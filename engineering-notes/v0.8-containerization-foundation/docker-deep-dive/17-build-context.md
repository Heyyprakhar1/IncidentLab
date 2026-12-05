# Docker Build Context Explained: Input Boundaries, BuildKit Providers, Filtering, and Named Contexts

---

## 1. Docker Build Context — Overview and Engineering Mental Model

### 1.1 What the Build Context Represents

The **Docker build context** is the input filesystem (or remote source tree) made available to the image builder when you run `docker build` or `docker buildx build`. In the standard invocation:

```bash
docker build -t my-app:1.0 .
```

the **positional argument** (`.`)—not your current shell directory in isolation, and not automatically the directory containing the `Dockerfile`—specifies the build context root.

> [!IMPORTANT]
> **Keep Four Locations Strictly Distinct:**
> 1. **Shell Current Working Directory (CWD):** Where your terminal runs `docker build`; relative CLI arguments (such as `-f ../docker/api.Dockerfile` and `./services/api`) resolve from CWD.
> 2. **Selected `Dockerfile` Path (`-f`):** Tells the CLI which instruction file to send to the Dockerfile frontend; moving `-f` **never** changes the build context root.
> 3. **Build Context Root (Positional `PATH`/`URL`/`-`):** The `/` root from which local `COPY` and `ADD` `<src>` paths resolve.
> 4. **Container Image `WORKDIR`:** The target working directory *inside* the build stage image, anchoring relative `<dest>` paths on `COPY` and `ADD` (never `<src>`).

### 1.2 Build Context Is Not the Final Image

A common beginner misconception is that placing files in the build context puts them into the image. In reality, the build context is the **universe of candidate inputs** exposed to build instructions (`COPY`, `ADD`, `RUN --mount=type=bind`). Only paths explicitly referenced by those instructions—and surviving `.dockerignore` filtering—enter image layers or stage filesystems.

| Concept | Role in Build | Controls | Common Failure Mode |
| :--- | :--- | :--- | :--- |
| **Shell CWD** | Evaluates relative CLI flags/args | Where `-f` and context `PATH` point | Running `docker build .` from repo root accidentally exposes the whole monorepo |
| **`Dockerfile` (`-f`)** | Supplies build instructions | What stages, `COPY`, `ADD`, and `RUN` steps execute | Assuming `-f services/api/Dockerfile .` sets context root to `services/api/` |
| **Context Root (`PATH`)** | Defines `/` for build-context `<src>` | Which host files can be read by `COPY`/`ADD` | `COPY ../sibling.txt` fails because `sibling.txt` sits outside the context root |
| **`.dockerignore` / `<df>.dockerignore`** | Excludes matching context paths | What local files are hidden from `COPY`/`ADD` and context transfer | Relying on `.dockerignore` as a standalone secret store instead of `--mount=type=secret` |
| **Image `WORKDIR`** | Sets stage working directory | Where relative `<dest>` paths land inside the image | Expecting `COPY file.txt .` to read from or `COPY --from` to follow `WORKDIR` |

---

## 2. Visual Context Resolution and Transfer Architecture

### 2.1 Four-Column Context Resolution and Transfer Lifecycle

![Docker Build Context Resolution, Filtering, BuildKit Transfer, and Security Lifecycle](assets/build-context/build-context-resolution-and-transfer-lifecycle.svg)

*Figure 1: End-to-end build context architecture separating (1) host CWD, `-f` Dockerfile, and context source types, (2) ignore discovery and BuildKit session providers, (3) frontend LLB compilation, solver execution, and symlink rules, and (4) selective `COPY` cache dependencies and security boundaries.*

### 2.2 Context Resolution and Provider Pipeline

```mermaid
flowchart TD
    CLI["Docker CLI / Buildx<br/>(-f Dockerfile, positional context, --build-context)"] --> TYP{"What is the<br/>positional context?"}

    TYP -- "Local directory PATH" --> IGN{"dockerfile.dockerignore<br/>next to -f exists?"}
    IGN -- "Yes" --> IGNF["Apply dockerfile.dockerignore<br/>(overrides root .dockerignore)"]
    IGN -- "No" --> IGNR["Apply context-root .dockerignore<br/>(if present; last match wins)"]
    IGNF --> SESS["BuildKit Session (fsutil)<br/>Streams incremental metadata &amp; reads<br/>(legacy builder tars full tree upfront)"]
    IGNR --> SESS

    TYP -- "Stdin '-' with Dockerfile" --> EMPTY["Empty filesystem context<br/>(COPY . copies 0 files; COPY file fails)"]
    TYP -- "Stdin '-' with tar stream" --> STIN["Tarball stream context<br/>(pre-packaged; no local .dockerignore walk)"]
    TYP -- "Remote Git URL or HTTP tarball" --> REM["Builder-side fetch via git/http provider<br/>(builder host may differ from CLI host)"]

    SESS --> SOLV["Dockerfile Frontend -> LLB -> BuildKit Solver<br/>(also reads excluded Dockerfile / ignore files)"]
    EMPTY --> SOLV
    STIN --> SOLV
    REM --> SOLV
    NAMED["--build-context name=dir|image|target|url"] --> SOLV

    SOLV --> CONS["Stage Execution:<br/>COPY / ADD src from context root '/'<br/>COPY --from=name or RUN --mount=from=name<br/>-> WORKDIR-anchored dest in image"]
```

*Figure 2: Context type classification, ignore-file precedence, BuildKit session/remote source providers, and LLB solver consumption.*

---

## 3. Build Architecture and Context Types

### 3.1 CLI, Buildx, BuildKit, Frontend, LLB, and Solver Interactions

Modern Docker builds (`docker build` backed by Buildx/BuildKit) do **not** always execute as a monolithic "tar entire directory, upload everything, then run lines 1..N sequentially." Instead, multiple cooperating components interact across the build:

1. **Docker CLI & Buildx Plugin:** Parses `-f`, positional context, `--secret`, and `--build-context` flags, opens a bidirectional **BuildKit session**, and announces available local filesystem capabilities (`fsutil`) and authentication/secret providers.
2. **Dockerfile Frontend (`# syntax=docker/dockerfile:1.20`):** Runs inside BuildKit, requests only the `Dockerfile` and applicable ignore rules first, parses instructions, and compiles them into a **Low-Level Build (LLB)** Directed Acyclic Graph (DAG).
3. **BuildKit Solver & Source Providers:** Evaluates the LLB graph concurrently across independent stages and pulls files from pluggable **source providers**:
   - **Local Session Provider (`local`):** Uses the open gRPC/session channel back to the CLI host to stat paths, compute diffs, and stream only requested directory trees or file blocks incrementally (though exact inspection scope depends on instructions such as `COPY . .` vs. `COPY app.txt` and builder cache state).
   - **Remote Providers (`git`, `http`):** Execute **on the builder host**, not on the CLI workstation. When using a remote Buildx builder (`docker-container`, Kubernetes, or SSH/TLS endpoint), the remote builder fetches Git repositories or HTTP tarballs over its own network—and the CLI's local `.dockerignore` does not rewrite remote URLs.
   - **Image / Layout Providers (`docker-image`, `oci-layout`, stage targets):** Pull layers directly from registries or local image stores for `FROM` and `--build-context`.
4. **Contrast with the Deprecated Legacy Builder:** Docker's legacy non-BuildKit builder had no incremental `fsutil` session: it built a single tar stream of the entire `.dockerignore`-filtered directory upfront (`Sending build context to Docker daemon ...`) before evaluating instruction 1. Do not assume modern BuildKit behaves identically to that legacy tar upload.

### 3.2 Five Build Context Input Modes

| Context Mode | CLI Invocation Example | What Moves Over the Wire / Builder | `.dockerignore` Behavior |
| :--- | :--- | :--- | :--- |
| **Local directory** | `docker build -f docker/api.df ./services/api` | Incremental BuildKit session sync of `./services/api` + `-f` Dockerfile | Applies `<df>.dockerignore` (next to `-f`) or root `.dockerignore` |
| **Stdin Dockerfile + local dir** | `docker build -f - ./services/api < api.df` | Stdin Dockerfile + incremental session sync of `./services/api` | Applies context-root `.dockerignore` |
| **Stdin Dockerfile (empty fs)** | `docker build - < api.df` | Stdin Dockerfile only; **empty filesystem context** (`0` files) | None (no local filesystem context) |
| **Stdin tarball stream** | `tar -C ./app -czf - . \| docker build -` | Compressed tar stream piped to builder | Pre-packaged tar stream; observed **not** filtered by `.dockerignore` inside tar (`BuildKit v0.26.2`) |
| **Remote Git or HTTP tarball** | `docker build https://example.invalid/repo.git#sha:sub` | Builder clones Git `#ref:subdir` or fetches HTTP tarball directly | Remote Git tree observed **not** filtered by repo `.dockerignore` on `BuildKit v0.26.2`; use `COPY --exclude` or selective `COPY` |

- **Empty Filesystem Context Nuance (`docker build - < Dockerfile`):** On `Docker 29.1.3` / `BuildKit v0.26.2`, `COPY . /out/` inside an empty stdin context **succeeds while copying zero files**, whereas `COPY missing.txt /out/` fails (`"/missing.txt": not found`). Always test empty contexts against specific required paths rather than assuming `COPY .` errors out.
- **Remote Context Trust & Pinning:** Just like `ADD` ([Chapter 04](04-add-instruction.md)), remote Git contexts using `#main` or mutable tags can change silently between builds; pin a full **40-character commit SHA** (`#<sha>:subdir`). Remote HTTP tarball contexts (`docker build https://.../ctx.tar.gz`) have no built-in CLI `--checksum` flag—prefer fetching and verifying artifacts explicitly inside a stage or vendoring verified inputs.

### 3.3 Named Build Contexts (`--build-context`)

Buildx/BuildKit (`dockerfile:1.4+`) allows attaching additional named contexts alongside the primary positional context (`--build-context name=value`):

```bash
docker buildx build \
  --build-context shared=../shared-libs \
  --build-context pinned_base=docker-image://alpine:3.20@sha256:d9e853e87e55526f6b2917df91a2115c36dd7c696a35be12163d44e6e2a4b6bc \
  -f services/api/Dockerfile \
  ./services/api
```

Inside the `Dockerfile`, a named context can be consumed in **two ways**:
1. **`COPY --from=shared ...`:** Copies files from `shared`'s root `/` into an image layer (supporting `shared`'s own `.dockerignore` when `shared` is a local directory).
2. **`RUN --mount=type=bind,from=shared,source=...,target=/mnt/shared`:** Mounts `shared` read-only during a single `RUN` step (for compilers, linters, or test fixtures) **without adding `shared`'s raw files to any image layer**.
3. **Named Image / Target Overrides (`docker-image://`, `target:`, `oci-layout://`):** Pinning `FROM` aliases or base tools via `--build-context name=docker-image://...` lets CI pipelines swap or pin images centrally without editing the `Dockerfile`. *(Local directory and `docker-image://` named contexts are verified in Lab 4; `oci-layout://` and `target:` overrides follow the same Buildx syntax per [Build context docs](https://docs.docker.com/build/building/context/#named-contexts).)*

---

## 4. Source Resolution, Boundaries, and Ignore Precedence

### 4.1 Source Path Anchoring, `../` Normalization, and Symlinks

1. **Positional Root Anchoring:** Every local `COPY <src>` and `ADD <src>` resolves `<src>` from the positional context root (`/`)—never from your shell CWD and never from the directory holding `-f <Dockerfile>`. Meanwhile, relative `<dest>` resolves from the current stage's `WORKDIR`.
2. **Parent-Directory Normalization (`../`):** BuildKit normalizes `../` paths against the context root `/`. Consequently:
   - `COPY ../outside_only.txt /out/` **fails** (`"/outside_only.txt": not found`) when `outside_only.txt` exists only outside the context root.
   - `COPY ../in_root.txt /out/` **succeeds** in BuildKit if `in_root.txt` resides inside the context root, because `../` clamps to `/` (whereas the legacy builder rejected any `../` leaving the context).
3. **Symlink Boundary Rules (`Docker 29.1.3` / `BuildKit v0.26.2`, `dockerfile:1.20`):** Do **not** assume all symlink operations behave identically—tested behavior depends on *how* the symlink is referenced:
   - **Direct symlink source pointing inside context (`COPY in_ctx_link /out/`):** Dereferenced to a regular file containing the in-context target's bytes.
   - **Direct symlink source pointing outside context (`COPY out_link /out/`):** Fails at cache/checksum resolution (`"/out_link": not found`).
   - **Attempted traversal through a directory symlink (`COPY ext_dir_link/nested.txt /out/`):** Fails (`"/ext_dir_link/nested.txt": not found`).
   - **Symlinks inside a copied directory (`COPY sub/ /out/sub/`):** Preserved inside the container **as symlink objects** (`lrwxrwxrwx`) pointing to their stored target paths—meaning host target file contents outside the context are **not** copied into the image, though broken or unexpected symlink paths inside the container can still affect runtime behavior.

### 4.2 `.dockerignore` vs. `<dockerfile>.dockerignore` Precedence and Frontend Visibility

When excluding files from a local directory context:

- **Dockerfile-Specific Ignore Precedence:** When invoking `docker build -f docker/svc.Dockerfile <context>`, Buildx/BuildKit checks for **`docker/svc.Dockerfile.dockerignore` beside the selected `Dockerfile`** first. When found, that file **overrides** the context-root `.dockerignore` (it does not merge with it). If no `<dockerfile>.dockerignore` sits next to `-f`, Buildx falls back to `.dockerignore` at the context root. *(Placing `svc.Dockerfile.dockerignore` at the context root while `-f` points to `docker/svc.Dockerfile` did **not** override root `.dockerignore` in our Phase 2 test.)*
- **Rule Ordering (Last-Matching Rule Wins):** Rules evaluate top-to-bottom (`logs/` followed by `!logs/keep.log` keeps `keep.log`, whereas `!logs/keep.log` followed by `logs/` excludes it). Detailed pattern grammar, recursive `**` edge cases, and production ignore templates are covered in [Chapter 18: `.dockerignore`](18-dockerignore.md).
- **Frontend Access vs. `COPY` Access:** Even when the `Dockerfile` itself and `.dockerignore` are listed inside `.dockerignore`, the BuildKit frontend **still reads both files** so the build can parse instructions and apply exclusions, whereas `COPY docker/self.Dockerfile /out/` fails (`not found`) because `COPY` honors `.dockerignore`. *(Always exclude `Dockerfile*` and `.dockerignore` from `COPY . .` when you do not want build recipes copied into `/app`.)*

---

## 5. Caching, Performance, Security, and Reproducibility

### 5.1 Transfer Metrics, Selective Reads, and `COPY` Cache Dependencies

Keep four distinct quantities separate when analyzing build performance:

1. **Context Directory Size on Disk:** Total bytes inside the host folder (e.g., `du -sh .`).
2. **BuildKit `transferring context:` Metric:** Bytes/metadata exchanged over the session for that build step (`#N transferring context: 183B done`). Because BuildKit syncs metadata incrementally and caches unchanged files between builds on persistent builders, `transferring context:` is **not** a universal count of total directory size or total image size.
3. **`COPY` / `ADD` Cache Key Dependencies:** Determined strictly by the paths matched by that specific instruction (`COPY . /app/` hashes every non-ignored file in context; `COPY app.txt /app/` hashes only `app.txt` and its permissions). Modifying an **unrelated** non-ignored file invalidates broad `COPY . /app/` (and all downstream `RUN` steps in that stage) while leaving selective `COPY app.txt /app/` **`CACHED`**. Modifying a `.dockerignore`-excluded file leaves **both** `CACHED`.
4. **Final Image Size:** Controlled by layer diffs emitted by `COPY`, `ADD`, and `RUN` ([Chapter 03](03-copy-instruction.md), [Chapter 05](05-run-instruction.md))—never by how big the context folder was.

> [!NOTE]
> Never infer a cache hit solely from elapsed wall-clock time or `transferring context:` byte counts. Inspect exact vertex lines (`#N CACHED` vs. `#N DONE`) in `docker buildx build --progress=plain` and verify output files in the resulting container.

### 5.2 Security & Reproducibility Boundaries

- **Scope Monorepo Contexts Tightly:** Running `docker build -f services/api/Dockerfile .` from the root of a multi-service repository exposes every team's directories, `.env` files, and `.git` history to broad `COPY . .` instructions unless carefully filtered. Prefer scoping the positional context to `./services/api` and pulling shared libraries explicitly via `--build-context shared=./shared`.
- **`.dockerignore` Is Not Secret Management:** `.dockerignore` reduces accidental context bloat and hides local files like `.env` from `COPY`/`ADD`, yet it offers **no** protection if a secret enters via `COPY --from`, remote `ADD`, or `ARG` ([Chapter 09](09-arg-instruction.md)), nor does it guarantee secrets aren't created/left in intermediate layers. Always pass genuine build-time credentials via **`RUN --mount=type=secret`** ([Chapter 05](05-run-instruction.md)) without copying or echoing them into layer filesystems or logs.

---

## 6. Hands-on Engineering Laboratories

All four labs run sequentially under `bash -euo pipefail`, pin cached `alpine:3.20@sha256:d9e853e87e55526f6b2917df91a2115c36dd7c696a35be12163d44e6e2a4b6bc` and `# syntax=docker/dockerfile:1.20@sha256:26147acbda4f14c5add9946e2fd2ed543fc402884fd75146bd342a7f6271dc1d`, verify the `>= 2.5 GiB` disk floor, isolate temporary fixtures in `/tmp` (using synthetic external files only), bind remote fixtures strictly to `127.0.0.1` ephemeral ports, clean up via `EXIT` traps, and print `CH17_LAB*_PASS` on the final line.

### Lab 1 — Dockerfile Location vs. Build Context

**Goal:** Prove CWD, `-f` Dockerfile location, positional context root, and image `WORKDIR` are independent; verify `../` normalization (positive and negative controls); and distinguish direct in-context symlinks, direct out-of-context symlinks, symlinks inside copied directories, and directory-symlink traversal.

```bash
#!/usr/bin/env bash
set -euo pipefail
RUN_ID="lab1-$(date +%s)-$$"
LAB_DIR=$(mktemp -d "/tmp/ch17-run-${RUN_ID}-XXXXXX")
REPO_DIR="$LAB_DIR/repo"
CTX_DIR="$REPO_DIR/services/api"
ELSEWHERE="$LAB_DIR/elsewhere"
EXT_DIR="$LAB_DIR/ext_target"
LOG_DIR="$LAB_DIR/logs"
mkdir -p "$REPO_DIR/docker" "$CTX_DIR/sub" "$ELSEWHERE" "$EXT_DIR/dir" "$LOG_DIR"

BASE_IMG="alpine:3.20@sha256:d9e853e87e55526f6b2917df91a2115c36dd7c696a35be12163d44e6e2a4b6bc"
SYNTAX_LINE="# syntax=docker/dockerfile:1.20@sha256:26147acbda4f14c5add9946e2fd2ed543fc402884fd75146bd342a7f6271dc1d"
IMG_OK="ch17-lab1-${RUN_ID}:ok"
IMG_FAIL="ch17-lab1-${RUN_ID}:fail"

cleanup() {
  local rc=$? cleanup_err=0
  cd /tmp || true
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
  local df_path="$1" ctx_path="$2" log_path="$3" expected_re="$4"
  local rc=0
  if docker build --no-cache --progress=plain -f "$df_path" -t "$IMG_FAIL" "$ctx_path" > "$log_path" 2>&1; then
    rc=0
  else
    rc=$?
  fi
  [ "$rc" -ne 0 ] || { echo "ERROR: expected build failure for $df_path" >&2; return 1; }
  grep -qiE "$expected_re" "$log_path" || { echo "ERROR: pattern '$expected_re' missing in $log_path" >&2; cat "$log_path" >&2; return 1; }
}

# Synthetic fixtures inside and outside context
printf 'API_CODE_%s\n' "$RUN_ID" > "$CTX_DIR/app.txt"
printf 'IN_ROOT_FILE_%s\n' "$RUN_ID" > "$CTX_DIR/in_root.txt"
printf 'DF_NEIGHBOR_SHOULD_NOT_WIN_%s\n' "$RUN_ID" > "$REPO_DIR/docker/app.txt"
printf 'CWD_FILE_SHOULD_NOT_WIN_%s\n' "$RUN_ID" > "$ELSEWHERE/app.txt"
printf 'SYNTH_OUTSIDE_%s\n' "$RUN_ID" > "$EXT_DIR/secret.txt"
printf 'SYNTH_EXT_DIR_NESTED_%s\n' "$RUN_ID" > "$EXT_DIR/dir/nested.txt"

# Symlink variations inside context
ln -s in_root.txt "$CTX_DIR/in_ctx_link"
ln -s "$EXT_DIR/secret.txt" "$CTX_DIR/out_link"
ln -s "$EXT_DIR/secret.txt" "$CTX_DIR/sub/ext_link"
ln -s ../in_root.txt "$CTX_DIR/sub/rel_in_link"
ln -s "$EXT_DIR/dir" "$CTX_DIR/ext_dir_link"

# Dockerfile sits outside CTX_DIR (at repo/docker/api.Dockerfile)
cat > "$REPO_DIR/docker/api.Dockerfile" <<EOF
${SYNTAX_LINE}
FROM ${BASE_IMG}
WORKDIR /srv/api
# Resolves from positional context root (services/api), not CWD or docker/
COPY app.txt relative_dest.txt
# ../ normalizes to context root '/' (positive control)
COPY ../in_root.txt /abs_dest/from_norm.txt
# Direct symlink pointing inside context dereferences
COPY in_ctx_link /abs_dest/in_ctx_link
# Symlinks inside copied directory remain symlink objects (no external host leak)
COPY sub/ /abs_dest/sub/
EOF

# Build from an unrelated CWD to prove CWD != context root != Dockerfile location
(
  cd "$ELSEWHERE"
  docker build --no-cache --progress=plain \
    -f "$REPO_DIR/docker/api.Dockerfile" \
    -t "$IMG_OK" \
    "$CTX_DIR" > "$LOG_DIR/ok.log" 2>&1
)

OUT=$(docker run --rm "$IMG_OK" sh -eu -c '
  echo "REL=$(cat /srv/api/relative_dest.txt)"
  echo "NORM=$(cat /abs_dest/from_norm.txt)"
  test ! -L /abs_dest/in_ctx_link && echo "DIRECT_IN=$(cat /abs_dest/in_ctx_link)"
  test -L /abs_dest/sub/ext_link && echo "DIR_EXT_SYMLINK=yes"
  test -L /abs_dest/sub/rel_in_link && echo "DIR_REL_SYMLINK=yes"
')

printf '%s\n' "$OUT" | grep -qx "REL=API_CODE_${RUN_ID}"
printf '%s\n' "$OUT" | grep -qx "NORM=IN_ROOT_FILE_${RUN_ID}"
printf '%s\n' "$OUT" | grep -qx "DIRECT_IN=IN_ROOT_FILE_${RUN_ID}"
printf '%s\n' "$OUT" | grep -qx "DIR_EXT_SYMLINK=yes"
printf '%s\n' "$OUT" | grep -qx "DIR_REL_SYMLINK=yes"

# Negative control 1: ../outside file absent from context root fails
cat > "$LAB_DIR/neg_outside.Dockerfile" <<EOF
${SYNTAX_LINE}
FROM ${BASE_IMG}
COPY ../secret.txt /out/secret.txt
EOF
expect_build_fail "$LAB_DIR/neg_outside.Dockerfile" "$CTX_DIR" "$LOG_DIR/neg1.log" "not found"

# Negative control 2: direct symlink pointing outside context fails
cat > "$LAB_DIR/neg_outlink.Dockerfile" <<EOF
${SYNTAX_LINE}
FROM ${BASE_IMG}
COPY out_link /out/out_link
EOF
expect_build_fail "$LAB_DIR/neg_outlink.Dockerfile" "$CTX_DIR" "$LOG_DIR/neg2.log" "not found"

# Negative control 3: traversal through external directory symlink fails
cat > "$LAB_DIR/neg_dirtrav.Dockerfile" <<EOF
${SYNTAX_LINE}
FROM ${BASE_IMG}
COPY ext_dir_link/nested.txt /out/nested.txt
EOF
expect_build_fail "$LAB_DIR/neg_dirtrav.Dockerfile" "$CTX_DIR" "$LOG_DIR/neg3.log" "not found"

echo "CH17_LAB1_PASS"
```

**Expected Output:** `CH17_LAB1_PASS`, proving context-root resolution overrides both CWD and `-f` location, `../` normalizes to context `/`, in-context direct symlinks dereference, directory symlinks remain symlinks, and external symlink dereference/traversal fails.

---

### Lab 2 — `.dockerignore` and Context Filtering

**Goal:** Verify `.dockerignore` exclusions, last-matching negation ordering, recursive `**/*.tmp` exclusion, `<dockerfile>.dockerignore` precedence beside `-f` over root `.dockerignore`, synthetic sensitive-file exclusion, and frontend access to excluded `Dockerfile`/`.dockerignore` while `COPY` blocks them.

```bash
#!/usr/bin/env bash
set -euo pipefail
RUN_ID="lab2-$(date +%s)-$$"
LAB_DIR=$(mktemp -d "/tmp/ch17-run-${RUN_ID}-XXXXXX")
CTX_DIR="$LAB_DIR/ctx"
LOG_DIR="$LAB_DIR/logs"
mkdir -p "$CTX_DIR/docker" "$CTX_DIR/logs" "$CTX_DIR/nested/deep" "$LOG_DIR"

BASE_IMG="alpine:3.20@sha256:d9e853e87e55526f6b2917df91a2115c36dd7c696a35be12163d44e6e2a4b6bc"
SYNTAX_LINE="# syntax=docker/dockerfile:1.20@sha256:26147acbda4f14c5add9946e2fd2ed543fc402884fd75146bd342a7f6271dc1d"
IMG_OK="ch17-lab2-${RUN_ID}:ok"
IMG_FAIL="ch17-lab2-${RUN_ID}:fail"

cleanup() {
  local rc=$? cleanup_err=0
  cd /tmp || true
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
  local df_path="$1" log_path="$2" expected_re="$3"
  local rc=0
  if docker build --no-cache --progress=plain -f "$df_path" -t "$IMG_FAIL" "$CTX_DIR" > "$log_path" 2>&1; then
    rc=0
  else
    rc=$?
  fi
  [ "$rc" -ne 0 ] || { echo "ERROR: expected build failure for $df_path" >&2; return 1; }
  grep -qiE "$expected_re" "$log_path" || { echo "ERROR: pattern '$expected_re' missing in $log_path" >&2; cat "$log_path" >&2; return 1; }
}

# Context fixtures
printf 'APP_KEEP_%s\n' "$RUN_ID" > "$CTX_DIR/app.txt"
printf 'SYNTH_ENV_%s\n' "$RUN_ID" > "$CTX_DIR/synthetic.env"
printf 'LOG_KEEP_%s\n' "$RUN_ID" > "$CTX_DIR/logs/keep.log"
printf 'LOG_DROP_%s\n' "$RUN_ID" > "$CTX_DIR/logs/drop.log"
printf 'TMP_DROP_%s\n' "$RUN_ID" > "$CTX_DIR/nested/deep/temp.tmp"
printf 'SVC_ONLY_%s\n' "$RUN_ID" > "$CTX_DIR/svc_data.txt"

# 1. Root .dockerignore: excludes synthetic.env, logs/ except !logs/keep.log, **/*.tmp, and svc_data.txt
cat > "$CTX_DIR/.dockerignore" <<'EOF'
synthetic.env
logs/
!logs/keep.log
**/*.tmp
svc_data.txt
EOF

cat > "$CTX_DIR/Dockerfile.base" <<EOF
${SYNTAX_LINE}
FROM ${BASE_IMG}
COPY . /app/
EOF
docker build --no-cache --progress=plain -f "$CTX_DIR/Dockerfile.base" -t "$IMG_OK" "$CTX_DIR" > "$LOG_DIR/base.log" 2>&1
OUT_BASE=$(docker run --rm "$IMG_OK" sh -eu -c '
  echo "APP=$(cat /app/app.txt)"
  echo "KEEP_LOG=$(cat /app/logs/keep.log)"
  test ! -e /app/logs/drop.log
  test ! -e /app/synthetic.env
  test ! -e /app/nested/deep/temp.tmp
  test ! -e /app/svc_data.txt
')
printf '%s\n' "$OUT_BASE" | grep -qx "APP=APP_KEEP_${RUN_ID}"
printf '%s\n' "$OUT_BASE" | grep -qx "KEEP_LOG=LOG_KEEP_${RUN_ID}"

# 2. Reversed rule ordering (!logs/keep.log BEFORE logs/): last matching rule excludes keep.log
cat > "$CTX_DIR/.dockerignore" <<'EOF'
synthetic.env
!logs/keep.log
logs/
**/*.tmp
EOF
docker build --no-cache --progress=plain -f "$CTX_DIR/Dockerfile.base" -t "$IMG_OK" "$CTX_DIR" > "$LOG_DIR/rev.log" 2>&1
docker run --rm "$IMG_OK" sh -eu -c 'test ! -e /app/logs/keep.log'

# 3. Dockerfile-specific ignore precedence: docker/svc.Dockerfile.dockerignore overrides root .dockerignore
cat > "$CTX_DIR/.dockerignore" <<'EOF'
synthetic.env
svc_data.txt
EOF
cat > "$CTX_DIR/docker/svc.Dockerfile.dockerignore" <<'EOF'
synthetic.env
app.txt
EOF
cat > "$CTX_DIR/docker/svc.Dockerfile" <<EOF
${SYNTAX_LINE}
FROM ${BASE_IMG}
COPY . /svc/
EOF
docker build --no-cache --progress=plain -f "$CTX_DIR/docker/svc.Dockerfile" -t "$IMG_OK" "$CTX_DIR" > "$LOG_DIR/dfign.log" 2>&1
OUT_DFIGN=$(docker run --rm "$IMG_OK" sh -eu -c '
  echo "SVC_DATA=$(cat /svc/svc_data.txt)"
  test ! -e /svc/app.txt
  test ! -e /svc/synthetic.env
')
printf '%s\n' "$OUT_DFIGN" | grep -qx "SVC_DATA=SVC_ONLY_${RUN_ID}"

# Confirm placing an ignore file in context root named after a nested Dockerfile does NOT override root .dockerignore
printf 'app.txt\n' > "$CTX_DIR/other.Dockerfile.dockerignore"
cat > "$CTX_DIR/docker/other.Dockerfile" <<EOF
${SYNTAX_LINE}
FROM ${BASE_IMG}
COPY svc_data.txt /out/svc_data.txt
EOF
expect_build_fail "$CTX_DIR/docker/other.Dockerfile" "$LOG_DIR/other.log" "not found"

# 4. Synthetic sensitive-file explicit COPY failure under .dockerignore
cat > "$CTX_DIR/Dockerfile.sec" <<EOF
${SYNTAX_LINE}
FROM ${BASE_IMG}
COPY synthetic.env /app/synthetic.env
EOF
expect_build_fail "$CTX_DIR/Dockerfile.sec" "$LOG_DIR/sec.log" "not found"

# 5. Frontend vs COPY visibility split: exclude docker/self.Dockerfile and .dockerignore inside .dockerignore
cat > "$CTX_DIR/.dockerignore" <<'EOF'
docker/self.Dockerfile
.dockerignore
EOF
cat > "$CTX_DIR/docker/self.Dockerfile" <<EOF
${SYNTAX_LINE}
FROM ${BASE_IMG}
RUN printf 'FRONTEND_PARSED_%s\n' "${RUN_ID}" > /parsed.txt
EOF
docker build --no-cache --progress=plain -f "$CTX_DIR/docker/self.Dockerfile" -t "$IMG_OK" "$CTX_DIR" > "$LOG_DIR/self.log" 2>&1
[ "$(docker run --rm "$IMG_OK" cat /parsed.txt)" = "FRONTEND_PARSED_${RUN_ID}" ]

cat > "$CTX_DIR/docker/self_copy.Dockerfile" <<EOF
${SYNTAX_LINE}
FROM ${BASE_IMG}
COPY docker/self.Dockerfile /out/self.Dockerfile
EOF
expect_build_fail "$CTX_DIR/docker/self_copy.Dockerfile" "$LOG_DIR/self_copy.log" "not found"

echo "CH17_LAB2_PASS"
```

**Expected Output:** `CH17_LAB2_PASS`, proving last-matching `.dockerignore` precedence, `<dockerfile>.dockerignore` override beside `-f`, and frontend access vs. `COPY` blocking of excluded `Dockerfile`/`.dockerignore` files.

---

### Lab 3 — Context Transfer and Cache Dependencies

**Goal:** Compare broad `COPY . /app/` against selective `COPY app.txt /app/` across unchanged inputs, excluded `.dockerignore` edits, unrelated non-ignored edits, and relevant `app.txt` edits using exact BuildKit `--progress=plain` vertex states and container outputs.

```bash
#!/usr/bin/env bash
set -euo pipefail
RUN_ID="lab3-$(date +%s)-$$"
LAB_DIR=$(mktemp -d "/tmp/ch17-run-${RUN_ID}-XXXXXX")
CTX_DIR="$LAB_DIR/ctx"
LOG_DIR="$LAB_DIR/logs"
mkdir -p "$CTX_DIR" "$LOG_DIR"

BASE_IMG="alpine:3.20@sha256:d9e853e87e55526f6b2917df91a2115c36dd7c696a35be12163d44e6e2a4b6bc"
SYNTAX_LINE="# syntax=docker/dockerfile:1.20@sha256:26147acbda4f14c5add9946e2fd2ed543fc402884fd75146bd342a7f6271dc1d"
IMG_BROAD="ch17-lab3-${RUN_ID}:broad"
IMG_SEL="ch17-lab3-${RUN_ID}:sel"

cleanup() {
  local rc=$? cleanup_err=0
  cd /tmp || true
  for img in "$IMG_BROAD" "$IMG_SEL"; do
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
is_cached = any(ln.strip() == f"{vid} CACHED" for ln in vlines)
is_done = any(ln.startswith(f"{vid} DONE ") for ln in vlines)
actual = "CACHED" if is_cached else ("DONE" if is_done else "UNKNOWN")
if actual != want:
    raise SystemExit(f"Pattern {pat!r} ({vid}) expected {want}, got {actual}\n" + "\n".join(vlines))
PY
}

# Context setup: app.txt (used), unrelated.txt (not ignored, not used by selective), ignored.log (.dockerignore)
printf 'APP_V1_%s\n' "$RUN_ID" > "$CTX_DIR/app.txt"
printf 'UNREL_V1_%s\n' "$RUN_ID" > "$CTX_DIR/unrelated.txt"
printf 'IGNORED_V1_%s\n' "$RUN_ID" > "$CTX_DIR/ignored.log"
cat > "$CTX_DIR/.dockerignore" <<'EOF'
ignored.log
Dockerfile.*
EOF

cat > "$CTX_DIR/Dockerfile.broad" <<EOF
${SYNTAX_LINE}
FROM ${BASE_IMG}
COPY . /app/
RUN cat /app/app.txt > /app/ran.txt
EOF

cat > "$CTX_DIR/Dockerfile.sel" <<EOF
${SYNTAX_LINE}
FROM ${BASE_IMG}
COPY app.txt /app/app.txt
RUN cat /app/app.txt > /app/ran.txt
EOF

# B1: Baseline builds -> DONE, context transfer vertex observed
docker build --progress=plain -f "$CTX_DIR/Dockerfile.broad" -t "$IMG_BROAD" "$CTX_DIR" > "$LOG_DIR/b1_broad.log" 2>&1
docker build --progress=plain -f "$CTX_DIR/Dockerfile.sel" -t "$IMG_SEL" "$CTX_DIR" > "$LOG_DIR/b1_sel.log" 2>&1
assert_vertex_state "$LOG_DIR/b1_broad.log" "COPY . /app/" "DONE"
assert_vertex_state "$LOG_DIR/b1_sel.log" "COPY app.txt /app/app.txt" "DONE"
grep -q "transferring context:" "$LOG_DIR/b1_broad.log"
grep -q "transferring context:" "$LOG_DIR/b1_sel.log"

# B2: Unchanged context -> both CACHED
docker build --progress=plain -f "$CTX_DIR/Dockerfile.broad" -t "$IMG_BROAD" "$CTX_DIR" > "$LOG_DIR/b2_broad.log" 2>&1
docker build --progress=plain -f "$CTX_DIR/Dockerfile.sel" -t "$IMG_SEL" "$CTX_DIR" > "$LOG_DIR/b2_sel.log" 2>&1
assert_vertex_state "$LOG_DIR/b2_broad.log" "COPY . /app/" "CACHED"
assert_vertex_state "$LOG_DIR/b2_sel.log" "COPY app.txt /app/app.txt" "CACHED"

# B3: Modify .dockerignore-excluded file -> both remain CACHED
python3 -c "print('X' * 16384)" >> "$CTX_DIR/ignored.log"
docker build --progress=plain -f "$CTX_DIR/Dockerfile.broad" -t "$IMG_BROAD" "$CTX_DIR" > "$LOG_DIR/b3_broad.log" 2>&1
docker build --progress=plain -f "$CTX_DIR/Dockerfile.sel" -t "$IMG_SEL" "$CTX_DIR" > "$LOG_DIR/b3_sel.log" 2>&1
assert_vertex_state "$LOG_DIR/b3_broad.log" "COPY . /app/" "CACHED"
assert_vertex_state "$LOG_DIR/b3_sel.log" "COPY app.txt /app/app.txt" "CACHED"
docker run --rm "$IMG_BROAD" sh -eu -c 'test ! -e /app/ignored.log'

# B4: Modify unrelated.txt -> broad COPY . busts (DONE), selective COPY app.txt stays CACHED
printf 'UNREL_V2_%s\n' "$RUN_ID" > "$CTX_DIR/unrelated.txt"
docker build --progress=plain -f "$CTX_DIR/Dockerfile.broad" -t "$IMG_BROAD" "$CTX_DIR" > "$LOG_DIR/b4_broad.log" 2>&1
docker build --progress=plain -f "$CTX_DIR/Dockerfile.sel" -t "$IMG_SEL" "$CTX_DIR" > "$LOG_DIR/b4_sel.log" 2>&1
assert_vertex_state "$LOG_DIR/b4_broad.log" "COPY . /app/" "DONE"
assert_vertex_state "$LOG_DIR/b4_broad.log" "RUN cat /app/app.txt > /app/ran.txt" "DONE"
assert_vertex_state "$LOG_DIR/b4_sel.log" "COPY app.txt /app/app.txt" "CACHED"
assert_vertex_state "$LOG_DIR/b4_sel.log" "RUN cat /app/app.txt > /app/ran.txt" "CACHED"
[ "$(docker run --rm "$IMG_BROAD" cat /app/unrelated.txt)" = "UNREL_V2_${RUN_ID}" ]

# B5: Modify relevant app.txt -> selective COPY & downstream RUN execute DONE
printf 'APP_V2_%s\n' "$RUN_ID" > "$CTX_DIR/app.txt"
docker build --progress=plain -f "$CTX_DIR/Dockerfile.sel" -t "$IMG_SEL" "$CTX_DIR" > "$LOG_DIR/b5_sel.log" 2>&1
assert_vertex_state "$LOG_DIR/b5_sel.log" "COPY app.txt /app/app.txt" "DONE"
assert_vertex_state "$LOG_DIR/b5_sel.log" "RUN cat /app/app.txt > /app/ran.txt" "DONE"
[ "$(docker run --rm "$IMG_SEL" cat /app/ran.txt)" = "APP_V2_${RUN_ID}" ]

echo "CH17_LAB3_PASS"
```

**Expected Output:** `CH17_LAB3_PASS`, confirming `.dockerignore`-excluded edits preserve cache for both, unrelated non-ignored edits bust broad `COPY .` while selective `COPY app.txt` stays `CACHED`, and `app.txt` edits re-execute selective `COPY` and downstream `RUN`.

---

### Lab 4 — Alternative and Named Build Contexts

**Goal:** Compare stdin `Dockerfile` with a local context (`-f - <dir>`), stdin `Dockerfile` with an empty filesystem context (`- < Dockerfile` using a specific missing-file negative control), stdin tarball streams, named directory and `docker-image://` contexts consumed via `COPY --from` and `RUN --mount=type=bind`, and controlled `127.0.0.1` loopback HTTP tarball and smart-HTTP Git build contexts.

```bash
#!/usr/bin/env bash
set -euo pipefail
RUN_ID="lab4-$(date +%s)-$$"
LAB_DIR=$(mktemp -d "/tmp/ch17-run-${RUN_ID}-XXXXXX")
LOCAL_CTX="$LAB_DIR/local_ctx"
TAR_CTX="$LAB_DIR/tar_ctx"
SHARED_DIR="$LAB_DIR/shared"
HTTP_DIR="$LAB_DIR/http"
GIT_ROOT="$LAB_DIR/repos"
LOG_DIR="$LAB_DIR/logs"
mkdir -p "$LOCAL_CTX" "$TAR_CTX" "$SHARED_DIR" "$HTTP_DIR" "$GIT_ROOT" "$LAB_DIR/git_work/sub" "$LOG_DIR"

BASE_IMG="alpine:3.20@sha256:d9e853e87e55526f6b2917df91a2115c36dd7c696a35be12163d44e6e2a4b6bc"
SYNTAX_LINE="# syntax=docker/dockerfile:1.20@sha256:26147acbda4f14c5add9946e2fd2ed543fc402884fd75146bd342a7f6271dc1d"
IMG_STDIN_LOCAL="ch17-lab4-${RUN_ID}:stdin_local"
IMG_EMPTY="ch17-lab4-${RUN_ID}:empty"
IMG_TAR="ch17-lab4-${RUN_ID}:tar"
IMG_NAMED="ch17-lab4-${RUN_ID}:named"
IMG_HTTP_TAR="ch17-lab4-${RUN_ID}:httptar"
IMG_GIT="ch17-lab4-${RUN_ID}:git"
IMG_FAIL="ch17-lab4-${RUN_ID}:fail"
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
  for img in "$IMG_STDIN_LOCAL" "$IMG_EMPTY" "$IMG_TAR" "$IMG_NAMED" "$IMG_HTTP_TAR" "$IMG_GIT" "$IMG_FAIL"; do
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

# 1. Stdin Dockerfile WITH local filesystem context (-f - <LOCAL_CTX>)
printf 'LOCAL_VIA_STDIN_DF_%s\n' "$RUN_ID" > "$LOCAL_CTX/local.txt"
cat > "$LAB_DIR/stdin_local.df" <<EOF
${SYNTAX_LINE}
FROM ${BASE_IMG}
COPY local.txt /out/local.txt
EOF
docker build --no-cache --progress=plain -f - -t "$IMG_STDIN_LOCAL" "$LOCAL_CTX" < "$LAB_DIR/stdin_local.df" > "$LOG_DIR/stdin_local.log" 2>&1
[ "$(docker run --rm "$IMG_STDIN_LOCAL" cat /out/local.txt)" = "LOCAL_VIA_STDIN_DF_${RUN_ID}" ]

# 2. Stdin Dockerfile WITH empty filesystem context (docker build - < Dockerfile)
cat > "$LAB_DIR/empty_dot.df" <<EOF
${SYNTAX_LINE}
FROM ${BASE_IMG}
COPY . /empty_out/
EOF
docker build --no-cache --progress=plain -t "$IMG_EMPTY" - < "$LAB_DIR/empty_dot.df" > "$LOG_DIR/empty_dot.log" 2>&1
[ "$(docker run --rm "$IMG_EMPTY" sh -c 'ls -A /empty_out | wc -l')" = "0" ]

# Negative control on empty context: specific nonexistent COPY source fails
cat > "$LAB_DIR/empty_miss.df" <<EOF
${SYNTAX_LINE}
FROM ${BASE_IMG}
COPY nonexistent_source.txt /out/miss.txt
EOF
MISS_RC=0
if docker build --no-cache --progress=plain -t "$IMG_FAIL" - < "$LAB_DIR/empty_miss.df" > "$LOG_DIR/empty_miss.log" 2>&1; then
  MISS_RC=0
else
  MISS_RC=$?
fi
[ "$MISS_RC" -ne 0 ]
grep -qi "not found" "$LOG_DIR/empty_miss.log"

# 3. Stdin tarball stream context (tar -czf - ... | docker build -)
printf 'STDIN_TAR_VAL_%s\n' "$RUN_ID" > "$TAR_CTX/tar_item.txt"
cat > "$TAR_CTX/Dockerfile" <<EOF
${SYNTAX_LINE}
FROM ${BASE_IMG}
COPY tar_item.txt /out/tar_item.txt
EOF
tar -C "$TAR_CTX" -czf - . | docker build --no-cache --progress=plain -t "$IMG_TAR" - > "$LOG_DIR/stdin_tar.log" 2>&1
[ "$(docker run --rm "$IMG_TAR" cat /out/tar_item.txt)" = "STDIN_TAR_VAL_${RUN_ID}" ]

# 4. Named contexts (--build-context shared=<dir>, pin_alpine=docker-image://...) via COPY --from and RUN --mount
printf 'SHARED_VAL_%s\n' "$RUN_ID" > "$SHARED_DIR/shared.txt"
printf 'SHARED_IGN_%s\n' "$RUN_ID" > "$SHARED_DIR/shared_ignored.txt"
printf 'shared_ignored.txt\n' > "$SHARED_DIR/.dockerignore"

cat > "$LOCAL_CTX/Dockerfile.named" <<EOF
${SYNTAX_LINE}
FROM ${BASE_IMG}
COPY --from=shared shared.txt /out/copied.txt
RUN --mount=type=bind,from=shared,source=shared.txt,target=/mnt/shared.txt \
    cp /mnt/shared.txt /out/mounted.txt
COPY --from=pin_alpine /etc/alpine-release /out/alpine_rel.txt
EOF
docker build --no-cache --progress=plain \
  --build-context "shared=$SHARED_DIR" \
  --build-context "pin_alpine=docker-image://${BASE_IMG}" \
  -f "$LOCAL_CTX/Dockerfile.named" -t "$IMG_NAMED" "$LOCAL_CTX" > "$LOG_DIR/named.log" 2>&1

OUT_NAMED=$(docker run --rm "$IMG_NAMED" sh -eu -c '
  echo "COPIED=$(cat /out/copied.txt)"
  echo "MOUNTED=$(cat /out/mounted.txt)"
  echo "ALPINE=$(cat /out/alpine_rel.txt)"
')
printf '%s\n' "$OUT_NAMED" | grep -qx "COPIED=SHARED_VAL_${RUN_ID}"
printf '%s\n' "$OUT_NAMED" | grep -qx "MOUNTED=SHARED_VAL_${RUN_ID}"
printf '%s\n' "$OUT_NAMED" | grep -qxE "ALPINE=3\.20\.[0-9]+"

# Negative control: named directory context respects its own .dockerignore
cat > "$LOCAL_CTX/Dockerfile.named_ign" <<EOF
${SYNTAX_LINE}
FROM ${BASE_IMG}
COPY --from=shared shared_ignored.txt /out/ign.txt
EOF
NIGN_RC=0
if docker build --no-cache --progress=plain --build-context "shared=$SHARED_DIR" -f "$LOCAL_CTX/Dockerfile.named_ign" -t "$IMG_FAIL" "$LOCAL_CTX" > "$LOG_DIR/named_ign.log" 2>&1; then
  NIGN_RC=0
else
  NIGN_RC=$?
fi
[ "$NIGN_RC" -ne 0 ]
grep -qi "not found" "$LOG_DIR/named_ign.log"

# 5. Controlled 127.0.0.1 loopback HTTP tarball build context
tar -C "$TAR_CTX" -czf "$HTTP_DIR/remote_ctx.tar.gz" .
python3 - "$HTTP_DIR" "$LAB_DIR/hport" <<'PY' &
import http.server, sys
root, port_file = sys.argv[1:3]
class Quiet(http.server.SimpleHTTPRequestHandler):
    def __init__(self, *args, **kwargs): super().__init__(*args, directory=root, **kwargs)
    def log_message(self, fmt, *args): pass
srv = http.server.ThreadingHTTPServer(("127.0.0.1", 0), Quiet)
open(port_file, "w").write(str(srv.server_address[1]))
srv.serve_forever()
PY
HPID=$!
for _ in $(seq 1 50); do [ -s "$LAB_DIR/hport" ] && break; sleep 0.1; done
[ -s "$LAB_DIR/hport" ]
HPORT=$(cat "$LAB_DIR/hport")

docker build --no-cache --progress=plain -t "$IMG_HTTP_TAR" "http://127.0.0.1:${HPORT}/remote_ctx.tar.gz" > "$LOG_DIR/http_tar.log" 2>&1
[ "$(docker run --rm "$IMG_HTTP_TAR" cat /out/tar_item.txt)" = "STDIN_TAR_VAL_${RUN_ID}" ]

# 6. Controlled 127.0.0.1 loopback smart-HTTP Git build context (#main:sub)
# Demonstrates remote Git .dockerignore non-application observed on BuildKit v0.26.2 vs selective COPY
HTTP_BACKEND="$(git --exec-path)/git-http-backend"
[ -x "$HTTP_BACKEND" ]
(
  cd "$LAB_DIR/git_work"
  git init -q -b main
  git config user.email "lab@example.com"
  git config user.name "Lab"
  printf 'GIT_KEEP_%s\n' "$RUN_ID" > sub/git_keep.txt
  printf 'GIT_IGN_%s\n' "$RUN_ID" > sub/git_ignored.txt
  printf 'git_ignored.txt\n' > sub/.dockerignore
  cat > sub/Dockerfile <<EOF
${SYNTAX_LINE}
FROM ${BASE_IMG}
COPY . /git_raw/
COPY --exclude=git_ignored.txt git_keep.txt /git_app/
EOF
  git add . && git commit -q -m "init"
  git clone -q --bare "$LAB_DIR/git_work" "$GIT_ROOT/repo.git"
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
        if clen: env["CONTENT_LENGTH"] = clen
        p = subprocess.run([backend], input=body, env=env, capture_output=True)
        head, _, payload = p.stdout.partition(b"\r\n\r\n")
        if not payload and b"\n\n" in p.stdout: head, _, payload = p.stdout.partition(b"\n\n")
        status, headers = 200, []
        for line in head.decode("latin1").splitlines():
            if line.lower().startswith("status:"): status = int(line.split(":", 1)[1].strip().split()[0])
            elif ":" in line: k, v = line.split(":", 1); headers.append((k.strip(), v.strip()))
        self.send_response(status)
        for k, v in headers: self.send_header(k, v)
        self.end_headers()
        self.wfile.write(payload)
    def do_GET(self): self.handle_cgi()
    def do_POST(self): self.handle_cgi()
srv = http.server.ThreadingHTTPServer(("127.0.0.1", 0), GitHandler)
open(port_file, "w").write(str(srv.server_address[1]))
srv.serve_forever()
PY
GPID=$!
for _ in $(seq 1 50); do [ -s "$LAB_DIR/gport" ] && break; sleep 0.1; done
[ -s "$LAB_DIR/gport" ]
GPORT=$(cat "$LAB_DIR/gport")

docker build --no-cache --progress=plain -t "$IMG_GIT" "http://127.0.0.1:${GPORT}/repo.git#main:sub" > "$LOG_DIR/git.log" 2>&1
OUT_GIT=$(docker run --rm "$IMG_GIT" sh -eu -c '
  test -e /git_raw/git_ignored.txt && echo "GIT_DOCKERIGNORE_APPLIED=no"
  echo "GIT_KEEP=$(cat /git_app/git_keep.txt)"
  test ! -e /git_app/git_ignored.txt
')
printf '%s\n' "$OUT_GIT" | grep -qx "GIT_DOCKERIGNORE_APPLIED=no"
printf '%s\n' "$OUT_GIT" | grep -qx "GIT_KEEP=GIT_KEEP_${RUN_ID}"

echo "CH17_LAB4_PASS"
```

**Expected Output:** `CH17_LAB4_PASS`, verifying stdin Dockerfile with/without local context, stdin tarball stream, `--build-context` directory & `docker-image://` consumption via `COPY --from` and `RUN --mount`, and loopback HTTP/Git build contexts.

---

## 7. Troubleshooting and Diagnostic Workflow

### 7.1 Build Context & Filtering Diagnostic Flow

```mermaid
flowchart TD
    ERR["Build Context Error, Missing File,<br/>or Unexpected Cache / Transfer Issue"] --> SYM{"Which symptom occurred?"}

    SYM -- "COPY / ADD source<br/>not found" --> LOC{"Where is the file on host?"}
    LOC -- "Outside positional context PATH" --> WIDE["Widen context PATH or use<br/>--build-context name=dir<br/>(-f alone never moves context root)"]
    LOC -- "Inside context PATH" --> IGNC["Check dockerfile.dockerignore<br/>next to -f (overrides root .dockerignore)<br/>and rule order (last match wins)"]
    LOC -- "Direct out-of-ctx symlink" --> SYML["Replace external symlink with real<br/>in-context file or named context"]

    SYM -- "COPY . missed expected<br/>exclusions" --> SRC{"Local directory vs.<br/>Git / tarball context?"}
    SRC -- "Local dir" --> ORD["Check if negation '!' precedes<br/>exclusion or wrong ignore file applied"]
    SRC -- "Git or pre-built tar" --> EXCL["Builder Git/tar streams may bypass<br/>.dockerignore; filter before tarring<br/>or use COPY --exclude=..."]

    SYM -- "Unrelated edit busted<br/>COPY cache" --> SEL["Replace broad COPY . . with<br/>targeted COPY manifest / COPY src/<br/>and check --progress=plain vertices"]
    SYM -- "Unexpectedly slow context<br/>or remote fetch failure" --> REM["Inspect .dockerignore exclusions;<br/>remember remote tar/Git URLs are fetched<br/>from the builder host network"]
```

*Figure 3: Diagnostic decision flow for build context boundaries, ignore-file precedence, symlink errors, and cache invalidation.*

### 7.2 Quick Diagnostic Reference

| Symptom | Root Cause | Diagnostic Check | Resolution |
| :--- | :--- | :--- | :--- |
| **`COPY file.txt` fails despite existing next to `-f`** | Context root is positional `PATH`, not `-f` Dockerfile's directory | Compare `-f` path vs. final `PATH` argument in `docker build` | Pass `COPY` path relative to context root or adjust positional `PATH` |
| **Root `.dockerignore` rule seemingly ignored** | `<dockerfile>.dockerignore` beside `-f` overrode root `.dockerignore` | Check `ls -la "$(dirname <dockerfile>)/*.dockerignore"` | Consolidate or update the `<dockerfile>.dockerignore` file next to `-f` |
| **`COPY .` succeeds silently on `docker build - < df`** | Empty stdin context holds `0` files; `COPY .` is a no-op | Inspect `ls -A /dest` or switch to explicit `COPY <file>` | Pass local context via `docker build -f - . < df` or pipe a tar stream |
| **`COPY out_link` or `COPY dir_link/file` fails** | Direct out-of-context symlink or traversal through external dir link | Run `readlink -f <src>` on host relative to context root | Replace symlink with real file inside context or use `--build-context` |
| **`git_ignored.txt` appeared from remote Git context** | Git/pre-built tar contexts did not apply `.dockerignore` on `BuildKit v0.26.2` | Inspect image contents (`docker run --rm <img> ls -la`) | Use selective `COPY` or `COPY --exclude=...` (`1.19+`) |
| **Editing unrelated file busts `COPY` + `RUN`** | Broad `COPY . .` includes unrelated non-ignored files in hash | Run `docker buildx build --progress=plain` and inspect vertex IDs | Split stable manifests and selective `COPY` ahead of `RUN` |

---

## 8. Architectural Knowledge Checks

### Check 1: Dockerfile Path (`-f`), CWD, and Context Root
**Scenario:** An engineer sits inside `repo/docker/` where `api.Dockerfile` and a local `config.yaml` exist, and runs:
```bash
docker build -f api.Dockerfile -t svc:dev ../services/api
```
Inside `api.Dockerfile`, `COPY config.yaml /app/` fails with `"/config.yaml": not found`, even though `config.yaml` is right inside CWD (`repo/docker/`).

**Question:** Why did `COPY config.yaml /app/` fail, and which three paths were conflated?

<details>
<summary>Expected Reasoning, Correct Answer, and Common Misconception</summary>

- **Expected Reasoning:** Separate shell CWD, `-f` Dockerfile path, and positional context root (`../services/api`).
- **Correct Answer:** Shell CWD (`repo/docker/`) resolved the CLI arguments `-f api.Dockerfile` and `../services/api`, making `repo/services/api` the **build context root**. `COPY config.yaml /app/` resolves from the build context root (`repo/services/api/config.yaml`), not from CWD or the Dockerfile's directory (`repo/docker/config.yaml`). Fix by placing `config.yaml` in `repo/services/api/`, widening the context root if needed (with `.dockerignore`), or passing `--build-context cfg=.`.
- **Common Misconception:** Assuming `COPY` resolves files relative to the `Dockerfile` location (`-f`) or the terminal's current directory.

</details>

### Check 2: `<dockerfile>.dockerignore` Precedence and Frontend Visibility
**Scenario:** A repository has `.dockerignore` at the root excluding `*.env` and `docs/`. A build runs `docker build -f docker/worker.Dockerfile .`, and `docker/worker.Dockerfile.dockerignore` exists containing only `*.env`. During the build, `COPY docs/ /app/docs/` succeeds (including `docs/`), and separately when `.dockerignore` excludes `docker/worker.Dockerfile`, the build still parses `docker/worker.Dockerfile` cleanly.

**Question:** Why were `docs/` copied despite root `.dockerignore`, and why could the builder still read an excluded `Dockerfile`?

<details>
<summary>Expected Reasoning, Correct Answer, and Common Misconception</summary>

- **Expected Reasoning:** Understand `<dockerfile>.dockerignore` override semantics and separate frontend input access from `COPY` context filtering.
- **Correct Answer:** First, when `<dockerfile>.dockerignore` exists next to `-f` (`docker/worker.Dockerfile.dockerignore`), Buildx/BuildKit uses it **instead of** (not merged with) root `.dockerignore`, so `docs/` was no longer excluded. Second, the Dockerfile frontend reads the `-f` Dockerfile and ignore file independently of `COPY`/`ADD` context filtering—excluding a `Dockerfile` inside `.dockerignore` blocks `COPY` from copying the `Dockerfile` into the image, not the frontend from executing it.
- **Common Misconception:** Assuming `<dockerfile>.dockerignore` merges additively with root `.dockerignore`, or assuming excluding a `Dockerfile` in `.dockerignore` breaks `docker build -f`.

</details>

### Check 3: Broad vs. Selective `COPY` Cache Keys and Transfer Metrics
**Scenario:** A team runs `docker buildx build --progress=plain` twice after editing `README.md` (not in `.dockerignore`). Pipeline A uses `COPY . /app/` before `RUN pip install -r requirements.txt`; Pipeline B uses `COPY requirements.txt /app/` -> `RUN pip install` -> `COPY src/ /app/src/`. Both builds display a `transferring context:` line, yet Pipeline A rebuilds `pip install` while Pipeline B keeps `pip install` `CACHED`.

**Question:** Why did seeing `transferring context:` in both logs not prevent Pipeline B from caching `pip install`, and what happens if `README.md` is added to `.dockerignore`?

<details>
<summary>Expected Reasoning, Correct Answer, and Common Misconception</summary>

- **Expected Reasoning:** Distinguish BuildKit session context synchronization (`transferring context:`) from per-vertex LLB input hashing (`COPY` cache keys).
- **Correct Answer:** In BuildKit, `transferring context:` reflects incremental session synchronization/metadata exchange, **not** layer invalidation by itself. Pipeline A's `COPY . /app/` depends on every non-ignored file in context, so editing `README.md` invalidated `COPY . /app/` and cascaded downstream into `RUN pip install`. Pipeline B's `COPY requirements.txt` and `RUN pip install` vertices depend only on `requirements.txt` (and `COPY src/` depends only on `src/`), so both stayed `CACHED`. Adding `README.md` to `.dockerignore` excludes it from Pipeline A's `COPY . /app/` as well, keeping Pipeline A `CACHED` when `README.md` changes.
- **Common Misconception:** Treating `transferring context:` as proof that the entire directory was uploaded or that every `COPY` step lost cache.

</details>

### Check 4: Empty Stdin Contexts, Named Contexts, and Secret Boundaries
**Scenario:** An engineer writes a CI step piping a generated `Dockerfile` via stdin (`docker build - < generated.df`) containing `COPY . /empty/` and claims: (a) `COPY . /empty/` failed to detect missing context files, and (b) adding `.env` to `.dockerignore` is sufficient secret protection when switching to a local directory context.

**Question:** Evaluate both claims and describe how `--build-context` + `RUN --mount=type=secret` solve multi-directory inputs and credentials safely.

<details>
<summary>Expected Reasoning, Correct Answer, and Common Misconception</summary>

- **Expected Reasoning:** Distinguish empty stdin context semantics from missing-file failures, and distinguish context filtering (`.dockerignore`) from ephemeral secret mounting (`RUN --mount=type=secret`).
- **Correct Answer:** Both claims are wrong: (a) on `Docker 29.1.3` / `BuildKit v0.26.2`, `docker build - < generated.df` supplies an empty filesystem context where `COPY . /empty/` succeeds with `0` files rather than failing (verify specific expected files, or pass `-f - .` / a tar stream when local files are needed); (b) `.dockerignore` only filters local context reads—it does not protect credentials created during stages, passed via `ARG`, or pulled via remote sources. Supply extra host directories safely via `--build-context shared=../shared` (`COPY --from=shared` or `RUN --mount=type=bind,from=shared,...`) and pass build credentials exclusively through `RUN --mount=type=secret`.
- **Common Misconception:** Assuming `COPY .` fails on empty stdin contexts, or treating `.dockerignore` as complete secret management.

</details>

---

## 9. Engineering Takeaways and Transition to `.dockerignore`

### Production Build Context Checklist

1. **Separate `-f` from Context `PATH`:** Always choose the narrowest positional directory that covers required inputs, and use `-f` when `Dockerfile` lives elsewhere.
2. **Use `<dockerfile>.dockerignore` and `--build-context` Intentionally:** Place per-target ignore files beside custom `-f` Dockerfiles in multi-image repos, and use `--build-context` (`COPY --from` or `RUN --mount=type=bind`) instead of widening context roots to the whole monorepo.
3. **Isolate Cache Dependencies:** Prefer selective `COPY` (dependency manifests before source code) and pair `COPY . .` with `.dockerignore` (remembering remote Git and pre-built tarball contexts do not automatically apply `.dockerignore` on `BuildKit v0.26.2`).
4. **Verify Boundaries Without Leaking Secrets:** Never use `.dockerignore` as a substitute for `RUN --mount=type=secret`, and pin remote Git contexts to 40-character commit SHAs.

### Authoritative References & Cross-References

- **Official Documentation:**
  - [Docker Build Context](https://docs.docker.com/build/building/context/) (local, stdin, Git, tarball, and named `--build-context` specs)
  - [Dockerfile Reference (`.dockerignore`, `COPY`, `ADD`)](https://docs.docker.com/reference/dockerfile/)
  - [BuildKit Architecture & Cache Invalidation](https://docs.docker.com/build/buildkit/) & [Build Cache Invalidation](https://docs.docker.com/build/cache/invalidation/)
  - [Build Secrets](https://docs.docker.com/build/building/secrets/)
- **Next Topic:** Proceed to [Chapter 18: `.dockerignore`](18-dockerignore.md) for an exhaustive deep dive into ignore-pattern syntax, globbing, directory-exclusion edge cases, negation pitfalls, and production ignore templates.
- **Related Deep-Dive Chapters:**
  - [Chapter 03 (`COPY`)](03-copy-instruction.md), [Chapter 04 (`ADD`)](04-add-instruction.md), [Chapter 05 (`RUN`)](05-run-instruction.md), [Chapter 09 (`ARG`)](09-arg-instruction.md) & [Chapter 16 (`COPY vs. ADD`)](16-copy-vs-add.md)
  - [Chapter 20 (`BuildKit`)](20-buildkit.md), [Chapter 21 (`Layer Caching Internals`)](21-layer-caching-internals.md), [Chapter 23 (`Container Security`)](23-container-security.md) & [Chapter 34 (`Multi-Stage Patterns`)](34-multi-stage-patterns.md)
