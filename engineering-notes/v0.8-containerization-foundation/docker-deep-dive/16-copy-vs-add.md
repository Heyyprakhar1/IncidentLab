# COPY vs. ADD Explained: Source Resolution, Archive Semantics, Caching, and Production Decisions

---

## 1. COPY vs. ADD — Overview and Engineering Mental Model

### 1.1 Choosing by Required Behavior, Not Habit

Both `COPY` and `ADD` transfer files into an OCI image filesystem layer during `docker build`, yet they embody very different design philosophies:

- **`COPY` is single-purpose and explicit:** It copies files and directories verbatim from a local build context, an earlier build stage, an external OCI image, or a BuildKit named context (`--from=...`). It never unpacks archives on its own and never makes network requests.
- **`ADD` is multi-purpose:** Alongside local context copying, `ADD` automatically unpacks recognized local tar archives (detected by content magic bytes), fetches remote `http://` and `https://` URLs, and clones remote Git repositories (`#ref:subdir`) under BuildKit.

**Why `COPY` is the default choice for ordinary files:** When a `Dockerfile` says `COPY . /app/`, any reviewer immediately knows files enter `/app/` unmodified. Writing `ADD . /app/` or `ADD bundle.tar.gz /app/` introduces implicit magic-byte archive inspection—or, with `ADD <url>`, external network retrieval—that obscures build intent. At the same time, **`ADD` is neither deprecated nor inherently unsafe**: when you intentionally want BuildKit-verified remote downloads (`--checksum`), Git source fetching, or controlled tar extraction (`--unpack=true`), `ADD` is a documented, first-class instruction.

```dockerfile
# syntax=docker/dockerfile:1.20
FROM alpine:3.20

# Explicit verbatim copy (local archive stays a .tar.gz file)
COPY release.tar.gz /opt/raw/release.tar.gz

# Intentional local archive extraction (or ADD --unpack=false to keep literal)
ADD release.tar.gz /opt/unpacked/

# Intentional verified remote archive unpack (HTTP requires --unpack=true in 1.17+)
ADD --checksum=sha256:0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef \
    --unpack=true https://example.invalid/release.tar.gz /opt/remote/
```

*(Syntax mechanics, trailing-slash edge cases, and flag histories for each instruction individually are covered in [Chapter 03: The COPY Instruction](03-copy-instruction.md) and [Chapter 04: The ADD Instruction](04-add-instruction.md). This chapter focuses on comparative architecture and engineering selection.)*

### 1.2 Comparative Feature Matrix

| Capability / Behavior | `COPY` | `ADD` | Notes & Minimum Frontend |
| :--- | :--- | :--- | :--- |
| **Local context files & directories** | **Yes** | **Yes** | Both filter inputs through `.dockerignore` and block context escapes (`../`). |
| **Local tar archive auto-extraction** | **No** *(copied literally)* | **Yes** *(magic-byte tar sniff)* | `ADD` unpacks `tar`, `.tar.gz`, `.tar.bz2`, `.tar.xz`, `.tar.zst` unless `--unpack=false` (`1.17+`). |
| **Non-tar archives (`.zip`, plain `.gz`)** | **Copied literally** | **Copied literally** | Neither instruction unpacks `.zip` or standalone compressed files; use `RUN`. |
| **Multi-stage & external OCI (`--from`)** | **Yes** | **No** *(parse error)* | `ADD --from=...` fails at parse time (`unknown flag: --from` on `dockerfile:1.20`). |
| **Named build contexts (`--build-context`)** | **Yes** (`--from=<name>`) | **No** *(no `--from`)* | Requires BuildKit / Buildx (`COPY --from=<name>`). |
| **Parent path preservation (`--parents`)** | **Yes** (`1.20` stable; `1.7-labs`) | **No** *(parse error)* | `ADD --parents` fails at parse time (`unknown flag: --parents`). |
| **Remote HTTP / HTTPS download** | **No** | **Yes** | Defaults to `0:0`, mode **`0600`**, literal file unless `--unpack=true` (`1.17+`). |
| **Remote Git repository (`#ref:subdir`)** | **No** | **Yes** *(BuildKit only)* | Strips `.git` by default; pass `--keep-git-dir=true` (`1.5` stable / `1.1` table) to retain. |
| **Integrity check (`--checksum`)** | **No** | **Yes** *(remote HTTP/Git)* | HTTP `sha256:...` (`1.6+`); Git commit SHA (`1.16.0` impl). Not supported on local files. |
| **Ownership & permissions (`--chown`/`--chmod`)** | **Yes** | **Yes** *(caveat on tars)* | `--chmod` (`1.2` octal, `1.14` symbolic) did not rewrite extracted tar member modes in tested `BuildKit v0.26.2`. |
| **Independent rebased layer (`--link`)** | **Yes** (`1.4+`) | **Yes** (`1.4+`) | Both reject named `--chown` with `--link`; use numeric `UID:GID`. |
| **Inline exclusions (`--exclude`)** | **Yes** (`1.19` stable) | **Yes** (`1.19` stable) | Filters context/stage paths; did not filter internal tar members in tested `BuildKit v0.26.2`. |

### 1.3 Production Decision Matrix

| Engineering Requirement | Recommended Choice | Why This Choice Wins |
| :--- | :--- | :--- |
| **Application code, config files, dependency manifests** | **`COPY`** | Communicates literal copy intent cleanly; respects `.dockerignore`; supports `--chown`/`--chmod`/`--link`. |
| **Copying compiled binaries or assets from another stage/image/named context** | **`COPY --from=...`** | Only `COPY` supports `--from`; bypasses `.dockerignore` on earlier stages; keeps build tools out of runtime. |
| **Keeping a `.tar.gz` archive intact inside the image** | **`COPY`** *(or `ADD --unpack=false`)* | `COPY` guarantees no accidental extraction across all builders and frontend versions. |
| **Unpacking a trusted local tarball with no extra build-time tools** | **`ADD`** *(or `COPY` + `RUN tar`)* | Avoids installing/shipping `tar` in minimal/distroless targets; remember `--chown` if non-root owns files. |
| **Fetching a simple public HTTP(S) tarball/binary with known SHA-256** | **`ADD --checksum=...`** | Built-in SHA-256 check (`1.6+`) and optional `--unpack=true` (`1.17+`) without `curl`/`wget` in the image. |
| **Fetching a pinned Git commit into a build stage** | **`ADD <url>#<40-char-sha>`** | Clean worktree checkout without installing `git`; pair with `--checksum=<40-char-sha>`. |
| **Downloads needing custom auth headers, GPG/Cosign signatures, `.zip`, or post-unpack cleanup** | **`RUN --mount=type=secret`** *(+ `COPY --from`)* | Full CLI control (`curl`, `gpg`, `unzip`, `rm`) in one ephemeral layer; keeps secrets and temp archives out of final layers. |

---

## 2. Visual Source Resolution and Instruction Selection

### 2.1 Four-Stage Source-to-Production Architecture

![COPY vs. ADD Source Resolution, BuildKit Execution, and Production Decision Lifecycle](assets/copy-vs-add/copy-vs-add-source-resolution-and-decision-lifecycle.svg)

*Figure 1: Comparative architecture showing (1) input planes and `.dockerignore` boundaries, (2) `COPY` vs. `ADD` vs. `RUN` instruction selection, (3) BuildKit magic-byte extraction, modes, caching, and OCI image identity, and (4) security and production decision rules.*

### 2.2 Instruction-Selection Decision Flowchart

```mermaid
flowchart TD
    REQ["Need files or artifacts in an image layer"] --> SRC{"Where does the source live?"}

    SRC -- "Earlier stage, external OCI image,<br/>or --build-context name" --> CFROM["Use COPY --from=...<br/>(ADD --from is unsupported)"]
    SRC -- "Local build context" --> LTYPE{"Is source a tar archive<br/>to unpack during copy?"}
    LTYPE -- "No (regular file, dir, .zip, plain .gz,<br/>or keep .tar* as a literal file)" --> CLOCAL["Use COPY<br/>(explicit literal transfer; --parents / --exclude if needed)"]
    LTYPE -- "Yes (trusted tar/gz/bz2/xz/zst)" --> LTAR{"Need mode rewrite, member filter,<br/>or untrusted tar sanitization?"}
    LTAR -- "No" --> ALOCAL["Use ADD<br/>(auto-extracts by magic bytes; pair with --chown)"]
    LTAR -- "Yes" --> CRUN["Use COPY + RUN tar (or builder stage)<br/>for explicit chmod/filtering/cleanup"]

    SRC -- "Remote HTTP/HTTPS or Git URL" --> RCTRL{"Need custom CLI flags, GPG/Cosign sigs,<br/>.zip unpack, or single-layer cleanup?"}
    RCTRL -- "No (simple artifact + SHA-256<br/>or pinned 40-char Git commit)" --> AREM["Use ADD --checksum=...<br/>(+ --unpack=true for HTTP tar, --chmod for 0600 files,<br/>HTTP_AUTH_*/GIT_AUTH_*/--ssh for private auth)"]
    RCTRL -- "Yes" --> RSEC["Use RUN --mount=type=secret<br/>with curl/wget + explicit signature/hash check + cleanup<br/>(copy artifacts to runtime via COPY --from)"]
```

*Figure 2: Engineering decision workflow for selecting between `COPY`, `COPY --from`, `ADD`, and `RUN --mount=type=secret`.*

---

## 3. Comparative Syntax, Sources, Flags, and Destination Semantics

### 3.1 Build Context, `.dockerignore`, and Context Boundaries

Both `COPY` and `ADD` share identical local build-context boundaries:

1. **Context Root Containment:** Local `<src>` paths resolve relative to the build context root (`.` in `docker build .`). Neither `COPY` nor `ADD` can read arbitrary host files outside that root (`COPY ../outside.txt /app/` fails). In BuildKit, paths with `../` are normalized against the context root and fail if absent, whereas the legacy builder rejects `../` escaping the root explicitly.
2. **`.dockerignore` Filtering:** Before local `COPY` or `ADD` runs, the `.dockerignore` file at the build context root filters exposed paths (evaluating rules sequentially, last matching rule wins). Any path excluded by `.dockerignore` is invisible to **both** broad (`COPY . .`, `ADD . .`) and explicit (`COPY .env .`, `ADD .env .`) local instructions.
3. **Where `.dockerignore` Does *Not* Apply:** `.dockerignore` never filters files copied from an earlier stage or external image (`COPY --from=builder`), nor does it filter remote HTTP/Git `ADD` URLs. When using a BuildKit named context (`--build-context shared=../shared`), that named directory uses its own `.dockerignore` if present rather than the main context's `.dockerignore`.

### 3.2 Local Archives vs. Literal Files: Magic-Byte Inspection

The sharpest behavioral divergence on local inputs is how each instruction handles archives:

- **`COPY` always transfers verbatim:** `COPY app.tar.gz /opt/` places `/opt/app.tar.gz` as a compressed regular file, regardless of content bytes or filename.
- **`ADD` inspects magic bytes, not extensions:** On local regular files, `ADD` reads the file header to detect a tar archive (uncompressed `tar` or compressed via `gzip`, `bzip2`, `xz`, or `zstd`).
  - A valid gzipped tar stream named `misleading.bin` **is auto-extracted** by `ADD` into `<dest>`.
  - Plain text named `fake.tar.gz` **is copied literally** as `/dest/fake.tar.gz` because its bytes lack valid tar headers.
  - Standalone compressed files (`note.txt.gz`), `.zip` archives, and 0-byte files are **not** tar streams, so both `COPY` and `ADD` copy them literally.
- **Explicit Extraction Control (`--unpack`, `dockerfile:1.17+`):** `ADD --unpack=false` disables local tar auto-extraction (keeping `bundle.tar.gz` literal, just like `COPY`), while `ADD --unpack=true` enables extraction on remote HTTP/HTTPS tarballs (which otherwise download as literal files).

### 3.3 `COPY --from` vs. Remote `ADD` Sources

Only **`COPY`** reads from build stages, external OCI images, or named contexts; only **`ADD`** reads from remote HTTP/HTTPS or Git URLs:

- **`COPY --from=<stage|image|context>`:**
  - `<src>` always resolves from the root (`/`) of the `--from` source, **ignoring any `WORKDIR` declared in that earlier stage**. For example, if stage `builder` set `WORKDIR /build` and wrote `/build/app.bin`, `COPY --from=builder app.bin /app/` fails; you must write `COPY --from=builder /build/app.bin /app/`.
  - `COPY --from` works identically with local named contexts (`docker buildx build --build-context ext=../shared .`) as well as OCI images (`--from=alpine:3.20@...`).
  - `ADD --from=...` is **not supported**: on `Docker 29.1.3` / `BuildKit v0.26.2` (`docker/dockerfile:1.20`), it fails immediately at parse time (`unknown flag: --from`).
- **Remote HTTP/HTTPS (`ADD` only):**
  - Downloads are saved literally at `<dest>` (or `<dest>/<url-basename>` when `<dest>` ends with `/`) unless `--unpack=true` (`1.17+`) is specified.
  - Downloaded files default to UID/GID `0:0` and restrictive **`0600`** permissions (`-rw-------`). Pair executable scripts or non-root assets with `--chmod` and `--chown`.
- **Remote Git Repositories (`ADD` only, BuildKit):**
  - Supports `#<ref>:<subdir>` fragments (for example, `ADD https://example.invalid/repo.git#<40-char-sha>:sub /app/`).
  - Strips `.git` metadata by default; pass `--keep-git-dir=true` (`dockerfile:1.5` / reference table `1.1`) only when build tools require Git history.
  - Local `COPY` and `ADD` also support JSON array form (`COPY ["my dir/file.txt", "/dest/"]`) when paths contain spaces (per [Dockerfile Reference](https://docs.docker.com/reference/dockerfile/#copy)).

### 3.4 Destination Semantics and Comparative Flags

For local non-extracted files and directories, `COPY` and `ADD` share the same destination rules ([Chapter 03 §3](03-copy-instruction.md)):

- Relative `<dest>` anchors to the current stage's `WORKDIR`; absolute `<dest>` anchors to `/`.
- Trailing `/` on `<src>` directories is ignored—both `COPY src /app/` and `COPY src/ /app/` copy the *contents* of `src` into `/app/` rather than creating `/app/src/`.
- Multi-source copies (`COPY a.txt b.txt /app/`) or remote URLs preserving the URL basename require `<dest>` to end with `/` (or be an existing directory).
- Extracting a local or remote tar archive onto an existing regular file fails; always target a directory path (ending in `/`).

| Flag | `COPY` Support | `ADD` Support | Comparative Caveats (`dockerfile:1.20` / `BuildKit v0.26.2`) |
| :--- | :--- | :--- | :--- |
| **`--from=<src>`** | **Yes** | **No** | Parse error (`unknown flag: --from`) on `ADD`. |
| **`--parents`** | **Yes** (`1.20`) | **No** | Parse error (`unknown flag: --parents`) on `ADD`. |
| **`--unpack=<bool>`** | **No** | **Yes** (`1.17+`) | Controls local non-unpack (`false`) and remote HTTP tar unpack (`true`). |
| **`--checksum=<hash>`** | **No** | **Yes** (`1.6+` HTTP / `1.16` Git) | `sha256:<64-hex>` for HTTP; commit SHA for Git. Fails on local context files. |
| **`--keep-git-dir=<bool>`** | **No** | **Yes** (`1.5` / `1.1` table) | Retains `.git` directory on Git URL sources. |
| **`--chown=<u:g>`** | **Yes** | **Yes** | Defaults to `0:0` regardless of `USER`. Leaves existing dest dirs unchanged; sets UID/GID on newly created parent dirs and unpacked tar members. |
| **`--chmod=<mode>`** | **Yes** (`1.2`/`1.14`) | **Yes** (`1.2`/`1.14`) | Essential on remote HTTP `ADD` (`0600` default). **Did not** alter extracted tar member modes in tested `BuildKit v0.26.2`. |
| **`--link`** | **Yes** (`1.4+`) | **Yes** (`1.4+`) | Builds parent-less rebased layer; rejects named `--chown` (use numeric `UID:GID`); does not follow existing dest symlinks. |
| **`--exclude=<pat>`** | **Yes** (`1.19`) | **Yes** (`1.19`) | Excludes local/stage paths inline; **did not** filter internal tar members in tested `BuildKit v0.26.2`. |

---

## 4. BuildKit Execution, Filesystem Effects, and Cache Behaviour

### 4.1 Ownership, Permissions, and Layer Copy-Up

Both `COPY` and `ADD` default file ownership to **`0:0` (`root:root`)**, even when an earlier `USER` instruction is active:

- **Atomic `--chown` and `--chmod` vs. `RUN chown`/`chmod`:** Setting ownership or permissions in a follow-up `RUN chown -R` triggers an `overlayfs` Copy-on-Write copy-up, duplicating modified file entries into a second image layer (`docker history` logical size doubles). Passing `--chown=1000:1000 --chmod=0755` directly on `COPY` (or non-archive `ADD`) applies metadata inside the single copy layer.
- **Unpacked Tar Metadata Caveat:** When `ADD` extracts a local or remote tar archive, extracted files inherit permissions from the tar headers, and `--chmod` did **not** rewrite extracted member modes in `BuildKit v0.26.2` (`dockerfile:1.20`). If strict permission normalization is needed on extracted archive trees, unpack via `RUN tar` with explicit `chmod` in a builder stage and transfer via `COPY --from --chown --chmod`.
- **Numeric `UID:GID` with `--link`:** Because `--link` creates an isolated, parent-less layer merged via snapshot rebasing, it cannot read `/etc/passwd` or `/etc/group` from base layers; use numeric `--chown=1000:1000` rather than usernames.

### 4.2 BuildKit Cache Keys: `mtime`, Metadata, HTTP, and Git

BuildKit evaluates each `COPY` and `ADD` instruction as a vertex in a Directed Acyclic Graph (DAG):

1. **Local Files (`COPY` and `ADD`):**
   - Per Docker's [Build cache invalidation](https://docs.docker.com/build/cache/invalidation/) specification, **file modification timestamps (`mtime`) are ignored** in cache keys. Running `touch` on a local file without changing its bytes or permission bits leaves both `COPY` and `ADD` vertices **`CACHED`**.
   - Changing **file bytes**, **relevant permission metadata** (such as `chmod 0755` on a source file), **instruction flags** (`--chown`, `--chmod`, `--unpack`), or **parent stage state** causes the vertex—and downstream dependent steps in that stage—to re-execute (**`DONE`**).
2. **Remote HTTP/HTTPS (`ADD`):**
   - On rebuild without `--no-cache`, BuildKit contacts the HTTP server to fetch/revalidate the resource.
   - Updating an HTTP `Last-Modified` header while serving **identical response bytes** triggers HTTP retrieval while keeping the `ADD` copy vertex and downstream `RUN` steps **`CACHED`** (verified on `BuildKit v0.26.2`).
   - Changing response **bytes** causes the `ADD` copy vertex and downstream `RUN` steps to execute (`DONE`), and fails immediately with `digest mismatch` if `--checksum=sha256:...` no longer matches.
3. **Remote Git (`ADD`):**
   - A mutable branch (`#main`) or mutable tag (`#v1.0.0`) resolves to whatever commit the remote currently advertises; pushing a new commit invalidates the Git vertex (`DONE`).
   - Pinning `#<40-char-commit-sha>` alongside `--checksum=<40-char-commit-sha>` keeps the vertex **`CACHED`** even after `main` advances on the remote.

### 4.3 OCI Image Identity: Why Pinned Inputs Alone Do Not Guarantee Byte-Identical Images

Even when you pin `# syntax=docker/dockerfile:1.20@sha256:...`, `FROM alpine:3.20@sha256:...`, and identical source bytes, distinguish four separate OCI identity layers ([Chapter 11](11-label-instruction.md), [Chapter 14](14-healthcheck-instruction.md)):

| Identity Layer | Location / Inspection | Sensitivity to Build Timing & Metadata |
| :--- | :--- | :--- |
| **`rootfs.diff_ids`** | `config` JSON (`rootfs.diff_ids[]`) | Content SHA-256 of each uncompressed layer tar. Base layer `diff_id` stays identical; however, an uncached (`--no-cache`) `COPY`/`ADD` layer without `SOURCE_DATE_EPOCH` records current tar entry/auto-created directory timestamps (`mtime`), changing that layer's `diff_id`! |
| **Serialized `config` JSON** | `manifest.config.digest` | Records `rootfs.diff_ids`, `config`, and `history[].created` timestamps. Uncached rebuilds alter `created`, changing the `config` digest. |
| **Platform OCI Manifest** | `application/vnd.oci.image.manifest.v1+json` | References `config.digest` and compressed `layers[].digest`. Changes whenever `config` or layer blobs change. |
| **Outer OCI Index / `.Id`** | `docker image inspect -f '{{.Id}}'` (`index.json`) | On Docker `29.1.3` (OCI store), `.Id` reflects the outer index descriptor, which can also change across builds due to attached BuildKit provenance/attestation manifests even when the inner platform manifest and `diff_ids` match. |

In short: **pinned inputs guarantee what source bytes enter the build, not byte-for-byte identical image digests** across uncached rebuilds or varying timestamps/attestations. Reproducible OCI builds additionally require deterministic build timestamps (`SOURCE_DATE_EPOCH`), consistent cache/builder settings, and `--provenance=false` (or normalized attestation handling) where outer index equality is demanded.

---

## 5. Security, Reproducibility, and Production Decision-Making

### 5.1 Build Context & `.dockerignore` Are Hygiene Controls, Not Standalone Security

- **Always pair `COPY . .` with `.dockerignore`:** Exclude `.git/`, `.env`, local virtualenvs, build logs, and key files so they never bloat the context transfer or enter image layers.
- **Layer Persistence Warning:** Deleting a `COPY`-ed or `ADD`-ed secret in a subsequent `RUN rm` instruction **only writes an OCI whiteout entry**—the secret bytes remain permanently extractable inside the earlier layer tarball (`docker save`). Even copying secrets into a builder stage and omitting them from `COPY --from` can leak them via exported build caches (`--cache-to`) or retained intermediate stages.
- **Not a Complete Security Boundary:** `.dockerignore` protects only against accidental inclusion from the local context; it does not prevent files created inside stages (`COPY --from`), remote `ADD` downloads, or misconfigured `RUN` commands from introducing sensitive material. Always combine `.dockerignore` with build-time secret mounts (`RUN --mount=type=secret`, [Chapter 05](05-run-instruction.md)) and zero-secret build contexts.

### 5.2 Archive Extraction Risks and Trust Boundaries

Auto-extracting archives (`ADD local.tar.gz` or `ADD --unpack=true https://...`) parses tar headers and writes filesystem trees directly into the image:

1. **Path Traversal, Symlinks, and Overwrites:** Malicious tar archives historically used `../` path traversal or planted symlinks to escape `<dest>` or overwrite critical files. Although a synthetic `../` test on `BuildKit v0.26.2` clamped paths inside `<dest>` ([Chapter 04 §5.2](04-add-instruction.md)), single synthetic observations do **not** guarantee general immunity against symlink tricks, unexpected directory-merge overwrites, or future parser flaws.
2. **Preserved Permissions & Ownership:** Tar headers can carry `0777`, setuid/setgid bits, or arbitrary numeric UIDs/GIDs unless overridden or normalized (`--chown` overrides UID/GID; `--chmod` did not override extracted member modes in tested `BuildKit v0.26.2`).
3. **Decompression Bombs:** A small `.tar.gz` or `.tar.zst` in the build context can unpack into gigabytes of uncompressed layer data.

### 5.3 Remote Integrity, Mutability, and Authentication

- **Never Use Mutable URLs or Tags Unchecked:** Floating HTTP URLs (`.../latest.tar.gz`) and Git branches/tags (`#main`, `#v1.0.0`) can silently change upstream between builds. Pin HTTP artifacts with `--checksum=sha256:<64-hex>` and Git sources with `#<40-char-commit-sha>` + `--checksum=<40-char-commit-sha>`.
- **`--checksum` Guarantees Integrity, Not Publisher Authenticity:** `--checksum` verifies that downloaded bytes match the recorded SHA-256 digest; it does **not** verify who signed or published the upstream artifact, nor does it scan archive contents. When upstream projects provide GPG or Cosign signatures, verify signatures explicitly inside a `RUN` step (and copy only the verified artifact via `COPY --from`).
- **Remote Authentication Without Layer Leaks:** Never write `ADD https://user:token@...`—credentials in URLs bake into `Dockerfile` text, build logs, and `docker history`. Instead:
  - For BuildKit `ADD`, use host-scoped `--secret id=HTTP_AUTH_TOKEN_<host>` / `HTTP_AUTH_HEADER_<host>`, `--secret id=GIT_AUTH_TOKEN` / `GIT_AUTH_HEADER`, or `--ssh default` ([Build secrets](https://docs.docker.com/build/building/secrets/)).
  - When older builders lack `HTTP_AUTH_*`, or when downloads need custom headers, `.zip` extraction, signature checks, or deleting the downloaded archive in the **same layer**, use `RUN --mount=type=secret` with `curl`/`wget`, verify `sha256sum` / signatures, extract, and `rm` inside that single `RUN` instruction.

---

## 6. Hands-on Engineering Laboratories

All four laboratories are standalone Bash scripts designed to run sequentially under `bash -euo pipefail`. Each pins cached `alpine:3.20@sha256:d9e853e87e55526f6b2917df91a2115c36dd7c696a35be12163d44e6e2a4b6bc` and `# syntax=docker/dockerfile:1.20@sha256:26147acbda4f14c5add9946e2fd2ed543fc402884fd75146bd342a7f6271dc1d`, verifies the `>= 2.5 GiB` root disk floor, isolates temporary state in `/tmp`, binds local HTTP/Git fixtures exclusively to `127.0.0.1` ephemeral ports, cleans up chapter-owned resources via `EXIT` traps, and emits `CH16_LAB*_PASS` on its final line.

### Lab 1 — Local Files and Archive Behaviour

**Goal:** Compare `COPY` and `ADD` on ordinary files and directories, literal `.tar.gz` preservation vs. automatic extraction, misleading extensions (`misleading.bin` containing a gzipped tar vs. plain-text `fake.tar.gz`), non-tar compressed files (`.gz`, `.zip`), and explicit `ADD --unpack=false`.

```bash
#!/usr/bin/env bash
set -euo pipefail
RUN_ID="lab1-$(date +%s)-$$"
LAB_DIR=$(mktemp -d "/tmp/ch16-run-${RUN_ID}-XXXXXX")
CTX_DIR="$LAB_DIR/ctx"
SRC_DIR="$LAB_DIR/src"
LOG_DIR="$LAB_DIR/logs"
mkdir -p "$CTX_DIR/appdir" "$SRC_DIR/bundle" "$LOG_DIR"

BASE_IMG="alpine:3.20@sha256:d9e853e87e55526f6b2917df91a2115c36dd7c696a35be12163d44e6e2a4b6bc"
SYNTAX_LINE="# syntax=docker/dockerfile:1.20@sha256:26147acbda4f14c5add9946e2fd2ed543fc402884fd75146bd342a7f6271dc1d"
IMG_TEST="ch16-lab1-${RUN_ID}:test"

cleanup() {
  local rc=$? cleanup_err=0
  cd /tmp || true
  if docker image inspect "$IMG_TEST" >/dev/null 2>&1; then
    docker rmi "$IMG_TEST" >/dev/null || { echo "CLEANUP_WARN: failed rmi $IMG_TEST" >&2; cleanup_err=1; }
  fi
  if [ -n "${LAB_DIR:-}" ] && [ -e "$LAB_DIR" ]; then
    rm -rf "$LAB_DIR" || { echo "CLEANUP_WARN: failed rm -rf $LAB_DIR" >&2; cleanup_err=1; }
  fi
  [ "$rc" -ne 0 ] && return "$rc"
  return "$cleanup_err"
}
trap cleanup EXIT

AVAIL_BYTES=$(df -B1 --output=avail / | tail -n 1 | tr -d ' ')
[ "$AVAIL_BYTES" -ge 2684354560 ] || { echo "ABORT: / below 2.5 GiB ($AVAIL_BYTES bytes)"; exit 1; }

# Ordinary local file and directory
printf 'PLAIN_FILE_%s\n' "$RUN_ID" > "$CTX_DIR/plain.txt"
printf 'DIR_ITEM_%s\n' "$RUN_ID" > "$CTX_DIR/appdir/item.txt"

# Real tar.gz archive + misleadingly named copy (.bin)
printf 'TAR_MEMBER_%s\n' "$RUN_ID" > "$SRC_DIR/bundle/hello.txt"
tar -czf "$CTX_DIR/bundle.tar.gz" -C "$SRC_DIR/bundle" hello.txt
cp "$CTX_DIR/bundle.tar.gz" "$CTX_DIR/misleading.bin"

# Misleading .tar.gz extension containing plain text (not a tar stream)
printf 'NOT_A_TAR_STREAM_%s\n' "$RUN_ID" > "$CTX_DIR/fake.tar.gz"

# Non-tar compressed files (.gz and .zip)
printf 'RAW_GZ_PAYLOAD_%s\n' "$RUN_ID" | gzip -c > "$CTX_DIR/note.txt.gz"
python3 - "$CTX_DIR/pkg.zip" "$RUN_ID" <<'PY'
import sys, zipfile
with zipfile.ZipFile(sys.argv[1], "w") as zf:
    zf.writestr("inside.txt", f"ZIP_MEMBER_{sys.argv[2]}\n")
PY

TAR_SHA=$(sha256sum "$CTX_DIR/bundle.tar.gz" | awk '{print $1}')
MEMBER_SHA=$(sha256sum "$SRC_DIR/bundle/hello.txt" | awk '{print $1}')
FAKE_SHA=$(sha256sum "$CTX_DIR/fake.tar.gz" | awk '{print $1}')
GZ_SHA=$(sha256sum "$CTX_DIR/note.txt.gz" | awk '{print $1}')
ZIP_SHA=$(sha256sum "$CTX_DIR/pkg.zip" | awk '{print $1}')

cat > "$CTX_DIR/Dockerfile" <<EOF
${SYNTAX_LINE}
FROM ${BASE_IMG}

# 1. Ordinary file and directory comparison
COPY plain.txt /copy_plain/
ADD plain.txt /add_plain/
COPY appdir/ /copy_dir/
ADD appdir/ /add_dir/

# 2. Local tar.gz: COPY keeps literal file; ADD auto-extracts; ADD --unpack=false keeps literal
COPY bundle.tar.gz /copy_tar/
ADD bundle.tar.gz /add_tar/
ADD --unpack=false bundle.tar.gz /add_nounpack/

# 3. Misleading extensions (magic-byte inspection ignores filename suffix)
COPY misleading.bin /copy_mislead/
ADD misleading.bin /add_mislead/
ADD fake.tar.gz /add_fake/

# 4. Non-tar compressed formats remain literal in both COPY and ADD
COPY note.txt.gz /copy_gz/
ADD note.txt.gz /add_gz/
COPY pkg.zip /copy_zip/
ADD pkg.zip /add_zip/
EOF

docker build --no-cache --progress=plain -f "$CTX_DIR/Dockerfile" -t "$IMG_TEST" "$CTX_DIR" > "$LOG_DIR/build.log" 2>&1

OUT=$(docker run --rm "$IMG_TEST" sh -eu -c '
  echo "PLAIN_COPY=$(cat /copy_plain/plain.txt)"
  echo "PLAIN_ADD=$(cat /add_plain/plain.txt)"
  echo "DIR_COPY=$(cat /copy_dir/item.txt)"
  echo "DIR_ADD=$(cat /add_dir/item.txt)"
  sha256sum /copy_tar/bundle.tar.gz | awk "{print \"COPY_TAR=\" \$1}"
  sha256sum /add_tar/hello.txt | awk "{print \"ADD_TAR_MEMBER=\" \$1}"
  test ! -e /add_tar/bundle.tar.gz
  sha256sum /add_nounpack/bundle.tar.gz | awk "{print \"ADD_NOUNPACK=\" \$1}"
  test ! -e /add_nounpack/hello.txt
  sha256sum /copy_mislead/misleading.bin | awk "{print \"COPY_MISLEAD=\" \$1}"
  sha256sum /add_mislead/hello.txt | awk "{print \"ADD_MISLEAD_MEMBER=\" \$1}"
  test ! -e /add_mislead/misleading.bin
  sha256sum /add_fake/fake.tar.gz | awk "{print \"ADD_FAKE=\" \$1}"
  sha256sum /copy_gz/note.txt.gz | awk "{print \"COPY_GZ=\" \$1}"
  sha256sum /add_gz/note.txt.gz | awk "{print \"ADD_GZ=\" \$1}"
  sha256sum /copy_zip/pkg.zip | awk "{print \"COPY_ZIP=\" \$1}"
  sha256sum /add_zip/pkg.zip | awk "{print \"ADD_ZIP=\" \$1}"
  test ! -d /add_zip/inside.txt
')

printf '%s\n' "$OUT" | grep -qx "PLAIN_COPY=PLAIN_FILE_${RUN_ID}"
printf '%s\n' "$OUT" | grep -qx "PLAIN_ADD=PLAIN_FILE_${RUN_ID}"
printf '%s\n' "$OUT" | grep -qx "DIR_COPY=DIR_ITEM_${RUN_ID}"
printf '%s\n' "$OUT" | grep -qx "DIR_ADD=DIR_ITEM_${RUN_ID}"
printf '%s\n' "$OUT" | grep -qx "COPY_TAR=${TAR_SHA}"
printf '%s\n' "$OUT" | grep -qx "ADD_TAR_MEMBER=${MEMBER_SHA}"
printf '%s\n' "$OUT" | grep -qx "ADD_NOUNPACK=${TAR_SHA}"
printf '%s\n' "$OUT" | grep -qx "COPY_MISLEAD=${TAR_SHA}"
printf '%s\n' "$OUT" | grep -qx "ADD_MISLEAD_MEMBER=${MEMBER_SHA}"
printf '%s\n' "$OUT" | grep -qx "ADD_FAKE=${FAKE_SHA}"
printf '%s\n' "$OUT" | grep -qx "COPY_GZ=${GZ_SHA}"
printf '%s\n' "$OUT" | grep -qx "ADD_GZ=${GZ_SHA}"
printf '%s\n' "$OUT" | grep -qx "COPY_ZIP=${ZIP_SHA}"
printf '%s\n' "$OUT" | grep -qx "ADD_ZIP=${ZIP_SHA}"

echo "CH16_LAB1_PASS"
```

**Expected Output:** `CH16_LAB1_PASS`, proving `COPY` preserves archives literally, `ADD` unpacks by magic bytes (`bundle.tar.gz` and `misleading.bin`) while leaving plain-text `fake.tar.gz`, `.gz`, `.zip`, and `--unpack=false` files intact.

---

### Lab 2 — Source Resolution and Build Boundaries

**Goal:** Verify build-context `.dockerignore` enforcement across `COPY` and `ADD`, context-root confinement (`../outside.txt`), `COPY --from=<stage>` bypassing `.dockerignore` and resolving from stage `/`, `COPY --from=<named-context>` via `--build-context`, controlled loopback HTTP and smart-HTTP Git `ADD` fixtures, and parse rejection of `ADD --from`.

```bash
#!/usr/bin/env bash
set -euo pipefail
RUN_ID="lab2-$(date +%s)-$$"
LAB_DIR=$(mktemp -d "/tmp/ch16-run-${RUN_ID}-XXXXXX")
CTX_DIR="$LAB_DIR/ctx"
EXT_DIR="$LAB_DIR/extctx"
HTTP_DIR="$LAB_DIR/http"
GIT_ROOT="$LAB_DIR/repos"
LOG_DIR="$LAB_DIR/logs"
mkdir -p "$CTX_DIR" "$EXT_DIR" "$HTTP_DIR/src" "$GIT_ROOT" "$LAB_DIR/work/sub" "$LOG_DIR"

BASE_IMG="alpine:3.20@sha256:d9e853e87e55526f6b2917df91a2115c36dd7c696a35be12163d44e6e2a4b6bc"
SYNTAX_LINE="# syntax=docker/dockerfile:1.20@sha256:26147acbda4f14c5add9946e2fd2ed543fc402884fd75146bd342a7f6271dc1d"
IMG_OK="ch16-lab2-${RUN_ID}:ok"
IMG_FAIL="ch16-lab2-${RUN_ID}:fail"
HPID=""
GPID=""

cleanup() {
  local rc=$? cleanup_err=0
  cd /tmp || true
  for p in "$HPID" "$GPID"; do
    if [ -n "$p" ] && kill -0 "$p" 2>/dev/null; then
      kill "$p" 2>/dev/null || true
      wait "$p" 2>/dev/null || true
    fi
  done
  for img in "$IMG_OK" "$IMG_FAIL"; do
    if docker image inspect "$img" >/dev/null 2>&1; then
      docker rmi "$img" >/dev/null || { echo "CLEANUP_WARN: failed rmi $img" >&2; cleanup_err=1; }
    fi
  done
  if [ -n "${LAB_DIR:-}" ] && [ -e "$LAB_DIR" ]; then
    rm -rf "$LAB_DIR" || { echo "CLEANUP_WARN: failed rm -rf $LAB_DIR" >&2; cleanup_err=1; }
  fi
  [ "$rc" -ne 0 ] && return "$rc"
  return "$cleanup_err"
}
trap cleanup EXIT

AVAIL_BYTES=$(df -B1 --output=avail / | tail -n 1 | tr -d ' ')
[ "$AVAIL_BYTES" -ge 2684354560 ] || { echo "ABORT: / below 2.5 GiB ($AVAIL_BYTES bytes)"; exit 1; }

expect_build_fail() {
  local df_path="$1" tag="$2" log_path="$3" expected_re="$4"
  shift 4
  local rc=0
  if docker build --no-cache --progress=plain "$@" -f "$df_path" -t "$tag" "$CTX_DIR" > "$log_path" 2>&1; then
    rc=0
  else
    rc=$?
  fi
  [ "$rc" -ne 0 ] || { echo "ERROR: expected build failure for $df_path" >&2; return 1; }
  grep -qiE "$expected_re" "$log_path" || { echo "ERROR: expected pattern '$expected_re' in $log_path" >&2; cat "$log_path" >&2; return 1; }
}

# Main build context + sibling outside file + .dockerignore
printf 'OUTSIDE_%s\n' "$RUN_ID" > "$LAB_DIR/outside.txt"
printf 'CTX_VISIBLE_%s\n' "$RUN_ID" > "$CTX_DIR/visible.txt"
printf 'CTX_IGNORED_%s\n' "$RUN_ID" > "$CTX_DIR/ignored.secret"
printf 'ignored.secret\n' > "$CTX_DIR/.dockerignore"

# External named context with its own .dockerignore
printf 'EXT_KEEP_%s\n' "$RUN_ID" > "$EXT_DIR/ext_keep.txt"
printf 'EXT_IGNORED_%s\n' "$RUN_ID" > "$EXT_DIR/ext_ignored.txt"
printf 'ext_ignored.txt\n' > "$EXT_DIR/.dockerignore"

# Loopback HTTP server (127.0.0.1 ephemeral port only)
printf 'HTTP_UNPACKED_%s\n' "$RUN_ID" > "$HTTP_DIR/src/from_http.txt"
tar -czf "$HTTP_DIR/remote.tar.gz" -C "$HTTP_DIR/src" from_http.txt
python3 - "$HTTP_DIR" "$LAB_DIR/hport" <<'PY' &
import http.server, sys
root, port_file = sys.argv[1:3]
class Quiet(http.server.SimpleHTTPRequestHandler):
    def __init__(self, *args, **kwargs):
        super().__init__(*args, directory=root, **kwargs)
    def log_message(self, fmt, *args): pass
srv = http.server.ThreadingHTTPServer(("127.0.0.1", 0), Quiet)
with open(port_file, "w") as f:
    f.write(str(srv.server_address[1]))
srv.serve_forever()
PY
HPID=$!
for _ in $(seq 1 50); do [ -s "$LAB_DIR/hport" ] && break; sleep 0.1; done
[ -s "$LAB_DIR/hport" ]
HPORT=$(cat "$LAB_DIR/hport")

# Loopback smart-HTTP Git fixture (127.0.0.1 ephemeral port only)
HTTP_BACKEND="$(git --exec-path)/git-http-backend"
[ -x "$HTTP_BACKEND" ]
(
  cd "$LAB_DIR/work"
  git init -q -b main
  git config user.email "lab@example.com"
  git config user.name "Lab"
  printf 'GIT_ROOT_%s\n' "$RUN_ID" > root.txt
  printf 'GIT_SUB_%s\n' "$RUN_ID" > sub/sub.txt
  git add . && git commit -q -m "initial"
  git clone -q --bare "$LAB_DIR/work" "$GIT_ROOT/sample.git"
)
python3 - "$GIT_ROOT" "$HTTP_BACKEND" "$LAB_DIR/gport" <<'PY' &
import http.server, os, subprocess, sys
git_root, backend, port_file = sys.argv[1:4]
class GitHandler(http.server.BaseHTTPRequestHandler):
    def log_message(self, fmt, *args): pass
    def handle_cgi(self):
        path_info, _, query = self.path.partition("?")
        env = os.environ.copy()
        env.update({
            "GIT_PROJECT_ROOT": git_root,
            "GIT_HTTP_EXPORT_ALL": "1",
            "PATH_INFO": path_info,
            "QUERY_STRING": query,
            "REQUEST_METHOD": self.command,
            "CONTENT_TYPE": self.headers.get("Content-Type", ""),
        })
        clen = self.headers.get("Content-Length")
        body = self.rfile.read(int(clen)) if clen else b""
        if clen:
            env["CONTENT_LENGTH"] = clen
        p = subprocess.run([backend], input=body, env=env, capture_output=True)
        head, _, payload = p.stdout.partition(b"\r\n\r\n")
        if not payload and b"\n\n" in p.stdout:
            head, _, payload = p.stdout.partition(b"\n\n")
        status, headers = 200, []
        for line in head.decode("latin1").splitlines():
            if line.lower().startswith("status:"):
                status = int(line.split(":", 1)[1].strip().split()[0])
            elif ":" in line:
                k, v = line.split(":", 1)
                headers.append((k.strip(), v.strip()))
        self.send_response(status)
        for k, v in headers:
            self.send_header(k, v)
        self.end_headers()
        self.wfile.write(payload)
    def do_GET(self): self.handle_cgi()
    def do_POST(self): self.handle_cgi()
srv = http.server.ThreadingHTTPServer(("127.0.0.1", 0), GitHandler)
with open(port_file, "w") as f:
    f.write(str(srv.server_address[1]))
srv.serve_forever()
PY
GPID=$!
for _ in $(seq 1 50); do [ -s "$LAB_DIR/gport" ] && break; sleep 0.1; done
[ -s "$LAB_DIR/gport" ]
GPORT=$(cat "$LAB_DIR/gport")

# Positive verification Dockerfile across all source planes
cat > "$CTX_DIR/Dockerfile.ok" <<EOF
${SYNTAX_LINE}
FROM ${BASE_IMG} AS builder
WORKDIR /build
RUN printf 'STAGE_ART_%s\n' "${RUN_ID}" > /build/stage_art.txt && \
    printf 'STAGE_IGNORED_NAME_%s\n' "${RUN_ID}" > /build/ignored.secret

FROM ${BASE_IMG}
WORKDIR /app
# 1. Local context
COPY visible.txt /app/copy_visible.txt
ADD visible.txt /app/add_visible.txt
# 2. Stage --from bypasses .dockerignore and anchors src at stage '/'
COPY --from=builder /build/stage_art.txt /app/
COPY --from=builder /build/ignored.secret /app/from_stage.secret
# 3. External named context (--build-context extctx=...)
COPY --from=extctx ext_keep.txt /app/
# 4. Controlled loopback HTTP ADD (literal default 0600 vs --unpack=true)
ADD http://127.0.0.1:${HPORT}/remote.tar.gz /http_raw/
ADD --unpack=true http://127.0.0.1:${HPORT}/remote.tar.gz /http_unpacked/
# 5. Controlled loopback smart-HTTP Git ADD (#ref:subdir & --keep-git-dir)
ADD http://127.0.0.1:${GPORT}/sample.git#main:sub /git_sub/
ADD --keep-git-dir=true http://127.0.0.1:${GPORT}/sample.git#main /git_kept/
EOF

docker build --no-cache --progress=plain \
  --build-context "extctx=$EXT_DIR" \
  -f "$CTX_DIR/Dockerfile.ok" -t "$IMG_OK" "$CTX_DIR" > "$LOG_DIR/ok.log" 2>&1

OUT=$(docker run --rm "$IMG_OK" sh -eu -c '
  echo "COPY_VIS=$(cat /app/copy_visible.txt)"
  echo "ADD_VIS=$(cat /app/add_visible.txt)"
  echo "STAGE_ART=$(cat /app/stage_art.txt)"
  echo "STAGE_IGN=$(cat /app/from_stage.secret)"
  echo "EXT_KEEP=$(cat /app/ext_keep.txt)"
  echo "HTTP_MODE=$(stat -c "%a" /http_raw/remote.tar.gz)"
  echo "HTTP_UNPACK=$(cat /http_unpacked/from_http.txt)"
  echo "GIT_SUB=$(cat /git_sub/sub.txt)"
  test ! -d /git_sub/.git
  test -d /git_kept/.git && echo "GIT_KEPT_DIR=yes"
  echo "GIT_KEPT_ROOT=$(cat /git_kept/root.txt)"
')

printf '%s\n' "$OUT" | grep -qx "COPY_VIS=CTX_VISIBLE_${RUN_ID}"
printf '%s\n' "$OUT" | grep -qx "ADD_VIS=CTX_VISIBLE_${RUN_ID}"
printf '%s\n' "$OUT" | grep -qx "STAGE_ART=STAGE_ART_${RUN_ID}"
printf '%s\n' "$OUT" | grep -qx "STAGE_IGN=STAGE_IGNORED_NAME_${RUN_ID}"
printf '%s\n' "$OUT" | grep -qx "EXT_KEEP=EXT_KEEP_${RUN_ID}"
printf '%s\n' "$OUT" | grep -qx "HTTP_MODE=600"
printf '%s\n' "$OUT" | grep -qx "HTTP_UNPACK=HTTP_UNPACKED_${RUN_ID}"
printf '%s\n' "$OUT" | grep -qx "GIT_SUB=GIT_SUB_${RUN_ID}"
printf '%s\n' "$OUT" | grep -qx "GIT_KEPT_DIR=yes"
printf '%s\n' "$OUT" | grep -qx "GIT_KEPT_ROOT=GIT_ROOT_${RUN_ID}"

# Negative boundary tests:
cat > "$CTX_DIR/Dockerfile.ign_copy" <<EOF
${SYNTAX_LINE}
FROM ${BASE_IMG}
COPY ignored.secret /out/
EOF
expect_build_fail "$CTX_DIR/Dockerfile.ign_copy" "$IMG_FAIL" "$LOG_DIR/ign_copy.log" "not found"

cat > "$CTX_DIR/Dockerfile.ign_add" <<EOF
${SYNTAX_LINE}
FROM ${BASE_IMG}
ADD ignored.secret /out/
EOF
expect_build_fail "$CTX_DIR/Dockerfile.ign_add" "$IMG_FAIL" "$LOG_DIR/ign_add.log" "not found"

cat > "$CTX_DIR/Dockerfile.outside" <<EOF
${SYNTAX_LINE}
FROM ${BASE_IMG}
COPY ../outside.txt /out/
EOF
expect_build_fail "$CTX_DIR/Dockerfile.outside" "$IMG_FAIL" "$LOG_DIR/outside.log" "not found"

cat > "$CTX_DIR/Dockerfile.ext_ign" <<EOF
${SYNTAX_LINE}
FROM ${BASE_IMG}
COPY --from=extctx ext_ignored.txt /out/
EOF
expect_build_fail "$CTX_DIR/Dockerfile.ext_ign" "$IMG_FAIL" "$LOG_DIR/ext_ign.log" "not found" --build-context "extctx=$EXT_DIR"

cat > "$CTX_DIR/Dockerfile.stage_wd" <<EOF
${SYNTAX_LINE}
FROM ${BASE_IMG} AS builder
WORKDIR /build
RUN echo ok > /build/only_in_build.txt
FROM ${BASE_IMG}
COPY --from=builder only_in_build.txt /out/
EOF
expect_build_fail "$CTX_DIR/Dockerfile.stage_wd" "$IMG_FAIL" "$LOG_DIR/stage_wd.log" "not found"

cat > "$CTX_DIR/Dockerfile.add_from" <<EOF
${SYNTAX_LINE}
FROM ${BASE_IMG} AS builder
RUN echo ok > /art.txt
FROM ${BASE_IMG}
ADD --from=builder /art.txt /out/
EOF
expect_build_fail "$CTX_DIR/Dockerfile.add_from" "$IMG_FAIL" "$LOG_DIR/add_from.log" "unknown flag: --from"

echo "CH16_LAB2_PASS"
```

**Expected Output:** `CH16_LAB2_PASS`, verifying context boundaries, `.dockerignore` scope, `--from` stage and named contexts, loopback HTTP/Git `ADD`, and `ADD --from` parse rejection.

---

### Lab 3 — Cache Behaviour and Reproducibility

**Goal:** Inspect exact BuildKit `--progress=plain` vertex lines (`DONE` vs. `CACHED`) and output bytes across unchanged inputs, `mtime`-only `touch`, mode changes, byte changes, HTTP `Last-Modified` vs. body changes, `ADD --checksum` pass/fail, Git pinned commit SHA vs. mutable `#main`, and `docker save` OCI `rootfs.diff_ids` / `config` / platform manifest / outer `.Id` differences.

```bash
#!/usr/bin/env bash
set -euo pipefail
RUN_ID="lab3-$(date +%s)-$$"
LAB_DIR=$(mktemp -d "/tmp/ch16-run-${RUN_ID}-XXXXXX")
CTX_LOCAL="$LAB_DIR/ctx_local"
CTX_HTTP="$LAB_DIR/ctx_http"
CTX_GIT="$LAB_DIR/ctx_git"
HTTP_STATE="$LAB_DIR/http_state"
GIT_ROOT="$LAB_DIR/repos"
LOG_DIR="$LAB_DIR/logs"
mkdir -p "$CTX_LOCAL" "$CTX_HTTP" "$CTX_GIT" "$HTTP_STATE" "$GIT_ROOT" "$LAB_DIR/work" "$LOG_DIR"

BASE_IMG="alpine:3.20@sha256:d9e853e87e55526f6b2917df91a2115c36dd7c696a35be12163d44e6e2a4b6bc"
SYNTAX_LINE="# syntax=docker/dockerfile:1.20@sha256:26147acbda4f14c5add9946e2fd2ed543fc402884fd75146bd342a7f6271dc1d"
IMG_COPY="ch16-lab3-${RUN_ID}:copy"
IMG_ADD="ch16-lab3-${RUN_ID}:add"
IMG_HTTP="ch16-lab3-${RUN_ID}:http"
IMG_GIT_PIN="ch16-lab3-${RUN_ID}:gitpin"
IMG_GIT_MUT="ch16-lab3-${RUN_ID}:gitmut"
IMG_BAD="ch16-lab3-${RUN_ID}:bad"
IMG_ID1="ch16-lab3-${RUN_ID}:id1"
IMG_ID2="ch16-lab3-${RUN_ID}:id2"
HPID=""
GPID=""

cleanup() {
  local rc=$? cleanup_err=0
  cd /tmp || true
  for p in "$HPID" "$GPID"; do
    if [ -n "$p" ] && kill -0 "$p" 2>/dev/null; then
      kill "$p" 2>/dev/null || true
      wait "$p" 2>/dev/null || true
    fi
  done
  for img in "$IMG_COPY" "$IMG_ADD" "$IMG_HTTP" "$IMG_GIT_PIN" "$IMG_GIT_MUT" "$IMG_BAD" "$IMG_ID1" "$IMG_ID2"; do
    if docker image inspect "$img" >/dev/null 2>&1; then
      docker rmi "$img" >/dev/null || { echo "CLEANUP_WARN: failed rmi $img" >&2; cleanup_err=1; }
    fi
  done
  if [ -n "${LAB_DIR:-}" ] && [ -e "$LAB_DIR" ]; then
    rm -rf "$LAB_DIR" || { echo "CLEANUP_WARN: failed rm -rf $LAB_DIR" >&2; cleanup_err=1; }
  fi
  [ "$rc" -ne 0 ] && return "$rc"
  return "$cleanup_err"
}
trap cleanup EXIT

AVAIL_BYTES=$(df -B1 --output=avail / | tail -n 1 | tr -d ' ')
[ "$AVAIL_BYTES" -ge 2684354560 ] || { echo "ABORT: / below 2.5 GiB ($AVAIL_BYTES bytes)"; exit 1; }

assert_vertex_state() {
  local log_file="$1" pattern="$2" expected_state="$3"
  python3 - "$log_file" "$pattern" "$expected_state" <<'PY'
import re, sys
log_text = open(sys.argv[1], encoding="utf-8", errors="replace").read()
pat, want = sys.argv[2], sys.argv[3]
matches = re.findall(r'^#\d+\s+\[[^\]]+\]\s+.*' + re.escape(pat) + r'.*$', log_text, re.M)
if not matches:
    raise SystemExit(f"Vertex not found for pattern: {pat}")
vid = matches[-1].split()[0]
vlines = [ln for ln in log_text.splitlines() if ln.startswith(vid + " ")]
block = "\n".join(vlines)
is_cached = any(ln.strip() == f"{vid} CACHED" for ln in vlines)
is_done = any(ln.startswith(f"{vid} DONE ") for ln in vlines)
actual = "CACHED" if is_cached else ("DONE" if is_done else "UNKNOWN")
if actual != want:
    raise SystemExit(f"Pattern {pat!r} ({vid}) expected {want}, got {actual}\n{block}")
PY
}

# --- Part 1: Local COPY & ADD cache behavior (unchanged, mtime, mode, bytes) ---
printf 'COPY_V1_%s\n' "$RUN_ID" > "$CTX_LOCAL/copy_src.txt"
printf 'ADD_V1_%s\n' "$RUN_ID" > "$CTX_LOCAL/add_src.txt"
chmod 0644 "$CTX_LOCAL/copy_src.txt" "$CTX_LOCAL/add_src.txt"

cat > "$CTX_LOCAL/Dockerfile.copy" <<EOF
${SYNTAX_LINE}
FROM ${BASE_IMG}
COPY copy_src.txt /app/copy_src.txt
EOF
cat > "$CTX_LOCAL/Dockerfile.add" <<EOF
${SYNTAX_LINE}
FROM ${BASE_IMG}
ADD add_src.txt /app/add_src.txt
EOF

# B1: First build -> both DONE
docker build --progress=plain -f "$CTX_LOCAL/Dockerfile.copy" -t "$IMG_COPY" "$CTX_LOCAL" > "$LOG_DIR/bc1.log" 2>&1
docker build --progress=plain -f "$CTX_LOCAL/Dockerfile.add" -t "$IMG_ADD" "$CTX_LOCAL" > "$LOG_DIR/ba1.log" 2>&1
assert_vertex_state "$LOG_DIR/bc1.log" "COPY copy_src.txt /app/copy_src.txt" "DONE"
assert_vertex_state "$LOG_DIR/ba1.log" "ADD add_src.txt /app/add_src.txt" "DONE"

# B2: Unchanged inputs -> both CACHED
docker build --progress=plain -f "$CTX_LOCAL/Dockerfile.copy" -t "$IMG_COPY" "$CTX_LOCAL" > "$LOG_DIR/bc2.log" 2>&1
docker build --progress=plain -f "$CTX_LOCAL/Dockerfile.add" -t "$IMG_ADD" "$CTX_LOCAL" > "$LOG_DIR/ba2.log" 2>&1
assert_vertex_state "$LOG_DIR/bc2.log" "COPY copy_src.txt /app/copy_src.txt" "CACHED"
assert_vertex_state "$LOG_DIR/ba2.log" "ADD add_src.txt /app/add_src.txt" "CACHED"

# B3: mtime-only touch -> both remain CACHED
touch -d "+10 minutes" "$CTX_LOCAL/copy_src.txt" "$CTX_LOCAL/add_src.txt"
docker build --progress=plain -f "$CTX_LOCAL/Dockerfile.copy" -t "$IMG_COPY" "$CTX_LOCAL" > "$LOG_DIR/bc3.log" 2>&1
docker build --progress=plain -f "$CTX_LOCAL/Dockerfile.add" -t "$IMG_ADD" "$CTX_LOCAL" > "$LOG_DIR/ba3.log" 2>&1
assert_vertex_state "$LOG_DIR/bc3.log" "COPY copy_src.txt /app/copy_src.txt" "CACHED"
assert_vertex_state "$LOG_DIR/ba3.log" "ADD add_src.txt /app/add_src.txt" "CACHED"

# B4: Mode metadata change on copy_src.txt -> COPY DONE (mode 755), ADD still CACHED
chmod 0755 "$CTX_LOCAL/copy_src.txt"
docker build --progress=plain -f "$CTX_LOCAL/Dockerfile.copy" -t "$IMG_COPY" "$CTX_LOCAL" > "$LOG_DIR/bc4.log" 2>&1
docker build --progress=plain -f "$CTX_LOCAL/Dockerfile.add" -t "$IMG_ADD" "$CTX_LOCAL" > "$LOG_DIR/ba4.log" 2>&1
assert_vertex_state "$LOG_DIR/bc4.log" "COPY copy_src.txt /app/copy_src.txt" "DONE"
assert_vertex_state "$LOG_DIR/ba4.log" "ADD add_src.txt /app/add_src.txt" "CACHED"
[ "$(docker run --rm "$IMG_COPY" stat -c '%a' /app/copy_src.txt)" = "755" ]

# B5: Source byte edit on add_src.txt -> ADD DONE, COPY still CACHED
printf 'ADD_V2_%s\n' "$RUN_ID" > "$CTX_LOCAL/add_src.txt"
docker build --progress=plain -f "$CTX_LOCAL/Dockerfile.copy" -t "$IMG_COPY" "$CTX_LOCAL" > "$LOG_DIR/bc5.log" 2>&1
docker build --progress=plain -f "$CTX_LOCAL/Dockerfile.add" -t "$IMG_ADD" "$CTX_LOCAL" > "$LOG_DIR/ba5.log" 2>&1
assert_vertex_state "$LOG_DIR/bc5.log" "COPY copy_src.txt /app/copy_src.txt" "CACHED"
assert_vertex_state "$LOG_DIR/ba5.log" "ADD add_src.txt /app/add_src.txt" "DONE"
[ "$(docker run --rm "$IMG_ADD" cat /app/add_src.txt)" = "ADD_V2_${RUN_ID}" ]

# --- Part 2: Remote HTTP caching (Last-Modified vs bytes) & --checksum ---
printf 'HTTP_BODY_V1_%s\n' "$RUN_ID" > "$HTTP_STATE/body.txt"
printf 'Wed, 05 Dec 2026 09:00:00 GMT' > "$HTTP_STATE/lastmod.txt"

python3 - "$HTTP_STATE" "$LAB_DIR/hport" <<'PY' &
import http.server, os, sys
state_dir, port_file = sys.argv[1:3]
class Handler(http.server.BaseHTTPRequestHandler):
    def log_message(self, fmt, *args): pass
    def do_GET(self):
        body = open(os.path.join(state_dir, "body.txt"), "rb").read()
        lm = open(os.path.join(state_dir, "lastmod.txt"), encoding="utf-8").read().strip()
        self.send_response(200)
        self.send_header("Content-Type", "text/plain")
        self.send_header("Content-Length", str(len(body)))
        self.send_header("Last-Modified", lm)
        self.end_headers()
        self.wfile.write(body)
srv = http.server.ThreadingHTTPServer(("127.0.0.1", 0), Handler)
with open(port_file, "w") as f:
    f.write(str(srv.server_address[1]))
srv.serve_forever()
PY
HPID=$!
for _ in $(seq 1 50); do [ -s "$LAB_DIR/hport" ] && break; sleep 0.1; done
[ -s "$LAB_DIR/hport" ]
HPORT=$(cat "$LAB_DIR/hport")

cat > "$CTX_HTTP/Dockerfile" <<EOF
${SYNTAX_LINE}
FROM ${BASE_IMG}
ADD http://127.0.0.1:${HPORT}/artifact.txt /app/artifact.txt
RUN cp /app/artifact.txt /app/artifact_copy.txt
EOF

docker build --progress=plain -f "$CTX_HTTP/Dockerfile" -t "$IMG_HTTP" "$CTX_HTTP" > "$LOG_DIR/h1.log" 2>&1
assert_vertex_state "$LOG_DIR/h1.log" "ADD http://127.0.0.1:${HPORT}/artifact.txt /app/artifact.txt" "DONE"
assert_vertex_state "$LOG_DIR/h1.log" "RUN cp /app/artifact.txt /app/artifact_copy.txt" "DONE"

# H2: Update Last-Modified header with identical bytes -> ADD & RUN stay CACHED
printf 'Wed, 05 Dec 2026 09:10:00 GMT' > "$HTTP_STATE/lastmod.txt"
docker build --progress=plain -f "$CTX_HTTP/Dockerfile" -t "$IMG_HTTP" "$CTX_HTTP" > "$LOG_DIR/h2.log" 2>&1
assert_vertex_state "$LOG_DIR/h2.log" "ADD http://127.0.0.1:${HPORT}/artifact.txt /app/artifact.txt" "CACHED"
assert_vertex_state "$LOG_DIR/h2.log" "RUN cp /app/artifact.txt /app/artifact_copy.txt" "CACHED"

# H3: Change HTTP response bytes -> ADD & RUN execute DONE
printf 'HTTP_BODY_V2_%s\n' "$RUN_ID" > "$HTTP_STATE/body.txt"
docker build --progress=plain -f "$CTX_HTTP/Dockerfile" -t "$IMG_HTTP" "$CTX_HTTP" > "$LOG_DIR/h3.log" 2>&1
assert_vertex_state "$LOG_DIR/h3.log" "ADD http://127.0.0.1:${HPORT}/artifact.txt /app/artifact.txt" "DONE"
assert_vertex_state "$LOG_DIR/h3.log" "RUN cp /app/artifact.txt /app/artifact_copy.txt" "DONE"
[ "$(docker run --rm "$IMG_HTTP" cat /app/artifact_copy.txt)" = "HTTP_BODY_V2_${RUN_ID}" ]

# H4: Valid vs wrong ADD --checksum=sha256:...
GOOD_SHA=$(sha256sum "$HTTP_STATE/body.txt" | awk '{print $1}')
BAD_SHA="0000000000000000000000000000000000000000000000000000000000000000"
cat > "$CTX_HTTP/Dockerfile.goodsum" <<EOF
${SYNTAX_LINE}
FROM ${BASE_IMG}
ADD --checksum=sha256:${GOOD_SHA} http://127.0.0.1:${HPORT}/artifact.txt /app/verified.txt
EOF
docker build --no-cache --progress=plain -f "$CTX_HTTP/Dockerfile.goodsum" -t "$IMG_HTTP" "$CTX_HTTP" > "$LOG_DIR/hgood.log" 2>&1
[ "$(docker run --rm "$IMG_HTTP" cat /app/verified.txt)" = "HTTP_BODY_V2_${RUN_ID}" ]

cat > "$CTX_HTTP/Dockerfile.badsum" <<EOF
${SYNTAX_LINE}
FROM ${BASE_IMG}
ADD --checksum=sha256:${BAD_SHA} http://127.0.0.1:${HPORT}/artifact.txt /app/verified.txt
EOF
BAD_RC=0
if docker build --no-cache --progress=plain -f "$CTX_HTTP/Dockerfile.badsum" -t "$IMG_BAD" "$CTX_HTTP" > "$LOG_DIR/hbad.log" 2>&1; then
  BAD_RC=0
else
  BAD_RC=$?
fi
[ "$BAD_RC" -ne 0 ]
grep -qi "digest mismatch" "$LOG_DIR/hbad.log"

# --- Part 3: Git pinned commit SHA vs mutable branch ref ---
HTTP_BACKEND="$(git --exec-path)/git-http-backend"
[ -x "$HTTP_BACKEND" ]
(
  cd "$LAB_DIR/work"
  git init -q -b main
  git config user.email "lab@example.com"
  git config user.name "Lab"
  printf 'GIT_V1_%s\n' "$RUN_ID" > version.txt
  git add . && git commit -q -m "v1"
  git rev-parse HEAD > "$LAB_DIR/commit1"
  git clone -q --bare "$LAB_DIR/work" "$GIT_ROOT/app.git"
)
COMMIT1=$(cat "$LAB_DIR/commit1")

python3 - "$GIT_ROOT" "$HTTP_BACKEND" "$LAB_DIR/gport" <<'PY' &
import http.server, os, subprocess, sys
git_root, backend, port_file = sys.argv[1:4]
class GitHandler(http.server.BaseHTTPRequestHandler):
    def log_message(self, fmt, *args): pass
    def handle_cgi(self):
        path_info, _, query = self.path.partition("?")
        env = os.environ.copy()
        env.update({
            "GIT_PROJECT_ROOT": git_root,
            "GIT_HTTP_EXPORT_ALL": "1",
            "PATH_INFO": path_info,
            "QUERY_STRING": query,
            "REQUEST_METHOD": self.command,
            "CONTENT_TYPE": self.headers.get("Content-Type", ""),
        })
        clen = self.headers.get("Content-Length")
        body = self.rfile.read(int(clen)) if clen else b""
        if clen:
            env["CONTENT_LENGTH"] = clen
        p = subprocess.run([backend], input=body, env=env, capture_output=True)
        head, _, payload = p.stdout.partition(b"\r\n\r\n")
        if not payload and b"\n\n" in p.stdout:
            head, _, payload = p.stdout.partition(b"\n\n")
        status, headers = 200, []
        for line in head.decode("latin1").splitlines():
            if line.lower().startswith("status:"):
                status = int(line.split(":", 1)[1].strip().split()[0])
            elif ":" in line:
                k, v = line.split(":", 1)
                headers.append((k.strip(), v.strip()))
        self.send_response(status)
        for k, v in headers:
            self.send_header(k, v)
        self.end_headers()
        self.wfile.write(payload)
    def do_GET(self): self.handle_cgi()
    def do_POST(self): self.handle_cgi()
srv = http.server.ThreadingHTTPServer(("127.0.0.1", 0), GitHandler)
with open(port_file, "w") as f:
    f.write(str(srv.server_address[1]))
srv.serve_forever()
PY
GPID=$!
for _ in $(seq 1 50); do [ -s "$LAB_DIR/gport" ] && break; sleep 0.1; done
[ -s "$LAB_DIR/gport" ]
GPORT=$(cat "$LAB_DIR/gport")

cat > "$CTX_GIT/Dockerfile.pin" <<EOF
${SYNTAX_LINE}
FROM ${BASE_IMG}
ADD --checksum=${COMMIT1} http://127.0.0.1:${GPORT}/app.git#${COMMIT1} /repo/
EOF
cat > "$CTX_GIT/Dockerfile.mut" <<EOF
${SYNTAX_LINE}
FROM ${BASE_IMG}
ADD http://127.0.0.1:${GPORT}/app.git#main /repo/
EOF

docker build --progress=plain -f "$CTX_GIT/Dockerfile.pin" -t "$IMG_GIT_PIN" "$CTX_GIT" > "$LOG_DIR/gpin1.log" 2>&1
docker build --progress=plain -f "$CTX_GIT/Dockerfile.mut" -t "$IMG_GIT_MUT" "$CTX_GIT" > "$LOG_DIR/gmut1.log" 2>&1
[ "$(docker run --rm "$IMG_GIT_PIN" cat /repo/version.txt)" = "GIT_V1_${RUN_ID}" ]
[ "$(docker run --rm "$IMG_GIT_MUT" cat /repo/version.txt)" = "GIT_V1_${RUN_ID}" ]

# Advance bare repo main branch to V2
(
  cd "$LAB_DIR/work"
  printf 'GIT_V2_%s\n' "$RUN_ID" > version.txt
  git add . && git commit -q -m "v2"
  git push -q "$GIT_ROOT/app.git" main
)

docker build --progress=plain -f "$CTX_GIT/Dockerfile.pin" -t "$IMG_GIT_PIN" "$CTX_GIT" > "$LOG_DIR/gpin2.log" 2>&1
docker build --progress=plain -f "$CTX_GIT/Dockerfile.mut" -t "$IMG_GIT_MUT" "$CTX_GIT" > "$LOG_DIR/gmut2.log" 2>&1
assert_vertex_state "$LOG_DIR/gpin2.log" "ADD --checksum=${COMMIT1}" "CACHED"
assert_vertex_state "$LOG_DIR/gmut2.log" "ADD http://127.0.0.1:${GPORT}/app.git#main /repo/" "DONE"
[ "$(docker run --rm "$IMG_GIT_PIN" cat /repo/version.txt)" = "GIT_V1_${RUN_ID}" ]
[ "$(docker run --rm "$IMG_GIT_MUT" cat /repo/version.txt)" = "GIT_V2_${RUN_ID}" ]

# --- Part 4: OCI Image Identity (diff_ids, config, platform manifest, outer .Id) ---
docker build --progress=plain -f "$CTX_LOCAL/Dockerfile.copy" -t "$IMG_ID1" "$CTX_LOCAL" > "$LOG_DIR/id1.log" 2>&1
sleep 1
docker build --no-cache --progress=plain -f "$CTX_LOCAL/Dockerfile.copy" -t "$IMG_ID2" "$CTX_LOCAL" > "$LOG_DIR/id2.log" 2>&1
mkdir -p "$LAB_DIR/save1" "$LAB_DIR/save2"
docker save "$IMG_ID1" | tar -xf - -C "$LAB_DIR/save1"
docker save "$IMG_ID2" | tar -xf - -C "$LAB_DIR/save2"

python3 - "$LAB_DIR/save1" "$LAB_DIR/save2" "$IMG_ID1" "$IMG_ID2" <<'PY'
import hashlib, json, os, subprocess, sys

def inspect_saved(d, tag):
    outer_id = subprocess.check_output(["docker", "image", "inspect", "-f", "{{.Id}}", tag], text=True).strip()
    mjson = json.load(open(os.path.join(d, "manifest.json")))
    cfg_rel = mjson[0]["Config"]
    cfg_bytes = open(os.path.join(d, cfg_rel), "rb").read()
    cfg_digest = "sha256:" + hashlib.sha256(cfg_bytes).hexdigest()
    cfg = json.loads(cfg_bytes)
    idx = json.load(open(os.path.join(d, "index.json")))
    top_desc = idx["manifests"][0]["digest"]
    plat_digest = top_desc
    blob_path = os.path.join(d, "blobs", "sha256", top_desc.split(":", 1)[1])
    if os.path.exists(blob_path):
        top_obj = json.load(open(blob_path))
        if "manifests" in top_obj:
            plats = [m["digest"] for m in top_obj["manifests"] if m.get("platform", {}).get("os") == "linux"]
            if plats:
                plat_digest = plats[0]
    return {
        "outer_id": outer_id,
        "top_desc": top_desc,
        "plat_digest": plat_digest,
        "cfg_digest": cfg_digest,
        "diff_ids": cfg["rootfs"]["diff_ids"],
    }

s1 = inspect_saved(sys.argv[1], sys.argv[3])
s2 = inspect_saved(sys.argv[2], sys.argv[4])
assert s1["diff_ids"][0] == s2["diff_ids"][0], "Base Alpine diff_id should match"
assert s1["cfg_digest"] != s2["cfg_digest"], "Uncached rebuild config digest should differ due to timestamps"
assert s1["plat_digest"] != s2["plat_digest"], "Platform manifest digest should differ"
assert s1["outer_id"] != s2["outer_id"], "Outer OCI index .Id should differ"
PY

echo "CH16_LAB3_PASS"
```

**Expected Output:** `CH16_LAB3_PASS`, confirming `mtime` cache stability, mode/byte invalidation, HTTP `Last-Modified` vs. body caching, `--checksum` enforcement, Git SHA pinning vs. `#main`, and OCI identity differences on uncached rebuilds despite pinned inputs.

---

### Lab 4 — Production Security and Instruction Selection

**Goal:** Using harmless synthetic fixtures only, demonstrate explicit `COPY --chown --chmod`, literal archive preservation (`COPY`) vs. SHA-256 verified remote tarball extraction (`ADD --checksum --unpack=true`), synthetic sensitive-file exclusion via `.dockerignore`, remote HTTP `0600` default vs. `--chmod`, and `RUN --mount=type=secret` with explicit verification, `.zip` extraction, and single-layer cleanup when `ADD` is unsuitable.

```bash
#!/usr/bin/env bash
set -euo pipefail
RUN_ID="lab4-$(date +%s)-$$"
LAB_DIR=$(mktemp -d "/tmp/ch16-run-${RUN_ID}-XXXXXX")
CTX_DIR="$LAB_DIR/ctx"
HTTP_DIR="$LAB_DIR/http"
UPSTREAM_DIR="$CTX_DIR/upstream"
LOG_DIR="$LAB_DIR/logs"
mkdir -p "$CTX_DIR" "$HTTP_DIR/tar_src" "$UPSTREAM_DIR" "$LOG_DIR"

BASE_IMG="alpine:3.20@sha256:d9e853e87e55526f6b2917df91a2115c36dd7c696a35be12163d44e6e2a4b6bc"
SYNTAX_LINE="# syntax=docker/dockerfile:1.20@sha256:26147acbda4f14c5add9946e2fd2ed543fc402884fd75146bd342a7f6271dc1d"
IMG_PROD="ch16-lab4-${RUN_ID}:prod"
IMG_FAIL="ch16-lab4-${RUN_ID}:fail"
HPID=""

cleanup() {
  local rc=$? cleanup_err=0
  cd /tmp || true
  if [ -n "$HPID" ] && kill -0 "$HPID" 2>/dev/null; then
    kill "$HPID" 2>/dev/null || true
    wait "$HPID" 2>/dev/null || true
  fi
  for img in "$IMG_PROD" "$IMG_FAIL"; do
    if docker image inspect "$img" >/dev/null 2>&1; then
      docker rmi "$img" >/dev/null || { echo "CLEANUP_WARN: failed rmi $img" >&2; cleanup_err=1; }
    fi
  done
  if [ -n "${LAB_DIR:-}" ] && [ -e "$LAB_DIR" ]; then
    rm -rf "$LAB_DIR" || { echo "CLEANUP_WARN: failed rm -rf $LAB_DIR" >&2; cleanup_err=1; }
  fi
  [ "$rc" -ne 0 ] && return "$rc"
  return "$cleanup_err"
}
trap cleanup EXIT

AVAIL_BYTES=$(df -B1 --output=avail / | tail -n 1 | tr -d ' ')
[ "$AVAIL_BYTES" -ge 2684354560 ] || { echo "ABORT: / below 2.5 GiB ($AVAIL_BYTES bytes)"; exit 1; }

# Harmless synthetic files and .dockerignore exclusion
cat > "$CTX_DIR/app.sh" <<EOF
#!/bin/sh
echo "APP_OK_${RUN_ID}"
EOF
chmod 0644 "$CTX_DIR/app.sh"

printf 'SYNTHETIC_API_KEY=DEMO_NEVER_SHIP_%s\n' "$RUN_ID" > "$CTX_DIR/synthetic.env"
cat > "$CTX_DIR/.dockerignore" <<'EOF'
synthetic.env
*.secret
EOF

# Local tarball for literal COPY preservation
printf 'LOCAL_ARCHIVE_MEMBER_%s\n' "$RUN_ID" > "$HTTP_DIR/tar_src/local_item.txt"
tar -czf "$CTX_DIR/release.tar.gz" -C "$HTTP_DIR/tar_src" local_item.txt
LOCAL_TAR_SHA=$(sha256sum "$CTX_DIR/release.tar.gz" | awk '{print $1}')

# Remote HTTP fixtures on 127.0.0.1 ephemeral port
printf 'REMOTE_TAR_MEMBER_%s\n' "$RUN_ID" > "$HTTP_DIR/tar_src/remote_item.txt"
tar -czf "$HTTP_DIR/remote_release.tar.gz" -C "$HTTP_DIR/tar_src" remote_item.txt
REMOTE_TAR_SHA=$(sha256sum "$HTTP_DIR/remote_release.tar.gz" | awk '{print $1}')

cat > "$HTTP_DIR/helper.sh" <<EOF
#!/bin/sh
echo "REMOTE_HELPER_${RUN_ID}"
EOF

python3 - "$HTTP_DIR" "$LAB_DIR/hport" <<'PY' &
import http.server, sys
root, port_file = sys.argv[1:3]
class Quiet(http.server.SimpleHTTPRequestHandler):
    def __init__(self, *args, **kwargs):
        super().__init__(*args, directory=root, **kwargs)
    def log_message(self, fmt, *args): pass
srv = http.server.ThreadingHTTPServer(("127.0.0.1", 0), Quiet)
with open(port_file, "w") as f:
    f.write(str(srv.server_address[1]))
srv.serve_forever()
PY
HPID=$!
for _ in $(seq 1 50); do [ -s "$LAB_DIR/hport" ] && break; sleep 0.1; done
[ -s "$LAB_DIR/hport" ]
HPORT=$(cat "$LAB_DIR/hport")

# Non-tar .zip artifact for RUN --mount=type=secret + verification + single-layer cleanup
python3 - "$UPSTREAM_DIR/pkg.zip" "$RUN_ID" <<'PY'
import sys, zipfile
with zipfile.ZipFile(sys.argv[1], "w") as zf:
    zf.writestr("service.txt", f"ZIP_VERIFIED_{sys.argv[2]}\n")
PY
ZIP_SHA=$(sha256sum "$UPSTREAM_DIR/pkg.zip" | awk '{print $1}')
printf 'SYNTHETIC_BEARER_DEMO_16_%s' "$RUN_ID" > "$LAB_DIR/dl_tok.secret"

# Negative test: .dockerignore prevents synthetic.env from being copied
cat > "$CTX_DIR/Dockerfile.neg" <<EOF
${SYNTAX_LINE}
FROM ${BASE_IMG}
COPY synthetic.env /app/synthetic.env
EOF
NEG_RC=0
if docker build --no-cache --progress=plain -f "$CTX_DIR/Dockerfile.neg" -t "$IMG_FAIL" "$CTX_DIR" > "$LOG_DIR/neg.log" 2>&1; then
  NEG_RC=0
else
  NEG_RC=$?
fi
[ "$NEG_RC" -ne 0 ]
grep -qi "not found" "$LOG_DIR/neg.log"

# Positive production patterns comparison Dockerfile
cat > "$CTX_DIR/Dockerfile.prod" <<EOF
${SYNTAX_LINE}
FROM ${BASE_IMG}

# 1. Explicit ownership and executable permissions on local script (atomic single layer)
COPY --chown=1000:1000 --chmod=0755 app.sh /app/app.sh

# 2. Predictable literal archive preservation via COPY
COPY --chown=1000:1000 release.tar.gz /opt/raw/release.tar.gz

# 3. Remote HTTP ADD default (0:0, 0600) vs explicit --chown/--chmod
ADD http://127.0.0.1:${HPORT}/helper.sh /opt/raw/helper_default.sh
ADD --chown=1000:1000 --chmod=0755 http://127.0.0.1:${HPORT}/helper.sh /opt/bin/helper.sh

# 4. Controlled remote tar extraction with --checksum verification
ADD --checksum=sha256:${REMOTE_TAR_SHA} --unpack=true http://127.0.0.1:${HPORT}/remote_release.tar.gz /opt/unpacked/

# 5. RUN with secret mount + explicit SHA-256 check + .zip unpack + single-layer cleanup
RUN --mount=type=bind,source=upstream,target=/mnt/upstream,readonly \
    --mount=type=secret,id=dl_tok,target=/run/secrets/dl_tok,required=true \
    sh -eu -c ' \
      TOKEN=\$(cat /run/secrets/dl_tok); \
      LEN=\$(wc -c < /mnt/upstream/pkg.zip); \
      { printf "HTTP/1.1 200 OK\r\nContent-Length: %s\r\nConnection: close\r\n\r\n" "\$LEN"; cat /mnt/upstream/pkg.zip; } | nc -l -s 127.0.0.1 -p 18080 >/tmp/req.hdr & \
      NPID=\$!; \
      sleep 0.1; \
      wget -q --header="Authorization: Bearer \${TOKEN}" -O /tmp/pkg.zip http://127.0.0.1:18080/pkg.zip; \
      wait "\$NPID" || true; \
      grep -q "Authorization: Bearer \${TOKEN}" /tmp/req.hdr; \
      echo "${ZIP_SHA}  /tmp/pkg.zip" | sha256sum -c - >/dev/null; \
      mkdir -p /opt/zip_app; \
      unzip -q /tmp/pkg.zip -d /opt/zip_app; \
      chown -R 1000:1000 /opt/zip_app; \
      rm -f /tmp/pkg.zip /tmp/req.hdr \
    '

USER 1000:1000
EOF

docker build --no-cache --progress=plain \
  --secret "id=dl_tok,src=$LAB_DIR/dl_tok.secret" \
  -f "$CTX_DIR/Dockerfile.prod" -t "$IMG_PROD" "$CTX_DIR" > "$LOG_DIR/prod.log" 2>&1

OUT=$(docker run --rm "$IMG_PROD" sh -eu -c '
  echo "ID_OUT=$(id -u):$(id -g)"
  echo "APP_STAT=$(stat -c "%u:%g:%a" /app/app.sh)"
  echo "APP_EXEC=$(/app/app.sh)"
  echo "LOCAL_TAR=$(sha256sum /opt/raw/release.tar.gz | awk "{print \$1}")"
  echo "HELPER_DEF_STAT=$(stat -c "%u:%g:%a" /opt/raw/helper_default.sh)"
  echo "HELPER_BIN_STAT=$(stat -c "%u:%g:%a" /opt/bin/helper.sh)"
  echo "HELPER_EXEC=$(/opt/bin/helper.sh)"
  echo "UNPACKED_ITEM=$(cat /opt/unpacked/remote_item.txt)"
  echo "ZIP_ITEM=$(cat /opt/zip_app/service.txt)"
  test ! -e /tmp/pkg.zip
  test ! -e /tmp/req.hdr
  test ! -e /app/synthetic.env
')

printf '%s\n' "$OUT" | grep -qx "ID_OUT=1000:1000"
printf '%s\n' "$OUT" | grep -qx "APP_STAT=1000:1000:755"
printf '%s\n' "$OUT" | grep -qx "APP_EXEC=APP_OK_${RUN_ID}"
printf '%s\n' "$OUT" | grep -qx "LOCAL_TAR=${LOCAL_TAR_SHA}"
printf '%s\n' "$OUT" | grep -qx "HELPER_DEF_STAT=0:0:600"
printf '%s\n' "$OUT" | grep -qx "HELPER_BIN_STAT=1000:1000:755"
printf '%s\n' "$OUT" | grep -qx "HELPER_EXEC=REMOTE_HELPER_${RUN_ID}"
printf '%s\n' "$OUT" | grep -qx "UNPACKED_ITEM=REMOTE_TAR_MEMBER_${RUN_ID}"
printf '%s\n' "$OUT" | grep -qx "ZIP_ITEM=ZIP_VERIFIED_${RUN_ID}"

# Confirm neither synthetic env nor bearer secret leaked into image history
HIST=$(docker history --no-trunc "$IMG_PROD")
if printf '%s' "$HIST" | grep -q "DEMO_NEVER_SHIP_${RUN_ID}"; then
  echo "ERROR: synthetic env leaked into history" >&2; exit 1
fi
if printf '%s' "$HIST" | grep -q "SYNTHETIC_BEARER_DEMO_16_${RUN_ID}"; then
  echo "ERROR: synthetic bearer token leaked into history" >&2; exit 1
fi

echo "CH16_LAB4_PASS"
```

**Expected Output:** `CH16_LAB4_PASS`, verifying atomic `--chown`/`--chmod`, `.dockerignore` exclusion, `0600` remote HTTP default vs. `--chmod`, verified `ADD --checksum --unpack=true`, and single-layer `RUN --mount=type=secret` verification without leaking credentials or temporary `.zip` files.

---

## 7. Troubleshooting and Diagnostic Workflow

### 7.1 Comparative Troubleshooting Flowchart

```mermaid
flowchart TD
    ERR["Unexpected COPY or ADD Failure / Output"] --> CLS{"What symptom appeared?"}

    CLS -- "Parse error: unknown flag<br/>(--from or --parents)" --> FLG["Flag belongs exclusively to COPY<br/>Switch ADD to COPY (and verify #35; syntax=docker/dockerfile:1.20)"]
    CLS -- "Source file not found<br/>during build" --> SRC{"Where is the source?"}
    SRC -- "Local build context" --> LCHK["Check .dockerignore last-matching rule<br/>and verify path stays inside context root"]
    SRC -- "COPY --from=stage" --> SCHK["Check path from stage root '/'<br/>(WORKDIR in source stage is ignored)"]

    CLS -- "Archive unpacked unexpectedly<br/>or stayed literal" --> ARC{"Intended behavior?"}
    ARC -- "Wanted literal file" --> ALIT["Switch ADD to COPY (or ADD --unpack=false)"]
    ARC -- "Wanted extraction" --> AEXT{"Is source a remote URL,<br/>.zip/plain .gz, or 0-byte?"}
    AEXT -- "Remote HTTP tar" --> RTAR["Add --unpack=true (1.17+) or use RUN tar"]
    AEXT -- ".zip / plain .gz / empty" --> NTAR["Not a tar stream; use RUN unzip / gunzip"]

    CLS -- "Permission denied or<br/>wrong owner at runtime" --> PERM["Remote HTTP ADD defaults to 0:0 and 0600;<br/>set --chown=UID:GID and --chmod=0755/0644<br/>(or chmod inside RUN for extracted tars)"]
    CLS -- "digest mismatch or<br/>unexpected cache miss" --> CHE{"Remote or local?"}
    CHE -- "Remote HTTP/Git" --> RCH["Upstream bytes/commit changed or wrong hash;<br/>verify integrity and pin 40-char commit SHA"]
    CHE -- "Local file" --> LCH["Check byte, permission-bit, flag, or parent edits<br/>(mtime changes alone stay CACHED)"]
```

*Figure 3: Comparative diagnostic flow for `COPY` and `ADD` build failures, archive surprises, permission issues, and cache misses.*

### 7.2 Quick Diagnostic Reference

| Symptom | Likely Root Cause | Diagnostic Check | Fix |
| :--- | :--- | :--- | :--- |
| **`unknown flag: --from` or `--parents`** | Flag used on `ADD`, or outdated syntax/legacy builder | Inspect instruction keyword & `# syntax=` header | Switch to `COPY` with `# syntax=docker/dockerfile:1.20` under BuildKit |
| **File missing in `COPY` / `ADD`, present on host** | Excluded by `.dockerignore` or outside context root | Check `.dockerignore` rules bottom-up; inspect `docker build` path | Adjust `.dockerignore` exception order (`!file` after `dir/`) or use `--build-context` |
| **Stage artifact missing in `COPY --from=builder`** | Relative path assumed `builder`'s `WORKDIR` | Inspect `builder` stage paths from `/` | Use absolute path from `builder` root (e.g., `/build/dist/app`) |
| **`.tar.gz` copied literally by `ADD`** | Remote HTTP URL without `--unpack=true`, or file lacks tar magic bytes (e.g., plain text/zip) | Run `file <artifact>` and inspect `ADD` flags | Add `--unpack=true` (`1.17+`) for HTTP tarballs, or `RUN unzip`/`gunzip` |
| **Unexpectedly extracted `.bin` file** | `ADD` matched tar magic bytes inside a non-`.tar` filename | Inspect file magic bytes via `file <artifact>` | Switch to `COPY` (or `ADD --unpack=false`) |
| **`Permission denied` on remote `ADD` script** | HTTP `ADD` defaults to mode `0600` and UID/GID `0:0` | Run `docker run --rm <img> stat -c '%u:%g:%a' <path>` | Pass `--chown=1000:1000 --chmod=0755` |
| **Cache miss when only `COPY`/`ADD` seems untouched** | Source file mode changed (`chmod`), flags changed, or earlier step in stage changed | Inspect `docker buildx build --progress=plain` vertex lines | Isolate volatile inputs below stable manifests or use `--link` |

---

## 8. Architectural Knowledge Checks

### Check 1: Local Tarballs, `.zip` Archives, and Plain Files
**Scenario:** A team writes `ADD release.zip /opt/` and `ADD payload.bin /opt/` in their `Dockerfile`. On inspection, `/opt/release.zip` remained a literal zip file, whereas `/opt/payload.bin` disappeared and produced `/opt/server` and `/opt/config.yaml`.

**Question:** Why did `ADD` extract `payload.bin` while leaving `release.zip` untouched, and how should the team rewrite the `Dockerfile` to make both behaviors explicit?

<details>
<summary>Expected Reasoning, Correct Answer, and Common Misconception</summary>

- **Expected Reasoning:** Distinguish magic-byte tar inspection from filename suffixes and tar-stream support from non-tar archive formats.
- **Correct Answer:** `ADD` inspects content magic bytes rather than filename suffixes and only auto-extracts recognized tar streams (`tar`, `.tar.gz`, `.tar.bz2`, `.tar.xz`, `.tar.zst`). Because `payload.bin` contained a valid tar stream, `ADD` extracted its members; because `.zip` is not a tar stream, `ADD` copied `release.zip` literally. To make intent unmistakable: use `COPY release.zip /opt/` followed by `RUN unzip -q /opt/release.zip -d /opt/ && rm -f /opt/release.zip` (or unpack in a builder stage and `COPY --from`), and either rename `payload.bin` to `payload.tar.gz` with intentional `ADD` or use `COPY` + `RUN tar`.
- **Common Misconception:** Assuming `ADD` decides whether to extract from filename extensions (`.tar.gz`, `.zip`, `.bin`) or can unpack `.zip` files automatically.

</details>

### Check 2: Multi-Stage Transfers, Named Contexts, and `.dockerignore`
**Scenario:** A `Dockerfile` has `.dockerignore` excluding `*.secret` and `artifacts/`. Stage 1 (`FROM ... AS builder`) sets `WORKDIR /build`, compiles `/build/app.bin`, and writes `/build/test.secret`. Stage 2 tries `ADD --from=builder app.bin /srv/` and fails immediately. Switching to `COPY --from=builder app.bin /srv/` also fails, whereas `COPY --from=builder /build/test.secret /srv/` succeeds—including `test.secret` even though `*.secret` is in `.dockerignore`.

**Question:** Explain all three outcomes (`ADD --from` failure, relative `COPY --from` failure, and `.secret` inclusion).

<details>
<summary>Expected Reasoning, Correct Answer, and Common Misconception</summary>

- **Expected Reasoning:** Separate instruction flag support (`COPY` vs. `ADD`), source path anchoring (`/` vs. `WORKDIR`), and `.dockerignore` scope (build context vs. `--from` stages).
- **Correct Answer:**
  1. `ADD` does **not** support `--from` and fails at parse time (`unknown flag: --from`).
  2. `COPY --from=builder` resolves `<src>` from the `builder` stage's root `/`, ignoring `builder`'s `WORKDIR /build`, so `app.bin` was not found at `/app.bin` (must be `/build/app.bin`).
  3. `.dockerignore` filters only local build-context transfers (main context or a directory passed via `--build-context`), **never** files produced inside an earlier `FROM ... AS builder` stage—so `/build/test.secret` copied unconditionally.
- **Common Misconception:** Believing `ADD` is a superset of `COPY`, believing `COPY --from` respects the source stage's `WORKDIR`, or assuming `.dockerignore` filters multi-stage artifacts.

</details>

### Check 3: Remote Integrity, Caching, and Pinned Image Identity
**Scenario:** An engineer pins `# syntax=docker/dockerfile:1.20@sha256:...` and `FROM alpine:3.20@sha256:...`, runs `ADD --checksum=sha256:<digest> https://downloads.example.invalid/tool.tar.gz /opt/`, and runs `ADD https://git.example.invalid/repo.git#v1.2.0 /src/`. They claim: (a) `tool.tar.gz` will automatically extract into `/opt/`, (b) `#v1.2.0` is immutable, and (c) two fresh `--no-cache` builds of this Dockerfile will produce byte-identical OCI `.Id` digests.

**Question:** Identify what is wrong with all three claims.

<details>
<summary>Expected Reasoning, Correct Answer, and Common Misconception</summary>

- **Expected Reasoning:** Distinguish remote HTTP `ADD` defaults (`--unpack=true`), Git tag mutability vs. 40-char commit SHAs, and OCI image identity layers (`diff_ids`, `config`, manifest, outer `.Id`).
- **Correct Answer:**
  1. Remote HTTP `ADD` saves tarballs **literally** (`0600`) by default; `--unpack=true` (`1.17+`) is required to extract `tool.tar.gz`.
  2. Git tags (`#v1.2.0`) are **mutable pointers** that can be force-pushed; pin a full 40-character commit SHA and pair it with `--checksum=<40-char-sha>`.
  3. Pinned inputs alone do **not** guarantee byte-identical images across uncached rebuilds: uncached `COPY`/`ADD` steps record build-time timestamps (and `config.history[].created` + attestation manifests can differ), altering `rootfs.diff_ids`, serialized `config`, platform manifest, and outer `.Id` unless deterministic timestamps (`SOURCE_DATE_EPOCH`) and controlled attestation/cache settings are also used.
- **Common Misconception:** Treating remote HTTP `ADD` like local tar auto-extraction, treating Git tags as immutable, or equating pinned `FROM` digests with bit-for-bit reproducible output images.

</details>

### Check 4: Production Security and Instruction Selection
**Scenario:** A security audit flags this snippet in a production service `Dockerfile`:
```dockerfile
FROM alpine:3.20
ADD https://ci-user:s3cr3t@artifacts.example.invalid/plugin.zip /tmp/plugin.zip
COPY .env /app/.env
RUN /bin/sh -c 'unzip -q /tmp/plugin.zip -d /app && rm -f /tmp/plugin.zip /app/.env'
```

**Question:** List the four distinct defects in this snippet and show the production-grade replacement pattern.

<details>
<summary>Expected Reasoning, Correct Answer, and Common Misconception</summary>

- **Expected Reasoning:** Evaluate credential persistence in image history/layers, OCI layer whiteouts, archive handling, and `--mount=type=secret` + multi-stage isolation.
- **Correct Answer:**
  1. `ADD https://ci-user:s3cr3t@...` embeds credentials permanently in the Dockerfile, build logs, and `docker history`.
  2. `COPY .env /app/.env` followed by `RUN rm -f /app/.env` leaves `.env` permanently extractable inside the `COPY` layer tarball (`rm` only creates a whiteout).
  3. Downloading `/tmp/plugin.zip` in `ADD` and deleting it in `RUN` wastes an entire layer storing the compressed `.zip` forever.
  4. `plugin.zip` lacks integrity/signature verification and relies on implicit `0:0` ownership.
  **Replacement:** Exclude `.env` via `.dockerignore`, pass build-time auth via `RUN --mount=type=secret` inside a builder stage to fetch, cryptographically verify (`sha256sum`/GPG/Cosign), unpack `plugin.zip`, and `rm` temporary files in one `RUN` step, then transfer only the clean runtime artifacts into the final stage with `COPY --from=builder --chown=1000:1000`.
- **Common Misconception:** Assuming `RUN rm` erases files added in earlier instructions, or assuming `ADD` URLs hide credentials.

</details>

---

## 9. Engineering Takeaways and Transition to Build Context

### Production `COPY` vs. `ADD` Checklist

1. **Default to `COPY` for Local Files and Multi-Stage Builds:** Keep `COPY` as the standard for ordinary source files, manifests, and all `--from` stage/image/named-context transfers (`ADD` does not support `--from` or `--parents`).
2. **Use `ADD` Deliberately and Explicitly:** Reserve `ADD` for intentional local tar extraction, `--unpack=true` + `--checksum=sha256:...` remote HTTP tarballs, or pinned 40-char commit SHA Git sources—and explicitly set `--chown`/`--chmod` because remote HTTP `ADD` defaults to `0:0` and `0600`.
3. **Switch to `RUN --mount=type=secret` When `ADD` Falls Short:** Use `RUN` (ideally in a multi-stage builder) whenever external downloads require non-tar formats (`.zip`), GPG/Cosign signature verification, custom HTTP headers, or single-layer cleanup.
4. **Separate Cache Keys from Reproducibility Guarantees:** `mtime` changes alone stay `CACHED` locally and HTTP `Last-Modified` changes with identical bytes keep layers `CACHED`, yet pinned inputs alone still do not guarantee byte-identical outer OCI images without deterministic timestamps (`SOURCE_DATE_EPOCH`) and controlled attestations.

### Authoritative References & Cross-References

- **Official Documentation:**
  - [Dockerfile Reference (`COPY`, `ADD`, `.dockerignore`)](https://docs.docker.com/reference/dockerfile/)
  - [Docker Build Context](https://docs.docker.com/build/building/context/) & [Multi-Stage Builds](https://docs.docker.com/build/building/multi-stage/)
  - [Build Cache Invalidation](https://docs.docker.com/build/cache/invalidation/)
  - [Build Secrets (`--mount=type=secret`, `HTTP_AUTH_*`, `GIT_AUTH_*`, `--ssh`)](https://docs.docker.com/build/building/secrets/)
  - [OCI Image Format Specification](https://specs.opencontainers.org/image-spec/) & [Git `git-http-backend`](https://git-scm.com/docs/git-http-backend)
- **Next Topic:** Proceed to [Chapter 17: Docker Build Context](17-build-context.md) to examine how build contexts are packaged, transferred to BuildKit, scoped with `--build-context`, and optimized for transfer speed and security.
- **Related Deep-Dive Chapters:**
  - [Chapter 03 (`COPY`)](03-copy-instruction.md), [Chapter 04 (`ADD`)](04-add-instruction.md), [Chapter 05 (`RUN`)](05-run-instruction.md), [Chapter 09 (`ARG`)](09-arg-instruction.md) & [Chapter 15 (`Shell Form vs. Exec Form`)](15-shell-vs-exec-form.md)
  - [Chapter 11 (`LABEL` & OCI Identity)](11-label-instruction.md), [Chapter 18 (`.dockerignore`)](18-dockerignore.md), [Chapter 21 (`Layer Caching Internals`)](21-layer-caching-internals.md), [Chapter 23 (`Container Security`)](23-container-security.md), [Chapter 33 (`Cache Invalidation`)](33-dockerfile-cache-invalidation.md) & [Chapter 34 (`Multi-Stage Patterns`)](34-multi-stage-patterns.md)
