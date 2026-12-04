# COPY Explained: Moving Build Artifacts Into Image Layers

---

## 1. Chapter Overview & Mental Model

### 1.1 Bridging External Inputs and Immutable Image Layers

Once `FROM` establishes a base root filesystem (`rootfs`) and `WORKDIR` anchors the execution directory, an image still lacks your application code, configuration files, and compiled build outputs. The `COPY` instruction transfers files and directories from an external source (the build context, an earlier build stage, an OCI image, or a BuildKit named context) into a new immutable filesystem diff layer inside the target image:

```dockerfile
FROM python:3.12-slim
WORKDIR /app
COPY requirements.txt .
```

Unlike shell utilities such as `cp`, `COPY` is a **declarative builder instruction** evaluated by the container image builder:
- **No Shell Execution:** Ordinary `COPY` never invokes `/bin/sh`. Glob patterns are evaluated directly by the builder using Go's `filepath.Match` semantics.
- **Boundary Isolation:** `COPY` cannot read arbitrary files from the host filesystem; source paths are strictly scoped to the build context root or the specified `--from` root filesystem.
- **Content-Addressable Caching:** Each `COPY` instruction evaluates file content and structural metadata checksums to reuse or invalidate cached layers deterministically.

### 1.2 Syntax Forms and Variable Expansion

The `COPY` instruction supports two syntactic forms:

```dockerfile
# 1. Whitespace-delimited (standard) form
COPY [--chown=<user>:<group>] [--chmod=<perms>] [--from=<src>] [--link] [--exclude=<pattern>] [--parents] <src>... <dest>

# 2. JSON-array (exec) form — required when paths contain whitespace
COPY ["<src>", ..., "<dest>"]
```

- **Paths Containing Spaces:** Because the standard form splits arguments on whitespace, any source or destination path containing spaces **must** use the JSON-array form (with backslashes escaped on Windows paths).
- **Variable Substitution:** `COPY` expands `ENV` and `ARG` variables declared earlier in the stage (e.g., `COPY --from=builder /out/${APP_NAME} /app/`).
- **Multiple Sources:** Per the Dockerfile specification, when listing multiple `<src>` paths or using wildcards that match more than one entry, `<dest>` **must** be a directory and end with an explicit trailing slash `/` (always terminate multi-source destinations with `/` for portability).

### 1.3 Distinguishing `COPY` from `FROM`, `WORKDIR`, and `ADD`

| Instruction | Architectural Responsibility | Input Source | Modifies Image Layers? |
| :--- | :--- | :--- | :--- |
| **`FROM`** | Initializes stage rootfs and inherited OCI config | Registry / local image / prior stage | No (sets base snapshot) |
| **`WORKDIR`** | Sets `Config.WorkingDir` and anchors relative `<dest>` | Container rootfs path | Only if directory is created |
| **`COPY`** | Transfers files/directories transparently into image | Build context, `--from` stage/image, named context | **Yes** (emits a filesystem diff layer) |
| **`ADD`** | Transfers files plus tar extraction and remote URL fetch | Build context, `--from`, or HTTP/Git URL | **Yes** (emits a filesystem diff layer) |

For straightforward file, directory, and multi-stage artifact transfers, **`COPY` is the default engineering choice** because its behavior is explicit and predictable without implicit archive extraction or remote network side effects. *(Archive extraction and remote source semantics are covered in [Chapter 04: The ADD Instruction](04-add-instruction.md) and [Chapter 16: COPY vs ADD](16-copy-vs-add.md).)*

### 1.4 What You Will Learn & Prerequisites

This chapter covers:
- **Visual Data Flow:** How build contexts, `.dockerignore`, `--from` stages, and named contexts feed into `COPY` layers.
- **Path & Trailing-Slash Semantics:** Exact rules for directory flattening, file renaming, existing destinations, and globs.
- **Context Boundaries & `.dockerignore`:** Context-root scoping, parent-navigation differences between builders, and `.dockerignore` rule ordering.
- **Ownership, Permissions & Caching:** `--chown`, `--chmod`, `mtime`-independent cache invalidation, and layer storage trade-offs.
- **Multi-Stage & Modern BuildKit Flags:** `COPY --from`, `# syntax=docker/dockerfile:1` directives, `--link`, `--exclude`, and `--parents`.
- **Security & Troubleshooting:** Preventing immutable layer secret leaks and diagnosing build or runtime missing-file errors.

**Prerequisites:** Familiarity with base images from [Chapter 01: The FROM Instruction](01-from-instruction.md), working directories from [Chapter 02: The WORKDIR Instruction](02-workdir-instruction.md), and an active Docker daemon.
**Estimated Reading Time:** 15–18 minutes (plus 15–20 minutes for hands-on laboratories).

---

## 2. The Visual Mental Model

### 2.1 Three Input Planes, One Layer Pipeline

A common misconception is treating `COPY` as a simple host-to-container file copy. In reality, `COPY` accepts inputs from **three distinct planes**, each with different filtering and path-anchoring rules:

![Docker COPY Data Flow and Layer Architecture](assets/copy/copy-data-flow-and-layers.svg)

*Figure 1: Architectural data flow of the `COPY` instruction across input source planes, metadata and cache evaluation, and `WORKDIR`-anchored target placement.*

| Input Plane | Syntax | `.dockerignore` Applied? | Source Path Anchor | Primary Use Case |
| :--- | :--- | :--- | :--- | :--- |
| **Default Build Context** | `COPY <src> <dest>` | **Yes** (client-side/context root) | Build context root (`/`) | Copying local application source and manifests |
| **Build Stage / OCI Image** | `COPY --from=<stage\|image> <src> <dest>` | **No** (bypasses `.dockerignore`) | Source stage/image root (`/`) | Multi-stage artifact transfer and grabbing binaries from external images |
| **Named Context (BuildKit)** | `docker buildx build --build-context name=<src>` + `COPY --from=name` | Depends on context type (own `.dockerignore` if local dir) | Named context root (`/`) | Pulling shared monorepo libs, pinned images, or external directories without widening root context |

> [!IMPORTANT]
> **The Input/Output Anchor Asymmetry:**
> `WORKDIR` in the current stage **only** anchors relative `<dest>` paths. It **never** affects `<src>`. Regardless of whether `WORKDIR /app` is active in the current stage or `WORKDIR /build` was active in a previous `--from=builder` stage, `<src>` always resolves from the root (`/`) of its respective source plane.

---

## 3. Path Resolution, Directory Semantics, and Build Context

### 3.1 Source vs. Destination Trailing-Slash Rules

The single most frequent source of unexpected directory layouts in Dockerfiles is misunderstanding trailing slashes on `<src>` versus `<dest>`.

**Rule 1 — Trailing slashes on ordinary `<src>` directories are disregarded:**
When `<src>` is a directory, Docker copies the **contents** of that directory—not the directory folder itself—regardless of whether `<src>` ends with `/`:

```dockerfile
WORKDIR /app

# Copies CONTENTS of local ./src into /app/ (e.g., /app/main.py)
# Neither form creates /app/src/!
COPY src /app/
COPY src/ /app/

# To preserve the directory name "src" inside /app, include it in <dest>:
COPY src/ /app/src/
# Or equivalently using relative destination anchored by WORKDIR /app:
COPY src/ ./src/
```

**Rule 2 — Trailing slashes on `<dest>` distinguish file rename vs. directory placement:**

| Instruction | `<src>` Type | Destination State | Resulting Path in Image | Underlying Mechanism |
| :--- | :--- | :--- | :--- | :--- |
| `COPY src /app/` | Directory | Directory (or absent) | `/app/<contents of src>` | Copies directory contents directly into `/app/` |
| `COPY src/ /app/` | Directory | Directory (or absent) | `/app/<contents of src>` | Trailing slash on `<src>` is disregarded; identical to `COPY src /app/` |
| `COPY src/ /app/src/` | Directory | Directory (or absent) | `/app/src/<contents of src>` | Preserves `src` folder because `src/` appears in `<dest>` |
| `COPY file.txt /new-file` | Single file | Path does not exist; no trailing `/` | `/new-file` (regular file) | `<dest>` treated as target filename (renames `file.txt`) |
| `COPY file.txt /new-directory/` | Single file | Trailing `/` present | `/new-directory/file.txt` | Builder creates `/new-directory/` and places `file.txt` inside |
| `COPY file.txt /existing_dir` | Single file | `/existing_dir` already exists as dir | `/existing_dir/file.txt` | Existing directory takes precedence; file placed inside |

### 3.2 Directory Merging, Conflicts, and Multi-Source Rules

- **Directory Merging:** If `<src>` contains subdirectories that already exist at `<dest>`, the directories **merge**. Conflicting filenames are overwritten **file-by-file** in favor of the newly copied content, while unrelated existing files in `<dest>` remain intact.
- **Type Mismatch Conflict:** Copying a directory onto an existing regular file at `<dest>` fails at build time (`cannot copy to non-directory` under BuildKit; `not a directory` under the legacy builder).
- **Multi-Source / Wildcard Rule:**
  - *Official Dockerfile Specification:* Whenever multiple `<src>` arguments or multi-match wildcards are used, `<dest>` **must** be a directory and end with a trailing slash `/` (`https://docs.docker.com/reference/dockerfile/`).
  - *Observed Local Deviation vs. Legacy Builder:* The legacy builder rejects missing trailing slashes (`When using COPY with more than one source file, the destination must be a directory and end with a /`). However, in our tested local environment (`Docker 29.1.3`, `Buildx 0.30.1`, `BuildKit v0.26.2`, both built-in and `docker/dockerfile:1@sha256:572cebbc...` frontends), `COPY first.txt second.txt /dest` succeeded (`BUILD_RC=0`) and created `/dest` as a regular file containing the last listed source's contents (observed with reversed source order as well). Treat that behavior strictly as an observed deviation in this tested environment rather than a universal BuildKit guarantee.
  - *Portable Recommendation:* Always terminate multi-source and wildcard destinations with an explicit trailing slash `/`.
- **Globbing Without a Shell:** Wildcards in `<src>` use Go's `filepath.Match` rules (`*` matches non-separator characters within a single path segment, `?` matches one character, `[...]` matches character classes). Ordinary `COPY` does **not** expand shell brace syntax (`{a,b}`) or shell recursive `**` patterns (recursive globbing requires BuildKit frontend features such as `--parents`).

```mermaid
flowchart TD
    A["Dockerfile: COPY &lt;src...&gt; &lt;dest&gt;"] --> B{"Multiple sources or<br/>multi-match glob?"}

    B -- "Yes" --> C{"Does &lt;dest&gt; end with<br/>an explicit '/'?"}
    C -- "No" --> ERR1["Spec Violation (must end with '/')<br/>Legacy: Build Error | Some builds: Silent Overwrite"]
    C -- "Yes" --> D["Resolve &lt;dest&gt; directory<br/>(Relative to WORKDIR, or from '/')"]

    B -- "No (Single &lt;src&gt;)" --> E{"Is &lt;src&gt; a directory?"}
    E -- "Yes" --> F["Copy CONTENTS of &lt;src&gt;<br/>(Trailing '/' on &lt;src&gt; disregarded)"]
    F --> D

    E -- "No (Single File)" --> G{"Does &lt;dest&gt; end with '/'<br/>OR exist as a directory?"}
    G -- "Yes" --> H["Place file inside &lt;dest&gt;/&lt;basename(src)&gt;<br/>(Create missing parent dirs)"]
    G -- "No" --> I{"Does &lt;dest&gt; exist as a file<br/>or is path absent?"}
    I -- "Yes" --> J["Write/overwrite regular file<br/>at exact &lt;dest&gt; path"]
    D --> K{"Any dir-onto-file<br/>type conflict?"}
    K -- "Yes" --> ERR2["Build Error: not a directory"]
    K -- "No" --> L["Merge directories &amp;<br/>overwrite matching files"]

    style A fill:#0c4a6e,stroke:#38bdf8,stroke-width:2px,color:#fff
    style ERR1 fill:#881337,stroke:#e11d48,stroke-width:2px,color:#fff
    style ERR2 fill:#881337,stroke:#e11d48,stroke-width:2px,color:#fff
    style H fill:#064e3b,stroke:#10b981,stroke-width:2px,color:#fff
    style J fill:#064e3b,stroke:#10b981,stroke-width:2px,color:#fff
    style L fill:#064e3b,stroke:#10b981,stroke-width:2px,color:#fff
```

*Figure 2: Deterministic source and destination path resolution flow for ordinary `COPY` instructions.*

### 3.3 Context Boundaries, Path Normalization, and Symlinks

The build context passed to `docker build [OPTIONS] PATH` defines the hard boundary of local host visibility:

1. **Context-Root Jailing:** Leading slashes in `<src>` (e.g., `COPY /app.py .`) do **not** read `/app.py` from the host root; they resolve relative to the **build context root**.
2. **Parent Navigation (`../`) — Legacy Builder vs. BuildKit:**
   - **No Host Escape in Either Builder:** Neither builder can retrieve files outside the supplied build context directory.
   - **Legacy Builder:** Explicitly rejects any `../` traversal in `<src>` immediately with `COPY failed: forbidden path outside the build context: ../<file>`.
   - **BuildKit:** Normalizes path segments relative to the context root rather than always rejecting `../` syntax upfront. If an identically named file exists *inside* the context root, normalized resolution can resolve to that in-context file—never to the external parent directory on the host.
   - **Proper Solutions for Sibling Files:** Widen the context to the common parent (`docker build -f service/Dockerfile .`) or pass a BuildKit named context (`--build-context shared=../shared`). *(See [Chapter 17: Build Context](17-build-context.md).)*
3. **Symlink Semantics:**
   - **Copying a Symlink Entry (`COPY . .`):** Symlinks inside the context are copied **as symlink entries** (`lrwxrwxrwx`) preserving their link target string in both BuildKit and the legacy builder. A symlink pointing to `/etc/passwd` or `../../host-secret` does **not** exfiltrate host files into the image; inside the container, it resolves against the container's own rootfs (or becomes a dangling link).
   - **Naming a Symlink Directly as `<src>`:** In contrast to recursive directory copies, naming an in-context symlink directly as `<src>` (e.g., `COPY direct-link /app/`) dereferenced the target and wrote a regular file in both BuildKit (`v0.26.2`) and the legacy builder; avoid relying on symlinks as explicit build inputs.
   - **Destination Symlinks:** Ordinary `COPY` resolves symlinks along `<dest>` within the target stage rootfs (for example, copying into `/var/run/...` follows `/var/run -> /run`). By contrast, `COPY --link` builds an isolated layer and emits its own directory entry—replacing a prior symlink at `<dest>` instead of following it (see Section 5.2).

### 3.4 `.dockerignore` Filtering and the Last-Matching-Rule Principle

Before `COPY` evaluates build-context sources, the `.dockerignore` file at the root of the build context filters which paths are exposed to the build:

- **Applies to Context, Not `--from`:** Any path excluded by `.dockerignore` is invisible to *both* broad (`COPY . .`) and explicit (`COPY .env .`) build-context `COPY` instructions, reducing context transfer size and preventing accidental secret inclusion.
- **Pattern Ordering & Last-Matching-Rule Principle:** Unlike Git's `.gitignore` (which skips traversing excluded directories and therefore cannot re-include files inside `logs/` once `logs/` is excluded), Docker's `.dockerignore` evaluates patterns sequentially from top to bottom against candidate paths and applies the **last matching rule**:

```dockerignore
# Pattern A: Directory rule followed by negation
logs/
!logs/keep.log
# Result in Docker: logs/keep.log IS INCLUDED because '!logs/keep.log' matches last!

# Pattern B: Glob rule followed by negation
logs/*
!logs/keep.log
# Result in Docker: logs/keep.log IS INCLUDED; other files in logs/ are excluded.

# Pattern C: Reversed order (negation before exclusion)
!logs/keep.log
logs/
# Result in Docker: logs/keep.log IS EXCLUDED because 'logs/' is the last matching rule!
```

> [!NOTE]
> **Always Verify Rule Order Empirically:**
> Because engineers frequently transfer `.gitignore` mental models to `.dockerignore`, misordered `!` exception rules are a common source of accidentally excluded or accidentally included artifacts. Always place `!` exceptions **after** the broader exclusion pattern they override. *(Deep `.dockerignore` pattern rules are covered in [Chapter 18: .dockerignore](18-dockerignore.md).)*

---

## 4. Ownership, Permissions, Caching, and Layer Security

### 4.1 Ownership, Mode Preservation, and Directory Creation Nuances

File ownership and permissions created by `COPY` depend on six distinct factors rather than a single universal default:

1. **Default Ownership of Copied Files:** Files copied into Linux containers via `COPY` default to UID/GID `0:0` (`root:root`), **even if an earlier `USER` instruction is active**. `USER` controls `RUN`, `CMD`, and `ENTRYPOINT` execution identity, not `COPY` file ownership.
2. **Source Permission Preservation:** `COPY` preserves file permission bits from the build context stream (for example, a script with mode `0750` on Linux retains `0750` in the image, subject to platform mode mapping).
3. **Local Context vs. Git Context Metadata:** Local filesystem contexts preserve local host POSIX modes (meaning checkouts on Windows NTFS often lack the `+x` bit). When building directly from a Git URL context, Git trees store only `100644` (non-executable) and `100755` (executable) file modes.
4. **Existing Destination Directories:** If `<dest>` (or a parent directory along `<dest>`) already exists in the stage (for example, `/app` created by `WORKDIR /app` or by a base image), neither `COPY` nor `COPY --chown` modifies the existing directory's ownership or permissions.
5. **Newly Created Intermediate Directories:** If `COPY` must auto-create missing intermediate parent directories along `<dest>`, their ownership matches the `COPY` operation (`0:0` by default, or the `--chown` UID:GID when `--chown` is specified), rather than universally defaulting to `root:root` in all cases.
6. **Explicit `--chown` and `--chmod`:**
   - `--chown=<user>:<group>` accepts numeric IDs (`--chown=1000:1000`) or named users/groups (`--chown=appuser:appgroup`).
     - *Official Dockerfile Specification:* Named lookups query `/etc/passwd` and `/etc/group` inside the target stage's rootfs; if those files are missing or do not contain the specified names, the specification states the build fails, whereas numeric UIDs/GIDs require no lookup (`https://docs.docker.com/reference/dockerfile/`).
     - *Observed Local Deviation (`Docker 29.1.3` / `Buildx 0.30.1` / `BuildKit v0.26.2`):* The legacy builder fails on missing users (`no such user`), and BuildKit with `--link` fails on any named `--chown` (`user and group names can't be resolved when used with --link, use numeric uid[:gid] instead`). However, without `--link` in this tested environment (both built-in and `docker/dockerfile:1@sha256:572cebbc...` frontends), nonexistent users/groups silently fell back to `0:0` (`root:root`) with `BUILD_RC=0`—an observed deviation from the specification rather than a guaranteed BuildKit behavior.
     - *Portable Recommendation:* Create named accounts in an earlier `RUN` step before `COPY --chown`, or use **numeric `UID:GID`** (`--chown=1000:1000`), which works portably across `FROM scratch`, distroless images, `--link`, and all builders. (While some distroless images ship `/etc/passwd` entries such as `nonroot` UID `65532`, `FROM scratch` has none.)
   - `--chmod=<mode>` (BuildKit-only) sets permissions atomically during the copy step, supporting octal modes (e.g., `--chmod=0755`, Dockerfile `1.2+`) and symbolic modes (e.g., `--chmod=+x`, `--chmod=u=rwX,go=rX`, Dockerfile `1.14+`). Prefer `u=rwX,go=rX` over recursive octal `0644` when copying directories, because octal `0644` removes the directory traversal (`+x`) bit.
   - **Linux vs. Windows Containers:** `--chown` and `--chmod` semantics apply to Linux container images. Windows containers use Windows security identifiers (`ContainerUser`, `ContainerAdministrator`) and NTFS ACLs rather than POSIX UIDs/GIDs and octal mode bits.

### 4.2 Layer Storage: Logical Size vs. Physical Disk and Transfer Size

A classic anti-pattern is copying files as `root` and fixing permissions in a second instruction:

```dockerfile
# Anti-pattern: Copy-on-Write duplicates touched files in a second layer
COPY payload.bin /app/payload.bin
RUN chown -R 1000:1000 /app

# Recommended: Sets ownership atomically inside the single COPY layer
COPY --chown=1000:1000 payload.bin /app/payload.bin
```

Because container filesystems are layered (`overlayfs`), mutating file metadata via `RUN chown -R` triggers a Copy-on-Write copy-up of every touched file into the `RUN` layer:

- **Logical Layer Size (`docker history`):** In our empirical verification of a 1 MiB (`1048576`-byte) `payload.bin` on Docker `29.1.3` (`overlayfs` / `containerd` snapshotter), `COPY` + `RUN chown -R` emitted **two** `1.06MB` logical layers (`2.12MB` combined in `docker history`), whereas `COPY --chown=1000:1000` emitted a **single** `1.06MB` layer.
- **Compressed Registry Transfer Size:** Registry pushes compress each layer blob (`gzip` or `zstd`). Highly compressible repeated file contents may shrink substantially over the wire, though metadata changes still force transferring two separate tar blobs instead of one.
- **Actual Local Disk Consumption & Shared Layers:** Physical disk usage depends on the active storage driver or snapshotter (`overlayfs`, `containerd` snapshotter, `stargz`, `btrfs`), deduplication, and shared base layers across images. `docker history` reports logical uncompressed layer sizes, not exact physical disk usage.

### 4.3 Cache Invalidation Mechanics (`mtime` Ignored)

Builders evaluate whether a `COPY` layer can be served from cache by hashing the matched file contents and structural metadata (such as permissions, ownership flags, symlink targets, and destination path):

- **`mtime` Alone Does Not Invalidate Cache:** As documented in Docker's build cache invalidation specification, file modification timestamps (`mtime`) are **not** included in `COPY` cache checksums. Running `touch app.py` without changing bytes or permissions preserves the cache hit.
- **Manifest-First Ordering:** Place infrequently changing dependency manifests before volatile application source so dependency installation steps remain cached when only application code changes:

```dockerfile
FROM python:3.12-slim
WORKDIR /app

# 1. Stable dependency manifest first -> preserves pip install cache
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# 2. Frequently edited source last -> isolates cache invalidation
COPY src/ ./src/
```

- **Scope of Downstream Invalidation:** When a `COPY` instruction misses cache, subsequent instructions in that stage that depend on that layer state re-execute. However, in BuildKit's DAG-based execution model, independent stages or unrelated branches in a multi-stage build can still execute in parallel and reuse their own cached subgraphs. *(Deep cache-graph internals are covered in [Chapter 21: Layer Caching Internals](21-layer-caching-internals.md) and [Chapter 33: Dockerfile Cache Invalidation](33-dockerfile-cache-invalidation.md).)*

### 4.4 Security Boundaries: Layer Secret Persistence and Secret Mounts

> [!CAUTION]
> **Deleting a `COPY`-ed Secret in `RUN` Does Not Erase It:**
> ```dockerfile
> # VULNERABLE: DUMMY_API_TOKEN remains forever in the COPY layer tarball!
> COPY .env /app/.env
> RUN ./fetch-private-pkg.sh && rm /app/.env
> ```
> Because OCI layers are append-only snapshots, `RUN rm /app/.env` only records a whiteout entry hiding `/app/.env` in the final merged rootfs. Anyone with `docker save` or registry pull access can extract the `.env` blob directly from the earlier layer.

Similarly, copying secrets into an intermediate builder stage (`FROM ... AS builder`) and omitting them from the final `COPY --from=builder` **does not guarantee they are absent from remote build caches** (`--cache-to`) or unpruned intermediate stages stored on CI runners.

**The Safe Pattern — BuildKit Secret Mounts:**
Pass genuine build-time credentials via `RUN --mount=type=secret`, which mounts the secret ephemerally in memory/tmpfs for that single `RUN` step without writing it to any image layer:

```dockerfile
# syntax=docker/dockerfile:1
FROM python:3.12-slim
WORKDIR /app
RUN --mount=type=secret,id=pkg_token \
    sh -c 'TOKEN=$(cat /run/secrets/pkg_token) && echo "Authenticated build step (token not persisted)"'
```

*(Note: Secret mounts prevent automatic layer persistence, **unless** the command inside `RUN` deliberately writes the secret into an image path or echoes it into build logs. See Docker's official [Build secrets documentation](https://docs.docker.com/build/building/secrets/) and [Chapter 23: Container Security](23-container-security.md).)*

---

## 5. Multi-Stage Transfers and Modern BuildKit Flags

### 5.1 Cross-Stage and External Image Transfers (`COPY --from`)

`COPY --from` pulls artifacts from any earlier named stage (`AS builder`), numeric stage index (`--from=0`, discouraged because reordering stages breaks it), external OCI image (`--from=nginx:1.27-alpine`), or BuildKit named context:

```dockerfile
FROM alpine:3.20 AS builder
WORKDIR /build
RUN echo "compiled-output" > /build/artifact.bin && \
    echo "DUMMY_BUILD_KEY=not-for-runtime" > /build/build.key

FROM alpine:3.20
WORKDIR /app
# Source path MUST be absolute from builder's rootfs (/build/artifact.bin),
# ignoring builder's WORKDIR (/build). Destination '.' uses current WORKDIR (/app).
COPY --from=builder /build/artifact.bin .
```

Key operational rules for `COPY --from`:
- **Source `WORKDIR` Independence:** `--from=builder` always resolves `<src>` from the root `/` of `builder`'s filesystem, never from `builder`'s `WORKDIR`.
- **No `.dockerignore` Filtering:** `.dockerignore` does not filter files generated inside or copied from a `--from` stage or external image.
- **Lazy Stage Evaluation:** In BuildKit, unreferenced stages are skipped entirely during graph execution unless explicitly targeted (`--target`). *(Covered in [Chapter 34: Multi-Stage Patterns](34-multi-stage-patterns.md).)*

### 5.2 BuildKit Frontend Directives and Compatibility Matrix

Modern `COPY` flags rely on the **Dockerfile frontend** executed by BuildKit rather than the legacy builder inside Docker Engine:

- **Engine vs. BuildKit vs. Buildx vs. Frontend:**
  - **Docker Engine** runs the container daemon and legacy builder (deprecated).
  - **BuildKit** is the modern graph-based build engine.
  - **Buildx** is the CLI plugin (`docker buildx build`) that drives BuildKit.
  - **Dockerfile Frontend (`# syntax=docker/dockerfile:...`)** is the versioned parser image that interprets Dockerfile instructions independently of Docker Engine release cycles.
- **Floating vs. Pinned Frontend Directives:**
  - `# syntax=docker/dockerfile:1` *(floating major tag)* automatically receives backward-compatible `1.x` minor releases and security fixes.
  - `# syntax=docker/dockerfile:1.20` *(pinned minor tag)* or `@sha256:...` locks exact parser semantics for reproducible CI builds.

| Feature / Flag | Minimum Stable Frontend Version | Purpose & Key Caveat |
| :--- | :--- | :--- |
| `COPY --chown` | Core Dockerfile (`17.09+`, legacy & BuildKit) | Assigns UID/GID atomically during copy. Named lookups require `/etc/passwd` in target stage. |
| `COPY --from` | Core Dockerfile (`17.05+`, legacy & BuildKit) | Copies from named stage, external OCI image, or BuildKit named context. |
| `COPY --chmod` *(octal)* | `docker/dockerfile:1.2` | Sets octal permissions (e.g., `--chmod=0755`) atomically without a `RUN chmod` layer. |
| `COPY --link` | `docker/dockerfile:1.4` | Places copied files in an independent, parent-less layer merged via snapshot rebasing so upstream `FROM`/`RUN` changes do not invalidate static asset layers. **Caveats:** (1) Does not follow destination symlinks from earlier layers (e.g., if `/linkdir -> /real` exists, `COPY --link` replaces `/linkdir` with a real directory instead of writing to `/real`); (2) Combining `--link --chown=<name>` fails (`user and group names can't be resolved when used with --link, use numeric uid[:gid] instead`) because isolated layers cannot read base `/etc/passwd`. |
| `COPY --chmod` *(symbolic)* | `docker/dockerfile:1.14` | Supports symbolic modes (`--chmod=+x`, `--chmod=u=rwX,go=rX`) safe for recursive directory copies. |
| `COPY --exclude` | `docker/dockerfile:1.19` *(introduced in `1.7-labs`)* | Filters out matching paths inline (`COPY --exclude=*.md --exclude=tests . /app/`), useful for both context and `--from` stage copies. |
| `COPY --parents` | `docker/dockerfile:1.20` *(introduced in `1.7-labs`)* | Preserves parent directory structure (`COPY --parents src/**/config.json /out/`) and supports a `/./` pivot point (`src/./sub/file.txt` → `/out/sub/file.txt`). |

*(Example using modern BuildKit frontend flags — requires BuildKit/`buildx` enabled)*:

```dockerfile
# syntax=docker/dockerfile:1
FROM alpine:3.20
WORKDIR /app
COPY --link --chown=1000:1000 --chmod=u=rwX,go=rX --exclude=*.tmp src/ ./src/
```

*(Authoritative specifications: [Dockerfile reference](https://docs.docker.com/reference/dockerfile/), [Build cache invalidation](https://docs.docker.com/build/cache/invalidation/), [Build context](https://docs.docker.com/build/building/context/), and [Build secrets](https://docs.docker.com/build/building/secrets/).)*

---

## 6. Hands-On Verification Laboratory

The following four laboratories are self-contained, use `alpine:3.20`, isolate inputs in temporary directories created with `mktemp -d`, and clean up only the temporary directories and image tags they create.

> [!NOTE]
> **BuildKit Execution Note:**
> The laboratories below are validated against **BuildKit** (`DOCKER_BUILDKIT=1` / `docker buildx build --progress=plain`). Core `COPY` mechanics also execute on Docker's deprecated legacy builder, with behavioral differences (such as missing-`--chown` user fallback and multi-source trailing-`/` enforcement) noted explicitly where they occur.

### Lab 1: Path Resolution — Trailing Slashes, Merging, Conflicts, and Multi-Source Rules

**Goal:** Verify that trailing slashes on source directories are disregarded, preserve vs. flatten directory names intentionally, test directory merging and single-file rename vs. directory placement, confirm the directory-onto-file conflict error, and verify multi-source trailing-slash destination behavior.

**Commands:**

```bash
LAB1_DIR=$(mktemp -d)
cd "$LAB1_DIR"
mkdir -p src/nested
echo "single-file" > single.txt
echo "#!/bin/sh" > src/app.sh
echo "env=prod" > src/nested/config.conf

cat << 'EOF' > Dockerfile
FROM alpine:3.20
WORKDIR /app
RUN mkdir -p /app/existing_dir && echo "keep" > /app/existing_dir/old.txt
RUN mkdir -p /app/merge_dir/nested && echo "keep" > /app/merge_dir/keep.txt && echo "old" > /app/merge_dir/nested/config.conf

# 1. Relative single-file copy anchored by WORKDIR (/app/single.txt)
COPY single.txt .

# 2. Source trailing slash disregarded: both copy CONTENTS of src/
COPY src /app/no_slash_src/
COPY src/ /app/with_slash_src/
COPY src/ /app/flattened/

# 3. Preserve "src" folder name by naming it in destination
COPY src/ ./preserved_src/

# 4. Merge directory onto existing directory (overwrites config.conf, keeps keep.txt)
COPY src/ /app/merge_dir/

# 5. Single-file rename vs. directory placement vs. existing directory
COPY single.txt /opt/new-file
COPY single.txt /opt/new-directory/
COPY single.txt /app/existing_dir

# 6. Multi-source copy with explicit trailing '/'
COPY single.txt src/app.sh /opt/multi_dir/
EOF

# Negative test: copying a directory onto an existing regular file
cat << 'EOF' > Dockerfile.conflict
FROM alpine:3.20
RUN echo "existing-file" > /app_file
COPY src /app_file
EOF

DOCKER_BUILDKIT=1 docker build --progress=plain -t copy-lab1:v1 .

set +e
CONFLICT_OUT=$(DOCKER_BUILDKIT=1 docker build --progress=plain -f Dockerfile.conflict -t copy-lab1-err:v1 . 2>&1)
CONFLICT_RC=$?
set -e
echo "CONFLICT_RC=$CONFLICT_RC"
echo "$CONFLICT_OUT"

# Deterministic Assertions
test "$CONFLICT_RC" -ne 0
grep -qE "cannot copy to non-directory|not a directory" <<<"$CONFLICT_OUT"
docker run --rm copy-lab1:v1 sh -c '
  set -e
  test -f /app/single.txt
  test -f /app/no_slash_src/app.sh
  test -f /app/with_slash_src/app.sh
  test -f /app/flattened/app.sh
  test ! -d /app/flattened/src
  test -f /app/preserved_src/nested/config.conf
  test -f /app/merge_dir/keep.txt
  test "$(cat /app/merge_dir/nested/config.conf)" = "env=prod"
  test -f /opt/new-file
  test -f /opt/new-directory/single.txt
  test -f /app/existing_dir/old.txt
  test -f /app/existing_dir/single.txt
  test -f /opt/multi_dir/single.txt
  test -f /opt/multi_dir/app.sh
'
echo "Assertion passed: All Lab 1 source/destination rules verified."

# Scoped Cleanup
cd /tmp && rm -rf "$LAB1_DIR"
docker rmi copy-lab1:v1
```

**Observe:** Both `COPY src /app/no_slash_src/` and `COPY src/ /app/with_slash_src/` produce identical layouts, proving source trailing slashes are disregarded. `COPY src/ /app/merge_dir/` merges subdirectories and updates `config.conf` to `env=prod` while preserving `keep.txt`. `Dockerfile.conflict` fails deterministically with `cannot copy to non-directory` (BuildKit) or `not a directory` (legacy). *(Note: Per the official Dockerfile specification, multi-source `<dest>` must end with `/`; always terminate multi-source destinations with `/` rather than relying on the observed `BuildKit v0.26.2` deviation where omitting `/` created a regular file containing the last source's contents.)*

**Why it matters:** Prevents the everyday mistake of flattening `src/` into `/app/` when `/app/src/` was intended, or accidentally renaming a multi-file destination.

---

### Lab 2: Build Context Boundaries, Path Normalization, and `.dockerignore` Rules

**Goal:** Verify that `COPY` cannot retrieve files outside the build context, compare parent-navigation (`../`) behavior with an in-context positive control, confirm `.dockerignore` blocks even explicit `COPY`, and test `.dockerignore` negation pattern ordering.

**Commands:**

```bash
LAB2_DIR=$(mktemp -d)
mkdir -p "$LAB2_DIR/ctx/logs"
echo "external-only" > "$LAB2_DIR/only-outside.txt"
echo "outside-version" > "$LAB2_DIR/shared-name.txt"
echo "inside-version" > "$LAB2_DIR/ctx/shared-name.txt"
echo "app-code" > "$LAB2_DIR/ctx/app.txt"
echo "DUMMY_SECRET=example" > "$LAB2_DIR/ctx/.env"
echo "debug" > "$LAB2_DIR/ctx/logs/debug.log"
echo "keep" > "$LAB2_DIR/ctx/logs/keep.log"
ln -s /etc/passwd "$LAB2_DIR/ctx/host-link"

cd "$LAB2_DIR/ctx"

# 1. Negative test: true external file outside context
cat << 'EOF' > Dockerfile.escape
FROM alpine:3.20
COPY ../only-outside.txt /app/
EOF

# 2. Positive control: '../shared-name.txt' when 'shared-name.txt' ALSO exists inside ctx
cat << 'EOF' > Dockerfile.norm
FROM alpine:3.20
COPY ../shared-name.txt /app/
EOF

# 3. Explicit COPY of an ignored file
cat << 'EOF' > Dockerfile.ignored
FROM alpine:3.20
COPY .env /app/
EOF

# 4. Compare .dockerignore patterns: logs/ + !logs/keep.log vs logs/* + !logs/keep.log
cat << 'EOF' > Dockerfile
FROM alpine:3.20
WORKDIR /app
COPY . .
EOF

set +e
ESC_ERR=$(DOCKER_BUILDKIT=1 docker build --progress=plain -f Dockerfile.escape -t copy-lab2-esc:v1 . 2>&1)
ESC_RC=$?
NORM_OUT=$(DOCKER_BUILDKIT=1 docker build --progress=plain -f Dockerfile.norm -t copy-lab2-norm:v1 . 2>&1)
NORM_RC=$?
set -e

printf '.env\nlogs/\n!logs/keep.log\n' > .dockerignore
set +e
IGN_ERR=$(DOCKER_BUILDKIT=1 docker build --progress=plain -f Dockerfile.ignored -t copy-lab2-ign:v1 . 2>&1)
IGN_RC=$?
set -e
DOCKER_BUILDKIT=1 docker build --progress=plain -t copy-lab2-dirneg:v1 .

printf '.env\nlogs/*\n!logs/keep.log\n' > .dockerignore
DOCKER_BUILDKIT=1 docker build --progress=plain -t copy-lab2-globneg:v1 .

printf '!logs/keep.log\nlogs/\n' > .dockerignore
DOCKER_BUILDKIT=1 docker build --progress=plain -t copy-lab2-rev:v1 .

# Deterministic Assertions
test "$ESC_RC" -ne 0
test "$IGN_RC" -ne 0
test "$NORM_RC" -eq 0
test "$(docker run --rm copy-lab2-norm:v1 cat /app/shared-name.txt)" = "inside-version"
grep -qE "outside the build context|not found" <<<"$ESC_ERR"
grep -qE "not found|excluded by .dockerignore" <<<"$IGN_ERR"
docker run --rm copy-lab2-dirneg:v1 sh -c '
  set -e
  test -f /app/app.txt
  test ! -f /app/.env
  test ! -f /app/logs/debug.log
  test -f /app/logs/keep.log
  test -L /app/host-link
'
docker run --rm copy-lab2-globneg:v1 sh -c '
  set -e
  test -f /app/app.txt
  test ! -f /app/.env
  test ! -f /app/logs/debug.log
  test -f /app/logs/keep.log
'
docker run --rm copy-lab2-rev:v1 sh -c 'test ! -e /app/logs/keep.log'
echo "Assertion passed: Context boundaries, normalization, symlinks, and last-matching-rule .dockerignore verified."

# Scoped Cleanup
cd /tmp && rm -rf "$LAB2_DIR"
docker rmi copy-lab2-dirneg:v1 copy-lab2-globneg:v1 copy-lab2-rev:v1 copy-lab2-norm:v1 2>/dev/null || true
```

**Observe:**
- `Dockerfile.escape` fails (`ESC_RC=1`) because `only-outside.txt` is outside the context boundary; `Dockerfile.ignored` fails (`IGN_RC=1`) because `.dockerignore` removes `.env` from the context before `COPY` runs.
- On `Dockerfile.norm`, BuildKit normalizes `../shared-name.txt` against the context root and copies `inside-version` (never `outside-version` from the host parent). (By contrast, the legacy builder rejects `../shared-name.txt` with `forbidden path outside the build context`.)
- **Both** `logs/` + `!logs/keep.log` and `logs/*` + `!logs/keep.log` **keep `/app/logs/keep.log`**, whereas reversing the order (`!logs/keep.log` before `logs/`) excludes `keep.log`—proving Docker's `.dockerignore` applies the **last matching rule**, unlike Git's directory-pruning `.gitignore`.
- `host-link` is preserved as a symlink (`test -L /app/host-link`) without leaking host `/etc/passwd` contents.

**Why it matters:** Prevents false assumptions about `.dockerignore` negation behavior and clarifies why `../` never bypasses build context isolation.

---

### Lab 3: Ownership (`--chown`), Permissions (`--chmod`), and Layer Behavior

**Goal:** Verify numeric and named `--chown` behavior, confirm pre-existing directory vs. newly created parent directory ownership, reproduce the `--link --chown=<name>` failure, set executable permissions atomically on a non-executable host file via `--chmod`, and compare logical `docker history` layers between `COPY` + `RUN chown -R` vs. atomic `COPY --chown`.

**Commands:**

```bash
LAB3_DIR=$(mktemp -d)
cd "$LAB3_DIR"
printf '#!/bin/sh\necho "executed as uid=$(id -u) gid=$(id -g)"\n' > run.sh
chmod 0644 run.sh
dd if=/dev/zero of=payload.bin bs=1024 count=1024 2>/dev/null

# 1. Named --chown combined with --link fails deterministically
cat << 'EOF' > Dockerfile.linknamed
# syntax=docker/dockerfile:1
FROM alpine:3.20
RUN adduser -D -u 1000 appuser
COPY --link --chown=appuser:appuser payload.bin /app/
EOF

# 2. Equivalent comparison: COPY + RUN chown/chmod vs atomic COPY --chown --chmod
cat << 'EOF' > Dockerfile.bloat
FROM alpine:3.20
RUN adduser -D -u 1000 appuser
COPY payload.bin /app/payload.bin
COPY run.sh /app/run.sh
RUN chown -R 1000:1000 /app && chmod 0755 /app/run.sh
USER appuser
CMD ["/app/run.sh"]
EOF

cat << 'EOF' > Dockerfile.atomic
# syntax=docker/dockerfile:1
FROM alpine:3.20
RUN adduser -D -u 1000 appuser
RUN mkdir -p /app/existing_root
COPY --chown=appuser:appuser payload.bin /app/new_named/payload.bin
COPY --chown=1000:1000 --chmod=0755 run.sh /app/existing_root/run.sh
USER appuser
CMD ["/app/existing_root/run.sh"]
EOF

set +e
LINK_ERR=$(DOCKER_BUILDKIT=1 docker build --progress=plain -f Dockerfile.linknamed -t copy-lab3-err:v1 . 2>&1)
LINK_RC=$?
set -e
echo "LINK_RC=$LINK_RC"
echo "$LINK_ERR"

DOCKER_BUILDKIT=1 docker build --progress=plain -f Dockerfile.bloat -t copy-lab3-bloat:v1 .
DOCKER_BUILDKIT=1 docker build --progress=plain -f Dockerfile.atomic -t copy-lab3-atomic:v1 .

echo "=== Logical Layer Comparison (docker history) ==="
docker history --no-trunc copy-lab3-bloat:v1
docker history --no-trunc copy-lab3-atomic:v1

# Deterministic Assertions
test "$LINK_RC" -ne 0
grep -q "user and group names can't be resolved when used with --link" <<<"$LINK_ERR"
LAB3_OUT=$(docker run --rm copy-lab3-atomic:v1 sh -c '
  set -e
  test "$(stat -c "%u:%g" /app/existing_root)" = "0:0"
  test "$(stat -c "%u:%g" /app/new_named)" = "1000:1000"
  test "$(stat -c "%u:%g" /app/new_named/payload.bin)" = "1000:1000"
  test "$(stat -c "%u:%g" /app/existing_root/run.sh)" = "1000:1000"
  test "$(stat -c "%a" /app/existing_root/run.sh)" = "755"
  /app/existing_root/run.sh
')
grep -q "executed as uid=1000 gid=1000" <<<"$LAB3_OUT"
echo "Assertion passed: Atomic --chown, --chmod on non-executable source, parent ownership, and --link lookup error verified."

# Scoped Cleanup
cd /tmp && rm -rf "$LAB3_DIR"
docker rmi copy-lab3-bloat:v1 copy-lab3-atomic:v1
```

**Observe:** `Dockerfile.linknamed` fails (`LINK_RC=1`) because `--link` requires numeric ownership identifiers when `--chown` is used (its isolated layer cannot read `/etc/passwd`). In `copy-lab3-atomic:v1`, pre-existing `/app/existing_root` remains `0:0`, newly created `/app/new_named` and `payload.bin` inherit `1000:1000` via named `--chown`, and non-executable host `run.sh` (`0644`) becomes `0755` via `--chmod=0755` and runs as UID `1000`. *(Note: Although the official specification states unresolved non-`--link` named `--chown` fails the build, in this tested `BuildKit v0.26.2` environment it silently fell back to `0:0`—always verify accounts exist or use numeric `UID:GID`.)* In `docker history`, `copy-lab3-bloat:v1` emits two `1.06MB` logical layers (`COPY` plus `RUN chown -R`) whereas `copy-lab3-atomic:v1` emits one `1.06MB` layer. *(Note: `docker history` reflects logical layer entries rather than compressed transfer size or physical disk usage across snapshotters.)*

**Why it matters:** Eliminates Copy-on-Write metadata duplication layers and prevents runtime `Permission denied` or `no such user` surprises.

---

### Lab 4: Multi-Stage `COPY --from`, `mtime` Invalidation, and Dependency-First Cache Reuse

**Goal:** Prove that `COPY --from=<stage>` ignores the source stage's `WORKDIR`, filters out build-only artifacts, ignores `mtime`-only file touches, and preserves dependency-layer caching when manifest `COPY` precedes volatile source `COPY`.

**Commands:**

```bash
LAB4_DIR=$(mktemp -d)
RUN_ID="run-$(date +%s)-$$"
mkdir -p "$LAB4_DIR/ctx/src" "$LAB4_DIR/logs"
printf 'pkgA==1.0.0-%s\n' "$RUN_ID" > "$LAB4_DIR/ctx/deps.txt"
printf '#!/bin/sh\necho "app-release=%s-v1"\n' "$RUN_ID" > "$LAB4_DIR/ctx/src/main.sh"
chmod 0755 "$LAB4_DIR/ctx/src/main.sh"
cd "$LAB4_DIR/ctx"

# Negative test: COPY --from resolves from source root '/', NOT builder WORKDIR (/build)
cat << 'EOF' > Dockerfile.relfrom
FROM alpine:3.20 AS builder
WORKDIR /build
RUN echo "ok" > /build/artifact.txt

FROM alpine:3.20
WORKDIR /app
COPY --from=builder artifact.txt .
EOF

# Unoptimized sequence: broad COPY . . before dependency step
cat << 'EOF' > Dockerfile.bad
FROM alpine:3.20
WORKDIR /app
COPY . /app/
RUN sh -c 'cat /app/deps.txt > /app/.deps-lock && date +%s%N > /app/.build-stamp'
EOF

# Optimized multi-stage sequence: deps manifest before source + selective COPY --from
cat << 'EOF' > Dockerfile.good
FROM alpine:3.20 AS builder
WORKDIR /build
COPY deps.txt .
RUN sh -c 'cat /build/deps.txt > /build/.deps-lock && date +%s%N > /build/.build-stamp'
COPY src/ ./src/
RUN sh -c 'cp /build/src/main.sh /build/dist.sh && echo "DUMMY_BUILD_SECRET=only-in-builder" > /build/tmp.key'

FROM alpine:3.20
WORKDIR /app
COPY --from=builder /build/dist.sh .
COPY --from=builder /build/.deps-lock .
CMD ["sh", "/app/dist.sh"]
EOF

set +e
RELFROM_ERR=$(DOCKER_BUILDKIT=1 docker build --progress=plain -f Dockerfile.relfrom -t copy-lab4-rel:v1 . 2>&1)
RELFROM_RC=$?
set -e

DOCKER_BUILDKIT=1 docker build --progress=plain -f Dockerfile.bad -t copy-lab4-bad:v1 . > "$LAB4_DIR/logs/bad_v1.log" 2>&1
DOCKER_BUILDKIT=1 docker build --progress=plain -f Dockerfile.good -t copy-lab4-good:v1 . > "$LAB4_DIR/logs/good_v1.log" 2>&1

# 1. mtime-only touch (no content change): COPY src/ and downstream steps stay CACHED
sleep 1 && touch "$LAB4_DIR/ctx/src/main.sh"
DOCKER_BUILDKIT=1 docker build --progress=plain -f Dockerfile.good -t copy-lab4-good:mtime . > "$LAB4_DIR/logs/good_mtime.log" 2>&1

# 2. Content edit to application source only (deps.txt unchanged)
printf '#!/bin/sh\necho "app-release=%s-v2"\n' "$RUN_ID" > "$LAB4_DIR/ctx/src/main.sh"
DOCKER_BUILDKIT=1 docker build --progress=plain -f Dockerfile.bad -t copy-lab4-bad:v2 . > "$LAB4_DIR/logs/bad_v2.log" 2>&1
DOCKER_BUILDKIT=1 docker build --progress=plain -f Dockerfile.good -t copy-lab4-good:v2 . > "$LAB4_DIR/logs/good_v2.log" 2>&1

echo "--- Unoptimized rebuild ---" && cat "$LAB4_DIR/logs/bad_v2.log"
echo "--- Optimized rebuild ---" && cat "$LAB4_DIR/logs/good_v2.log"

# Deterministic Assertions:
# 1. Negative test fails on missing /artifact.txt
# 2. mtime-only touch preserves cache on COPY src/
# 3. Optimized rebuild caches the specific dependency RUN step; unoptimized rebuild re-executes it
# 4. Final image outputs app-release=${RUN_ID}-v2 and excludes /build/tmp.key
test "$RELFROM_RC" -ne 0
grep -q "not found" <<<"$RELFROM_ERR"
awk '/COPY src\/ \.\/src\//{f=1} f && /CACHED/{ok=1; exit} f && /DONE/{exit} END{exit !ok}' "$LAB4_DIR/logs/good_mtime.log"
awk '/RUN sh -c .*deps\.txt/{found=1} found && /CACHED/{ok=1; exit} found && /DONE/{exit} END{exit !ok}' "$LAB4_DIR/logs/good_v2.log"
awk '/RUN sh -c .*deps\.txt/{found=1} found && /DONE/{ok=1; exit} found && /CACHED/{exit} END{exit !ok}' "$LAB4_DIR/logs/bad_v2.log"
test "$(docker run --rm copy-lab4-good:v2)" = "app-release=${RUN_ID}-v2"
docker run --rm copy-lab4-good:v2 sh -c '
  set -e
  test -f /app/dist.sh
  test -f /app/.deps-lock
  test ! -f /app/tmp.key
  test ! -d /build
'
echo "Assertion passed: Source WORKDIR independence, mtime cache preservation, step-specific reuse, and artifact isolation verified."

# Scoped Cleanup
cd /tmp && rm -rf "$LAB4_DIR"
docker rmi copy-lab4-bad:v1 copy-lab4-bad:v2 copy-lab4-good:v1 copy-lab4-good:mtime copy-lab4-good:v2
```

**Observe:** `Dockerfile.relfrom` fails (`RELFROM_RC=1`) because `COPY --from=builder artifact.txt .` looks for `/artifact.txt` rather than `/build/artifact.txt`. Touching `src/main.sh` (`mtime` change only) keeps `COPY src/ ./src/` `CACHED`. After modifying `src/main.sh` bytes, `Dockerfile.bad` re-runs `RUN ... deps.txt` (`DONE`), whereas `Dockerfile.good` hits cache (`CACHED`) on the dependency `RUN` step and rebuilds only from `COPY src/ ./src/` onward—emitting `app-release=${RUN_ID}-v2` with zero build secrets leaked into `/app`.

**Why it matters:** Keeps CI rebuild times fast and ensures intermediate builder secrets or scratch logs do not reach the runtime image.

---

## 7. Troubleshooting Common `COPY` Errors

| Error Signature | Underlying Cause | Diagnostic Step | Actionable Resolution |
| :--- | :--- | :--- | :--- |
| `COPY failed: file not found in build context or excluded by .dockerignore` | File does not exist at `<src>`, is misspelled relative to context root, or is matched by `.dockerignore`. | Verify path from context root; inspect `.dockerignore` rules top-to-bottom. | Fix path relative to context root or adjust `.dockerignore` rule ordering (place `!` exception after exclusion). |
| `forbidden path outside the build context: ../...` | Legacy builder rejected `../` traversal outside context root (BuildKit normalizes `../` to context root and fails if absent). | Inspect `docker build` context argument (`PATH`) vs `COPY` path. | Widen context (`docker build -f app/Dockerfile .`) or use BuildKit `--build-context`. |
| `When using COPY with more than one source file, the destination must be a directory and end with a /` *(or silent file overwrite observed in tested BuildKit `v0.26.2`)* | Multiple `<src>` paths or multi-match glob copied to `<dest>` lacking trailing `/` (violates official spec). | Inspect `<dest>` argument in `COPY` and verify container `<dest>` type. | Always append trailing slash `/` (e.g., `COPY *.json /app/config/`). |
| Files landed directly in `/app/` instead of `/app/src/` | `COPY src/ .` copies the *contents* of `src/`, not the folder name. | Run `docker run --rm <image> ls -la /app`. | Name target subdirectory in `<dest>`: `COPY src/ ./src/`. |
| `unable to convert uid/gid ... no such user` / `user and group names can't be resolved when used with --link` *(or `0:0` fallback observed in tested non-`--link` BuildKit `v0.26.2`)* | Named user/group in `--chown` absent from target `/etc/passwd` (violates spec), or combined with `--link`. | Check `RUN adduser` ordering, whether `--link` is set, and inspect `stat -c '%u:%g'` inside container. | Create user before `COPY --chown`, or use numeric `--chown=1000:1000`. |
| `the --chmod option requires BuildKit` / unknown flag `--link` or `--parents` | Legacy builder active (`buildx` missing or `DOCKER_BUILDKIT=0`), or outdated frontend tag. | Check `docker buildx version` and `# syntax=` directive. | Enable BuildKit/Buildx and set `# syntax=docker/dockerfile:1` (or pinned minimum version). |
| `exec: "./start.sh": permission denied` | Host checkout lacked `+x` bit (common on Windows) or `--chmod` was omitted. | Inspect mode via `docker run --rm <image> ls -l /app/start.sh`. | Use `COPY --chmod=0755` (BuildKit) or fix mode in Git (`git update-index --chmod=+x`). |
| Dependency `RUN` step re-runs on every source edit | Broad `COPY . .` placed before `pip install` / `npm ci`. | Inspect Dockerfile instruction order and build logs. | Copy lockfiles/manifests (`requirements.txt`, `package*.json`) first, install deps, then copy source. |

### 7.1 Diagnostic Decision Tree

```mermaid
flowchart TD
    A["COPY Failure or Unexpected Image Contents"] --> B{"Did failure occur at<br/>build time or runtime?"}

    B -- "Build Time" --> C{"Inspect Error Message"}
    C -- "'outside the build context'" --> C1["Widen context root (-f sub/Dockerfile .)<br/>or use BuildKit --build-context"]
    C -- "'not found' / 'excluded'" --> C2{"Is path in .dockerignore<br/>or missing from --from stage?"}
    C2 -- "Build context" --> C2A["Check .dockerignore last-matching rule<br/>and verify path from context root '/'"]
    C2 -- "--from stage" --> C2B["Remember --from ignores stage WORKDIR;<br/>use full path from stage root '/'"]
    C -- "'must end with a /'" --> C3["Append trailing '/' to &lt;dest&gt;<br/>for multi-source or glob copies"]
    C -- "'no such user' / '--link' lookup" --> C4["Create user prior to COPY or use<br/>numeric --chown=UID:GID (required for --link)"]
    C -- "'requires BuildKit'" --> C5["Build with BuildKit/Buildx and set<br/># syntax=docker/dockerfile:1"]

    B -- "Runtime" --> D{"Inspect Container Symptom"}
    D -- "Files flattened in WORKDIR" --> D1["Change 'COPY dir/ .' to 'COPY dir/ ./dir/'<br/>to preserve folder name"]
    D -- "Permission denied (execute)" --> D2["Check mode: use COPY --chmod=0755<br/>or commit +x bit in Git"]
    D -- "Permission denied (write)" --> D3["Verify --chown UID:GID matches USER<br/>and writable data subdirs exist"]
    D -- "Cache misses on source edit" --> D4["Move manifest COPY + install RUN<br/>above volatile source COPY"]

    style A fill:#881337,stroke:#e11d48,stroke-width:2px,color:#fff
    style C1 fill:#064e3b,stroke:#10b981,stroke-width:2px,color:#fff
    style C2A fill:#064e3b,stroke:#10b981,stroke-width:2px,color:#fff
    style C2B fill:#064e3b,stroke:#10b981,stroke-width:2px,color:#fff
    style C3 fill:#064e3b,stroke:#10b981,stroke-width:2px,color:#fff
    style C4 fill:#064e3b,stroke:#10b981,stroke-width:2px,color:#fff
    style C5 fill:#064e3b,stroke:#10b981,stroke-width:2px,color:#fff
    style D1 fill:#064e3b,stroke:#10b981,stroke-width:2px,color:#fff
    style D2 fill:#064e3b,stroke:#10b981,stroke-width:2px,color:#fff
    style D3 fill:#064e3b,stroke:#10b981,stroke-width:2px,color:#fff
    style D4 fill:#064e3b,stroke:#10b981,stroke-width:2px,color:#fff
```

*Figure 3: Structured decision tree for diagnosing `COPY` build errors, missing files, permission failures, and cache invalidation.*

---

## 8. Architectural Knowledge Check

Test your understanding of `COPY` internals with these four engineering scenarios:

<details>
<summary><strong>Scenario 1: Given <code>WORKDIR /app</code> and a local directory <code>src/api/server.py</code>, what is the exact difference between <code>COPY src/ .</code>, <code>COPY src/ ./src/</code>, and <code>COPY src/api/server.py /app/server</code>?</strong></summary>

<br>

**Answer:**
1. `COPY src/ .` copies the **contents** of `src/` directly into `WORKDIR` (`/app`), producing `/app/api/server.py` (no `/app/src/` folder is created, and trailing `/` on `src/` is disregarded).
2. `COPY src/ ./src/` places the contents inside `/app/src/`, producing `/app/src/api/server.py`.
3. `COPY src/api/server.py /app/server` checks whether `/app/server` already exists as a directory. If `/app/server` does not exist (and has no trailing `/`), the single source file is renamed to the regular file `/app/server`. If `/app/server` already exists as a directory, the file lands inside it at `/app/server/server.py`.

</details>

<br>

<details>
<summary><strong>Scenario 2: A project's <code>.dockerignore</code> contains <code>logs/</code> followed by <code>!logs/keep.log</code>, and the Dockerfile runs <code>COPY . /app/</code> alongside <code>COPY --from=builder /build/logs/debug.log /app/</code>. Which log files reach <code>/app/</code>?</strong></summary>

<br>

**Answer:**
Both `/app/logs/keep.log` (from the build context) and `/app/debug.log` (from `builder`) reach `/app/`:
1. **Build context (`.dockerignore`):** Docker evaluates `.dockerignore` rules sequentially and applies the **last matching rule**. Because `!logs/keep.log` appears *after* `logs/`, `keep.log` is re-included while other files under `logs/` remain excluded. (Had `logs/` been placed *after* `!logs/keep.log`, `keep.log` would have been excluded.)
2. **Multi-stage `--from=builder`:** `.dockerignore` applies **only** to the client build context, never to files produced inside earlier build stages. Thus `/build/logs/debug.log` is copied unconditionally into `/app/debug.log`.

</details>

<br>

<details>
<summary><strong>Scenario 3: An engineer adds <code>USER 1000</code>, then runs <code>COPY .env /app/.env</code>, <code>RUN ./setup.sh && rm /app/.env</code>, and <code>RUN chown -R 1000:1000 /app</code>. Identify the three distinct architectural flaws in this sequence.</strong></summary>

<br>

**Answer:**
1. **Ownership Ignore & Failure:** `COPY` ignores active `USER 1000` and writes `/app/.env` owned by `0:0` (`root:root`). Furthermore, because `USER 1000` is already active, the subsequent `RUN chown -R 1000:1000 /app` fails with `Operation not permitted` (non-root UID 1000 cannot `chown` root-owned files).
2. **Copy-on-Write Layer Bloat:** Even if `RUN chown -R` had executed as `root`, mutating ownership after `COPY` forces `overlayfs` to copy up every touched file into a second filesystem layer, inflating logical image layers instead of setting ownership atomically with `COPY --chown=1000:1000`.
3. **Permanent Secret Leak:** `rm /app/.env` in a later `RUN` instruction only creates a whiteout entry hiding `.env` at runtime; the `.env` file bytes remain permanently stored inside the earlier `COPY` layer tarball. Build-time credentials should instead use `RUN --mount=type=secret` (without writing or printing the secret).

</details>

<br>

<details>
<summary><strong>Scenario 4: In a multi-stage Dockerfile, Stage 1 declares <code>WORKDIR /build</code> and generates <code>/build/dist/app</code>. Stage 2 declares <code>WORKDIR /app</code> and runs <code>COPY --from=builder dist/app .</code>, failing with <code>file does not exist</code>. Why, and when would adding <code>--link</code> to a <code>COPY --chown=appuser:appuser</code> fail?</strong></summary>

<br>

**Answer:**
1. **`--from` Source Root Independence:** `COPY --from=builder` always resolves source paths relative to the **root (`/`)** of `builder`'s filesystem, completely ignoring `builder`'s `WORKDIR /build`. Because `dist/app` resolves to `/dist/app` instead of `/build/dist/app`, the copy fails. The fix is `COPY --from=builder /build/dist/app .` (which places the binary at `/app/app` using Stage 2's `WORKDIR`).
2. **`--link` + Named `--chown` Limitation:** `COPY --link` constructs an isolated, parent-less layer merged via snapshot rebasing, so it has no access to the base stage's `/etc/passwd` or `/etc/group` at copy time. Passing a named user (`--chown=appuser:appuser`) fails (`--chown=appuser:appuser: user and group names can't be resolved when used with --link, use numeric uid[:gid] instead`); numeric IDs (`--chown=1000:1000`) must be used instead.

</details>

---

## 9. Key Engineering Takeaways & Next Steps

1. **Trailing slashes behave asymmetrically:** Source trailing slashes on directories are disregarded (`COPY src /app/` and `COPY src/ /app/` both copy contents), whereas destination trailing slashes enforce directory placement and are required by the Dockerfile specification for multi-source copies (always terminate multi-source destinations with an explicit `/`).
2. **Source and destination use different anchors:** `WORKDIR` anchors relative `<dest>` paths only; `<src>` always resolves from the build context root or the `--from` stage/image root (`/`).
3. **`.dockerignore` obeys last-matching-rule ordering:** Place `!` negation lines *after* broad exclusions, and remember `.dockerignore` never filters `COPY --from`.
4. **`COPY` defaults to `0:0` and ignores `USER`:** Use atomic `COPY --chown` (numeric `UID:GID` for portability and `--link`) and BuildKit `COPY --chmod` to avoid Copy-on-Write layer duplication from `RUN chown`/`chmod`.
5. **Cache keys ignore `mtime`:** Order stable dependency manifests ahead of volatile application source, and rely on content/metadata hashing rather than timestamps.
6. **Never `COPY` secrets into image layers:** `RUN rm` cannot remove data from earlier OCI layer tarballs; use `RUN --mount=type=secret` for build-time credentials.

---

### What's Next: The `ADD` Instruction

When do you legitimately need archive auto-extraction or remote URL fetching beyond straightforward file copying? In [Chapter 04: The ADD Instruction](04-add-instruction.md), we examine `ADD`'s additional semantics, cache implications, and why `COPY` remains the safer default.
