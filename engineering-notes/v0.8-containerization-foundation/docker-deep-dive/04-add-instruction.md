# ADD Explained: Archive Extraction, Remote Sources, and Trust Boundaries

---

## 1. Chapter Overview & Mental Model

### 1.1 Beyond Plain File Transfer

In [Chapter 03: The COPY Instruction](03-copy-instruction.md), you saw how `COPY` moves local build-context files and cross-stage artifacts into an image with transparent, single-purpose semantics. The `ADD` instruction shares that baseline filesystem-layer model for local context files, while adding two specialized capabilities:

1. **Automatic Local Tar Extraction:** When `<src>` is a local tar archive in a recognized compression format, `ADD` unpacks its members into `<dest>` instead of copying the archive blob verbatim.
2. **Remote Resource Retrieval:** `ADD` can fetch files from HTTP/HTTPS URLs and (under BuildKit) clone remote Git repositories directly into an image layer.

```dockerfile
# syntax=docker/dockerfile:1.20
FROM alpine:3.20
WORKDIR /app

# Local tar archive: unpacked into /app/
ADD bundle.tar.gz .

# Remote HTTP archive: verified with --checksum and unpacked into /app/ via --unpack=true
# (Without --unpack=true, ADD saves the archive literally as /app/bundle.tar.gz)
ADD --checksum=sha256:<64-hex-digest> --unpack=true https://example.com/bundle.tar.gz /app/
```

Because `ADD` combines copying, magic-byte archive inspection, and network retrieval inside a single keyword, its side effects are easy to misread. **For ordinary files, directories, and multi-stage builds, `COPY` remains the standard default.** Reserve `ADD` strictly for cases where automatic archive extraction or verified remote retrieval is intentionally required.

### 1.2 Syntax Forms and Scope Boundaries

`ADD` supports whitespace-delimited and JSON-array forms (the JSON form is mandatory whenever paths contain spaces):

```dockerfile
# Standard form
ADD [--keep-git-dir=<bool>] [--checksum=<hash>] [--chown=<user>:<group>] [--chmod=<perms>] [--link] [--exclude=<pattern>] [--unpack=<bool>] <src>... <dest>

# JSON-array form (required for paths containing spaces)
ADD ["<src>", ..., "<dest>"]
```

**Critical Boundary — No `--from` and No `--parents`:**
Unlike `COPY`, `ADD` does **not** support `--from` (multi-stage transfers) or `--parents` (relative directory preservation). On BuildKit `v0.26.2` with `docker/dockerfile:1.20`, both `ADD --from=...` and `ADD --parents ...` fail immediately at parse time (`unknown flag: --from`, `unknown flag: --parents`). Use `COPY` whenever transferring files between stages, from external images, or with `--parents`.

### 1.3 Comparing `COPY`, `ADD`, and `RUN curl`

| Capability | `COPY` | `ADD` | `RUN curl` / `RUN tar` |
| :--- | :--- | :--- | :--- |
| **Local files & directories** | Yes (preferred) | Yes (identical to `COPY` for non-archives) | No (unless bind-mounted) |
| **Multi-stage / image `--from`** | **Yes** (`COPY --from` persists cross-stage filesystem transfers) | **No** (`unknown flag: --from`) | No standalone `--from` flag (`RUN --mount=type=bind,from=builder` can read stage artifacts during execution; mounted files do **not** persist into the image unless copied/written into rootfs) |
| **Local tar auto-extraction** | No (copies archive file) | **Yes** (magic-byte check; override with `--unpack=false`) | Yes (explicit `tar` command) |
| **Remote HTTP/HTTPS fetch** | No | Yes (`0600` default; `--checksum`, `--unpack=true`, `HTTP_AUTH_*`) | **Yes** (full CLI flags, GPG/signature checks, cleanup in one layer) |
| **Remote Git fetch** | No | Yes (BuildKit: `#ref:dir`, `--keep-git-dir`, `--checksum`) | Yes (requires installing `git` in stage) |

*(For the full side-by-side decision guide, see [Chapter 16: COPY vs ADD](16-copy-vs-add.md).)*

### 1.4 What You Will Learn & Prerequisites

This chapter covers:
- **Visual Pipeline:** How `ADD` routes local files, local archives, HTTP URLs, and Git repositories.
- **Archive Recognition & Metadata:** Magic-byte tar detection, supported compression formats, member UID/GID/mode behavior, and `--chown`/`--chmod`/`--exclude` boundaries.
- **Remote HTTP & Git Mechanics:** `0600` defaults, `--unpack=true`, `--checksum`, `Last-Modified` vs. cache invalidation, `#ref:dir`, `--keep-git-dir`, and `HTTP_AUTH_*`/`GIT_AUTH_*`/`--ssh` authentication.
- **Compatibility & Security:** Frontend version matrix (`1.1` through `1.20`), BuildKit vs. legacy builder differences, archive trust boundaries, and troubleshooting.

**Prerequisites:** Understanding of base images ([Chapter 01](01-from-instruction.md)), `WORKDIR` ([Chapter 02](02-workdir-instruction.md)), and `COPY` context/path rules ([Chapter 03](03-copy-instruction.md)).
**Estimated Reading Time:** 16–20 minutes (plus 20–25 minutes for hands-on laboratories).

---

## 2. The Visual Mental Model

### 2.1 Four Source Branches, One Verification and Layer Pipeline

Unlike `COPY`, whose source behavior is uniform across files and directories, `ADD` branches sharply depending on whether `<src>` is a plain local path, a local tar archive, an HTTP/HTTPS URL, or a Git repository:

![Docker ADD Instruction Source Pipeline and Extraction Architecture](assets/add/add-source-pipeline-and-extraction.svg)

*Figure 1: End-to-end `ADD` pipeline across local files, magic-byte tar archives, HTTP/HTTPS URLs, and Git repositories.*

| Source Branch | `.dockerignore` Applied? | Default Extraction | Default Ownership & Mode | Integrity Flag (`--checksum`) |
| :--- | :--- | :--- | :--- | :--- |
| **Local File / Directory** | **Yes** | None (literal copy) | `0:0`, preserves context mode (`--chown`/`--chmod` apply) | Not supported |
| **Local Tar Archive** | **Yes** *(to archive file)* | **Auto-unpack** (`tar`, `gz`, `bz2`, `xz`, `zstd`) unless `--unpack=false` | Preserves tar member UID/GID & mode (`--chown` overrides UID/GID; `--chmod` does **not** alter members in tested BuildKit) | Not supported |
| **Remote HTTP/HTTPS URL** | **No** | **Literal download** unless `--unpack=true` (`1.17+`) | `0:0`, **`0600`** (`--chown`/`--chmod` apply to downloaded file) | `sha256:<64-hex>` (`1.6+`) |
| **Remote Git Repository** | **No** *(repo `.dockerignore` if used as context, not `ADD`)* | Checkout worktree (`.git` stripped unless `--keep-git-dir=true`) | Checkout tree permissions | Commit SHA (prefer full 40-char SHA) |

> [!IMPORTANT]
> **Relative Destinations Still Anchor to `WORKDIR`:**
> Regardless of which `ADD` source branch is used, `<dest>` follows the same `WORKDIR` anchoring rules established in [Chapter 02](02-workdir-instruction.md) and [Chapter 03](03-copy-instruction.md): relative `<dest>` paths resolve against `Config.WorkingDir`, while absolute `<dest>` paths resolve from `/`.

---

## 3. Local Sources and Automatic Archive Extraction

### 3.1 Magic-Byte Recognition vs. Filename Extension

When `<src>` is a local file inside the build context, `ADD` does **not** decide whether to extract based on the filename suffix (`.tar.gz` vs. `.dat`). Instead, the builder inspects the file's **content bytes (magic bytes)** to determine whether it is a valid tar archive in a recognized compression format:

- **Recognized Tar Compression Formats (Official Reference & Verified Locally):**
  - **Uncompressed tar (`identity`):** `.tar`
  - **gzip-compressed tar:** `.tar.gz`, `.tgz`
  - **bzip2-compressed tar:** `.tar.bz2`, `.tbz2`
  - **xz-compressed tar:** `.tar.xz`, `.txz`
  - **zstd-compressed tar:** `.tar.zst`, `.tzst`
- **Formats That Copy Literally (NOT Extracted):**
  - **Standalone compressed non-tar files** (e.g., `single.gz`, `data.bz2`, `file.xz`): even though `gzip`/`bzip2`/`xz` compression is recognized, the decompressed stream is **not a tar archive**, so `ADD` copies `single.gz` verbatim as a file.
  - **ZIP archives (`.zip`):** not a tar format; copied literally as `bundle.zip`.
  - **Empty 0-byte files named `empty.tar.gz`:** contain no tar header; copied literally as an empty regular file.
  - **Tar archives with misleading extensions** (e.g., `mystery.dat` containing a valid `tar.gz` stream): **are auto-extracted** because content magic bytes match a compressed tar archive.

*(All eleven cases above—including `COPY` as a literal-file control—were empirically verified on `BuildKit v0.26.2` with `docker/dockerfile:1.20`.)*

### 3.2 Explicit Extraction Control (`--unpack`)

Prior to `docker/dockerfile:1.17`, preventing `ADD` from extracting a local tar archive required switching to `COPY`, while unpacking a remote HTTP tar archive required `RUN tar`. Frontend **`1.17+`** introduces `--unpack=<bool>`:

```dockerfile
# syntax=docker/dockerfile:1.20
FROM alpine:3.20

# Suppress automatic extraction of a local tar archive (identical to COPY)
ADD --unpack=false bundle.tar.gz /opt/raw/bundle.tar.gz

# Download and extract a remote HTTP archive in a single verified step
ADD --checksum=sha256:<digest> --unpack=true https://example.com/bundle.tar.gz /opt/app/
```

### 3.3 Archive Extraction Metadata, Merging, and Conflicts

Archive extraction does **not** apply flags identically to ordinary file transfers. Empirical verification on `BuildKit v0.26.2` (`docker/dockerfile:1.20`) using a `tar.gz` archive carrying explicit numeric ownership (`1234:1234`) and distinct modes (`0755` directory, `0750` executable, `0640` file) established the following behavior:

1. **Default Ownership & Permissions:**
   - **Extracted tar members** preserve their archive-header numeric UID/GID (`1234:1234`) and mode bits (`0755`, `0750`, `0640`).
   - **Newly created destination directories** created by `ADD` itself (e.g., `/def_new/` when absent) are owned by `0:0` (`root:root`, `0755`).
   - **Pre-existing destination directories** (e.g., `/existing_dir/` created earlier in the stage) retain their existing ownership and permissions.
2. **`ADD --chown` on Archives:**
   - `ADD --chown=2345:2345 meta.tar.gz /chown_new/` transforms extracted archive members **and** any newly created destination directory (`/chown_new`) to `2345:2345` while preserving original tar mode bits (`0755`, `0750`, `0640`).
   - Pre-existing destination directories (e.g., `/existing_chown`) keep their prior `0:0` ownership while extracted contents inside become `2345:2345`.
3. **`ADD --chmod` on Archives vs. Non-Archive Files:**
   - On **ordinary local files** (`ADD --chmod=+x plain.sh /app/`) and **remote HTTP files** (`ADD --chmod=0755 https://...`), `--chmod` sets the destination file mode as expected.
   - **Observed Behavior on Extracted Archives:** On `BuildKit v0.26.2` (`docker/dockerfile:1.20`), both `ADD --chmod=0700 meta.tar.gz /out/` and symbolic `ADD --chmod=u=rwX,go=rX meta.tar.gz /out/` were accepted syntactically (`RC=0`), **but did not override the extracted tar members' permissions** (`0755`, `0750`, `0640` remained unchanged). Do not rely on `--chmod` to rewrite permissions inside unpacked tarballs without verifying your builder version or applying an explicit `RUN chmod` when needed.
4. **`ADD --exclude` on Archives vs. Local Directories:**
   - On an **ordinary local directory** (`ADD --exclude=*.md dir/ /out/`), `*.md` files are excluded from the layer.
   - **Observed Behavior on Extracted Archives:** Passing `--exclude=meta.tar.gz`, `--exclude=dir1/data.txt`, or `--exclude=*.txt` alongside `ADD ... meta.tar.gz /out/` was accepted syntactically (`RC=0`), **but neither skipped the archive nor filtered internal archive members**.
5. **Directory Merging & File Conflicts:**
   - Extracting an archive onto an existing directory **merges** subdirectories, overwriting matching files file-by-file while keeping unrelated existing files intact.
   - Extracting an archive onto an existing **regular file** fails the build (`mkdir /target: not a directory`).

```mermaid
flowchart TD
    A["Dockerfile: ADD [flags] &lt;src...&gt; &lt;dest&gt;"] --> B{"What kind of &lt;src&gt;?"}

    B -- "HTTP / HTTPS URL" --> C["Download remote resource<br/>(Default mode 0600, UID/GID 0:0;<br/>--checksum=sha256:... if set)"]
    C --> D{"--unpack=true<br/>(1.17+)?"}
    D -- "No (Default)" --> E["Write downloaded file literally<br/>(URL basename if &lt;dest&gt; ends with '/')"]
    D -- "Yes" --> F["Inspect stream &amp; extract tar members<br/>into WORKDIR-resolved &lt;dest&gt;"]

    B -- "Remote Git URL (BuildKit)" --> G["Fetch repo ref &amp; optional :subdir<br/>(--checksum=&lt;commit-sha&gt; if set)"]
    G --> H{"--keep-git-dir=true?"}
    H -- "No (Default)" --> I["Copy worktree without .git<br/>into &lt;dest&gt;"]
    H -- "Yes" --> J["Copy worktree including .git<br/>into &lt;dest&gt;"]

    B -- "Local Build Context<br/>(filtered by .dockerignore)" --> K{"Directory or non-tar<br/>regular file?"}
    K -- "Yes" --> L["Copy like COPY<br/>(Trailing '/' rules, --chmod applies)"]
    K -- "Archive candidate" --> M{"Valid tar magic bytes<br/>(tar/gz/bz2/xz/zst)<br/>AND --unpack != false?"}
    M -- "No (.zip, plain .gz,<br/>empty, or --unpack=false)" --> L
    M -- "Yes" --> N["Unpack archive members into &lt;dest&gt;<br/>(Preserves member modes; --chown overrides UID/GID)"]

    style A fill:#0c4a6e,stroke:#38bdf8,stroke-width:2px,color:#fff
    style E fill:#064e3b,stroke:#10b981,stroke-width:2px,color:#fff
    style F fill:#064e3b,stroke:#10b981,stroke-width:2px,color:#fff
    style I fill:#064e3b,stroke:#10b981,stroke-width:2px,color:#fff
    style J fill:#064e3b,stroke:#10b981,stroke-width:2px,color:#fff
    style L fill:#064e3b,stroke:#10b981,stroke-width:2px,color:#fff
    style N fill:#064e3b,stroke:#10b981,stroke-width:2px,color:#fff
```

*Figure 2: `ADD` source classification, magic-byte tar inspection, and unpack decision flow.*

---

## 4. Remote HTTP/HTTPS and Git Repository Sources

### 4.1 Remote HTTP/HTTPS Retrieval Mechanics

When `<src>` is an `http://` or `https://` URL:
- **Bypasses `.dockerignore`:** Remote URLs are fetched by the builder, not from the local build context.
- **Default Permissions & Ownership:** Downloaded files default to UID/GID `0:0` and **restrictive `0600` permissions** (`-rw-------`). To make a downloaded script or binary readable/executable by non-root users, pass `--chown` and `--chmod` (e.g., `ADD --chmod=0755 https://.../tool /usr/local/bin/tool`).
- **Destination Filename Resolution:** If `<dest>` ends with `/` (e.g., `/opt/`), the filename derives from the URL basename (`/opt/pkg.tar.gz`). If `<dest>` does not end with `/` and is not an existing directory, the downloaded file is saved at that exact path (`/opt/renamed.sh`).
- **Default Non-Extraction:** Remote tarballs downloaded over HTTP/HTTPS are **not** automatically unpacked unless `--unpack=true` (`docker/dockerfile:1.17+`) is explicitly set.
- **SHA-256 Verification (`--checksum`, `1.6+`):** Passing `--checksum=sha256:<64-hex-digest>` validates the downloaded content hash before committing the layer; any mismatch aborts the build (`digest mismatch ...`). Note that SHA-256 is the supported HTTP digest format.

### 4.2 HTTP Retrieval vs. Source Caching vs. Downstream Layer Reuse

Understanding HTTP `ADD` caching requires separating documented cache mechanics from individual test runs across three stages in BuildKit:
1. **HTTP Retrieval / Revalidation:** When rebuilding without `--no-cache`, BuildKit contacts the remote HTTP endpoint to obtain or revalidate the resource.
2. **BuildKit Source Caching & `Last-Modified`:** Per Docker's build cache invalidation specification, `mtime` (including timestamps set from HTTP `Last-Modified` headers) is **not** included in the filesystem layer cache checksum. In our controlled local HTTP experiment (`BuildKit v0.26.2`), changing `Last-Modified` by 10 minutes with identical response bytes triggered a new HTTP `GET` request (source fetch vertex `DONE`), while both the `ADD` copy vertex and downstream `RUN` layer remained `CACHED` because all other build inputs and parent state were unchanged.
3. **Cache Invalidation Factors:** In the same controlled experiment, changing the remote response bytes caused the `ADD` copy vertex and downstream `RUN` vertex to re-execute (`DONE`). More broadly, cache reuse in BuildKit depends not only on remote bytes, but also on structural flags (`--chown`, `--chmod`, `--unpack`, `--checksum`), parent filesystem state, frontend parser behavior, and local/remote cache availability.

### 4.3 Remote Git Repository Sources (`#ref:dir` and `--keep-git-dir`)

Under BuildKit, `ADD` accepts remote Git repository URLs (`https://...git` or `git@...`) with fragment selectors `#<ref>:<subdir>`:

```dockerfile
# syntax=docker/dockerfile:1.20
FROM alpine:3.20

# Branch (floating — avoid for production releases)
ADD https://example.com/repo.git#main /src/

# Tag + subdirectory selection (tags are mutable pointers unless checksum-pinned)
ADD https://example.com/repo.git#v1.0.0:sub /sub/

# Full commit SHA + commit checksum verification + .git retention
ADD --keep-git-dir=true --checksum=6a85540378b03aeb2a8043cebdb3d27dc6232e86 \
    https://example.com/repo.git#6a85540378b03aeb2a8043cebdb3d27dc6232e86 /pinned/
```

- **Reference Types & Mutability:**
  - **Branch (`#main`)**: Floating pointer; rebuilds pull new commits automatically.
  - **Tag (`#v1.0.0`)**: **Mutable pointer** in Git (tags can be force-pushed to different commits). Never treat an unverified Git tag as immutable.
  - **Full Commit SHA (`#6a855403...`)**: Immutable object identifier in Git; recommended for production reproducibility.
- **Git Checksum Verification (`--checksum`):** For Git sources, `--checksum` accepts a commit SHA (full 40-character SHA or a shorter prefix). While short prefixes (such as 7 characters) are accepted syntactically, **always use the full 40-character commit SHA** to minimize prefix collision risk and make pinning unambiguous.
- **`.git` Directory Stripping (`--keep-git-dir`):** By default, BuildKit excludes `.git` metadata from the target directory to save space and avoid leaking commit history. Set `--keep-git-dir=true` only when build tooling (e.g., `git describe` or version embedding) needs repository metadata.

### 4.4 Remote Authentication (`HTTP_AUTH_*`, `GIT_AUTH_*`, `--ssh`)

> [!CAUTION]
> **Never Embed Credentials in `ADD` URLs:**
> Writing `ADD https://user:token@internal.example.com/pkg.tar.gz /app/` bakes credentials into the Dockerfile instruction string, build logs, and OCI image history/config metadata (`docker history`).

Instead, Docker BuildKit supports ephemeral authentication mechanisms that keep secrets out of image layers:
- **HTTP Authentication Secrets (`HTTP_AUTH_TOKEN_<host>`, `HTTP_AUTH_HEADER_<host>`):** Documented in Docker's build secrets specification and empirically verified on `BuildKit v0.26.2`:
  - `HTTP_AUTH_TOKEN_<host>` automatically sends `Authorization: Bearer <token>` for requests matching `<host>` (e.g., `--secret id=HTTP_AUTH_TOKEN_127.0.0.1,src=...`).
  - `HTTP_AUTH_HEADER_<host>` sends a custom raw `Authorization` header value.
  - *Compatibility Note:* Older BuildKit/Engine versions without host-scoped `HTTP_AUTH_*` secret support require falling back to `RUN --mount=type=secret` with `curl` or `wget` in a multi-stage builder.
- **Git Authentication:**
  - **SSH (`--ssh`):** Forward your SSH agent (`docker buildx build --ssh default .`) when fetching `git@host:org/repo.git` without baking private keys into the image.
  - **HTTPS (`GIT_AUTH_TOKEN`, `GIT_AUTH_HEADER`):** Pass ephemeral Git HTTP secrets via `--secret id=GIT_AUTH_TOKEN` (HTTP Basic with `x-access-token`) or `--secret id=GIT_AUTH_HEADER` (custom `Authorization` header, optionally host-scoped).

---

## 5. Flags, Caching, Security, and Builder Compatibility

### 5.1 `ADD` Flag Compatibility Matrix (Dockerfile Reference vs. Historical Capabilities)

It is important to distinguish the **minimum frontend version listed in the [Dockerfile reference](https://docs.docker.com/reference/dockerfile/#add)** from the **historical introduction of specific source capabilities**, and from **Docker Engine / BuildKit backend versions** (selecting a newer `# syntax=` tag still depends on backend support for runtime capabilities such as `HTTP_AUTH_*` secrets or `zstd` extraction):

| Flag / Feature | Official Reference Table Version | Historical Introduction & Source-Specific Nuances | Verified Scope & Caveats |
| :--- | :--- | :--- | :--- |
| `ADD --chown` | Core (`Docker 17.09+`) | Core legacy & BuildKit support | Transforms extracted tar member UID/GID and newly created dest dirs; leaves existing dest dirs unchanged. |
| `ADD --keep-git-dir` | `1.1` *(reference table)* | Remote Git URL support appeared alongside `1.1` docs; `--keep-git-dir` was introduced in `dockerfile/1.5.0-labs` / stabilized in `1.5` (BuildKit `v0.11.0+`) | Retains `.git` directory on Git URLs (stripped by default). |
| `ADD --chmod` *(octal)* | `1.2` | Octal `--chmod` (`0755`) introduced in `1.2` | Applies to local non-archive files and remote HTTP files; **did not** alter extracted tar member modes in tested `BuildKit v0.26.2`. |
| `ADD --chmod` *(symbolic)* | `1.14` *(separate from `1.2`)* | Symbolic modes (`+x`, `u=rwX,go=rX`) added in `1.14` | Same behavior: applies to non-archive/HTTP files; does not rewrite extracted tar member modes in tested `BuildKit v0.26.2`. |
| `ADD --link` | `1.4` | Rebased parent-less layer support | Works on local files and archives; named `--chown` fails with `--link` (use numeric `UID:GID`). |
| `ADD --checksum` *(HTTP)* | `1.6` | `sha256:<digest>` verification for HTTP(S) added in `1.6` | Fails build on digest mismatch; remote sources only. |
| `ADD --checksum` *(Git)* | `1.6` *(table groups `--checksum`)* | Commit SHA verification for Git repositories implemented in `dockerfile/1.16.0` (distinct from HTTP `--checksum` in `1.6`) | Prefer full 40-char commit SHA over short prefixes; verified on `1.20` + `BuildKit v0.26.2`. |
| `ADD --unpack` | `1.17` | Explicit `--unpack=true\|false` introduced in `1.17` | Unpacks remote HTTP tarballs or disables local tar auto-extraction. |
| `ADD --exclude` | `1.19` | Introduced in `1.7-labs`; promoted to stable in `1.19` (BuildKit `v0.25.0+`) | Filters local context directories; **did not** filter internal tar members in tested `BuildKit v0.26.2`. |
| `HTTP_AUTH_TOKEN_<host>` / `HTTP_AUTH_HEADER_<host>` | BuildKit secret spec | BuildKit pre-defined host-scoped HTTP secrets (verified on `BuildKit v0.26.2`; unavailable in legacy & older BuildKit releases) | Fallback to `RUN --mount=type=secret` + `curl` when unsupported. |
| **`--from` / `--parents`** | **Not supported on `ADD`** | `COPY`-only flags | Parse error (`unknown flag`) on `ADD`. |

*(Official references: [Dockerfile reference (`ADD`)](https://docs.docker.com/reference/dockerfile/#add), [Build cache invalidation](https://docs.docker.com/build/cache/invalidation/), [Build context](https://docs.docker.com/build/building/context/), and [Build secrets](https://docs.docker.com/build/building/secrets/).)*

**Legacy Builder vs. BuildKit and Reproducibility Terminology:** Docker's deprecated legacy builder does **not** support Git URLs, `--chmod`, `--link`, `--keep-git-dir`, `--checksum`, `--unpack`, `--exclude`, or `HTTP_AUTH_*` secrets; use BuildKit (`docker buildx build` / `DOCKER_BUILDKIT=1`). When declaring syntax and base images, distinguish mutability tiers:
- **Floating tag** (`# syntax=docker/dockerfile:1`, `alpine:3`): tracks the latest compatible minor release automatically.
- **Versioned tag** (`# syntax=docker/dockerfile:1.20`, `alpine:3.20`): narrows to a specific minor release line, **but remains mutable** if upstream publishes patch updates; versioned tags alone do **not** guarantee immutable or fully reproducible builds.
- **Immutable digest-pinned reference** (`# syntax=docker/dockerfile:1.20@sha256:26147acbda4f14c5add9946e2fd2ed543fc402884fd75146bd342a7f6271dc1d`, `alpine:3.20@sha256:d9e853e87e55526f6b2917df91a2115c36dd7c696a35be12163d44e6e2a4b6bc`): locks the exact frontend parser and base rootfs manifest digests (used as verification evidence for our local tests), though downstream remote `ADD` URLs or package installs can still affect final build reproducibility unless independently pinned.

### 5.2 Archive Extraction and Supply-Chain Security Boundaries

Treating `ADD` as a harmless file copy overlooks significant trust-boundary risks when archives or URLs originate outside your control:

1. **Archive Path Traversal & Symlinks:** Malicious tar archives historically attempted `../` traversal ("Zip Slip" / tar extraction escapes) or planted symlinks targeting sensitive paths. In our specific synthetic fixture (`sec.tar` containing `../dotdot_member.txt`) under `BuildKit v0.26.2` (`docker/dockerfile:1.20`), the `../` member path was clamped inside `/sec_test/dotdot_member.txt`; however, **this single synthetic observation does not establish general safety against malicious archives, symlink attacks, or future extraction vulnerabilities**. Symlink members and unexpected file overwrites inside `<dest>` can still replace configuration files or binaries during directory merges.
2. **Preserved Ownership & Executable Bits:** Because extracted tar members preserve archive-header modes (and UIDs/GIDs when `--chown` is omitted), an untrusted tarball can introduce unexpected `0777`, setuid, or arbitrary UID/GID files into the layer.
3. **Excessive Extraction Size (Decompression Bombs):** A small compressed `.tar.gz` or `.tar.zst` in the context can expand into gigabytes of uncompressed layer data on disk.
4. **Remote Mutability & Checksum vs. Trust:** `--checksum=sha256:...` guarantees **integrity** (the fetched bytes match the expected digest), **not publisher authenticity or safety**—if an upstream source was compromised before you recorded its hash, `--checksum` faithfully downloads the compromised payload. For third-party releases requiring GPG/Cosign signature verification or post-download cleanup, prefer a multi-stage builder using `RUN curl` + cryptographic signature verification + `COPY --from`.
5. **Multi-Stage Secret Caveat:** As noted in [Chapter 03](03-copy-instruction.md), omitting an intermediate artifact from a final `COPY --from` stage does **not** guarantee absence from intermediate stage layers or exported build caches (`--cache-to`).

---

## 6. Hands-On Verification Laboratory

All four laboratories are independently executable, use `alpine:3.20` and `# syntax=docker/dockerfile:1.20` (`@sha256:26147acb...`), enable `set -euo pipefail`, isolate resources via `mktemp -d` and per-run unique tags/content, preserve genuine exit codes in `EXIT` traps without global pruning, and validate explicit failure reasons.

### Lab 1: Archive Recognition, Format Matrix, `--unpack`, and Unsupported Flags

**Goal:** Verify magic-byte tar recognition across `tar`, `tar.gz`, `tar.bz2`, `tar.xz`, `tar.zst`, and a misleadingly named file (`mystery.dat`); prove non-extraction of empty files, standalone `.gz`, `.zip`, `ADD --unpack=false`, and `COPY`; and confirm `ADD --from` and `ADD --parents` fail parsing.

**Commands:**

```bash
set -euo pipefail
RUN_ID="run-$(date +%s)-$$"
LAB1_DIR=$(mktemp -d)
IMG_ARCH="add-lab1-arch-${RUN_ID}:v1"
IMG_FROM="add-lab1-from-${RUN_ID}:v1"
IMG_PARENTS="add-lab1-par-${RUN_ID}:v1"

cleanup() {
  local rc=$?
  cd /tmp || true
  rm -rf "$LAB1_DIR"
  for img in "$IMG_ARCH" "$IMG_FROM" "$IMG_PARENTS"; do
    docker image inspect "$img" >/dev/null 2>&1 && docker rmi "$img" >/dev/null || true
  done
  return "$rc"
}
trap cleanup EXIT

cd "$LAB1_DIR"
mkdir -p src/sub
printf 'TAR_PAYLOAD_%s\n' "$RUN_ID" > src/sub/hello.txt
printf 'SINGLE_GZ_%s\n' "$RUN_ID" > single.txt
printf 'ZIP_PAYLOAD_%s\n' "$RUN_ID" > zipmember.txt

tar -cf arch.tar -C src .
tar -czf arch.tar.gz -C src .
tar -cjf arch.tar.bz2 -C src .
tar -cJf arch.tar.xz -C src .
tar --zstd -cf arch.tar.zst -C src .
cp arch.tar.gz mystery.dat
: > empty.tar.gz
gzip -c single.txt > single.gz
python3 - <<'PY'
import zipfile
with zipfile.ZipFile("bundle.zip", "w") as z:
    z.write("zipmember.txt")
PY

cat << 'EOF' > Dockerfile.archives
# syntax=docker/dockerfile:1.20
FROM alpine:3.20
ADD arch.tar /d_tar/
ADD arch.tar.gz /d_tgz/
ADD arch.tar.bz2 /d_tbz2/
ADD arch.tar.xz /d_txz/
ADD arch.tar.zst /d_tzst/
ADD mystery.dat /d_mystery/
ADD empty.tar.gz /d_empty/
ADD single.gz /d_singlegz/
ADD bundle.zip /d_zip/
ADD --unpack=false arch.tar.gz /d_nounpack/
COPY arch.tar.gz /d_copy/
EOF

cat << 'EOF' > Dockerfile.bad_from
# syntax=docker/dockerfile:1.20
FROM alpine:3.20 AS b
RUN echo ok > /tmp/ok
FROM alpine:3.20
ADD --from=b /tmp/ok /ok
EOF

cat << 'EOF' > Dockerfile.bad_parents
# syntax=docker/dockerfile:1.20
FROM alpine:3.20
ADD --parents single.txt /out/
EOF

DOCKER_BUILDKIT=1 docker build --no-cache --progress=plain -f Dockerfile.archives -t "$IMG_ARCH" .

set +e
ERR_FROM=$(DOCKER_BUILDKIT=1 docker build --no-cache --progress=plain -f Dockerfile.bad_from -t "$IMG_FROM" . 2>&1)
RC_FROM=$?
ERR_PARENTS=$(DOCKER_BUILDKIT=1 docker build --no-cache --progress=plain -f Dockerfile.bad_parents -t "$IMG_PARENTS" . 2>&1)
RC_PARENTS=$?
set -e

test "$RC_FROM" -ne 0
grep -q "unknown flag: --from" <<<"$ERR_FROM"
test "$RC_PARENTS" -ne 0
grep -q "unknown flag: --parents" <<<"$ERR_PARENTS"

docker run --rm -e "RUN_ID=$RUN_ID" "$IMG_ARCH" sh -c '
  set -e
  for d in /d_tar /d_tgz /d_tbz2 /d_txz /d_tzst /d_mystery; do
    test -f "$d/sub/hello.txt"
    test "$(cat "$d/sub/hello.txt")" = "TAR_PAYLOAD_${RUN_ID}"
  done
  test -f /d_empty/empty.tar.gz
  test "$(stat -c %s /d_empty/empty.tar.gz)" = "0"
  test -f /d_singlegz/single.gz
  test ! -e /d_singlegz/single.txt
  test -f /d_zip/bundle.zip
  test ! -e /d_zip/zipmember.txt
  test -f /d_nounpack/arch.tar.gz
  cmp -s /d_nounpack/arch.tar.gz /d_copy/arch.tar.gz
'
echo "Assertion passed: Lab 1 archive recognition, --unpack=false, literal controls, and unsupported flag rejections verified."
```

**Observe:** All five tar formats plus `mystery.dat` extract `sub/hello.txt` with exact `TAR_PAYLOAD_<RUN_ID>` contents, whereas `empty.tar.gz`, `single.gz`, `bundle.zip`, `ADD --unpack=false`, and `COPY` retain literal archive files (`cmp -s` matches byte-for-byte). `ADD --from` and `ADD --parents` fail parsing with `unknown flag`.

**Why it matters:** Proves `ADD` archive detection inspects stream magic bytes rather than filename extensions and clarifies why `--unpack=false` or `COPY` prevents unintended extraction.

---

### Lab 2: Archive Extraction Metadata, `--chown`, `--chmod`, `--exclude`, Merging, and Conflicts

**Goal:** Isolate how `ADD` handles archive member UID/GID and mode preservation, newly created vs. pre-existing destination directories, `--chown`, `--chmod` (archive vs. ordinary file), `--exclude` (archive vs. local directory), directory merging, and file-conflict rejection.

**Commands:**

```bash
set -euo pipefail
RUN_ID="run-$(date +%s)-$$"
LAB2_DIR=$(mktemp -d)
IMG_META="add-lab2-meta-${RUN_ID}:v1"
IMG_CONF="add-lab2-conf-${RUN_ID}:v1"

cleanup() {
  local rc=$?
  cd /tmp || true
  rm -rf "$LAB2_DIR"
  for img in "$IMG_META" "$IMG_CONF"; do
    docker image inspect "$img" >/dev/null 2>&1 && docker rmi "$img" >/dev/null || true
  done
  return "$rc"
}
trap cleanup EXIT

cd "$LAB2_DIR"
mkdir -p tree/dir1 local_dir
printf '#!/bin/sh\necho local_exec_%s\n' "$RUN_ID" > tree/dir1/run.sh
printf 'replaced_%s\n' "$RUN_ID" > tree/dir1/data.txt
chmod 0755 tree/dir1
chmod 0750 tree/dir1/run.sh
chmod 0640 tree/dir1/data.txt

printf '#!/bin/sh\necho plain_ok_%s\n' "$RUN_ID" > plain.sh
chmod 0644 plain.sh
printf 'keep_local_%s\n' "$RUN_ID" > local_dir/keep.txt
printf 'skip_md_%s\n' "$RUN_ID" > local_dir/skip.md

python3 - <<'PY'
import tarfile
with tarfile.open("meta.tar.gz", "w:gz") as tf:
    for path, arcname, mode in [
        ("tree/dir1", "dir1", 0o755),
        ("tree/dir1/run.sh", "dir1/run.sh", 0o750),
        ("tree/dir1/data.txt", "dir1/data.txt", 0o640),
    ]:
        ti = tf.gettarinfo(path, arcname=arcname)
        ti.uid = 1234
        ti.gid = 1234
        ti.uname = ""
        ti.gname = ""
        ti.mode = mode
        if ti.isdir():
            tf.addfile(ti)
        else:
            with open(path, "rb") as f:
                tf.addfile(ti, f)
PY

cat << 'EOF' > Dockerfile.meta
# syntax=docker/dockerfile:1.20
FROM alpine:3.20
RUN adduser -D -u 2345 u2345 && \
    mkdir -p /existing_dir/dir1 /existing_chown/dir1 && \
    echo "keep_old" > /existing_dir/keep.txt && \
    echo "old_data" > /existing_dir/dir1/data.txt

ADD meta.tar.gz /def_new/
ADD meta.tar.gz /existing_dir/
ADD --chown=2345:2345 meta.tar.gz /chown_new/
ADD --chown=2345:2345 meta.tar.gz /existing_chown/
ADD --chmod=0700 meta.tar.gz /chmod_oct/
ADD --chmod=u=rwX,go=rX meta.tar.gz /chmod_sym/
ADD --chmod=+x plain.sh /plain_sym/plain.sh
ADD --exclude=*.md local_dir/ /local_excl/
ADD --exclude=*.txt meta.tar.gz /tar_excl/
EOF

cat << 'EOF' > Dockerfile.conflict
# syntax=docker/dockerfile:1.20
FROM alpine:3.20
RUN echo "iamfile" > /target
ADD meta.tar.gz /target
EOF

DOCKER_BUILDKIT=1 docker build --no-cache --progress=plain -f Dockerfile.meta -t "$IMG_META" .

set +e
ERR_CONF=$(DOCKER_BUILDKIT=1 docker build --no-cache --progress=plain -f Dockerfile.conflict -t "$IMG_CONF" . 2>&1)
RC_CONF=$?
set -e

test "$RC_CONF" -ne 0
grep -q "not a directory" <<<"$ERR_CONF"

docker run --rm -e "RUN_ID=$RUN_ID" "$IMG_META" sh -c '
  set -e
  test "$(stat -c "%u:%g %a" /def_new)" = "0:0 755"
  test "$(stat -c "%u:%g %a" /def_new/dir1/run.sh)" = "1234:1234 750"
  test "$(stat -c "%u:%g %a" /def_new/dir1/data.txt)" = "1234:1234 640"

  test "$(cat /existing_dir/keep.txt)" = "keep_old"
  test "$(cat /existing_dir/dir1/data.txt)" = "replaced_${RUN_ID}"

  test "$(stat -c "%u:%g" /chown_new)" = "2345:2345"
  test "$(stat -c "%u:%g" /chown_new/dir1/run.sh)" = "2345:2345"
  test "$(stat -c "%u:%g" /existing_chown)" = "0:0"
  test "$(stat -c "%u:%g" /existing_chown/dir1/run.sh)" = "2345:2345"

  test "$(stat -c "%a" /chmod_oct/dir1/run.sh)" = "750"
  test "$(stat -c "%a" /chmod_sym/dir1/data.txt)" = "640"
  test "$(stat -c "%a" /plain_sym/plain.sh)" = "755"
  test "$(/plain_sym/plain.sh)" = "plain_ok_${RUN_ID}"

  test -f /local_excl/keep.txt
  test ! -e /local_excl/skip.md
  test -f /tar_excl/dir1/data.txt
'
echo "Assertion passed: Lab 2 archive metadata, --chown/--chmod/--exclude boundaries, merging, and file-conflict failure verified."
```

**Observe:** Extracted tar members preserve `1234:1234` and `750`/`640` by default; `--chown=2345:2345` updates extracted members and newly created `/chown_new` without modifying pre-existing `/existing_chown`; `--chmod` updates non-archive `plain.sh` (`644` → `755`) but leaves extracted archive member modes unchanged; `--exclude` filters `local_dir/` but not internal tar members; and extracting over a regular file fails (`not a directory`).

**Why it matters:** Prevents silent assumptions that `--chmod` or `--exclude` rewrite files inside extracted tarballs.

---

### Lab 3: Remote HTTP `ADD`, Integrity (`--checksum`), Auth Secrets, and Vertex-Matched Caching

**Goal:** Run an isolated loopback HTTP server outside the build context and verify default `0600` download permissions, explicit vs. URL-derived filenames, `--unpack=true`, `--checksum=sha256:...` pass/fail, `HTTP_AUTH_TOKEN_127.0.0.1` authentication, and `Last-Modified`-only vs. byte-content cache behavior.

**Commands:**

```bash
set -euo pipefail
RUN_ID="run-$(date +%s)-$$"
LAB3_DIR=$(mktemp -d)
SRV_DIR="$LAB3_DIR/srv"
CTX_DIR="$LAB3_DIR/ctx"
LOG_DIR="$LAB3_DIR/logs"
mkdir -p "$SRV_DIR" "$CTX_DIR" "$LOG_DIR" "$LAB3_DIR/raw/sub"

IMG_H1="add-lab3-h1-${RUN_ID}:v1"
IMG_BAD="add-lab3-bad-${RUN_ID}:v1"
IMG_AUTH="add-lab3-auth-${RUN_ID}:v1"
IMG_AUTH_FAIL="add-lab3-af-${RUN_ID}:v1"
IMG_C1="add-lab3-c1-${RUN_ID}:v1"
IMG_C2="add-lab3-c2-${RUN_ID}:v1"
IMG_C3="add-lab3-c3-${RUN_ID}:v1"
SPID=""

cleanup() {
  local rc=$?
  cd /tmp || true
  [ -n "$SPID" ] && kill "$SPID" 2>/dev/null || true
  rm -rf "$LAB3_DIR"
  for img in "$IMG_H1" "$IMG_BAD" "$IMG_AUTH" "$IMG_AUTH_FAIL" "$IMG_C1" "$IMG_C2" "$IMG_C3"; do
    docker image inspect "$img" >/dev/null 2>&1 && docker rmi "$img" >/dev/null || true
  done
  return "$rc"
}
trap cleanup EXIT

printf 'HTTP_TAR_%s\n' "$RUN_ID" > "$LAB3_DIR/raw/sub/item.txt"
tar -czf "$SRV_DIR/pkg.tar.gz" -C "$LAB3_DIR/raw" .
printf 'HTTP_PLAIN_V1_%s\n' "$RUN_ID" > "$SRV_DIR/tool.sh"
SHA_PKG=$(sha256sum "$SRV_DIR/pkg.tar.gz" | awk '{print $1}')
printf 'token-%s' "$RUN_ID" > "$LAB3_DIR/token.secret"

cat << 'PY' > "$LAB3_DIR/server.py"
import http.server, json, os, sys

srv_dir, req_log, state_file, port_file, tok_file = sys.argv[1:6]
expected_tok = open(tok_file).read().strip()

class Handler(http.server.BaseHTTPRequestHandler):
    def log_message(self, fmt, *args):
        pass
    def do_GET(self):
        with open(state_file) as f:
            st = json.load(f)
        with open(req_log, "a") as lf:
            lf.write(json.dumps({"path": self.path, "has_auth": "Authorization" in self.headers}) + "\n")
        if self.path == "/protected.txt":
            if self.headers.get("Authorization", "") != f"Bearer {expected_tok}":
                self.send_response(401)
                self.end_headers()
                return
            body = f"AUTH_PAYLOAD_{st['run_id']}\n".encode()
            self.send_response(200)
            self.send_header("Content-Length", str(len(body)))
            self.send_header("Last-Modified", st["mtime_hdr"])
            self.end_headers()
            self.wfile.write(body)
            return
        fp = os.path.join(srv_dir, self.path.lstrip("/").split("?")[0])
        if not os.path.isfile(fp):
            self.send_response(404)
            self.end_headers()
            return
        data = open(fp, "rb").read()
        self.send_response(200)
        self.send_header("Content-Length", str(len(data)))
        self.send_header("Last-Modified", st["mtime_hdr"])
        self.end_headers()
        self.wfile.write(data)

srv = http.server.ThreadingHTTPServer(("127.0.0.1", 0), Handler)
open(port_file, "w").write(str(srv.server_address[1]))
srv.serve_forever()
PY

printf '{"mtime_hdr":"Wed, 04 Dec 2026 05:00:00 GMT","run_id":"%s"}\n' "$RUN_ID" > "$LAB3_DIR/state.json"
python3 "$LAB3_DIR/server.py" "$SRV_DIR" "$LOG_DIR/req.jsonl" "$LAB3_DIR/state.json" "$LAB3_DIR/port" "$LAB3_DIR/token.secret" &
SPID=$!

for _ in $(seq 1 50); do [ -s "$LAB3_DIR/port" ] && break; sleep 0.1; done
test -s "$LAB3_DIR/port"
PORT=$(cat "$LAB3_DIR/port")

cd "$CTX_DIR"
cat << EOF > Df.http
# syntax=docker/dockerfile:1.20
FROM alpine:3.20
RUN adduser -D -u 2345 u2345
ADD http://127.0.0.1:${PORT}/pkg.tar.gz /def_dir/
ADD http://127.0.0.1:${PORT}/tool.sh /explicit/renamed.sh
ADD --chown=2345:2345 --chmod=0755 http://127.0.0.1:${PORT}/tool.sh /perm_dir/
ADD --unpack=true http://127.0.0.1:${PORT}/pkg.tar.gz /unpacked/
ADD --checksum=sha256:${SHA_PKG} http://127.0.0.1:${PORT}/pkg.tar.gz /verified/
EOF

cat << EOF > Df.badsum
# syntax=docker/dockerfile:1.20
FROM alpine:3.20
ADD --checksum=sha256:0000000000000000000000000000000000000000000000000000000000000000 http://127.0.0.1:${PORT}/pkg.tar.gz /bad/
EOF

cat << EOF > Df.auth
# syntax=docker/dockerfile:1.20
FROM alpine:3.20
ADD http://127.0.0.1:${PORT}/protected.txt /auth/
EOF

cat << EOF > Df.cache
# syntax=docker/dockerfile:1.20
FROM alpine:3.20
ADD http://127.0.0.1:${PORT}/tool.sh /cached/tool.sh
RUN cat /cached/tool.sh > /cached/out.txt
EOF

DOCKER_BUILDKIT=1 docker build --no-cache --progress=plain -f Df.http -t "$IMG_H1" . >"$LOG_DIR/h1.log" 2>&1
docker run --rm -e "RUN_ID=$RUN_ID" "$IMG_H1" sh -c '
  set -e
  test "$(stat -c "%u:%g %a %F" /def_dir/pkg.tar.gz)" = "0:0 600 regular file"
  test "$(stat -c "%u:%g %a %F" /explicit/renamed.sh)" = "0:0 600 regular file"
  test "$(stat -c "%u:%g %a %F" /perm_dir/tool.sh)" = "2345:2345 755 regular file"
  test "$(cat /unpacked/sub/item.txt)" = "HTTP_TAR_${RUN_ID}"
  cmp -s /def_dir/pkg.tar.gz /verified/pkg.tar.gz
'

set +e
ERR_BADSUM=$(DOCKER_BUILDKIT=1 docker build --no-cache --progress=plain -f Df.badsum -t "$IMG_BAD" . 2>&1)
RC_BADSUM=$?
ERR_NOAUTH=$(DOCKER_BUILDKIT=1 docker build --no-cache --progress=plain -f Df.auth -t "$IMG_AUTH_FAIL" . 2>&1)
RC_NOAUTH=$?
set -e
test "$RC_BADSUM" -ne 0
grep -q "digest mismatch" <<<"$ERR_BADSUM"
test "$RC_NOAUTH" -ne 0
grep -q "401" <<<"$ERR_NOAUTH"

docker buildx build --no-cache --progress=plain --load \
  --secret "id=HTTP_AUTH_TOKEN_127.0.0.1,src=$LAB3_DIR/token.secret" \
  -f Df.auth -t "$IMG_AUTH" . >"$LOG_DIR/auth.log" 2>&1
test "$(docker run --rm "$IMG_AUTH" cat /auth/protected.txt)" = "AUTH_PAYLOAD_${RUN_ID}"

# Cache test: Last-Modified change only vs byte content change
DOCKER_BUILDKIT=1 docker build --progress=plain -f Df.cache -t "$IMG_C1" . >"$LOG_DIR/c1.log" 2>&1
REQS_BEFORE=$(wc -l < "$LOG_DIR/req.jsonl")
printf '{"mtime_hdr":"Wed, 04 Dec 2026 05:10:00 GMT","run_id":"%s"}\n' "$RUN_ID" > "$LAB3_DIR/state.json"
DOCKER_BUILDKIT=1 docker build --progress=plain -f Df.cache -t "$IMG_C2" . >"$LOG_DIR/c2_mtime.log" 2>&1
REQS_AFTER=$(wc -l < "$LOG_DIR/req.jsonl")
test "$REQS_AFTER" -gt "$REQS_BEFORE"

# Capture exact vertex IDs in c2_mtime.log (2nd ADD vertex is copy op; RUN cat is downstream step)
V_COPY_MTIME=$(awk '/\[2\/3\] ADD http:/{v=$1} END{print v}' "$LOG_DIR/c2_mtime.log")
V_RUN_MTIME=$(awk '/\[3\/3\] RUN cat/{v=$1; exit} END{print v}' "$LOG_DIR/c2_mtime.log")
test -n "$V_COPY_MTIME"
test -n "$V_RUN_MTIME"
grep -q "^${V_COPY_MTIME} CACHED$" "$LOG_DIR/c2_mtime.log"
grep -q "^${V_RUN_MTIME} CACHED$" "$LOG_DIR/c2_mtime.log"

printf 'HTTP_PLAIN_V2_%s\n' "$RUN_ID" > "$SRV_DIR/tool.sh"
DOCKER_BUILDKIT=1 docker build --progress=plain -f Df.cache -t "$IMG_C3" . >"$LOG_DIR/c3_content.log" 2>&1
V_COPY_CONT=$(awk '/\[2\/3\] ADD http:/{v=$1} END{print v}' "$LOG_DIR/c3_content.log")
V_RUN_CONT=$(awk '/\[3\/3\] RUN cat/{v=$1; exit} END{print v}' "$LOG_DIR/c3_content.log")
test -n "$V_COPY_CONT"
test -n "$V_RUN_CONT"
grep -q "^${V_COPY_CONT} DONE " "$LOG_DIR/c3_content.log"
grep -q "^${V_RUN_CONT} DONE " "$LOG_DIR/c3_content.log"
test "$(docker run --rm "$IMG_C3" cat /cached/out.txt)" = "HTTP_PLAIN_V2_${RUN_ID}"

echo "Assertion passed: Lab 3 remote HTTP retrieval, 0600 defaults, --unpack=true, --checksum, HTTP_AUTH_TOKEN, and vertex-matched cache behavior verified."
```

**Observe:** Remote HTTP `ADD` defaults to `0:0` and `0600` and saves archives literally unless `--unpack=true` is specified. `--checksum` passes on valid SHA-256 and fails with `digest mismatch` on wrong digests. `HTTP_AUTH_TOKEN_127.0.0.1` authenticates `/protected.txt` without baking tokens into image history. In this controlled experiment, updating `Last-Modified` triggers a fresh HTTP `GET` while leaving the `ADD` copy vertex and downstream `RUN` vertex `CACHED` because remote bytes, structural flags, and parent state remain unchanged; changing remote bytes executes both (`DONE`).

**Why it matters:** Separates HTTP revalidation from layer invalidation and demonstrates verifiable, secret-safe HTTP fetching.

---

### Lab 4: Remote Git `ADD` (`#ref:dir`, `--keep-git-dir`, `--checksum=<sha>`) and Failure Controls

**Goal:** Serve a disposable bare Git repository over a local loopback smart-HTTP Git endpoint (`git-http-backend`) and verify branch/tag/subdirectory selection, default `.git` stripping vs. `--keep-git-dir=true`, commit SHA `--checksum` enforcement, and distinct failure behavior for checksum mismatch vs. invalid ref.

**Commands:**

```bash
set -euo pipefail
RUN_ID="run-$(date +%s)-$$"
LAB4_DIR=$(mktemp -d)
GIT_ROOT="$LAB4_DIR/repos"
CTX_DIR="$LAB4_DIR/ctx"
mkdir -p "$GIT_ROOT" "$CTX_DIR" "$LAB4_DIR/work/sub"

IMG_GIT="add-lab4-git-${RUN_ID}:v1"
IMG_BADSUM="add-lab4-bs-${RUN_ID}:v1"
IMG_BADREF="add-lab4-br-${RUN_ID}:v1"
GPID=""

cleanup() {
  local rc=$?
  cd /tmp || true
  [ -n "$GPID" ] && kill "$GPID" 2>/dev/null || true
  rm -rf "$LAB4_DIR"
  for img in "$IMG_GIT" "$IMG_BADSUM" "$IMG_BADREF"; do
    docker image inspect "$img" >/dev/null 2>&1 && docker rmi "$img" >/dev/null || true
  done
  return "$rc"
}
trap cleanup EXIT

HTTP_BACKEND="$(git --exec-path)/git-http-backend"
test -x "$HTTP_BACKEND"

cd "$LAB4_DIR/work"
git init -q -b main
git config user.email "lab@example.com"
git config user.name "Lab"
printf 'MAIN_V1_%s\n' "$RUN_ID" > root.txt
printf 'SUB_V1_%s\n' "$RUN_ID" > sub/file.txt
git add . && git commit -q -m "commit1"
COMMIT1=$(git rev-parse HEAD)
git tag v1.0.0

printf 'MAIN_V2_%s\n' "$RUN_ID" > root.txt
printf 'SUB_V2_%s\n' "$RUN_ID" > sub/file.txt
git add . && git commit -q -m "commit2"
COMMIT2=$(git rev-parse HEAD)

git checkout -q -b feature-x
printf 'FEAT_X_%s\n' "$RUN_ID" > root.txt
git add . && git commit -q -m "feature"
git checkout -q main
git clone -q --bare "$LAB4_DIR/work" "$GIT_ROOT/sample.git"

cat << 'PY' > "$LAB4_DIR/git_srv.py"
import http.server, os, subprocess, sys

git_root, backend, port_file = sys.argv[1:4]

class GitHandler(http.server.BaseHTTPRequestHandler):
    def log_message(self, fmt, *args):
        pass
    def handle_cgi(self):
        path_info, _, query = self.path.partition("?")
        env = os.environ.copy()
        env["GIT_PROJECT_ROOT"] = git_root
        env["GIT_HTTP_EXPORT_ALL"] = "1"
        env["PATH_INFO"] = path_info
        env["QUERY_STRING"] = query
        env["REQUEST_METHOD"] = self.command
        env["CONTENT_TYPE"] = self.headers.get("Content-Type", "")
        clen = self.headers.get("Content-Length")
        body = self.rfile.read(int(clen)) if clen else b""
        if clen:
            env["CONTENT_LENGTH"] = clen
        p = subprocess.run([backend], input=body, env=env, capture_output=True)
        head, _, payload = p.stdout.partition(b"\r\n\r\n")
        if not payload and b"\n\n" in p.stdout:
            head, _, payload = p.stdout.partition(b"\n\n")
        status = 200
        headers = []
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
    def do_GET(self):
        self.handle_cgi()
    def do_POST(self):
        self.handle_cgi()

srv = http.server.ThreadingHTTPServer(("127.0.0.1", 0), GitHandler)
open(port_file, "w").write(str(srv.server_address[1]))
srv.serve_forever()
PY

python3 "$LAB4_DIR/git_srv.py" "$GIT_ROOT" "$HTTP_BACKEND" "$LAB4_DIR/gport" &
GPID=$!
for _ in $(seq 1 50); do [ -s "$LAB4_DIR/gport" ] && break; sleep 0.1; done
test -s "$LAB4_DIR/gport"
GPORT=$(cat "$LAB4_DIR/gport")

cd "$CTX_DIR"
cat << EOF > Df.git
# syntax=docker/dockerfile:1.20
FROM alpine:3.20
ADD http://127.0.0.1:${GPORT}/sample.git#main /g_main/
ADD http://127.0.0.1:${GPORT}/sample.git#feature-x /g_feat/
ADD http://127.0.0.1:${GPORT}/sample.git#v1.0.0:sub /g_tag_sub/
ADD --keep-git-dir=true http://127.0.0.1:${GPORT}/sample.git#${COMMIT1} /g_keepgit/
ADD --checksum=${COMMIT1} http://127.0.0.1:${GPORT}/sample.git#v1.0.0 /g_chk_full/
EOF

cat << EOF > Df.git_badsum
# syntax=docker/dockerfile:1.20
FROM alpine:3.20
ADD --checksum=${COMMIT2} http://127.0.0.1:${GPORT}/sample.git#v1.0.0 /g_bad/
EOF

cat << EOF > Df.git_badref
# syntax=docker/dockerfile:1.20
FROM alpine:3.20
ADD http://127.0.0.1:${GPORT}/sample.git#no-such-ref-${RUN_ID} /g_badref/
EOF

DOCKER_BUILDKIT=1 docker build --no-cache --progress=plain -f Df.git -t "$IMG_GIT" .

set +e
ERR_BADSUM=$(DOCKER_BUILDKIT=1 docker build --no-cache --progress=plain -f Df.git_badsum -t "$IMG_BADSUM" . 2>&1)
RC_BADSUM=$?
ERR_BADREF=$(DOCKER_BUILDKIT=1 docker build --no-cache --progress=plain -f Df.git_badref -t "$IMG_BADREF" . 2>&1)
RC_BADREF=$?
set -e

test "$RC_BADSUM" -ne 0
grep -q "expected checksum to match ${COMMIT2}, got ${COMMIT1}" <<<"$ERR_BADSUM"
test "$RC_BADREF" -ne 0
grep -q "repository does not contain ref no-such-ref-${RUN_ID}" <<<"$ERR_BADREF"

docker run --rm -e "RUN_ID=$RUN_ID" "$IMG_GIT" sh -c '
  set -e
  test "$(cat /g_main/root.txt)" = "MAIN_V2_${RUN_ID}"
  test ! -d /g_main/.git
  test "$(cat /g_feat/root.txt)" = "FEAT_X_${RUN_ID}"
  test "$(cat /g_tag_sub/file.txt)" = "SUB_V1_${RUN_ID}"
  test ! -e /g_tag_sub/root.txt
  test -d /g_keepgit/.git
  test "$(cat /g_chk_full/root.txt)" = "MAIN_V1_${RUN_ID}"
'
echo "Assertion passed: Lab 4 Git #ref:dir, --keep-git-dir, commit SHA --checksum, and negative ref/checksum controls verified."
```

**Observe:** `#main` checks out `MAIN_V2` without `.git`; `#feature-x` checks out `FEAT_X`; `#v1.0.0:sub` checks out only the `sub/` directory from tag `v1.0.0`; `--keep-git-dir=true` retains `.git`; `--checksum=${COMMIT1}` passes against `#v1.0.0`, while `--checksum=${COMMIT2}` fails with `expected checksum to match` and `#no-such-ref-...` fails with `repository does not contain ref`.

**Why it matters:** Demonstrates reproducible Git source pinning with full commit SHAs and verifies subdirectory/metadata controls without external network flakiness.

---

## 7. Troubleshooting Common `ADD` Errors

| Error Signature | Underlying Cause | Diagnostic Step | Actionable Resolution |
| :--- | :--- | :--- | :--- |
| `unknown flag: --from` / `unknown flag: --parents` | `ADD` does not support `--from` or `--parents` (`COPY`-only flags). | Inspect Dockerfile instruction keyword. | Switch instruction to `COPY --from=...` or `COPY --parents ...`. |
| Archive copied as `.tar.gz` instead of extracted | Source was remote HTTP URL (missing `--unpack=true`), `--unpack=false` was set, file was 0 bytes, or format was `.zip`/standalone `.gz`. | Inspect source type, file magic bytes (`file <src>`), and `--unpack` flag. | Add `--unpack=true` (`1.17+`) for HTTP tarballs, or unpack `.zip`/`.gz` explicitly via `RUN unzip`/`gunzip`. |
| Archive extracted unexpectedly when literal file was intended | Local file contained tar magic bytes (even with non-`.tar` extension like `.dat`). | Run `file <src>` locally. | Use `COPY` (never auto-extracts) or `ADD --unpack=false` (`1.17+`). |
| `mkdir /target: not a directory` during archive extraction | `ADD` tried to extract a tar archive onto an existing regular file `/target`. | Check destination path in prior layers (`ls -ld /target`). | Extract into a directory path ending with `/` (`/target_dir/`). |
| Downloaded HTTP file unreadable/non-executable (`Permission denied`) | Remote HTTP `ADD` defaults to `0600` (`root:root`). | Inspect mode (`stat -c '%u:%g %a' <path>`). | Add `--chmod=0755` / `--chmod=0644` and `--chown=<uid>:<gid>` (requires `1.2+`). |
| `digest mismatch sha256:...` or `expected checksum to match ...` | Remote HTTP bytes or Git commit SHA differed from `--checksum`. | Recompute `sha256sum` or `git ls-remote` on upstream source. | Verify upstream integrity before updating pinned digest/commit SHA. |
| HTTP `401 Unauthorized` / `403 Forbidden` | Protected HTTP(S) resource missing bearer or custom auth header. | Check `--secret id=HTTP_AUTH_TOKEN_<host>` or `HTTP_AUTH_HEADER_<host>` and server logs. | Pass host-scoped `HTTP_AUTH_TOKEN_<host>` or `HTTP_AUTH_HEADER_<host>` secret (or use `RUN --mount=type=secret` + `curl`). |
| Git HTTP `401` / credential prompt failure | Private Git HTTP repository missing authentication secret. | Verify `--secret id=GIT_AUTH_TOKEN` / `GIT_AUTH_HEADER` and repository HTTPS permissions. | Pass `--secret id=GIT_AUTH_TOKEN` or `GIT_AUTH_HEADER` (never embed tokens in the URL). |
| Git SSH `Permission denied (publickey)` / host key error | Private Git SSH URL (`git@...`) invoked without forwarded SSH agent or trusted known hosts. | Test `ssh -T git@<host>` locally and verify `--ssh default` flag. | Run `docker buildx build --ssh default` with an active `ssh-agent` (never `COPY`/`ADD` private keys). |
| `repository does not contain ref ...` | Invalid or misspelled Git branch, tag, or commit in `#<ref>` (not an auth failure). | Run `git ls-remote <repo-url>` to list valid refs. | Fix the `#<ref>` fragment or verify the commit SHA exists on the remote. |
| `--chmod` or `--exclude` did not affect extracted tar contents | In tested `BuildKit v0.26.2`, `--chmod` and `--exclude` do not rewrite or filter members inside unpacked tarballs. | Inspect extracted files with `stat -c '%a %n'` / `find`. | Set member permissions with `RUN chmod` (or build tar cleanly), and filter members with `tar` / multi-stage `COPY`. |

### 7.1 Diagnostic Decision Tree

```mermaid
flowchart TD
    A["ADD Failure or Unexpected Behavior"] --> B{"Where did the problem occur?"}

    B -- "Parse / Flag Error" --> P1{"Is flag --from or --parents,<br/>or old frontend?"}
    P1 -- "--from or --parents" --> P1A["Switch instruction from ADD to COPY"]
    P1 -- "Unknown --unpack / --exclude / --checksum" --> P1B["Enable BuildKit and add<br/>#35; syntax=docker/dockerfile:1.20"]

    B -- "Archive Behavior" --> C{"Extracted when unwanted,<br/>or kept literal when extraction expected?"}
    C -- "Extracted unexpectedly" --> C1["Use COPY or ADD --unpack=false"]
    C -- "Not extracted" --> C2{"Remote HTTP, .zip/plain .gz,<br/>or 0-byte file?"}
    C2 -- "Remote HTTP tar" --> C2A["Add --unpack=true (1.17+)"]
    C2 -- ".zip / plain .gz / empty" --> C2B["Not a tar stream; use RUN unzip/gunzip"]
    C -- "mkdir: not a directory" --> C3["Destination path is an existing regular file;<br/>extract into a directory ending with '/'"]

    B -- "Remote HTTP / Git" --> D{"Check error class"}
    D -- "digest / checksum mismatch" --> D1["Upstream content or commit changed;<br/>verify integrity before updating hash"]
    D -- "HTTP 401 / 403" --> D2["Pass HTTP_AUTH_TOKEN_&lt;host&gt; / HTTP_AUTH_HEADER_&lt;host&gt;<br/>(or RUN --mount=type=secret + curl)"]
    D -- "Git HTTP auth failure" --> D2G["Pass GIT_AUTH_TOKEN or GIT_AUTH_HEADER secret<br/>(never embed tokens in URL)"]
    D -- "Git SSH publickey failure" --> D2S["Forward SSH agent via --ssh default<br/>(never bake private keys)"]
    D -- "repository does not contain ref" --> D2R["Invalid Git #ref (not an auth error);<br/>verify refs via git ls-remote"]
    D -- "0600 Permission denied" --> D3["Set --chmod=0755 / 0644 and --chown=&lt;uid&gt;:&lt;gid&gt;"]

    style A fill:#881337,stroke:#e11d48,stroke-width:2px,color:#fff
    style P1A fill:#064e3b,stroke:#10b981,stroke-width:2px,color:#fff
    style P1B fill:#064e3b,stroke:#10b981,stroke-width:2px,color:#fff
    style C1 fill:#064e3b,stroke:#10b981,stroke-width:2px,color:#fff
    style C2A fill:#064e3b,stroke:#10b981,stroke-width:2px,color:#fff
    style C2B fill:#064e3b,stroke:#10b981,stroke-width:2px,color:#fff
    style C3 fill:#064e3b,stroke:#10b981,stroke-width:2px,color:#fff
    style D1 fill:#064e3b,stroke:#10b981,stroke-width:2px,color:#fff
    style D2 fill:#064e3b,stroke:#10b981,stroke-width:2px,color:#fff
    style D2G fill:#064e3b,stroke:#10b981,stroke-width:2px,color:#fff
    style D2S fill:#064e3b,stroke:#10b981,stroke-width:2px,color:#fff
    style D2R fill:#064e3b,stroke:#10b981,stroke-width:2px,color:#fff
    style D3 fill:#064e3b,stroke:#10b981,stroke-width:2px,color:#fff
```

*Figure 3: Structured decision tree for diagnosing `ADD` parser errors, archive behavior, permission failures, and remote fetch issues.*

---

## 8. Architectural Knowledge Check

Test your understanding of `ADD` mechanics with these four engineering scenarios:

<details>
<summary><strong>Scenario 1: An archive <code>payload.tar.gz</code> is renamed to <code>payload.dat</code>, while <code>notes.txt.gz</code> is a gzipped single text file and <code>assets.zip</code> is a ZIP bundle. What does <code>ADD</code> place inside <code>/out/</code> for each, and how do you keep <code>payload.dat</code> as a literal file?</strong></summary>

<br>

**Answer:**
1. `payload.dat` is **automatically extracted** into `/out/`, because `ADD` inspects stream magic bytes rather than the filename suffix and detects a gzip-compressed tar archive.
2. `notes.txt.gz` and `assets.zip` are **copied literally** as `/out/notes.txt.gz` and `/out/assets.zip`, because neither contains a tar archive stream (`ADD` only auto-extracts recognized tar formats).
3. To copy `payload.dat` literally without extraction, use `COPY payload.dat /out/` or `ADD --unpack=false payload.dat /out/` (`docker/dockerfile:1.17+`).

</details>

<br>

<details>
<summary><strong>Scenario 2: A Dockerfile runs <code>ADD https://example.com/release.tar.gz /app/</code> without extra flags, and the container later fails with both "file not found" for extracted files and "Permission denied" when an unprivileged user reads <code>/app/release.tar.gz</code>. What two remote-HTTP rules caused this, and how does <code>Last-Modified</code> affect rebuild caching?</strong></summary>

<br>

**Answer:**
1. **Default Non-Extraction:** Remote HTTP/HTTPS tarballs are downloaded **literally** (`/app/release.tar.gz`) rather than auto-extracted; extracting during `ADD` requires `--unpack=true` (`docker/dockerfile:1.17+`).
2. **Default `0600` Permissions:** Remote HTTP downloads are created owned by `0:0` with mode `0600` (`-rw-------`), blocking read access for non-root users unless `--chmod` and/or `--chown` is set.
3. **`Last-Modified` vs. Cache:** HTTP `Last-Modified` sets the file's `mtime`, which is excluded from BuildKit's layer cache checksum. In our controlled HTTP experiment, when only `Last-Modified` changed while remote bytes remained identical, BuildKit fetched/revalidated the URL (`DONE` on source fetch) while reusing (`CACHED`) the copy and downstream `RUN` layers when other build inputs, parent filesystem state, and cache availability remained unchanged.

</details>

<br>

<details>
<summary><strong>Scenario 3: Compare <code>ADD https://git.example.com/app.git#v2.1.0:dist /app/</code> with <code>ADD --checksum=&lt;40-char-sha&gt; https://git.example.com/app.git#&lt;40-char-sha&gt;:dist /app/</code>, and explain what happens if you try <code>ADD --from=builder /dist /app/</code>.</strong></summary>

<br>

**Answer:**
1. **Tag Mutability vs. Commit Pinning:** Git tags (`#v2.1.0`) are **mutable references** that can be moved to different commits upstream. Pinning the full 40-character commit SHA and verifying it with `--checksum=<full-sha>` enforces immutable commit integrity (stronger than short prefixes). Both forms strip `.git` by default unless `--keep-git-dir=true` is passed.
2. **No `--from` on `ADD`:** `ADD` does not support `--from`; `ADD --from=builder ...` fails parsing (`unknown flag: --from`). Cross-stage transfers must use `COPY --from=builder ...`.

</details>

<br>

<details>
<summary><strong>Scenario 4: A team uses <code>ADD --checksum=sha256:&lt;hash&gt; https://vendor.example.com/sdk.tar.gz /opt/</code> for a third-party binary bundle and argues the image is therefore trusted and immune to permission bugs. Identify the three flaws in that assumption.</strong></summary>

<br>

**Answer:**
1. **Integrity vs. Publisher Trust:** `--checksum` verifies only that downloaded bytes match the recorded SHA-256 hash—it does **not** prove the publisher was uncompromised or substitute for cryptographic signature verification (GPG/Cosign).
2. **Tar Metadata Preservation & `--chmod` Limits:** Extracted tarballs preserve archive-header UID/GID and mode bits unless `--chown` overrides UID/GID, and in tested `BuildKit v0.26.2`, `--chmod` did not alter extracted tar member permissions—potentially leaving overly permissive or misowned binaries in `/opt/`.
3. **Literal vs. Unpacked Assumption:** Without `--unpack=true`, `ADD` downloads `sdk.tar.gz` literally into `/opt/sdk.tar.gz` with mode `0600` instead of unpacking it. For third-party downloads requiring signature checks or cleanup, prefer a multi-stage `RUN` step (`curl` + verify + `tar` + `chmod`) followed by `COPY --from`.

</details>

---

## 9. Key Engineering Takeaways & Next Steps

1. **`COPY` is the default; `ADD` is specialized:** Use `COPY` for all ordinary local files, directories, `--parents`, and multi-stage `--from` transfers (`ADD` supports neither `--from` nor `--parents`).
2. **Local archive extraction inspects magic bytes:** `ADD` automatically unpacks valid `tar`, `tar.gz`, `tar.bz2`, `tar.xz`, and `tar.zst` streams regardless of filename extension, while copying `.zip`, standalone `.gz`, empty files, and `--unpack=false` inputs literally.
3. **Archive metadata behaves differently from plain files:** Extracted tar members retain archive UID/GID and mode bits by default; `--chown` transforms member UID/GID, whereas `--chmod` and `--exclude` do not rewrite or filter internal tar members in tested `BuildKit v0.26.2`.
4. **Remote HTTP downloads default to `0600` literal files:** Pass `--unpack=true` (`1.17+`) to extract remote tarballs, `--chmod`/`--chown` to set usable permissions, `--checksum=sha256:...` (`1.6+`) to verify byte integrity, and `HTTP_AUTH_*` secrets (or `RUN --mount=type=secret` + `curl`) instead of URL credentials.
5. **Pin remote Git sources with full commit SHAs:** Git branches float and tags are mutable; use `#<full-commit-sha>` plus `--checksum=<full-commit-sha>` and keep `.git` stripped unless tooling explicitly needs `--keep-git-dir=true`.
6. **Integrity hashes do not equal supply-chain trust:** Treat untrusted tar archives and external URLs as security boundaries; prefer verified `RUN` + `COPY --from` pipelines whenever signature verification or cleanup is needed.

---

### What's Next: The `RUN` Instruction

When `ADD` or `COPY` brings build scripts, dependency manifests, or archives into the image, how do you execute compilers, package managers, and verification commands cleanly without bloating layers or leaking build-time secrets? In [Chapter 05: The RUN Instruction](05-run-instruction.md), we examine `RUN` subshells, layer caching, cache/secret mounts, and multi-command layer minimization.
