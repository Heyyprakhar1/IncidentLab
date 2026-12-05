# Chapter 21 — Layer Caching Internals

## 1. Layer Caching — Overview and Engineering Mental Model

Fast container builds are won or lost before a single compiler, package manager, or test runner executes: they are governed by how **BuildKit** hashes **Low-Level Builder (LLB)** vertices, resolves cached filesystem snapshots, propagates cache invalidations through a **directed acyclic graph (DAG)**, isolates non-image state in persistent cache mounts, and exchanges content-addressed cache artifacts across remote CI runners.

When engineers say "Docker cached the layer," they frequently collapse two distinct subsystems into a single concept:

| Subsystem | Scope & Location | Primary Identifier | Lifetime & Visibility |
| :--- | :--- | :--- | :--- |
| **OCI Image Layers** | Final exported image `rootfs` stored in the image store (`io.containerd.snapshotter.v1` / registry) | DiffID (`tar` digest) and compressed Blob Digest (`tar+gzip` / `zstd`) | Shipped to production hosts; directly contributes to pull size and attack surface |
| **BuildKit Build Cache** | Internal builder metadata, intermediate stage snapshots, source trees, and `exec.cachemount` directories | Content-addressed vertex cache keys and BuildKit cache records | Lives inside BuildKit on the builder host (or exported via `--cache-to`); invisible in the final image unless copied into a layer |

This distinction explains three common production surprises:

1. **Cached intermediate stages do not bloat final runtime images.** A `builder` stage can produce gigabytes of cached artifacts across twenty steps while a clean `COPY --from=builder` into a slim runtime stage produces a small final image. Build cache consumption lives on the builder (`docker buildx du`), not inside the pushed production image manifest.
2. **`RUN rm` in a later layer does not shrink prior cached layers.** Each `RUN` commit records an immutable filesystem diff against its parent snapshot. Deleting a temporary file in a subsequent `RUN` creates a whiteout entry on top of the earlier layer; it neither shrinks the earlier cached layer nor erases sensitive bytes from OCI history.
3. **Cache invalidation flows from graph inputs, not human intent.** BuildKit (`v0.26.2` in this environment) does not guess whether a change in an `ARG`, a file permission bit (`chmod`), or an upstream `RUN` command materially alters your binary. Unless decoupled explicitly (with multi-stage boundaries, `COPY --link`, cache mounts, or secret mounts), altering any input in a vertex's dependency chain forces every dependent vertex downstream to re-execute.

### Legacy Builder vs. BuildKit Solver Caching

| Capability | Legacy Docker Builder | Modern BuildKit (`docker buildx` / Engine `29.1.3` + `BuildKit v0.26.2`) |
| :--- | :--- | :--- |
| **Execution Model** | Strict linear top-to-bottom instruction evaluation | Content-addressed **LLB DAG** solved concurrently (`--mount`, multi-stage branches) |
| **Cache Matching** | Command string + parent layer chain (`ID`) | Exact vertex key lookup (**fast path**) plus output file/tree checksum convergence (**slow/result match**) |
| **Context Sensitivity** | Sent full build context tar before evaluating Dockerfile steps | Session-based selective file transfer driven by referenced `COPY` / `ADD` paths |
| **Non-Layer State** | None (everything wrote into image layers) | `RUN --mount=type=cache` (`exec.cachemount`), `secret`, `ssh`, `bind`, `tmpfs` |
| **Independent Copies** | Every `COPY` depended directly on the preceding layer's snapshot | `COPY --link` binds copied files to an empty root and attaches via fast `merging` |
| **External CI Cache** | Pulling whole previous final image (`--cache-from`) | Structured OCI cache manifests (`mode=min` / `mode=max`) over `local`, `registry`, `gha`, `inline` |

For surrounding foundations across the instruction and builder layers, see [Chapter 03 (`COPY`)](./03-copy-instruction.md), [Chapter 05 (`RUN`)](./05-run-instruction.md), [Chapter 09 (`ARG`)](./09-arg-instruction.md), [Chapter 16 (`COPY vs ADD`)](./16-copy-vs-add.md), [Chapter 17 (`Build Context`)](./17-build-context.md), [Chapter 18 (`.dockerignore`)](./18-dockerignore.md), [Chapter 19 (`Image Inspection`)](./19-image-inspection.md), and [Chapter 20 (`BuildKit`)](./20-buildkit.md).

---

## 2. Visual Cache Architecture and Resolution Lifecycle

The diagram below traces the complete lifecycle from LLB vertex definition and input hashing through solver lookup, fast/result cache resolution, invalidation cascading, `COPY --link` parent decoupling, persistent mounts, and OCI external cache export.

![Layer Cache Resolution and Invalidation Lifecycle](./assets/layer-caching/layer-cache-resolution-and-invalidation-lifecycle.svg)

### Vertex Cache Resolution and Cascade vs. `COPY --link` Decoupling

When BuildKit evaluates a build graph, every vertex either hits the fast key cache (`CACHED`), converges via deterministic content equivalence, re-executes (`DONE`) and invalidates downstream linear children, or—when using `COPY --link`—skips re-copying unchanged local files and only performs an `O(1)` filesystem `merging` operation onto the new parent snapshot.

```mermaid
flowchart TD
    V["LLB Vertex Inputs:<br/>Parent Digest + OpSpec + Input Checksums"] --> L{"Solver Cache Lookup"}
    L -->|"Exact Key Hit"| H["Fast Cache Hit (CACHED)<br/>Skip containerd spawn; bind snapshot"]
    L -->|"Key Miss"| E["Execute Op in Worker (DONE)<br/>Commit new overlayfs diff"]
    E --> R{"Downstream Consumer:<br/>Identical Artifact Bytes?"}
    R -->|"Yes (e.g. COPY --from match)"| RC["Result Convergence Hit (CACHED)<br/>Reuse downstream artifact vertex"]
    R -->|"No (Changed output digest)"| C["Linear Chain Cascade<br/>Dependent RUN / COPY vertices -> DONE"]
    U["Upstream RUN Invalidated"] -->|"Standard COPY"| C
    U -->|"COPY --link (Scratch Parent)"| M["Copy Vertex CACHED;<br/>Run Fast O(1) merging Op Only"]
```

---

## 3. Cache Identity, Inputs, and Invalidation Semantics

### What Enters a Vertex Cache Key?

Each LLB vertex in BuildKit derives its cache key recursively from four input families:

1. **Parent Snapshot Digest (`Parent`)**: The content digest of the preceding filesystem state on which the operation executes. Any layer diff change upstream alters every linear descendant's `Parent`, triggering a cascade.
2. **Operation Specification (`OpSpec`)**: Exact command string (`/bin/sh -c ...`), `WORKDIR`, `ENV` values visible to the operation, `USER`, `SHELL`, mount declarations (`type=cache,id=...,target=...`), and target flags.
3. **Materialized Source Inputs (`Inputs`)**: For `COPY` and `ADD`, BuildKit computes input hashes over file **byte contents**, **Unix permission mode bits** (such as `0644` vs `0755`), **ownership metadata** (`--chown` UID/GID), and **symlink targets**.
4. **Effective Build Arguments (`ARG`)**: Build arguments declared in the current stage enter subsequent `RUN` execution metadata in that stage.

### What BuildKit Intentionally Excludes from Local Cache Keys

Understanding what does **not** bust cache prevents wasted CI rebuilds and explains subtle security behavior:

* **Local file modification timestamps (`mtime`)**: BuildKit strips host `mtime` sensitivity from local `COPY` and `ADD` inputs (verified empirically via `touch -d "+2 hours"`: all `COPY` and `RUN` vertices stayed `CACHED`). Note that by contrast, [Chapter 16](./16-copy-vs-add.md) observed that HTTP `ADD` re-fetches remote headers/`Last-Modified` metadata while keeping downstream steps cached if bytes match.
* **Unreferenced context files and `.dockerignore` filters**: When you avoid `COPY .`, BuildKit's session transfer only pulls paths matched by active `COPY` / `ADD` vertices. Editing ignored files or unrelated context files preserves cache hits (see [Chapter 17](./17-build-context.md) and [Chapter 18](./18-dockerignore.md)).
* **Ephemeral secret and SSH mount payloads**: Files passed via `RUN --mount=type=secret` and SSH agent forwarding via `--mount=type=ssh` are intentionally excluded from vertex cache keys (see Section 4 and Lab 3).
* **Internal contents of `type=cache` directories**: BuildKit hashes the mount declaration (`id`, `target`, `sharing`, `ro`), not the arbitrary host files currently inside `exec.cachemount`.

### Empirical `ARG` Scope Nuance (Verified on `BuildKit v0.26.2`)

A frequent surprise appears with stage-scoped `ARG` declarations placed above `RUN` steps. During empirical testing on this host (`Docker 29.1.3`, `BuildKit v0.26.2`), declaring `ARG UNUSED_ARG=v1` after `COPY` steps and passing `--build-arg UNUSED_ARG=v2` produced the following vertex trace even though the `RUN` command never expanded `$UNUSED_ARG`:

* `COPY seed.txt`, `COPY app.txt`, and `COPY script.sh` above `ARG UNUSED_ARG` remained **`CACHED`**.
* Both subsequent `RUN` vertices (`RUN echo "mode=prod"...` and `RUN echo "final-step"...`) invalidated and ran **`DONE`**.

Because BuildKit records active declared `ARG` bindings in the execution environment passed to later `RUN` ops (visible in `docker history --no-trunc` as `RUN |2 BUILD_MODE=prod UNUSED_ARG=v2 /bin/sh -c ...`), declare fast-changing `ARG` variables (such as `GIT_SHA`, `BUILD_DATE`, or `APP_VERSION`) **as late as possible**—ideally only inside the final metadata stage or right above the specific step that consumes them. Keep built-in predefined proxy arguments (`HTTP_PROXY`, `HTTPS_PROXY`, `NO_PROXY`) reserved for proxy routing; as documented in [Chapter 09](./09-arg-instruction.md), BuildKit excludes predefined proxy arguments from layer cache keys and history.

### Invalidation Matrix Summary

| Trigger / Change | Directly Affected Vertex | Upstream Vertices | Downstream Linear Vertices | Observed Reason (`BuildKit v0.26.2`) |
| :--- | :--- | :--- | :--- | :--- |
| Unchanged inputs | `CACHED` | `CACHED` | `CACHED` | Identical parent + spec + inputs |
| Local `touch` (`mtime` update) | `CACHED` | `CACHED` | `CACHED` | Host `mtime` excluded from local source checksum |
| File byte edit (`COPY app.txt`) | `DONE` | `CACHED` | `DONE` cascade | Content hash altered -> new snapshot digest |
| File permission change (`chmod +x`) | `DONE` | `CACHED` | `DONE` cascade | Executable mode bit (`0644` -> `0755`) is part of input hash |
| Declared `ARG` change (used or unreferenced) | First `RUN` after `ARG` -> `DONE` | Preceding `COPY` -> `CACHED` | Downstream `RUN` -> `DONE` | Declared `ARG` enters later `RUN` execution environments |
| Secret payload rotation (`--mount=type=secret`) | `CACHED` | `CACHED` | `CACHED` | Secret contents excluded from cache key |
| Upstream `RUN` change before `COPY --link` | Upstream `RUN` -> `DONE` | `CACHED` | `COPY --link` copy vertex stays `cached: true`; only fast `LINK` merge executes | Linked copy targets scratch parent (`O(1)` merge) |

---

## 4. Dependency Graphs, Selective Reuse, and Cache Mounts

BuildKit lowers a multi-stage `Dockerfile` into a **DAG** rather than a flat single-threaded script. Two independent builder stages (`branch_a` and `branch_b`) execute concurrently, each maintaining an isolated parent chain until a consumer vertex (`COPY --from=...` or `RUN --mount=from=...`) joins them.

### Multi-Stage DAG Isolation and Persistent Mount Lifecycle

```mermaid
flowchart LR
    subgraph DAG["Multi-Stage LLB Dependency Graph"]
        direction TB
        BA["Stage branch_a<br/>COPY a.txt -> RUN cp<br/>(Remains CACHED)"]
        BB["Stage branch_b<br/>--no-cache-filter / Edit b.txt<br/>(Executes DONE)"]
        FIN["Stage final<br/>COPY --from=branch_a (CACHED)<br/>COPY --from=branch_b"]
        OUT{"Deterministic Output<br/>Digest Check"}
        BA -->|"a.out unchanged"| FIN
        BB -->|"b.out produced"| OUT
        OUT -->|"Bytes identical"| RES["Result Cache Hit:<br/>COPY --from=branch_b CACHED"]
        OUT -->|"Bytes changed"| RUN["Consumer Re-Executes:<br/>COPY --from=branch_b DONE"]
    end

    subgraph MOUNTS["Non-Image Mount Plane (Excluded from Final RootFS)"]
        direction TB
        CM["--mount=type=cache,id=...<br/>Host exec.cachemount<br/>Survives docker rmi & edits"]
        SEC["--mount=type=secret<br/>Injected runtime file<br/>Excluded from cache keys & layers"]
    end

    DAG -.->|"Read/write artifacts"| CM
    DAG -.->|"Read auth tokens"| SEC
```

### Content Convergence vs. Selective Stage Busting (`--no-cache-filter`)

In multi-stage pipelines, you sometimes want to force a fresh test, linter, or code-generation stage to execute even though its inputs appear identical locally, without discarding slow dependency caches in sibling stages:

* **`docker build --no-cache`**: Disables solver cache lookup across **all** stages and vertices from top to bottom. Note an important empirical finding on `BuildKit v0.26.2` (`docker` driver + `containerd` snapshotter): running `--no-cache` also initialized the matched build's `exec.cachemount` cleanly (resetting `main_count` back to `1`, matching the behavior first observed in [Chapter 05](./05-run-instruction.md)), while leaving completely separate cache mount IDs untouched (`iso_count` incremented cleanly from `1` to `2`). Do not treat `--no-cache` as guaranteed to preserve an actively matched build's cache mount state across all BuildKit versions or drivers.
* **`docker build --no-cache-filter=<stage>`**: Selectively bypasses cache matching only for target stage `<stage>` (for example, `branch_b`) while keeping sibling stage `branch_a` `CACHED`.
* **Result-Based Cache Convergence**: Empirical testing demonstrated an essential BuildKit optimization: when `--no-cache-filter=branch_b` forced `branch_b` to re-run (`COPY seed.txt`, `COPY b.txt`, `RUN cp` -> `DONE`), `branch_b` produced byte-identical `/b/b.out`. Downstream `[final 4/5] COPY --from=branch_b /b/b.out /out/b.out` and `[final 5/5] RUN cat ...` hit **`CACHED`**! BuildKit verified the exported artifact's content checksum against its prior output digest and short-circuited the remaining consumer pipeline. Only when `/b/b.out` actually changed (`beta-1` -> `beta-2`) did `[final 4/5]` and `[final 5/5]` transition to `DONE`.

### Parent Decoupling with `COPY --link`

Normally, `COPY a.txt /regular.txt` attaches its diff onto whatever filesystem snapshot came immediately before it (`Parent`). If an earlier `RUN` step changes (for instance, `RUN echo "parent=$SEED"`), `COPY a.txt` must re-execute (`DONE`) because its parent snapshot digest changed—even though `a.txt` is identical!

Adding `--link` (`COPY --link b_link.txt /linked.txt`) alters the LLB graph:

* BuildKit lowers `COPY --link` into two distinct graph vertices (directly observable via `--progress=rawjson`):
  1. `[4/4] COPY --link ...` uses an **empty root (`scratch`)** as its parent instead of the preceding `RUN` snapshot. When upstream `RUN` changes, this copy vertex keeps **`cached: true`**.
  2. `[4/4] LINK COPY --link ...` executes a lightweight `O(1)` filesystem merge (often logged as `merging 0.0s done` in `--progress=plain` when measurable) attaching that cached linked layer onto the updated parent snapshot, while `docker image inspect` confirms the linked layer's OCI `RootFS.Layers` diffID remains identical across both builds.
* **Caveats**: Linking skips reading `/etc/passwd` and `/etc/group` from previous layers, so named `--chown=appuser:appgroup` fails unless numeric IDs (`--chown=1000:1000`) are supplied (as documented in [Chapter 03](./03-copy-instruction.md) and [Chapter 16](./16-copy-vs-add.md)). Overwriting symlinks or non-directory paths from earlier layers also differs from standard `COPY` semantics.

### Persistent Cache Mounts (`--mount=type=cache`)

Package managers (`apt`, `apk`, `pip`, `npm`, `cargo`, `go build`) maintain hot local caches to avoid re-downloading and recompiling unchanged dependencies when a lockfile or compiler flag changes.

* **Out-of-Image Storage**: `RUN --mount=type=cache,id=...,target=...` mounts a host-managed `exec.cachemount` directory only during execution of that `RUN` vertex. Files written inside `target=` **never enter the committed image layer** and persist across both instruction invalidations (`main_count` incrementing `1 -> 2` when `CACHE_STEP` changed) and `docker rmi` of the resulting image.
* **Locking / Concurrency (`sharing=`)**:
  * `shared` (default): Multiple concurrent builds/stages can read and write the cache directory simultaneously; use only when the package manager supports concurrent lockfiles (e.g., `gomod`, `npm` >= v7) or isolate `id=` cleanly.
  * `locked`: Serializes access to the cache directory with a BuildKit mutex (safer for legacy `apt`/RPM databases that corrupt under parallel writes).
  * `private`: Spawns an isolated temporary copy/new cache directory if a concurrent holder already owns the lock.
* **Cache Mount Scopes (`id=`)**: Explicitly set `id=` when targeting toolchains (`id=go-build`, `id=pip-wheel`) so distinct projects or target architectures share or isolate caches intentionally (`id=cargo-$TARGETARCH`).

### Ephemeral Secret Exclusion (`--mount=type=secret`)

Rotating an API credential passed via `--secret id=api_key,src=...` must never invalidate build caches by leaking into image layer diffs or cache keys:

* Empirical verification (`BuildKit v0.26.2`) proved that changing `secret.txt` from 15 bytes to 32 bytes while keeping Dockerfile inputs unchanged kept `RUN --mount=type=secret` completely **`CACHED`** (`secret_bytes` remained `15` until an explicit build arg `SEC_STEP=2`—placed **after** the upstream `type=cache` `RUN` so `ARG` stage scoping did not bust upstream steps—re-triggered the secret vertex cleanly, updating `secret_bytes=32` while `main_count` stayed `2`).
* Inspecting `docker history --no-trunc` confirmed zero secret payload bytes appeared in command metadata or layer commits, and runtime container filesystem checks confirmed `/run/secrets/api_key` did not persist in the exported image.

---

## 5. External Cache, CI/CD, Security, and Production Optimization

In ephemeral CI/CD pipelines (where each job starts with an empty worker disk), BuildKit's internal local cache disappears at job completion unless exported with `--cache-to` and restored with `--cache-from`.

### OCI External Cache Structure & Backends

When exporting build cache with `--cache-to type=local,dest=...`, BuildKit writes an OCI-layout artifact containing:

* `oci-layout` and `index.json` pointing to a cache manifest (`application/vnd.oci.image.manifest.v1+json`)
* Cache configuration blob (`application/vnd.buildkit.cacheconfig.v0`) encoding the LLB DAG records and cache links
* Layer content blobs (`application/vnd.oci.image.layer.v1.tar+gzip` or `zstd`)

#### Cache Backend Support Matrix

| Backend (`type=`) | `mode=min` vs `mode=max` | `docker` Driver (Traditional Graph Driver) | `docker` Driver + `containerd` Store (`io.containerd.snapshotter.v1`) | `docker-container` / Remote Drivers | Primary Use Case |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`inline`** | **`min` only** | Supported (exported images) | Supported | Supported | Zero-extra-artifact caching embedded directly inside pushed image config |
| **`registry`** | `min` and `max` | Not supported | Supported | Supported | Recommended for multi-runner CI with remote container registries |
| **`local`** | `min` and `max` | Not supported | **Supported (Verified locally)** | Supported | CI workspace directory caching or artifact inspection (`--cache-to type=local`) |
| **`gha`** | `min` and `max` | Not supported | Supported | Supported | GitHub Actions native cache API integration |
| **`s3` / `azblob`** | `min` and `max` | Requires `docker-container` | Requires `docker-container` | Supported | Object-store remote build cache without registry write amplification |

#### Understanding `mode=min` vs. `mode=max`

* **`mode=min` (default)**: Exports only layers belonging directly to the final exported result stage (`runtime`). Intermediate stages (`builder` compiler toolchains and unused test stages) are omitted. On Lab 4's two-stage Dockerfile (`builder` + `runtime`), `mode=min` exported **4 cache-manifest layer entries (`6` blob files total)**. In a CI pipeline rebuilt on a fresh runner, `mode=min` still causes cache misses inside the `builder` stage whenever source code changes!
* **`mode=max`**: Exports **all** layers across intermediate stages and build steps (`builder` dependencies, toolchain installs, intermediate compilations). On the exact same Dockerfile, `mode=max` exported **9 cache-manifest layer entries (`11` blob files total)**. Always use `mode=max` when caching multi-stage builds on ephemeral CI runners.

> [!IMPORTANT]
> **Single-Builder Testing Caveat**: On a persistent local `docker` builder host, running `--cache-to type=local,dest=...` writes build records both to the exported local directory *and* into BuildKit's internal daemon store on that builder. Passing `--cache-from type=local,src=...` back into that same builder exercises manifest import resolution (`#7 importing cache manifest from local:...`), but does **not** prove external-only cache reuse independently of local daemon records unless evaluated on a cold isolated builder instance (a dedicated ephemeral `docker-container` builder or fresh CI runner).

### Production Optimization Playbook

1. **Order from Least-Volatile to Most-Volatile**: Place base image (`FROM`), OS packages, and runtime toolchains at the top; `COPY` dependency manifests (`package-lock.json`, `go.mod`, `requirements.txt`) next; execute dependency installation (`RUN` + optional `--mount=type=cache`); and `COPY` frequently changing application source code last.
2. **Never `COPY .` Before Manifest Installation (and Keep Exports Outside Context)**:
   * Empirical measurements demonstrated two costly penalties together: placing `COPY . /app` early forces dependency resolution to re-run whenever `app.txt` changes, and accidentally creating build artifacts or `--cache-to` directories inside the build context inflated the context transfer from **`86 B`** (`Dockerfile.opt` with selective `COPY`) to **`7.28 MB`** (`Dockerfile.unopt` with `COPY .`)! Always store `--cache-to` outputs outside the build context and use `.dockerignore` aggressively.
3. **Respect BuildKit Garbage Collection (GC) Policies**: BuildKit reclaims unused records automatically (`docker buildx du --verbose`) according to builder rules (on this host: Rule `#0` retains `source.local`, `exec.cachemount`, and `source.git.checkout` for `48h` up to `658.9 MiB`, while broad Rules `#1`–`#3` enforce free-space/reserved targets). Monitor active disk pressure instead of relying blindly on `docker system prune` in shared environments.
4. **Harden Cache Security Boundaries**: Never write credentials into image layers, `ENV`, or `ARG`. Use `RUN --mount=type=secret`, segregate untrusted PR builds from production release cache namespaces (`--cache-to` / `type=cache,id=`), and treat shared CI caches as a potential supply-chain tampering surface (`registry` cache verification + immutable base digests).

---

## 6. Hands-on Engineering Laboratories

Every laboratory below is completely self-contained inside `/tmp`, creates unique image tags and workspace directories cleaned via `trap`, protects pre-existing host resources untouched, enforces a strict `2.5 GiB` root filesystem floor, and prints an unambiguous pass marker upon verification.

### Lab 1 — Cache Identity & Invalidation Matrix (`mtime`, `chmod`, Content, and `ARG` Scope)

Empirically verify exactly which file, metadata, and `ARG` mutations invalidate BuildKit vertices on this host and which preserve `CACHED`.

```bash
#!/usr/bin/env bash
set -euo pipefail

BASE_IMG="alpine:3.20@sha256:d9e853e87e55526f6b2917df91a2115c36dd7c696a35be12163d44e6e2a4b6bc"
SYNTAX_LINE="# syntax=docker/dockerfile:1.20@sha256:26147acbda4f14c5add9946e2fd2ed543fc402884fd75146bd342a7f6271dc1d"
RUN_ID="l1-$(date +%s)-$$"
TAG="ch21-lab1:$RUN_ID"
WORK_DIR=$(mktemp -d "/tmp/ch21-lab1-XXXXXX")
LOG_DIR=$(mktemp -d "/tmp/ch21-lab1-logs-XXXXXX")

cleanup() {
  local rc=0
  docker rmi "$TAG" >/dev/null 2>&1 || true
  rm -rf "$WORK_DIR" "$LOG_DIR" || rc=1
  return "$rc"
}

on_exit() {
  local rc=$?
  set +e
  cleanup
  local cleanup_rc=$?
  if [ "$rc" -ne 0 ]; then
    exit "$rc"
  fi
  if [ "$cleanup_rc" -ne 0 ]; then
    exit "$cleanup_rc"
  fi
}
trap on_exit EXIT

AVAIL_ROOT=$(df -PB1 / | awk 'NR==2 {print $4}')
AVAIL_TMP=$(df -PB1 /tmp | awk 'NR==2 {print $4}')
[ "$AVAIL_ROOT" -ge 2684354560 ] || { echo "ERROR: root filesystem below 2.5 GiB floor ($AVAIL_ROOT)" >&2; exit 1; }
[ "$AVAIL_TMP" -ge 104857600 ] || { echo "ERROR: /tmp below 100 MiB floor ($AVAIL_TMP)" >&2; exit 1; }

assert_vertex() {
  local logfile="$1" pattern="$2" expected="$3"
  python3 - "$logfile" "$pattern" "$expected" <<'PY_EOF'
import re, sys
log_path, pattern, expected = sys.argv[1:4]
text = open(log_path, encoding="utf-8", errors="replace").read()
vertices = {}
for line in text.splitlines():
    m = re.match(r'^#(\d+)\s+(.*)$', line)
    if m:
        vertices.setdefault(m.group(1), []).append(m.group(2))

matches = []
for vid, lines in vertices.items():
    if any(pattern in ln for ln in lines):
        matches.append((vid, lines))

assert len(matches) == 1, f"Expected 1 vertex matching {pattern!r}, found {len(matches)}: {matches}"
vid, lines = matches[0]
joined = "\n".join(lines)
if expected == "CACHED":
    assert any(ln == "CACHED" for ln in lines), f"Vertex #{vid} ({pattern}) expected CACHED, got:\n{joined}"
elif expected == "DONE":
    assert not any(ln == "CACHED" for ln in lines) and any(ln.startswith("DONE ") for ln in lines), (
        f"Vertex #{vid} ({pattern}) expected fresh DONE (not CACHED), got:\n{joined}"
    )
else:
    raise AssertionError(f"Unsupported expected state: {expected}")
print(f"OK [{expected}] -> #{vid} matches {pattern!r}")
PY_EOF
}

printf '%s\n' "$RUN_ID" > "$WORK_DIR/seed.txt"
printf 'app-payload-v1\n' > "$WORK_DIR/app.txt"
printf '#!/bin/sh\necho ok\n' > "$WORK_DIR/script.sh"
chmod 0644 "$WORK_DIR/script.sh"

cat <<DF_EOF > "$WORK_DIR/Dockerfile"
$SYNTAX_LINE
FROM $BASE_IMG
WORKDIR /work
COPY seed.txt /work/seed.txt
COPY app.txt /work/app.txt
COPY script.sh /work/script.sh
ARG BUILD_MODE=prod
ARG UNUSED_ARG=v1
RUN echo "mode=\$BUILD_MODE" > /work/mode.txt && cat /work/app.txt >> /work/mode.txt
RUN echo "final-step" > /work/final.txt
DF_EOF

echo "=== Build 1: Cold build for RUN_ID=$RUN_ID ==="
docker build --progress=plain -t "$TAG" "$WORK_DIR" > "$LOG_DIR/b1_init.log" 2>&1
assert_vertex "$LOG_DIR/b1_init.log" "COPY seed.txt /work/seed.txt" "DONE"
assert_vertex "$LOG_DIR/b1_init.log" "COPY app.txt /work/app.txt" "DONE"
assert_vertex "$LOG_DIR/b1_init.log" "COPY script.sh /work/script.sh" "DONE"
assert_vertex "$LOG_DIR/b1_init.log" "RUN echo \"mode=" "DONE"

echo "=== Build 2: Unchanged rebuild ==="
docker build --progress=plain -t "$TAG" "$WORK_DIR" > "$LOG_DIR/b2_unchanged.log" 2>&1
assert_vertex "$LOG_DIR/b2_unchanged.log" "COPY app.txt /work/app.txt" "CACHED"
assert_vertex "$LOG_DIR/b2_unchanged.log" "RUN echo \"final-step\"" "CACHED"

echo "=== Build 3: Local host mtime touch (must remain CACHED) ==="
touch -d "+2 hours" "$WORK_DIR/app.txt"
docker build --progress=plain -t "$TAG" "$WORK_DIR" > "$LOG_DIR/b3_mtime.log" 2>&1
assert_vertex "$LOG_DIR/b3_mtime.log" "COPY app.txt /work/app.txt" "CACHED"
assert_vertex "$LOG_DIR/b3_mtime.log" "RUN echo \"final-step\"" "CACHED"

echo "=== Build 4: Declared-but-unreferenced ARG change (busts downstream RUN, preserves COPY) ==="
docker build --progress=plain --build-arg UNUSED_ARG=v2 -t "$TAG" "$WORK_DIR" > "$LOG_DIR/b4_unused_arg.log" 2>&1
assert_vertex "$LOG_DIR/b4_unused_arg.log" "COPY script.sh /work/script.sh" "CACHED"
assert_vertex "$LOG_DIR/b4_unused_arg.log" "RUN echo \"mode=" "DONE"
assert_vertex "$LOG_DIR/b4_unused_arg.log" "RUN echo \"final-step\"" "DONE"

echo "=== Build 5: Permission change chmod +x on script.sh (busts COPY script.sh + downstream RUN) ==="
chmod 0755 "$WORK_DIR/script.sh"
docker build --progress=plain -t "$TAG" "$WORK_DIR" > "$LOG_DIR/b5_chmod.log" 2>&1
assert_vertex "$LOG_DIR/b5_chmod.log" "COPY app.txt /work/app.txt" "CACHED"
assert_vertex "$LOG_DIR/b5_chmod.log" "COPY script.sh /work/script.sh" "DONE"
assert_vertex "$LOG_DIR/b5_chmod.log" "RUN echo \"mode=" "DONE"

echo "=== Build 6: Byte edit on app.txt (cascades through COPY script.sh and downstream RUN) ==="
printf 'app-payload-v2\n' > "$WORK_DIR/app.txt"
docker build --progress=plain -t "$TAG" "$WORK_DIR" > "$LOG_DIR/b6_content.log" 2>&1
assert_vertex "$LOG_DIR/b6_content.log" "COPY seed.txt /work/seed.txt" "CACHED"
assert_vertex "$LOG_DIR/b6_content.log" "COPY app.txt /work/app.txt" "DONE"
assert_vertex "$LOG_DIR/b6_content.log" "COPY script.sh /work/script.sh" "DONE"
assert_vertex "$LOG_DIR/b6_content.log" "RUN echo \"final-step\"" "DONE"

if ! cleanup; then
  echo "ERROR: Lab 1 cleanup failed" >&2
  exit 1
fi
echo "CH21_LAB1_PASS"
```

---

### Lab 2 — Multi-Stage DAG Isolation, `--no-cache-filter`, Result Convergence, and `COPY --link`

Demonstrate parallel DAG isolation, deterministic result-based caching under `--no-cache-filter`, and zero-recopy `merging` behavior with `COPY --link`.

```bash
#!/usr/bin/env bash
set -euo pipefail

BASE_IMG="alpine:3.20@sha256:d9e853e87e55526f6b2917df91a2115c36dd7c696a35be12163d44e6e2a4b6bc"
SYNTAX_LINE="# syntax=docker/dockerfile:1.20@sha256:26147acbda4f14c5add9946e2fd2ed543fc402884fd75146bd342a7f6271dc1d"
RUN_ID="l2-$(date +%s)-$$"
TAG_DAG="ch21-lab2-dag:$RUN_ID"
TAG_LINK1="ch21-lab2-link1:$RUN_ID"
TAG_LINK2="ch21-lab2-link2:$RUN_ID"
WORK_DIR=$(mktemp -d "/tmp/ch21-lab2-XXXXXX")
LOG_DIR=$(mktemp -d "/tmp/ch21-lab2-logs-XXXXXX")

cleanup() {
  local rc=0
  docker rmi "$TAG_DAG" "$TAG_LINK1" "$TAG_LINK2" >/dev/null 2>&1 || true
  rm -rf "$WORK_DIR" "$LOG_DIR" || rc=1
  return "$rc"
}

on_exit() {
  local rc=$?
  set +e
  cleanup
  local cleanup_rc=$?
  if [ "$rc" -ne 0 ]; then
    exit "$rc"
  fi
  if [ "$cleanup_rc" -ne 0 ]; then
    exit "$cleanup_rc"
  fi
}
trap on_exit EXIT

AVAIL_ROOT=$(df -PB1 / | awk 'NR==2 {print $4}')
AVAIL_TMP=$(df -PB1 /tmp | awk 'NR==2 {print $4}')
[ "$AVAIL_ROOT" -ge 2684354560 ] || { echo "ERROR: root filesystem below 2.5 GiB floor ($AVAIL_ROOT)" >&2; exit 1; }
[ "$AVAIL_TMP" -ge 104857600 ] || { echo "ERROR: /tmp below 100 MiB floor ($AVAIL_TMP)" >&2; exit 1; }

assert_vertex_mode() {
  local logfile="$1" pattern="$2" expected="$3"
  python3 - "$logfile" "$pattern" "$expected" <<'PY_EOF'
import re, sys
log_path, pattern, expected = sys.argv[1:4]
text = open(log_path, encoding="utf-8", errors="replace").read()
vertices = {}
for line in text.splitlines():
    m = re.match(r'^#(\d+)\s+(.*)$', line)
    if m:
        vertices.setdefault(m.group(1), []).append(m.group(2))

matches = [(vid, lines) for vid, lines in vertices.items() if any(pattern in ln for ln in lines)]
assert len(matches) == 1, f"Expected 1 vertex matching {pattern!r}, found {len(matches)}: {matches}"
vid, lines = matches[0]
joined = "\n".join(lines)
if expected == "CACHED":
    assert any(ln == "CACHED" for ln in lines), f"#{vid} ({pattern}) expected CACHED:\n{joined}"
elif expected == "DONE":
    assert not any(ln == "CACHED" for ln in lines) and any(ln.startswith("DONE ") for ln in lines), (
        f"#{vid} ({pattern}) expected DONE:\n{joined}"
    )
else:
    raise AssertionError(f"Unsupported mode: {expected}")
print(f"OK [{expected}] -> #{vid} matches {pattern!r}")
PY_EOF
}

printf '%s\n' "$RUN_ID" > "$WORK_DIR/seed.txt"
printf 'alpha-%s-v1\n' "$RUN_ID" > "$WORK_DIR/a.txt"
printf 'beta-%s-v1\n' "$RUN_ID" > "$WORK_DIR/b.txt"

cat <<DF_EOF > "$WORK_DIR/Dockerfile.dag"
$SYNTAX_LINE
FROM $BASE_IMG AS branch_a
WORKDIR /a
COPY seed.txt /a/seed.txt
COPY a.txt /a/a.txt
RUN cp /a/a.txt /a/a.out

FROM $BASE_IMG AS branch_b
WORKDIR /b
COPY seed.txt /b/seed.txt
COPY b.txt /b/b.txt
RUN cp /b/b.txt /b/b.out

FROM $BASE_IMG AS final
WORKDIR /out
COPY --from=branch_a /a/a.out /out/a.out
COPY --from=branch_b /b/b.out /out/b.out
RUN cat /out/a.out /out/b.out > /out/all.out
DF_EOF

echo "=== Part A: DAG Initial + --no-cache-filter Result Convergence ==="
docker build --progress=plain -f "$WORK_DIR/Dockerfile.dag" -t "$TAG_DAG" "$WORK_DIR" > "$LOG_DIR/dag1.log" 2>&1
assert_vertex_mode "$LOG_DIR/dag1.log" "[branch_a 5/5] RUN cp" "DONE"
assert_vertex_mode "$LOG_DIR/dag1.log" "[branch_b 5/5] RUN cp" "DONE"
assert_vertex_mode "$LOG_DIR/dag1.log" "[final 5/5] RUN cat" "DONE"

docker build --progress=plain --no-cache-filter=branch_b -f "$WORK_DIR/Dockerfile.dag" -t "$TAG_DAG" "$WORK_DIR" > "$LOG_DIR/dag2_ncf.log" 2>&1
assert_vertex_mode "$LOG_DIR/dag2_ncf.log" "[branch_a 5/5] RUN cp" "CACHED"
assert_vertex_mode "$LOG_DIR/dag2_ncf.log" "[branch_b 5/5] RUN cp" "DONE"
assert_vertex_mode "$LOG_DIR/dag2_ncf.log" "[final 3/5] COPY --from=branch_a" "CACHED"
assert_vertex_mode "$LOG_DIR/dag2_ncf.log" "[final 4/5] COPY --from=branch_b" "CACHED"
assert_vertex_mode "$LOG_DIR/dag2_ncf.log" "[final 5/5] RUN cat" "CACHED"

echo "=== Part B: Edit branch_b input -> isolates branch_a, updates final consumer ==="
printf 'beta-%s-v2\n' "$RUN_ID" > "$WORK_DIR/b.txt"
docker build --progress=plain -f "$WORK_DIR/Dockerfile.dag" -t "$TAG_DAG" "$WORK_DIR" > "$LOG_DIR/dag3_editb.log" 2>&1
assert_vertex_mode "$LOG_DIR/dag3_editb.log" "[branch_a 5/5] RUN cp" "CACHED"
assert_vertex_mode "$LOG_DIR/dag3_editb.log" "[branch_b 5/5] RUN cp" "DONE"
assert_vertex_mode "$LOG_DIR/dag3_editb.log" "[final 3/5] COPY --from=branch_a" "CACHED"
assert_vertex_mode "$LOG_DIR/dag3_editb.log" "[final 4/5] COPY --from=branch_b" "DONE"
assert_vertex_mode "$LOG_DIR/dag3_editb.log" "[final 5/5] RUN cat" "DONE"

echo "=== Part C: Standard COPY vs COPY --link under upstream parent change ==="
printf 'linked-%s\n' "$RUN_ID" > "$WORK_DIR/b_link.txt"
cat <<DF_EOF > "$WORK_DIR/Dockerfile.link"
$SYNTAX_LINE
FROM $BASE_IMG
ARG PARENT_SEED=${RUN_ID}-1
RUN echo "parent=\$PARENT_SEED" > /parent.txt
COPY a.txt /regular.txt
COPY --link b_link.txt /linked.txt
DF_EOF

docker build --progress=plain -f "$WORK_DIR/Dockerfile.link" -t "$TAG_LINK1" "$WORK_DIR" > "$LOG_DIR/link1.log" 2>&1
docker build --progress=rawjson --build-arg "PARENT_SEED=${RUN_ID}-2" -f "$WORK_DIR/Dockerfile.link" -t "$TAG_LINK2" "$WORK_DIR" > "$LOG_DIR/link2_raw.jsonl" 2>&1

python3 - "$LOG_DIR/link2_raw.jsonl" <<'PY_EOF'
import json, sys

states = {}
for line in open(sys.argv[1], encoding="utf-8", errors="replace"):
    line = line.strip()
    if not line.startswith("{"):
        continue
    obj = json.loads(line)
    for v in obj.get("vertexes", []) or []:
        name = v.get("name", "")
        cached = bool(v.get("cached"))
        if name:
            states[name] = states.get(name, False) or cached

run_hits = [c for k, c in states.items() if 'RUN echo "parent=' in k]
reg_hits = [c for k, c in states.items() if k.endswith("COPY a.txt /regular.txt")]
copy_link_hits = [c for k, c in states.items() if k.endswith("COPY --link b_link.txt /linked.txt") and " LINK " not in k]
merge_link_hits = [c for k, c in states.items() if "LINK COPY --link b_link.txt /linked.txt" in k]

assert run_hits == [False], f"Expected upstream RUN to re-exec (cached=False), got {run_hits}"
assert reg_hits == [False], f"Expected standard COPY to re-exec (cached=False), got {reg_hits}"
assert copy_link_hits == [True], f"Expected COPY --link copy vertex cached=True, got {copy_link_hits}"
assert merge_link_hits == [False], f"Expected LINK merge vertex cached=False, got {merge_link_hits}"
print("OK: COPY a.txt re-executed (cached=False); COPY --link b_link.txt stayed cached=True + fast LINK merge")
PY_EOF

LINKED_DIFF_1=$(docker image inspect --format '{{index .RootFS.Layers 3}}' "$TAG_LINK1")
LINKED_DIFF_2=$(docker image inspect --format '{{index .RootFS.Layers 3}}' "$TAG_LINK2")
echo "LINKED_DIFF_1=$LINKED_DIFF_1"
echo "LINKED_DIFF_2=$LINKED_DIFF_2"
[ "$LINKED_DIFF_1" = "$LINKED_DIFF_2" ] || { echo "ERROR: COPY --link layer diffID changed unexpectedly" >&2; exit 1; }

if ! cleanup; then
  echo "ERROR: Lab 2 cleanup failed" >&2
  exit 1
fi
echo "CH21_LAB2_PASS"
```

---

### Lab 3 — Persistent Cache Mounts (`exec.cachemount`), `--no-cache` Behavior, and Secret Exclusion

Verify persistent `type=cache` mount accumulation, non-leakage into final image layers, empirical `--no-cache` isolation vs. an unrelated cache mount, and `--mount=type=secret` key exclusion across secret rotations.

```bash
#!/usr/bin/env bash
set -euo pipefail

BASE_IMG="alpine:3.20@sha256:d9e853e87e55526f6b2917df91a2115c36dd7c696a35be12163d44e6e2a4b6bc"
SYNTAX_LINE="# syntax=docker/dockerfile:1.20@sha256:26147acbda4f14c5add9946e2fd2ed543fc402884fd75146bd342a7f6271dc1d"
RUN_ID="l3-$(date +%s)-$$"
TAG_MAIN="ch21-lab3-main:$RUN_ID"
TAG_ISO="ch21-lab3-iso:$RUN_ID"
CACHE_MAIN="ch21-l3-main-$RUN_ID"
CACHE_ISO="ch21-l3-iso-$RUN_ID"
WORK_DIR=$(mktemp -d "/tmp/ch21-lab3-XXXXXX")
LOG_DIR=$(mktemp -d "/tmp/ch21-lab3-logs-XXXXXX")

cleanup() {
  local rc=0
  docker rmi "$TAG_MAIN" "$TAG_ISO" >/dev/null 2>&1 || true
  rm -rf "$WORK_DIR" "$LOG_DIR" || rc=1
  return "$rc"
}

on_exit() {
  local rc=$?
  set +e
  cleanup
  local cleanup_rc=$?
  if [ "$rc" -ne 0 ]; then
    exit "$rc"
  fi
  if [ "$cleanup_rc" -ne 0 ]; then
    exit "$cleanup_rc"
  fi
}
trap on_exit EXIT

AVAIL_ROOT=$(df -PB1 / | awk 'NR==2 {print $4}')
AVAIL_TMP=$(df -PB1 /tmp | awk 'NR==2 {print $4}')
[ "$AVAIL_ROOT" -ge 2684354560 ] || { echo "ERROR: root filesystem below 2.5 GiB floor ($AVAIL_ROOT)" >&2; exit 1; }
[ "$AVAIL_TMP" -ge 104857600 ] || { echo "ERROR: /tmp below 100 MiB floor ($AVAIL_TMP)" >&2; exit 1; }

printf '%s\n' "$RUN_ID" > "$WORK_DIR/seed.txt"
printf 'secret-alpha-1\n' > "$WORK_DIR/secret.txt"

cat <<'DF_EOF' > "$WORK_DIR/Dockerfile"
# syntax=docker/dockerfile:1.20@sha256:26147acbda4f14c5add9946e2fd2ed543fc402884fd75146bd342a7f6271dc1d
FROM alpine:3.20@sha256:d9e853e87e55526f6b2917df91a2115c36dd7c696a35be12163d44e6e2a4b6bc
ARG CACHE_ID
ARG CACHE_STEP=1
WORKDIR /work
COPY seed.txt /work/seed.txt
RUN --mount=type=cache,id=${CACHE_ID},target=/var/cache/main \
    set -eu; \
    c=0; [ -f /var/cache/main/count ] && c=$(cat /var/cache/main/count); \
    c=$((c + 1)); echo "$c" > /var/cache/main/count; \
    echo "main_count=$c step=$CACHE_STEP" > /work/main_count.txt
ARG SEC_STEP=1
RUN --mount=type=secret,id=api_key,target=/run/secrets/api_key \
    len=$(wc -c < /run/secrets/api_key); \
    echo "secret_bytes=$len" > /work/secret_meta.txt
DF_EOF

cat <<'DF_EOF' > "$WORK_DIR/Dockerfile.iso"
# syntax=docker/dockerfile:1.20@sha256:26147acbda4f14c5add9946e2fd2ed543fc402884fd75146bd342a7f6271dc1d
FROM alpine:3.20@sha256:d9e853e87e55526f6b2917df91a2115c36dd7c696a35be12163d44e6e2a4b6bc
ARG ISO_CACHE_ID
ARG ISO_STEP=1
WORKDIR /iso
COPY seed.txt /iso/seed.txt
RUN --mount=type=cache,id=${ISO_CACHE_ID},target=/var/cache/iso \
    set -eu; \
    c=0; [ -f /var/cache/iso/count ] && c=$(cat /var/cache/iso/count); \
    c=$((c + 1)); echo "$c" > /var/cache/iso/count; \
    echo "iso_count=$c" > /iso/iso_count.txt
DF_EOF

echo "=== Step 1: Initial main and iso builds (count=1 each) ==="
docker build --progress=plain --build-arg "CACHE_ID=$CACHE_MAIN" --secret "id=api_key,src=$WORK_DIR/secret.txt" -t "$TAG_MAIN" "$WORK_DIR" > "$LOG_DIR/m1.log" 2>&1
docker build --progress=plain --build-arg "ISO_CACHE_ID=$CACHE_ISO" -f "$WORK_DIR/Dockerfile.iso" -t "$TAG_ISO" "$WORK_DIR" > "$LOG_DIR/i1.log" 2>&1

M1=$(docker run --rm "$TAG_MAIN" cat /work/main_count.txt)
S1=$(docker run --rm "$TAG_MAIN" cat /work/secret_meta.txt)
I1=$(docker run --rm "$TAG_ISO" cat /iso/iso_count.txt)
echo "Initial -> $M1 | $S1 | $I1"
[ "$M1" = "main_count=1 step=1" ]
[ "$S1" = "secret_bytes=15" ]
[ "$I1" = "iso_count=1" ]

echo "=== Step 2: Cache mount survives image removal + invalidation (1 -> 2) ==="
docker rmi "$TAG_MAIN" >/dev/null
docker build --progress=plain --build-arg "CACHE_ID=$CACHE_MAIN" --build-arg CACHE_STEP=2 --secret "id=api_key,src=$WORK_DIR/secret.txt" -t "$TAG_MAIN" "$WORK_DIR" > "$LOG_DIR/m2.log" 2>&1
M2=$(docker run --rm "$TAG_MAIN" cat /work/main_count.txt)
echo "After rmi + CACHE_STEP=2 -> $M2"
[ "$M2" = "main_count=2 step=2" ]

echo "=== Step 3: Rotate secret payload -> vertex stays CACHED until SEC_STEP busts ==="
printf 'rotated-secret-value-longer-32b\n' > "$WORK_DIR/secret.txt"
docker build --progress=plain --build-arg "CACHE_ID=$CACHE_MAIN" --build-arg CACHE_STEP=2 --secret "id=api_key,src=$WORK_DIR/secret.txt" -t "$TAG_MAIN" "$WORK_DIR" > "$LOG_DIR/m3_rot.log" 2>&1
S_ROT=$(docker run --rm "$TAG_MAIN" cat /work/secret_meta.txt)
echo "After secret rotation without SEC_STEP change -> $S_ROT"
[ "$S_ROT" = "secret_bytes=15" ]

docker build --progress=plain --build-arg "CACHE_ID=$CACHE_MAIN" --build-arg CACHE_STEP=2 --build-arg SEC_STEP=2 --secret "id=api_key,src=$WORK_DIR/secret.txt" -t "$TAG_MAIN" "$WORK_DIR" > "$LOG_DIR/m4_bust.log" 2>&1
S_BUST=$(docker run --rm "$TAG_MAIN" cat /work/secret_meta.txt)
M_AFTER_SEC=$(docker run --rm "$TAG_MAIN" cat /work/main_count.txt)
echo "After SEC_STEP=2 -> $S_BUST | $M_AFTER_SEC"
[ "$S_BUST" = "secret_bytes=32" ]
[ "$M_AFTER_SEC" = "main_count=2 step=2" ]

echo "=== Step 4: Inspect image layer/history hygiene (no cache or secret persistence) ==="
docker run --rm "$TAG_MAIN" sh -c '[ ! -e /run/secrets/api_key ] && [ ! -e /var/cache/main/count ]'
if docker history --no-trunc "$TAG_MAIN" | grep -qE 'secret-alpha-1|rotated-secret-value-longer-32b'; then
  echo "ERROR: Secret plaintext leaked into image history" >&2
  exit 1
fi

echo "=== Step 5: Observe --no-cache on main vs. isolated iso cache mount ==="
docker build --no-cache --progress=plain --build-arg "CACHE_ID=$CACHE_MAIN" --build-arg CACHE_STEP=2 --build-arg SEC_STEP=2 --secret "id=api_key,src=$WORK_DIR/secret.txt" -t "$TAG_MAIN" "$WORK_DIR" > "$LOG_DIR/m5_nocache.log" 2>&1
M_NC=$(docker run --rm "$TAG_MAIN" cat /work/main_count.txt)
echo "Observed --no-cache on main -> $M_NC"
[ -n "$M_NC" ]

docker build --progress=plain --build-arg "ISO_CACHE_ID=$CACHE_ISO" --build-arg ISO_STEP=2 -f "$WORK_DIR/Dockerfile.iso" -t "$TAG_ISO" "$WORK_DIR" > "$LOG_DIR/i2.log" 2>&1
I2=$(docker run --rm "$TAG_ISO" cat /iso/iso_count.txt)
echo "Unrelated iso mount after main --no-cache -> $I2"
[ "$I2" = "iso_count=2" ]

if ! cleanup; then
  echo "ERROR: Lab 3 cleanup failed" >&2
  exit 1
fi
echo "CH21_LAB3_PASS"
```

---

### Lab 4 — External OCI Cache Export (`mode=min` vs. `mode=max`), Manifest Inspection, and CI/CD Optimization

Export local OCI build cache (`mode=min` vs. `mode=max`) into `/tmp` directories stored strictly outside the build context, inspect the resulting OCI cache manifests and blob counts, trace `--cache-from` manifest import resolution, and benchmark an unoptimized `COPY .` Dockerfile against manifest-first selective `COPY`.

```bash
#!/usr/bin/env bash
set -euo pipefail

BASE_IMG="alpine:3.20@sha256:d9e853e87e55526f6b2917df91a2115c36dd7c696a35be12163d44e6e2a4b6bc"
SYNTAX_LINE="# syntax=docker/dockerfile:1.20@sha256:26147acbda4f14c5add9946e2fd2ed543fc402884fd75146bd342a7f6271dc1d"
RUN_ID="l4-$(date +%s)-$$"
TAG_M="ch21-lab4-multi:$RUN_ID"
TAG_UNOPT="ch21-lab4-unopt:$RUN_ID"
TAG_OPT="ch21-lab4-opt:$RUN_ID"
WORK_BASE=$(mktemp -d "/tmp/ch21-lab4-XXXXXX")
CTX_DIR="$WORK_BASE/ctx"
EXP_MIN="$WORK_BASE/exports/min"
EXP_MAX="$WORK_BASE/exports/max"
LOG_DIR=$(mktemp -d "/tmp/ch21-lab4-logs-XXXXXX")
mkdir -p "$CTX_DIR" "$EXP_MIN" "$EXP_MAX"

cleanup() {
  local rc=0
  docker rmi "$TAG_M" "$TAG_UNOPT" "$TAG_OPT" >/dev/null 2>&1 || true
  rm -rf "$WORK_BASE" "$LOG_DIR" || rc=1
  return "$rc"
}

on_exit() {
  local rc=$?
  set +e
  cleanup
  local cleanup_rc=$?
  if [ "$rc" -ne 0 ]; then
    exit "$rc"
  fi
  if [ "$cleanup_rc" -ne 0 ]; then
    exit "$cleanup_rc"
  fi
}
trap on_exit EXIT

AVAIL_ROOT=$(df -PB1 / | awk 'NR==2 {print $4}')
AVAIL_TMP=$(df -PB1 /tmp | awk 'NR==2 {print $4}')
[ "$AVAIL_ROOT" -ge 2684354560 ] || { echo "ERROR: root filesystem below 2.5 GiB floor ($AVAIL_ROOT)" >&2; exit 1; }
[ "$AVAIL_TMP" -ge 104857600 ] || { echo "ERROR: /tmp below 100 MiB floor ($AVAIL_TMP)" >&2; exit 1; }

printf '%s\n' "$RUN_ID" > "$CTX_DIR/seed.txt"
printf 'deps=%s-1\n' "$RUN_ID" > "$CTX_DIR/manifest.txt"
printf 'app=%s-v1\n' "$RUN_ID" > "$CTX_DIR/app.txt"

cat <<DF_EOF > "$CTX_DIR/Dockerfile.multi"
$SYNTAX_LINE
FROM $BASE_IMG AS builder
WORKDIR /src
COPY seed.txt /src/seed.txt
COPY manifest.txt /src/manifest.txt
RUN echo "built-deps-\$(cat /src/manifest.txt)" > /src/deps.out
COPY app.txt /src/app.txt
RUN cat /src/deps.out /src/app.txt > /src/app.bin

FROM $BASE_IMG AS runtime
WORKDIR /app
COPY --from=builder /src/app.bin /app/app.bin
DF_EOF

echo "=== Part A: Export OCI external cache (mode=min vs mode=max) ==="
docker build --progress=plain --cache-to "type=local,dest=$EXP_MIN,mode=min" -f "$CTX_DIR/Dockerfile.multi" -t "$TAG_M" "$CTX_DIR" > "$LOG_DIR/exp_min.log" 2>&1
docker build --progress=plain --cache-to "type=local,dest=$EXP_MAX,mode=max" -f "$CTX_DIR/Dockerfile.multi" -t "$TAG_M" "$CTX_DIR" > "$LOG_DIR/exp_max.log" 2>&1

[ -f "$EXP_MIN/index.json" ] && [ -f "$EXP_MAX/index.json" ]
MIN_MANIFEST=$(jq -r '.manifests[0].digest | sub("sha256:"; "")' "$EXP_MIN/index.json")
MAX_MANIFEST=$(jq -r '.manifests[0].digest | sub("sha256:"; "")' "$EXP_MAX/index.json")

MIN_LAYERS=$(jq '.layers | length' "$EXP_MIN/blobs/sha256/$MIN_MANIFEST")
MAX_LAYERS=$(jq '.layers | length' "$EXP_MAX/blobs/sha256/$MAX_MANIFEST")
MIN_CFG_MT=$(jq -r '.config.mediaType' "$EXP_MIN/blobs/sha256/$MIN_MANIFEST")
MAX_CFG_MT=$(jq -r '.config.mediaType' "$EXP_MAX/blobs/sha256/$MAX_MANIFEST")
MIN_BLOBS=$(find "$EXP_MIN/blobs" -type f | wc -l)
MAX_BLOBS=$(find "$EXP_MAX/blobs" -type f | wc -l)

echo "mode=min -> config=$MIN_CFG_MT manifestLayers=$MIN_LAYERS blobs=$MIN_BLOBS"
echo "mode=max -> config=$MAX_CFG_MT manifestLayers=$MAX_LAYERS blobs=$MAX_BLOBS"
[ "$MIN_CFG_MT" = "application/vnd.buildkit.cacheconfig.v0" ]
[ "$MAX_CFG_MT" = "application/vnd.buildkit.cacheconfig.v0" ]
[ "$MAX_LAYERS" -gt "$MIN_LAYERS" ]
[ "$MAX_BLOBS" -gt "$MIN_BLOBS" ]

echo "=== Part B: Trace --cache-from import manifest resolution ==="
docker build --progress=plain --cache-from "type=local,src=$EXP_MAX" -f "$CTX_DIR/Dockerfile.multi" -t "$TAG_M" "$CTX_DIR" > "$LOG_DIR/imp_max.log" 2>&1
grep -q 'importing cache manifest from local:' "$LOG_DIR/imp_max.log"

echo "=== Part C: Manifest-first selective COPY vs unoptimized COPY . ==="
cat <<DF_EOF > "$CTX_DIR/Dockerfile.unopt"
$SYNTAX_LINE
FROM $BASE_IMG
WORKDIR /app
COPY . /app
RUN cat /app/manifest.txt > /app/deps.compiled
RUN cat /app/deps.compiled /app/app.txt > /app/bundle.out
DF_EOF

cat <<DF_EOF > "$CTX_DIR/Dockerfile.opt"
$SYNTAX_LINE
FROM $BASE_IMG
WORKDIR /app
COPY seed.txt manifest.txt /app/
RUN cat /app/manifest.txt > /app/deps.compiled
COPY app.txt /app/app.txt
RUN cat /app/deps.compiled /app/app.txt > /app/bundle.out
DF_EOF

docker build --progress=plain -f "$CTX_DIR/Dockerfile.unopt" -t "$TAG_UNOPT" "$CTX_DIR" > "$LOG_DIR/u1.log" 2>&1
docker build --progress=plain -f "$CTX_DIR/Dockerfile.opt" -t "$TAG_OPT" "$CTX_DIR" > "$LOG_DIR/o1.log" 2>&1

printf 'app=%s-v2\n' "$RUN_ID" > "$CTX_DIR/app.txt"
docker build --progress=plain -f "$CTX_DIR/Dockerfile.unopt" -t "$TAG_UNOPT" "$CTX_DIR" > "$LOG_DIR/u2.log" 2>&1
docker build --progress=plain -f "$CTX_DIR/Dockerfile.opt" -t "$TAG_OPT" "$CTX_DIR" > "$LOG_DIR/o2.log" 2>&1

python3 - "$LOG_DIR/u2.log" "$LOG_DIR/o2.log" <<'PY_EOF'
import re, sys
def vertex_states(path):
    vertices = {}
    for line in open(path, encoding="utf-8", errors="replace"):
        m = re.match(r'^#(\d+)\s+(.*)$', line.rstrip())
        if m:
            vertices.setdefault(m.group(1), []).append(m.group(2))
    out = {}
    for vid, lines in vertices.items():
        hdr = lines[0]
        cached = any(ln == "CACHED" for ln in lines)
        out[hdr] = "CACHED" if cached else "DONE"
    return out

u = vertex_states(sys.argv[1])
o = vertex_states(sys.argv[2])

unopt_deps = [st for k, st in u.items() if "RUN cat /app/manifest.txt" in k]
opt_deps = [st for k, st in o.items() if "RUN cat /app/manifest.txt" in k]
assert unopt_deps == ["DONE"], f"Expected unoptimized dep install to bust, got {u}"
assert opt_deps == ["CACHED"], f"Expected manifest-first dep install to stay CACHED, got {o}"
print("OK: unoptimized COPY . invalidated dependency step (DONE); selective COPY kept deps CACHED")
PY_EOF

if ! cleanup; then
  echo "ERROR: Lab 4 cleanup failed" >&2
  exit 1
fi
echo "CH21_LAB4_PASS"
```

---

## 7. Troubleshooting and Cache Diagnostics

When builds unexpectedly miss cache or run slowly, inspect BuildKit's solver trace and cache usage systematically rather than guessing.

### Primary Diagnostic Commands

* **Expose vertex status (`CACHED` vs `DONE`) and context transfer bytes**:
  ```bash
  docker build --progress=plain --no-cache=false .
  ```
* **Inspect machine-readable vertex timings, cache hits, and parents (`stderr`)**:
  ```bash
  docker build --progress=rawjson . 2> build-events.jsonl
  ```
* **Audit active builder disk consumption and persistent `exec.cachemount` size**:
  ```bash
  docker buildx du --verbose
  ```
* **Verify layer history without truncation (spot unexpected `ARG` injections or oversized commits)**:
  ```bash
  docker history --no-trunc <image:tag>
  ```

### Symptom-to-Root-Cause Reference Table

| Observed Symptom | Likely Root Cause | Verification Check | Targeted Engineering Fix |
| :--- | :--- | :--- | :--- |
| Every rebuild misses cache starting at `COPY . /app` | An untracked file, build output, `node_modules`, or exported cache directory lives inside build context | Compare `#N transferring context:` size in `--progress=plain` | Add `.dockerignore` patterns ([Chapter 18](./18-dockerignore.md)); move `--cache-to` outputs outside context; replace `COPY .` with manifest-first selective `COPY` |
| `RUN` step re-runs even though its command text didn't change | An upstream `ARG` declared earlier in the stage changed, or a file's permissions (`chmod`) changed in `COPY` | Inspect `docker history --no-trunc` (`RUN \|N ARG=...`) and compare `git ls-files -s` file modes | Move volatile `ARG` declarations below slow `RUN` steps; normalize file modes consistently |
| Ephemeral CI runner misses all `builder` stage caches despite `--cache-to` | Default `mode=min` (or `type=inline`) only exports final stage layers, discarding intermediate builder stages | Check `--cache-to` flags or inspect OCI cache manifest `.layers \| length` | Switch `--cache-to` to `type=registry` or `type=gha`/`type=local` with `mode=max` |
| Multi-stage build misses cache on a sibling stage when one feature branch changes | Single monolithic build stage instead of isolated parallel stages or missing `--target` separation | Trace `#N [stage ...]` vertex graph in `--progress=plain` | Split independent components into separate `FROM ... AS <stage>` subgraphs joined by `COPY --from` |
| `COPY --link` fails resolving `--chown=appuser:appgroup` | Linked copies resolve against an empty `scratch` root lacking `/etc/passwd` and `/etc/group` | Read BuildKit error `user and group names can't be resolved when used with --link` | Pass numeric UID/GID (`--chown=1000:1000`) |
| `docker build` rejects `--cache-to type=local` or `type=registry` | Builder uses the traditional Docker graph driver instead of `io.containerd.snapshotter.v1` or `docker-container` | Run `docker info --format '{{.DriverStatus}}'` and `docker buildx inspect` | Use a `docker-container` builder instance or enable the containerd image store ([Chapter 20](./20-buildkit.md)) |

---

## 8. Architectural Knowledge Checks

<details>
<summary><strong>Check 1: Why does running <code>touch</code> on local source files keep <code>COPY</code> cached on BuildKit, whereas <code>chmod +x</code> on a single helper script invalidates every downstream step?</strong></summary>

1. **Timestamp Stripping**: For local build-context transfers, BuildKit excludes host `mtime` timestamps from file input checksums so clean git clones or file touches do not bust builds needlessly.
2. **Mode Bit Hashing & Linear Cascade**: Unix permission bits (`0644` vs `0755`), ownership, symlink targets, and raw byte hashes *are* included in `COPY` input digests because executable bits affect image semantics at runtime. Once `COPY script.sh` produces a modified snapshot digest, every subsequent linear vertex receives a different `Parent` snapshot digest and must re-execute (`DONE`) unless decoupled with multi-stage boundaries or `COPY --link`.

</details>

<details>
<summary><strong>Check 2: Your Dockerfile declares <code>ARG GIT_COMMIT=dev</code> directly below <code>FROM</code>, and an expensive <code>RUN apt-get install</code> runs right after <code>COPY packages.txt</code>. Even though the <code>apt-get</code> command never references <code>$GIT_COMMIT</code>, passing a new commit SHA busts the <code>apt-get</code> cache on every commit. Why, and how should you fix it?</strong></summary>

1. **Stage-Wide `ARG` Exposure**: BuildKit injects active declared `ARG` values into the execution environment of subsequent `RUN` vertices in that stage (verified in Probe 1 and Lab 1 on `BuildKit v0.26.2`), changing the `OpSpec` input hash of `RUN` even when the shell script does not read `$GIT_COMMIT`. Meanwhile, preceding `COPY` vertices above the consumer stay `CACHED`.
2. **Fix**: Defer volatile `ARG` declarations until **immediately before** the final step that consumes them (e.g., right before a `RUN` build-stamp write or `LABEL org.opencontainers.image.revision="$GIT_COMMIT"`), or isolate metadata labeling into the final runtime stage after heavy artifact creation.

</details>

<details>
<summary><strong>Check 3: A multi-stage CI pipeline pushes a final runtime image with <code>--cache-to type=inline</code> and pulls it with <code>--cache-from</code> on the next ephemeral CI runner. The final <code>runtime</code> stage hits cache only when the compiled binary is unchanged, yet every tiny code edit rebuilds the entire Go/Rust dependency download inside <code>builder</code> from scratch. What caused this, and what architecture resolves it?</strong></summary>

1. **Root Cause**: The `inline` cache backend only supports **`mode=min`**, embedding cache metadata exclusively for layers reachable in the final exported runtime image. Intermediate `builder` stage layers (compiler setup and dependency downloads) are discarded.
2. **Fix**: Enable an external cache backend supporting **`mode=max`** (such as `type=registry,ref=...,mode=max`, `type=gha,mode=max`, or `type=local` cached by the CI runner outside the build context) on a builder supporting it (containerd image store or `docker-container` driver), combined with persistent `--mount=type=cache` for package-manager artifacts where stateful runner caches are available.

</details>

<details>
<summary><strong>Check 4: Why should you never pass CI registry tokens using <code>--build-arg NPM_TOKEN=...</code> even if a later <code>RUN rm</code> cleans config files, and what guarantees does <code>RUN --mount=type=secret</code> provide instead?</strong></summary>

1. **Leakage & Cache Busting of `ARG`**: `ARG` values enter vertex `OpSpec` metadata (`docker history --no-trunc` exposes them in plaintext), bust downstream `RUN` caches whenever tokens rotate, and files created then deleted inside intermediate layers remain recoverable inside earlier cached OCI blobs.
2. **`--mount=type=secret` Protections**: Secret files mounted via `type=secret` live only on a transient in-memory mount during that single `RUN` execution, never enter OCI layer diffs or `docker history`, and have their byte payloads **excluded** from BuildKit cache keys—so routine credential rotation preserves `CACHED` builds (until an explicit non-secret busting trigger is bumped intentionally).

</details>

---

## 9. Engineering Takeaways and Transition to Chapter 22

* **OCI Image Layers Are Not BuildKit Cache Records**: Production pull sizes reflect only the final exported stage's rootfs diffs and metadata, whereas build speed depends on BuildKit's internal LLB DAG cache, result convergence, and host `exec.cachemount` storage.
* **Hash Sensitivity Follows Runtime Semantics**: Local `COPY` ignores host `mtime` and secret mount payloads while hashing bytes, permission bits (`chmod`), ownership, and active stage `ARG` values; position volatile arguments and frequent source edits near the bottom of stages.
* **Break Linear Cascades Deliberately**: Use multi-stage DAG branches (`branch_a`, `branch_b` -> `final`), `--no-cache-filter=<stage>`, `COPY --link` (`O(1)` `merging`), and persistent `RUN --mount=type=cache` to bound the blast radius of upstream changes.
* **Optimize External CI Caches Consciously**: Prefer `mode=max` over `inline`/`mode=min` for multi-stage ephemeral runners, keep `--cache-to` paths outside the build context, and verify local cache assumptions on isolated runners rather than single persistent host builders.

### Authoritative References

* Docker Build Cache Overview & Optimization Guide: [https://docs.docker.com/build/cache/](https://docs.docker.com/build/cache/)
* Docker Cache Storage Backends (`inline`, `local`, `registry`, `gha`): [https://docs.docker.com/build/cache/backends/](https://docs.docker.com/build/cache/backends/)
* BuildKit Cache Management & Garbage Collection: [https://docs.docker.com/build/cache/garbage-collection/](https://docs.docker.com/build/cache/garbage-collection/)
* Dockerfile `COPY --link` & `--mount` Syntax Reference: [https://docs.docker.com/reference/dockerfile/](https://docs.docker.com/reference/dockerfile/)

With a complete engineering model of how BuildKit hashes, invalidates, isolates, and exports cached filesystem snapshots across DAG stages, [Chapter 22 — Dockerfile Best Practices](./22-dockerfile-best-practices.md) synthesizes all instruction semantics, multi-stage patterns, build contexts, security boundaries, and cache design rules into production-grade Dockerfile standards.
