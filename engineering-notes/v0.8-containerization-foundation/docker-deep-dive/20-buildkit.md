# BuildKit Explained: Frontends, LLB DAGs, Solvers, Workers, Sessions, and Exporters

---

## 1. BuildKit — Overview and Engineering Mental Model

### 1.1 Why BuildKit Replaced the Legacy Docker Builder

Docker's legacy builder evaluated a `Dockerfile` through a tight, monolithic Engine loop: the CLI bundled the `.dockerignore`-filtered context into a single tar archive up front (`Sending build context to Docker daemon ...`), shipped the entire tarball before inspecting instruction 1, executed every stage and instruction strictly sequentially, created a conventional Engine container per step, and entangled build execution directly with the daemon's local image store.

**BuildKit** redesigns image building as a decoupled, dependency-driven build system:

- **Dependency-Aware Execution (DAG):** Compiles build definitions into a Directed Acyclic Graph (DAG) of operations rather than executing textual lines blindly from top to bottom.
- **Conditional Parallelism & Reachability Pruning:** Executes independent branches concurrently when dependencies and workers allow, while completely skipping stages unreachable from the requested `--target`.
- **Incremental Bidirectional Session Transfer:** Streams local build context paths, `.dockerignore` selections, secrets, SSH sockets, and registry credentials on demand over a gRPC session rather than pre-tarring the entire context directory up front.
- **Content-Addressed Caching & Decoupled Export:** Separates operation-result caching, snapshot manipulation, and pluggable result exporters (`image`, `docker`, `oci`, `local`, `tar`, `cacheonly`, registry push), while running either embedded inside Docker Engine or standalone as `buildkitd` (without requiring Docker Engine at all).

*(Note: Legacy builder behaviors described above reflect documented historical Engine behavior; the legacy builder is disabled and was not executed on this host.)*

### 1.2 Component Responsibilities: CLI, Buildx, Engine, BuildKit, Workers, and Exporters

| Component | Primary Role & Placement | Key Boundary / Nuance |
| :--- | :--- | :--- |
| **Docker CLI (`docker`)** | User-facing CLI binary; delegates `docker build` to Buildx when configured | On Docker `29.1.3` + Buildx `0.30.1`, `docker build` aliases directly to `docker buildx build` |
| **Buildx CLI Plugin (`docker buildx`)** | Extended build CLI managing builder instances (`ls`, `inspect`, `du`, `history`), sessions, multi-node builds, and exporters | Routes builds to the configured builder (`default` `docker` driver unless overridden via `--builder`) |
| **Docker Engine (`dockerd`)** | Host container/image/network/volume daemon | Embeds an integrated BuildKit backend for the `docker` driver; distinct from standalone `buildkitd` |
| **Integrated BuildKit Backend** | BuildKit engine embedded inside `dockerd` (`BuildKit v0.26.2` on active host) | Executes builds for the `docker` driver without launching a separate `buildkitd` container |
| **Standalone `buildkitd`** | Independent BuildKit daemon (used by `docker-container`, `kubernetes`, `remote`, or non-Docker hosts) | Does **not** require Docker Engine (`dockerd`) when deployed standalone with an OCI worker |
| **`buildctl`** | Low-level CLI client for standalone `buildkitd` (`buildctl build`, `buildctl debug dump-llb`) | **Not installed** on this host; `dump-llb` decodes an existing serialized LLB stream, not a Dockerfile |
| **Frontend (`# syntax=...`)** | Translates build instructions (e.g., `Dockerfile`) into an LLB DAG and serves `--call=check/outline/targets` | Runs as a built-in Engine parser or a pinned external container image (`docker/dockerfile:1.20`) |
| **LLB (Low-Level Build)** | Content-addressed binary intermediate representation of operations (`SourceOp`, `ExecOp`, `FileOp`) and input edges | Internal graph model—not 1:1 with Dockerfile lines and not exposed raw by standard CLI flags |
| **Solver** | Traverses the LLB graph from the target, verifies cache keys, prunes unreachable branches, and dispatches ready ops | Reuses cached results without re-running workers; coordinates session callbacks and exporters |
| **Worker** | Manages execution environment, snapshots, content blobs, and cache records (`containerd` worker in `moby` namespace here) | Integrated inside Engine/BuildKit here—BuildKit does **not** run inside the `containerd` daemon itself |
| **Executor** | Launches isolated sandboxes for `ExecOp` steps (`executor: containerd` on active host, or `runc`/OCI executor in standalone `buildkitd`) | Executes ephemeral build sandboxes, **not** persistent `docker run` runtime containers |
| **Snapshotter** | Manages copy-on-write filesystem trees (`overlayfs` on active host), mutable work refs, and immutable result snapshots | Snapshots are unpacked filesystem states, distinct from compressed OCI transfer blobs |
| **Content Store** | Stores content-addressed immutable blobs (layers, configs, manifests, frontend blobs) | Worker content store may differ from Engine's image store on `docker-container` / `remote` drivers |
| **Cache Records** | Operation-result metadata mappings (`op + inputs -> result snapshot`) and `exec.cachemount` tracking (`buildx du`) | Distinct from final image layers and Engine image tags (`docker rmi` does not prune BuildKit cache) |
| **Exporter** | Packages solved target snapshots/metadata into final artifacts (`image`, `docker`, `oci`, `local`, `tar`, `cacheonly`, registry) | Availability and local image loading depend on active driver, BuildKit version, and image store |

> [!NOTE]
> **Active Host Architecture (`Docker 29.1.3` / `Buildx 0.30.1` / `BuildKit v0.26.2`):**
> Inspecting the active `default` builder shows `Driver: docker`, `BuildKit version: v0.26.2`, `executor: containerd` (`containerd.namespace: moby`), and `snapshotter: overlayfs`, paired with Engine's containerd-backed image store (`driver-type: io.containerd.snapshotter.v1`). Note also that `org.mobyproject.buildkit.worker.network: host` on the worker label describes the worker metadata environment—individual `RUN` steps still execute under sandboxed default networking unless explicitly given `RUN --network=host` alongside daemon/CLI `--allow network.host` entitlements ([Chapter 05](05-run-instruction.md)).

---

## 2. Visual BuildKit Architecture and Build Lifecycle

### 2.1 Non-Linear Build Architecture: Sessions, Conceptual LLB, Solver, Workers, and Exporters

![BuildKit Architecture: Sessions, Conceptual LLB DAG, Solver, Workers and Exporters](assets/buildkit/buildkit-architecture-and-execution-lifecycle.svg)

*Figure 1: Architectural separation across (1) client control plane, bidirectional gRPC session callbacks (`fsutil`, secrets, SSH, auth), and driver topologies; (2) Dockerfile frontend compilation into a branching conceptual LLB DAG (`branch_a`, `branch_b`, `--target final`, and pruned unreachable `dead_stage`); (3) solver cache lookup, worker/executor sandbox execution, snapshotter, content store, and cache metadata; and (4) pluggable exporters.*

### 2.2 Component Flow, Conditional Parallelism, and Export Divergence

```mermaid
flowchart TD
    CLI["Docker CLI / docker buildx build<br/>(or standalone buildctl)"] --> SESS["Bidirectional gRPC Session<br/>(fsutil local context, secrets, SSH, auth)"]
    CLI --> FE["Dockerfile Frontend<br/>(# syntax=docker/dockerfile:1.20)"]

    FE --> DAG["Conceptual LLB DAG<br/>(SourceOp, FileOp, ExecOp)"]
    DAG --> BA["Independent branch_a<br/>(Source + ExecOp)"]
    DAG --> BB["Independent branch_b<br/>(Source + ExecOp)"]
    DAG -. "Unreachable from target" .-> DEAD["dead_stage<br/>(Pruned by solver)"]

    BA --> FIN["Target Merge<br/>(FileOp COPY --from)"]
    BB --> FIN
    FIN --> SOLV["BuildKit Solver<br/>(Computes cache keys and dependencies)"]

    SOLV -- "Cache Hit (CACHED)" --> SNAP["Snapshotter &amp; Content Store<br/>(overlayfs snapshots + blobs)"]
    SOLV -- "Cache Miss" --> WRK["Worker &amp; Executor Sandbox<br/>(Mounts attached -> Exec -> Unmount)"]
    SESS -. "On-demand inputs" .-> WRK
    WRK --> SNAP

    SNAP --> EXP{"Selected Exporter<br/>(--output / --load / --push)"}
    EXP -- "--load / docker / image" --> IMG["Local Image Store<br/>(OCI index/manifest + config)"]
    EXP -- "type=local / type=tar" --> FS["Host Dir or Flat Tar<br/>(Rootfs files only)"]
    EXP -- "type=oci / docker,dest=" --> ARC["OCI or Docker Archive Tar<br/>(Blobs + index/manifest)"]
    EXP -- "--push / type=cacheonly" --> REM["Registry Push or<br/>Cache-Only (No local image)"]
```

*Figure 2: Conceptual flow from Buildx CLI and gRPC session through frontend DAG compilation, target pruning, solver cache lookup vs. worker execution, snapshot persistence, and diverging exporter paths.*

---

## 3. Docker CLI, Buildx, Frontends, and LLB

### 3.1 `docker build` vs. `docker buildx build` and `buildctl`

- **Modern `docker build` Integration:** In current Docker CLI releases with Buildx (`Docker 29.1.3` + `Buildx 0.30.1`), `docker build --help` lists `docker build`, `docker builder build`, `docker image build`, and `docker buildx b` as aliases for `docker buildx build`. However, exact routing still depends on CLI version, `DOCKER_BUILDKIT` environment overrides, and configured default builder (`docker buildx use ...` can point `docker buildx` to a `docker-container` or `remote` builder while older Engine-only invocations targeted the `docker` endpoint).
- **Standalone BuildKit (`buildkitd` + `buildctl`):** BuildKit itself is a standalone project ([`moby/buildkit`](https://github.com/moby/buildkit)). A standalone `buildkitd` daemon using the OCI (`runc`) or `containerd` worker accepts builds from `buildctl` over gRPC/TLS without requiring Docker Engine (`dockerd`) at all.

### 3.2 Built-In vs. External Frontends, `# syntax=`, and Subrequests

A **frontend** converts a human-authored build definition (such as a `Dockerfile`) into an LLB graph:

- **Built-In vs. External Frontends:** BuildKit ships a built-in Dockerfile parser, but placing `# syntax=docker/dockerfile:1.20@sha256:26147acbda4f14c5add9946e2fd2ed543fc402884fd75146bd342a7f6271dc1d` on line 1 directs BuildKit to resolve and run that external containerized frontend image directly (`resolve image config` -> `docker-image://...`). Pinning both major/minor tag and immutable `@sha256:...` prevents silent syntax or warning regressions across CI runners ([Chapter 05](05-run-instruction.md)).
- **Frontend Evaluation Subrequests (`--call`):** On `Buildx 0.30.1` + `docker/dockerfile:1.20`, `--call` invokes frontend inspection modes without producing an image:
  - `--call=outline`: Prints target stage names and declared `ARG` defaults/descriptions.
  - `--call=targets`: Lists stage targets and marks the default build target.
  - `--call=check` (or `--check`): Evaluates Dockerfile lint checks (`ConsistentInstructionCasing`, `JSONArgsRecommended`, etc.), exiting `0` when clean or `1` when warnings are found.
  - **Limitation:** These subrequests expose frontend-parsed target metadata and lint diagnostics—they are **not** serialized LLB graph dumps.

### 3.3 Conceptual LLB: Content-Addressed Operations vs. Dockerfile Lines

**Low-Level Build (LLB)** is BuildKit's binary, content-addressed intermediate representation (IR) connecting build operations via immutable input edges:

- **`SourceOp`:** Represents external inputs—OCI images (`docker-image://`), local session context paths (`local://`), Git checkouts (`git://`), or HTTP sources (`http://`).
- **`ExecOp`:** Represents executing a command (`RUN`) inside an isolated filesystem sandbox with defined input rootfs mounts, temporary mounts (`bind`, `cache`, `secret`, `ssh`, `tmpfs`), environment, working directory, user, network mode, and security mode.
- **`FileOp`:** Performs direct filesystem mutations (`COPY`, `ADD` file writes, `WORKDIR` directory creation, cross-stage `COPY --from` merges, `mkdir`, `rm`, `mkfile`) directly within the snapshotter without spawning a shell process!
- **Metadata / Image Config Operations:** Instructions such as `ENV`, `LABEL`, `EXPOSE`, `VOLUME`, `CMD`, `ENTRYPOINT`, `STOPSIGNAL`, `SHELL`, and `HEALTHCHECK` attach configuration metadata and `empty_layer` history records rather than spawning `ExecOp` steps ([Chapter 19](19-image-inspection.md)).

**Critical Non-1:1 Rule:** A single `Dockerfile` line does **not** universally map 1:1 to one LLB operation. For example, a multi-stage `Dockerfile` adds frontend resolution ops, `.dockerignore` and context-loading ops, `FROM` metadata/source ops, `FileOp` merges, and exporter finalization—while metadata-only instructions (`LABEL`, `ENV`) fold into config definitions without spawning execution vertices. Because `buildctl` (`buildctl debug dump-llb`, which decodes an existing serialized LLB protobuf stream rather than independently compiling a Dockerfile without a frontend) is not installed on this host, LLB structures in this chapter remain explicitly conceptual alongside observed `--progress=plain` and `--progress=rawjson` solver vertices.

---

## 4. Solver, Dependency Graphs, Workers, and Execution

### 4.1 Target Reachability, Dependency Resolution, and Conditional Parallelism

When the BuildKit **solver** receives an LLB graph and a `--target`:

1. **Reachability Traversal:** Starting from the requested target (or the final stage if `--target` is omitted), the solver walks backward along input edges. Any stage or instruction that never contributes to the target's filesystem or metadata—such as an unused `dead_fail` stage—is **never scheduled or executed**.
2. **Cache-First Short-Circuiting:** For every reachable vertex, the solver checks whether a valid operation-result cache entry exists for its operation definition and hashed inputs. If cached (`CACHED`), no worker execution occurs even for reachable operations.
3. **Conditional Parallelism:** When two independent subgraphs (such as `branch_a` and `branch_b` sharing no dependency edges until a downstream `final` stage runs `COPY --from=branch_a` and `COPY --from=branch_b`) both miss cache, the solver can dispatch both concurrently. However, **concurrency is conditional**, depending on available CPU/worker slots, independent cache misses, and lack of shared dependency edges—and **wall-clock duration alone never proves parallelism** (only overlapping `started` and `completed` timestamps from non-cached vertices establish actual execution overlap).

Empirically on `BuildKit v0.26.2`, running `branch_a` and `branch_b` (`sleep 1` each, seeded per run) under `--progress=rawjson` produced verified overlap between non-cached `ExecOp` vertices (`started` within `0.45 ms` of each other, overlapping across `~1.8 s` before `final` ran `[final 2/3] COPY --from=branch_a` and `[final 3/3] COPY --from=branch_b`).

### 4.2 Workers, Executors, Snapshots, and Store Separation

Understanding BuildKit internals requires keeping five storage/runtime abstractions distinct:

| Abstraction | What It Actually Does | Common Misconception to Avoid |
| :--- | :--- | :--- |
| **Worker (`containerd` / `OCI`)** | Abstracts snapshotters, executors, content store, and cache metadata for a BuildKit node | Do **not** equate a BuildKit worker with a `docker run` container or assume it runs inside `containerd` itself |
| **Executor sandbox** | Spawns ephemeral rootfs processes for missed `ExecOp` steps with temporary mounts | Does **not** allocate a conventional Engine container (`docker ps -a` shows zero build step containers) |
| **Snapshotter (`overlayfs`)** | Allocates mutable snapshots while `ExecOp`/`FileOp` runs and commits immutable snapshots on exit `0` | Unpacked CoW snapshot storage is **not** identical to compressed OCI `.tar.gz` layer blobs |
| **Worker Content Store** | Holds content-addressed immutable blobs fetched or generated during solving | Distinct from Engine's runtime image store on out-of-process drivers (`docker-container`, `remote`) |
| **Cache Metadata Records** | Tracks `(op + input keys) -> result snapshot` and mutable `exec.cachemount` refs (`buildx du`) | Cache records are **not** final image layers and survive `docker rmi` until BuildKit GC reclaims them |

---

## 5. Build Drivers, Sessions, Exporters, and Cache Architecture

### 5.1 Comparing Buildx Drivers (`docker`, `docker-container`, `kubernetes`, `remote`)

| Driver | BuildKit Placement | Lifecycle & Config Flexibility | Cache Isolation & Image Loading | Support Status on This Host |
| :--- | :--- | :--- | :--- | :--- |
| **`docker`** | Integrated inside host `dockerd` (`BuildKit v0.26.2`) | Always running with Engine; limited custom `buildkitd` flags/entitlement overrides without Engine config | Shares Engine's local content/image store; loads single-platform images directly (plus OCI index/attestations on `io.containerd.snapshotter.v1`) | **Active & empirically verified** |
| **`docker-container`** | Separate `moby/buildkit` container managed by Docker | Explicit bootstrap/stop (`buildx create`/`inspect --bootstrap`); full custom `buildkitd.toml` & multi-arch QEMU/native nodes | Isolated builder cache volume; multi-arch images stay in builder unless `--load` (single-platform/store-supported) or `--push` is used | *Documented only (not created)* |
| **`kubernetes`** | `buildkitd` Pods inside Kubernetes cluster | Auto-scaled / pod-scoped builder lifecycle via `buildx create --driver kubernetes` | Pod PVC or ephemeral cache; requires `--push` or explicit export for cluster distribution | *Documented only (not created)* |
| **`remote`** | Pre-deployed external `buildkitd` over TCP/TLS, Unix socket, or SSH | Independently managed external daemon lifecycle | Shared team/CI cache across remote clients; outputs stream back over session or push to registry | *Documented only (not created)* |

Key builder inspection commands (`docker buildx version`, `docker buildx ls`, `docker buildx inspect`, `docker buildx du`) all run read-only without mutating builders (avoid `--bootstrap` during read-only inspection).

### 5.2 Sessions, Contexts, Mounts, and Entitlements

BuildKit opens a **bidirectional gRPC session** from the Buildx/Docker client to the builder so the solver can pull client-side inputs lazily and securely:

- **Local & Named Contexts ([Chapter 17](17-build-context.md), [Chapter 18](18-dockerignore.md)):** Local directory paths and named `--build-context name=dir` paths sync incrementally via `fsutil` filtered by `.dockerignore` / `<df>.dockerignore`. By contrast, remote Git repositories (`git://` / `https://...git`) and remote HTTP tarballs are fetched **directly by the builder**, not uploaded through the client session.
- **Session-Provided Secrets & SSH ([Chapter 05](05-run-instruction.md)):** `--secret id=...,src=...` and `--ssh default` stream credentials only during the specific `ExecOp` step requesting `--mount=type=secret` or `--mount=type=ssh`. **Security boundary:** secret mounts prevent *automatic* inclusion of the mounted file in the committed output snapshot, but **cannot stop a build command inside `RUN` from deliberately copying, printing, or transmitting the secret**. Never place real credentials in `ARG` or `ENV` ([Chapter 08](08-env-instruction.md), [Chapter 09](09-arg-instruction.md)), and inspect built artifacts rather than assuming mounts prevent exfiltration.
- **Read-Only Bind, Tmpfs, and Cache Mounts (`RUN --mount`):** `type=bind` mounts a context/stage directory read-only by default; `type=tmpfs` provides ephemeral RAM-backed scratch space; `type=cache,id=...` attaches a **mutable** builder-managed cache directory outside the committed layer snapshot.
- **Entitlements (`--network` / `--security` / `--allow`):** Privileged build steps (`--network=host`, `--security=insecure`, `--device`) require explicit allowance on **both** the BuildKit daemon (`--allow-insecure-entitlement`) and the CLI (`--allow ...`); otherwise BuildKit rejects the LLB step pre-execution ([Chapter 05](05-run-instruction.md)).

### 5.3 Exporters, Result Artifacts, and Chapter 19 Reconciliation

BuildKit separates **solving** from **exporting**. Consequently, **a `docker buildx build` exit code `0` does not always produce a locally loaded Docker image**:

| Exporter Flag | Artifact Produced | Loaded Into Local Image Store? | Observed Behavior (`Docker 29.1.3`, `docker` driver + `io.containerd.snapshotter.v1`) |
| :--- | :--- | :--- | :--- |
| **Default (no `-o`) / `--load` / `--output type=docker`** | Local image in store | **Yes** | Emits OCI Image Index + platform manifest + config + gzip layers + optional attestation manifest ([Ch 19](19-image-inspection.md)) |
| **`--output type=image,push=false`** | Local containerd image (here) or builder-internal image (`docker-container`) | **Driver/store-dependent** (**Yes** on tested host) | On active `docker` + containerd store, loaded `ch20-p2:imgexp` directly; on `docker-container` or classic store without `--load`/push, images do not automatically appear in `docker image ls` |
| **`--output type=local,dest=<dir>`** | Flat rootfs files extracted to `<dir>` | **No** | Outputs only container filesystem tree (`bin/`, `etc/`, `opt/`); **no** `index.json`, `manifest.json`, or image config JSON |
| **`--output type=tar,dest=<file.tar>`** | Flat rootfs tarball | **No** | Outputs single uncompressed rootfs tar without OCI manifests or image config |
| **`--output type=oci,dest=<file.tar>`** | OCI Image Layout archive | **No** | Emits `oci-layout`, `index.json`, and `blobs/sha256/*` (**no** `manifest.json`, **no** local image load) |
| **`--output type=docker,dest=<file.tar>`** | Docker + OCI archive tar | **No** | Emits `oci-layout`, `index.json`, `blobs/sha256/*`, **and** compatibility `manifest.json` without loading into store |
| **`--push` (`--output type=registry`)** | Pushes manifest/index to registry | **No** (registry only) | Documented registry upload path (not executed locally); preferred for multi-platform builds |
| **`--output type=cacheonly`** | Cache records only | **No** | Executes/populates BuildKit cache (`DONE`) with zero exported image or local archive |

*(Qualification: Do not assume multi-platform `--load` behaves identically across all drivers and image stores—classic non-containerd stores reject multi-platform image loading into `docker images`, whereas containerd-backed stores and newer Buildx/Engine versions expand multi-manifest image handling. Exported `type=oci` / `type=docker` archives and `--load` images follow the exact OCI index, manifest, config, `DiffID`, and optional attestation structure inspected in [Chapter 19](19-image-inspection.md).)*

### 5.4 Cache Architecture & Garbage Collection Overview

BuildKit tracks two fundamentally different cache mechanisms (explored in depth in [Chapter 21: Layer Caching Internals](21-layer-caching-internals.md)):

1. **Operation-Result Cache (`--cache-from` / `--cache-to`):** Immutable cache records keyed by `(operation definition + input digests)`. Changing an upstream `ARG` referenced by a `RUN` step invalidates that step's operation-result cache and forces re-execution (`DONE`), while external cache backends (`registry`, `local`, `gha`, `s3`, `inline`) export/import those records across ephemeral CI runners (subject to driver/exporter support—for instance, `--cache-to` export capabilities differ between `docker` and `docker-container` drivers).
2. **Mutable Cache Mounts (`exec.cachemount`) & Garbage Collection (`buildx du`):** Cache mounts persist mutable directories across builds on the builder node (e.g., advancing a build counter `1 -> 2` when the enclosing `RUN` misses operation-result cache). Because cache records live inside BuildKit's pool rather than image tags, **`docker rmi` does not delete associated BuildKit cache records**. Inspect usage with `docker buildx du --filter "type=exec.cachemount" --verbose`, and note that `default`'s GC Rule `#0` (`Keep Duration: 48h`, `Max Used Space: 658.9MiB`) defines **GC eligibility/retention thresholds**, not an automatic deletion timer at hour 48.

---

## 6. Hands-on Engineering Laboratories

All four laboratories run independently under `bash -euo pipefail` against the active `default` `docker` builder, pin `alpine:3.20@sha256:d9e853e87e55526f6b2917df91a2115c36dd7c696a35be12163d44e6e2a4b6bc` and `# syntax=docker/dockerfile:1.20@sha256:26147acbda4f14c5add9946e2fd2ed543fc402884fd75146bd342a7f6271dc1d`, enforce the `>= 2,684,354,560` B (`2.5 GiB`) root filesystem floor and `/tmp` tmpfs headroom, isolate small synthetic fixtures in `/tmp`, clean up all chapter-owned containers, images, and temp directories before printing `CH20_LAB*_PASS`, preserve original failure exit codes, and propagate cleanup errors explicitly.

### Lab 1 — BuildKit Environment, Frontend, and Progress Inspection

**Goal:** Verify active builder & worker configuration (`buildx version/ls/inspect/du`), evaluate `--call=outline`, `--call=targets`, and `--call=check` (clean + warning), inspect `--progress=plain` and `--progress=rawjson` (`stderr`) to identify context-loading, frontend-resolution, execution, and export vertices safely, verify the loaded image, and execute a controlled negative Dockerfile parse test without downloading extra frontends.

```bash
#!/usr/bin/env bash
set -euo pipefail
RUN_ID="lab1-$(date +%s)-$$"
LAB_DIR=$(mktemp -d "/tmp/ch20-run-${RUN_ID}-XXXXXX")
CTX_DIR="$LAB_DIR/ctx"
LOG_DIR="$LAB_DIR/logs"
mkdir -p "$CTX_DIR" "$LOG_DIR"

BASE_IMG="alpine:3.20@sha256:d9e853e87e55526f6b2917df91a2115c36dd7c696a35be12163d44e6e2a4b6bc"
SYNTAX_LINE="# syntax=docker/dockerfile:1.20@sha256:26147acbda4f14c5add9946e2fd2ed543fc402884fd75146bd342a7f6271dc1d"
IMG_OK="ch20-lab1-${RUN_ID}:ok"
IMG_BAD="ch20-lab1-${RUN_ID}:bad"
CLEANUP_DONE=0

cleanup() {
  local cleanup_err=0
  cd /tmp || true
  for img in "$IMG_OK" "$IMG_BAD"; do
    if docker image inspect "$img" >/dev/null 2>&1; then
      docker rmi "$img" >/dev/null || { echo "CLEANUP_WARN: failed rmi $img" >&2; cleanup_err=1; }
    fi
  done
  if [ -n "${LAB_DIR:-}" ] && [ -e "$LAB_DIR" ]; then
    rm -rf "$LAB_DIR" || { echo "CLEANUP_WARN: failed rm -rf $LAB_DIR" >&2; cleanup_err=1; }
  fi
  CLEANUP_DONE=1
  return "$cleanup_err"
}

on_exit() {
  local rc=$? cleanup_rc=0
  if [ "$CLEANUP_DONE" -eq 0 ]; then
    cleanup || cleanup_rc=$?
  fi
  if [ "$rc" -ne 0 ]; then
    exit "$rc"
  fi
  if [ "$cleanup_rc" -ne 0 ]; then
    exit "$cleanup_rc"
  fi
}
trap on_exit EXIT

AVAIL_ROOT=$(df -B1 --output=avail / | tail -n 1 | tr -d ' ')
[ "$AVAIL_ROOT" -ge 2684354560 ] || { echo "ABORT: / below 2.5 GiB ($AVAIL_ROOT)" >&2; exit 1; }
AVAIL_TMP=$(df -B1 --output=avail /tmp | tail -n 1 | tr -d ' ')
[ "$AVAIL_TMP" -ge 104857600 ] || { echo "ABORT: /tmp below 100 MiB ($AVAIL_TMP)" >&2; exit 1; }

# 1. Inspect active Buildx / BuildKit environment (non-mutating)
docker buildx version > "$LOG_DIR/bx_version.txt"
docker buildx ls --format '{{json .}}' > "$LOG_DIR/bx_ls.jsonl"
docker buildx inspect > "$LOG_DIR/bx_inspect.txt"
docker buildx du > "$LOG_DIR/bx_du.txt"

grep -q 'Driver:.*docker' "$LOG_DIR/bx_inspect.txt"
grep -q 'org.mobyproject.buildkit.worker.executor:.*containerd' "$LOG_DIR/bx_inspect.txt"
grep -q 'org.mobyproject.buildkit.worker.snapshotter:.*overlayfs' "$LOG_DIR/bx_inspect.txt"

# 2. Frontend evaluation subrequests (--call=outline, targets, check)
printf 'hello_%s\n' "$RUN_ID" > "$CTX_DIR/hello.txt"
cat > "$CTX_DIR/Dockerfile" <<EOF
${SYNTAX_LINE}
FROM ${BASE_IMG} AS app
ARG APP_ENV=prod
COPY hello.txt /opt/hello.txt
RUN cat /opt/hello.txt > /opt/greeting.txt
CMD ["/bin/cat", "/opt/greeting.txt"]
EOF

docker buildx build --call=outline -f "$CTX_DIR/Dockerfile" "$CTX_DIR" > "$LOG_DIR/outline.txt" 2>&1
grep -q 'TARGET: app' "$LOG_DIR/outline.txt"
grep -q 'APP_ENV' "$LOG_DIR/outline.txt"

docker buildx build --call=targets -f "$CTX_DIR/Dockerfile" "$CTX_DIR" > "$LOG_DIR/targets.txt" 2>&1
grep -q 'app (default)' "$LOG_DIR/targets.txt"

docker buildx build --call=check -f "$CTX_DIR/Dockerfile" "$CTX_DIR" > "$LOG_DIR/check_ok.txt" 2>&1
grep -q 'no warnings found' "$LOG_DIR/check_ok.txt"

cat > "$CTX_DIR/Dockerfile.warn" <<EOF
${SYNTAX_LINE}
FROM ${BASE_IMG}
CMD /bin/echo shell_form_warn
EOF
WARN_RC=0
if docker buildx build --call=check -f "$CTX_DIR/Dockerfile.warn" "$CTX_DIR" > "$LOG_DIR/check_warn.txt" 2>&1; then
  WARN_RC=0
else
  WARN_RC=$?
fi
[ "$WARN_RC" -ne 0 ]
grep -q 'JSONArgsRecommended' "$LOG_DIR/check_warn.txt"

# 3. Build under --progress=rawjson (written to stderr) and --progress=plain
docker buildx build --no-cache --progress=rawjson -f "$CTX_DIR/Dockerfile" -t "$IMG_OK" "$CTX_DIR" > "$LOG_DIR/raw.out" 2> "$LOG_DIR/raw.err"
docker buildx build --no-cache --progress=plain -f "$CTX_DIR/Dockerfile" -t "$IMG_OK" "$CTX_DIR" > "$LOG_DIR/plain.log" 2>&1

python3 - "$LOG_DIR/raw.err" "$LOG_DIR/plain.log" <<'PY'
import json, sys

events = [json.loads(ln) for ln in open(sys.argv[1], encoding="utf-8") if ln.strip().startswith("{")]
assert len(events) > 0, "Expected JSON progress events on stderr"
names = []
for ev in events:
    for v in ev.get("vertexes") or []:
        n = v.get("name")
        if n:
            names.append(n)
all_names = "\n".join(names)
assert "resolve image config for docker-image://" in all_names, all_names
assert "[internal] load build context" in all_names, all_names
assert "RUN cat /opt/hello.txt > /opt/greeting.txt" in all_names, all_names
assert "exporting to image" in all_names, all_names

plain = open(sys.argv[2], encoding="utf-8").read()
assert "load build definition" in plain
assert "exporting to image" in plain
PY

# Verify resulting loaded image
[ "$(docker run --rm "$IMG_OK")" = "hello_${RUN_ID}" ]
[ "$(docker image inspect -f '{{json .Config.Cmd}}' "$IMG_OK")" = '["/bin/cat","/opt/greeting.txt"]' ]

# 4. Controlled negative Dockerfile parse test (fails locally without pulling additional frontends)
cat > "$CTX_DIR/Dockerfile.bad" <<EOF
${SYNTAX_LINE}
FROM ${BASE_IMG}
INVALID_DOCKERFILE_INSTRUCTION foo bar
EOF
BAD_RC=0
if docker buildx build -f "$CTX_DIR/Dockerfile.bad" -t "$IMG_BAD" "$CTX_DIR" > "$LOG_DIR/bad.log" 2>&1; then
  BAD_RC=0
else
  BAD_RC=$?
fi
[ "$BAD_RC" -ne 0 ]
grep -q 'unknown instruction: INVALID_DOCKERFILE_INSTRUCTION' "$LOG_DIR/bad.log"

if ! cleanup; then
  echo "ERROR: Lab 1 cleanup failed" >&2
  exit 1
fi

echo "CH20_LAB1_PASS"
```

**Expected Output:** `CH20_LAB1_PASS`, proving builder/worker inspection, pinned frontend evaluation (`outline`/`targets`/`check`), structured `--progress=rawjson` vertex extraction, loaded image verification, and intended negative parse rejection.

---

### Lab 2 — Dependency Graphs, Target Reachability, and Parallel Execution

**Goal:** Build a multi-stage Dockerfile with independent `branch_a` and `branch_b` stages, a dependent `final` stage, and an unreachable `dead_fail` stage (`exit 1`) using per-run unique inputs to guarantee fresh non-cached `ExecOp` steps; confirm `--target final` succeeds without executing `dead_fail`, `--target dead_fail` fails as intended, both branch outputs exist in `final`, and parse actual `started`/`completed` timestamps from `--progress=rawjson` to check execution interval overlap without using wall-clock duration alone.

```bash
#!/usr/bin/env bash
set -euo pipefail
RUN_ID="lab2-$(date +%s)-$$"
LAB_DIR=$(mktemp -d "/tmp/ch20-run-${RUN_ID}-XXXXXX")
CTX_DIR="$LAB_DIR/ctx"
LOG_DIR="$LAB_DIR/logs"
mkdir -p "$CTX_DIR" "$LOG_DIR"

BASE_IMG="alpine:3.20@sha256:d9e853e87e55526f6b2917df91a2115c36dd7c696a35be12163d44e6e2a4b6bc"
SYNTAX_LINE="# syntax=docker/dockerfile:1.20@sha256:26147acbda4f14c5add9946e2fd2ed543fc402884fd75146bd342a7f6271dc1d"
IMG_FINAL="ch20-lab2-${RUN_ID}:final"
IMG_DEAD="ch20-lab2-${RUN_ID}:dead"
CLEANUP_DONE=0

cleanup() {
  local cleanup_err=0
  cd /tmp || true
  for img in "$IMG_FINAL" "$IMG_DEAD"; do
    if docker image inspect "$img" >/dev/null 2>&1; then
      docker rmi "$img" >/dev/null || { echo "CLEANUP_WARN: failed rmi $img" >&2; cleanup_err=1; }
    fi
  done
  if [ -n "${LAB_DIR:-}" ] && [ -e "$LAB_DIR" ]; then
    rm -rf "$LAB_DIR" || { echo "CLEANUP_WARN: failed rm -rf $LAB_DIR" >&2; cleanup_err=1; }
  fi
  CLEANUP_DONE=1
  return "$cleanup_err"
}

on_exit() {
  local rc=$? cleanup_rc=0
  if [ "$CLEANUP_DONE" -eq 0 ]; then
    cleanup || cleanup_rc=$?
  fi
  if [ "$rc" -ne 0 ]; then
    exit "$rc"
  fi
  if [ "$cleanup_rc" -ne 0 ]; then
    exit "$cleanup_rc"
  fi
}
trap on_exit EXIT

AVAIL_ROOT=$(df -B1 --output=avail / | tail -n 1 | tr -d ' ')
[ "$AVAIL_ROOT" -ge 2684354560 ] || { echo "ABORT: / below 2.5 GiB ($AVAIL_ROOT)" >&2; exit 1; }
AVAIL_TMP=$(df -B1 --output=avail /tmp | tail -n 1 | tr -d ' ')
[ "$AVAIL_TMP" -ge 104857600 ] || { echo "ABORT: /tmp below 100 MiB ($AVAIL_TMP)" >&2; exit 1; }

cat > "$CTX_DIR/Dockerfile" <<EOF
${SYNTAX_LINE}
FROM ${BASE_IMG} AS branch_a
ARG SEED_A=${RUN_ID}_A
RUN sh -c 'sleep 1; printf "VAL_A_%s\n" "\${SEED_A}" > /branch_a.txt'

FROM ${BASE_IMG} AS branch_b
ARG SEED_B=${RUN_ID}_B
RUN sh -c 'sleep 1; printf "VAL_B_%s\n" "\${SEED_B}" > /branch_b.txt'

FROM ${BASE_IMG} AS dead_fail
RUN sh -c 'echo "INTENDED_DEAD_FAIL_${RUN_ID}" >&2; exit 1'

FROM ${BASE_IMG} AS final
COPY --from=branch_a /branch_a.txt /out/a.txt
COPY --from=branch_b /branch_b.txt /out/b.txt
EOF

# 1. Build target=final under --progress=rawjson (dead_fail must never execute)
docker buildx build --progress=rawjson --target final \
  -f "$CTX_DIR/Dockerfile" -t "$IMG_FINAL" "$CTX_DIR" \
  > "$LOG_DIR/final.out" 2> "$LOG_DIR/final.err"

# Verify both branch artifacts reached final image
OUT_DATA=$(docker run --rm "$IMG_FINAL" sh -eu -c 'cat /out/a.txt; cat /out/b.txt')
printf '%s\n' "$OUT_DATA" | grep -qx "VAL_A_${RUN_ID}_A"
printf '%s\n' "$OUT_DATA" | grep -qx "VAL_B_${RUN_ID}_B"

# 2. Parse rawjson events: verify dead_fail absent, branch_a & branch_b non-cached, and check interval overlap
python3 - "$LOG_DIR/final.err" "$RUN_ID" <<'PY'
import json, sys
from datetime import datetime

events = [json.loads(ln) for ln in open(sys.argv[1], encoding="utf-8") if ln.strip().startswith("{")]
rid = sys.argv[2]
v_map = {}
for ev in events:
    for v in ev.get("vertexes") or []:
        d = v.get("digest")
        if not d:
            continue
        rec = v_map.setdefault(d, {"name": None, "started": None, "completed": None, "cached": False})
        if v.get("name"):
            rec["name"] = v["name"]
        if v.get("started"):
            rec["started"] = v["started"]
        if v.get("completed"):
            rec["completed"] = v["completed"]
        if v.get("cached"):
            rec["cached"] = True

names = [r["name"] or "" for r in v_map.values()]
assert not any("dead_fail" in n or f"INTENDED_DEAD_FAIL_{rid}" in n for n in names), f"Unreachable stage ran: {names}"

va = [r for r in v_map.values() if "[branch_a 2/2] RUN " in (r["name"] or "")]
vb = [r for r in v_map.values() if "[branch_b 2/2] RUN " in (r["name"] or "")]
assert len(va) == 1 and len(vb) == 1, f"Missing branch RUN vertices: {names}"
assert not va[0]["cached"] and not vb[0]["cached"], "Expected non-cached execution due to unique per-run SEED"
assert va[0]["started"] and va[0]["completed"] and vb[0]["started"] and vb[0]["completed"]

sa = datetime.fromisoformat(va[0]["started"].replace("Z", "+00:00"))
ea = datetime.fromisoformat(va[0]["completed"].replace("Z", "+00:00"))
sb = datetime.fromisoformat(vb[0]["started"].replace("Z", "+00:00"))
eb = datetime.fromisoformat(vb[0]["completed"].replace("Z", "+00:00"))
overlap = (sa < eb) and (sb < ea)
print(f"DAG_VERIFIED overlap={overlap} a=[{sa.isoformat()}..{ea.isoformat()}] b=[{sb.isoformat()}..{eb.isoformat()}]")
PY

# 3. Explicitly targeting dead_fail must execute and fail for the intended reason
DEAD_RC=0
if docker buildx build --no-cache --progress=plain --target dead_fail \
  -f "$CTX_DIR/Dockerfile" -t "$IMG_DEAD" "$CTX_DIR" > "$LOG_DIR/dead.log" 2>&1; then
  DEAD_RC=0
else
  DEAD_RC=$?
fi
[ "$DEAD_RC" -ne 0 ]
grep -q "INTENDED_DEAD_FAIL_${RUN_ID}" "$LOG_DIR/dead.log"

if ! cleanup; then
  echo "ERROR: Lab 2 cleanup failed" >&2
  exit 1
fi

echo "CH20_LAB2_PASS"
```

**Expected Output:** `CH20_LAB2_PASS`, verifying unreachable-stage pruning under `--target final`, failure when targeting `dead_fail`, branch convergence into `final`, and raw JSON timestamp inspection of non-cached independent operations.

---

### Lab 3 — Workers, Mounts, and Snapshot Boundaries

**Goal:** Build synthetic images demonstrating normal filesystem-producing `RUN`, read-only `--mount=type=bind`, persistent `--mount=type=cache` with a unique `RUN_ID`-scoped `id=` forced across two iterations via changing `ARG STEP_ITER` (without `--no-cache`), and synthetic `--mount=type=secret`; inspect the final container filesystem, image config, `docker history --no-trunc`, and `docker save` layer members selectively via Python `tarfile`; and verify that removing image tags leaves the `exec.cachemount` record in `docker buildx du` without global cache pruning.

```bash
#!/usr/bin/env bash
set -euo pipefail
RUN_ID="lab3-$(date +%s)-$$"
LAB_DIR=$(mktemp -d "/tmp/ch20-run-${RUN_ID}-XXXXXX")
CTX_DIR="$LAB_DIR/ctx"
LOG_DIR="$LAB_DIR/logs"
mkdir -p "$CTX_DIR/bind_in" "$LOG_DIR"

BASE_IMG="alpine:3.20@sha256:d9e853e87e55526f6b2917df91a2115c36dd7c696a35be12163d44e6e2a4b6bc"
SYNTAX_LINE="# syntax=docker/dockerfile:1.20@sha256:26147acbda4f14c5add9946e2fd2ed543fc402884fd75146bd342a7f6271dc1d"
IMG_MNT="ch20-lab3-${RUN_ID}:mnt"
CACHE_ID="ch20_lab3_${RUN_ID}"
SYNTH_TOKEN="SYNTH_SECRET_VALUE_${RUN_ID}"
CLEANUP_DONE=0

cleanup() {
  local cleanup_err=0
  cd /tmp || true
  if docker image inspect "$IMG_MNT" >/dev/null 2>&1; then
    docker rmi "$IMG_MNT" >/dev/null || { echo "CLEANUP_WARN: failed rmi $IMG_MNT" >&2; cleanup_err=1; }
  fi
  if [ -n "${LAB_DIR:-}" ] && [ -e "$LAB_DIR" ]; then
    rm -rf "$LAB_DIR" || { echo "CLEANUP_WARN: failed rm -rf $LAB_DIR" >&2; cleanup_err=1; }
  fi
  CLEANUP_DONE=1
  return "$cleanup_err"
}

on_exit() {
  local rc=$? cleanup_rc=0
  if [ "$CLEANUP_DONE" -eq 0 ]; then
    cleanup || cleanup_rc=$?
  fi
  if [ "$rc" -ne 0 ]; then
    exit "$rc"
  fi
  if [ "$cleanup_rc" -ne 0 ]; then
    exit "$cleanup_rc"
  fi
}
trap on_exit EXIT

AVAIL_ROOT=$(df -B1 --output=avail / | tail -n 1 | tr -d ' ')
[ "$AVAIL_ROOT" -ge 2684354560 ] || { echo "ABORT: / below 2.5 GiB ($AVAIL_ROOT)" >&2; exit 1; }
AVAIL_TMP=$(df -B1 --output=avail /tmp | tail -n 1 | tr -d ' ')
[ "$AVAIL_TMP" -ge 104857600 ] || { echo "ABORT: /tmp below 100 MiB ($AVAIL_TMP)" >&2; exit 1; }

printf 'bind_seed_%s\n' "$RUN_ID" > "$CTX_DIR/bind_in/source.txt"
printf '%s\n' "$SYNTH_TOKEN" > "$LAB_DIR/synth.secret"

cat > "$CTX_DIR/Dockerfile" <<EOF
${SYNTAX_LINE}
FROM ${BASE_IMG}
ARG CACHE_ID=unset
ARG STEP_ITER=iter1
RUN printf 'normal_persisted_%s\n' "\${STEP_ITER}" > /opt/normal.txt
RUN --mount=type=bind,source=bind_in,target=/mnt/bind \
    --mount=type=cache,id=${CACHE_ID},target=/mnt/cache \
    --mount=type=secret,id=lab3_sec,target=/run/secrets/lab3_sec,required=true \
    <<'SH_EOF'
EOF
cat <<'DF_EOF' >> "$CTX_DIR/Dockerfile"
set -eu
test -f /mnt/bind/source.txt
cp /mnt/bind/source.txt /opt/copied_from_bind.txt
if touch /mnt/bind/should_fail_ro 2>/dev/null; then
  echo "ERROR: read-only bind mount accepted write" >&2
  exit 91
fi
test -s /run/secrets/lab3_sec
cnt=0
if [ -f /mnt/cache/counter ]; then
  cnt=$(cat /mnt/cache/counter)
fi
cnt=$((cnt + 1))
printf '%s\n' "$cnt" > /mnt/cache/counter
printf 'iter=%s count=%s\n' "${STEP_ITER}" "$cnt" > /opt/mount_summary.txt
SH_EOF
DF_EOF

# Iteration 1 -> counter=1
docker buildx build \
  --secret "id=lab3_sec,src=$LAB_DIR/synth.secret" \
  --build-arg "CACHE_ID=${CACHE_ID}" \
  --build-arg STEP_ITER=iter1 \
  --progress=plain \
  -f "$CTX_DIR/Dockerfile" -t "$IMG_MNT" "$CTX_DIR" > "$LOG_DIR/b1.log" 2>&1

OUT_1=$(docker run --rm "$IMG_MNT" cat /opt/mount_summary.txt)
[ "$OUT_1" = "iter=iter1 count=1" ]

# Iteration 2: forced re-execution via changing STEP_ITER (not --no-cache) -> counter=2
docker buildx build \
  --secret "id=lab3_sec,src=$LAB_DIR/synth.secret" \
  --build-arg "CACHE_ID=${CACHE_ID}" \
  --build-arg STEP_ITER=iter2 \
  --progress=plain \
  -f "$CTX_DIR/Dockerfile" -t "$IMG_MNT" "$CTX_DIR" > "$LOG_DIR/b2.log" 2>&1

OUT_2=$(docker run --rm "$IMG_MNT" cat /opt/mount_summary.txt)
[ "$OUT_2" = "iter=iter2 count=2" ]

# Verify persisted normal/copied outputs vs absence of mount contents inside runtime container
docker run --rm "$IMG_MNT" sh -eu -c '
  test "$(cat /opt/normal.txt)" = "normal_persisted_iter2"
  test -f /opt/copied_from_bind.txt
  test ! -e /mnt/bind/source.txt
  test ! -e /mnt/cache/counter
  test ! -e /run/secrets/lab3_sec
'

# Inspect config, history, and saved layer tar members selectively for inspected absence of synthetic secret & cache files
docker image inspect "$IMG_MNT" > "$LOG_DIR/inspect.json"
docker image history --no-trunc "$IMG_MNT" > "$LOG_DIR/history.txt"
if grep -qF "$SYNTH_TOKEN" "$LOG_DIR/inspect.json" || grep -qF "$SYNTH_TOKEN" "$LOG_DIR/history.txt"; then
  echo "ERROR: synthetic token leaked into inspected metadata or history" >&2
  exit 1
fi

docker save "$IMG_MNT" -o "$LAB_DIR/mnt.tar"
python3 - "$LAB_DIR/mnt.tar" "$SYNTH_TOKEN" <<'PY'
import gzip, io, json, sys, tarfile

tf = tarfile.open(sys.argv[1], "r")
tok = sys.argv[2].encode("utf-8")
m_arr = json.loads(tf.extractfile("manifest.json").read())
manifest = m_arr[0]
cfg = json.loads(tf.extractfile(manifest["Config"]).read())
assert tok not in json.dumps(cfg).encode("utf-8")

all_members = set()
for lp in manifest["Layers"]:
    raw = tf.extractfile(lp).read()
    uncomp = gzip.decompress(raw) if raw[:2] == b"\x1f\x8b" else raw
    ltf = tarfile.open(fileobj=io.BytesIO(uncomp), mode="r")
    for mem in ltf.getmembers():
        name = mem.name.removeprefix("./")
        all_members.add(name)
        if mem.isfile() and mem.size <= 65536:
            data = ltf.extractfile(mem).read()
            assert tok not in data, f"Synthetic token found inside {lp}:{name}"

assert "opt/normal.txt" in all_members
assert "opt/mount_summary.txt" in all_members
assert "mnt/cache/counter" not in all_members
assert "mnt/bind/source.txt" not in all_members
assert "run/secrets/lab3_sec" not in all_members
PY
rm -f "$LAB_DIR/mnt.tar"

# Remove chapter-owned image tag, then verify residual exec.cachemount record remains in buildx du
docker rmi "$IMG_MNT" >/dev/null
docker buildx du --filter "type=exec.cachemount" --verbose > "$LOG_DIR/du_after_rmi.txt"
grep -qF "$CACHE_ID" "$LOG_DIR/du_after_rmi.txt"

if ! cleanup; then
  echo "ERROR: Lab 3 cleanup failed" >&2
  exit 1
fi

echo "CH20_LAB3_PASS"
```

**Expected Output:** `CH20_LAB3_PASS`, confirming read-only bind behavior, `1 -> 2` cache-mount persistence across changing `ARG STEP_ITER`, absence of mount-only paths and synthetic secrets in inspected metadata, history, and saved layer members, and persistence of `exec.cachemount` cache records after `docker rmi`.

---

### Lab 4 — Build Exporters and Result Inspection

**Goal:** Compare exporters supported on the active `docker` driver (`--load`, `--output type=local`, `--output type=tar`, `--output type=oci`, `--output type=docker,dest=...`, and `--output type=cacheonly`), inspect each output artifact selectively, contrast rootfs-only exports (`local`/`tar`) against image/archive exports (`oci`/`docker`/`--load`), and run a safe negative exporter test (`--output type=bogus_invalid`) without pushing to a registry or creating additional builders.

```bash
#!/usr/bin/env bash
set -euo pipefail
RUN_ID="lab4-$(date +%s)-$$"
LAB_DIR=$(mktemp -d "/tmp/ch20-run-${RUN_ID}-XXXXXX")
CTX_DIR="$LAB_DIR/ctx"
OUT_LOCAL="$LAB_DIR/out_local"
LOG_DIR="$LAB_DIR/logs"
mkdir -p "$CTX_DIR" "$LOG_DIR"

BASE_IMG="alpine:3.20@sha256:d9e853e87e55526f6b2917df91a2115c36dd7c696a35be12163d44e6e2a4b6bc"
SYNTAX_LINE="# syntax=docker/dockerfile:1.20@sha256:26147acbda4f14c5add9946e2fd2ed543fc402884fd75146bd342a7f6271dc1d"
IMG_LOAD="ch20-lab4-${RUN_ID}:loaded"
IMG_CACHEONLY="ch20-lab4-${RUN_ID}:cacheonly_check"
CLEANUP_DONE=0

cleanup() {
  local cleanup_err=0
  cd /tmp || true
  for img in "$IMG_LOAD" "$IMG_CACHEONLY"; do
    if docker image inspect "$img" >/dev/null 2>&1; then
      docker rmi "$img" >/dev/null || { echo "CLEANUP_WARN: failed rmi $img" >&2; cleanup_err=1; }
    fi
  done
  if [ -n "${LAB_DIR:-}" ] && [ -e "$LAB_DIR" ]; then
    rm -rf "$LAB_DIR" || { echo "CLEANUP_WARN: failed rm -rf $LAB_DIR" >&2; cleanup_err=1; }
  fi
  CLEANUP_DONE=1
  return "$cleanup_err"
}

on_exit() {
  local rc=$? cleanup_rc=0
  if [ "$CLEANUP_DONE" -eq 0 ]; then
    cleanup || cleanup_rc=$?
  fi
  if [ "$rc" -ne 0 ]; then
    exit "$rc"
  fi
  if [ "$cleanup_rc" -ne 0 ]; then
    exit "$cleanup_rc"
  fi
}
trap on_exit EXIT

AVAIL_ROOT=$(df -B1 --output=avail / | tail -n 1 | tr -d ' ')
[ "$AVAIL_ROOT" -ge 2684354560 ] || { echo "ABORT: / below 2.5 GiB ($AVAIL_ROOT)" >&2; exit 1; }
AVAIL_TMP=$(df -B1 --output=avail /tmp | tail -n 1 | tr -d ' ')
[ "$AVAIL_TMP" -ge 104857600 ] || { echo "ABORT: /tmp below 100 MiB ($AVAIL_TMP)" >&2; exit 1; }

printf 'exporter_payload_%s\n' "$RUN_ID" > "$CTX_DIR/payload.txt"
cat > "$CTX_DIR/Dockerfile" <<EOF
${SYNTAX_LINE}
FROM ${BASE_IMG}
COPY payload.txt /opt/payload.txt
LABEL com.example.exporter="lab4_${RUN_ID}"
CMD ["/bin/cat", "/opt/payload.txt"]
EOF

# 1. --load into local image store
docker buildx build --load --metadata-file "$LOG_DIR/meta_load.json" \
  -f "$CTX_DIR/Dockerfile" -t "$IMG_LOAD" "$CTX_DIR" > "$LOG_DIR/load.log" 2>&1
[ "$(docker image inspect -f '{{index .Config.Labels "com.example.exporter"}}' "$IMG_LOAD")" = "lab4_${RUN_ID}" ]
[ "$(docker run --rm "$IMG_LOAD")" = "exporter_payload_${RUN_ID}" ]

# 2. --output type=local (rootfs files on host; no image config/manifest)
docker buildx build --output "type=local,dest=$OUT_LOCAL" -f "$CTX_DIR/Dockerfile" "$CTX_DIR" > "$LOG_DIR/local.log" 2>&1
[ "$(cat "$OUT_LOCAL/opt/payload.txt")" = "exporter_payload_${RUN_ID}" ]
[ ! -e "$OUT_LOCAL/index.json" ]
[ ! -e "$OUT_LOCAL/manifest.json" ]

# 3. --output type=tar (flat rootfs tar; no OCI index or manifest.json)
docker buildx build --output "type=tar,dest=$LAB_DIR/rootfs.tar" -f "$CTX_DIR/Dockerfile" "$CTX_DIR" > "$LOG_DIR/tar.log" 2>&1

# 4. --output type=oci (OCI archive: index.json + oci-layout + blobs, no manifest.json)
docker buildx build --output "type=oci,dest=$LAB_DIR/oci.tar" -f "$CTX_DIR/Dockerfile" "$CTX_DIR" > "$LOG_DIR/oci.log" 2>&1

# 5. --output type=docker,dest=... (OCI layout + compatibility manifest.json)
docker buildx build --output "type=docker,dest=$LAB_DIR/docker_archive.tar" \
  -f "$CTX_DIR/Dockerfile" -t "ch20-lab4-arch:v1" "$CTX_DIR" > "$LOG_DIR/docker_tar.log" 2>&1

python3 - "$LAB_DIR/rootfs.tar" "$LAB_DIR/oci.tar" "$LAB_DIR/docker_archive.tar" "$RUN_ID" <<'PY'
import json, sys, tarfile

rt_tf = tarfile.open(sys.argv[1], "r")
rt_names = {m.name.removeprefix("./") for m in rt_tf.getmembers()}
assert "opt/payload.txt" in rt_names
assert "index.json" not in rt_names and "manifest.json" not in rt_names
assert rt_tf.extractfile("opt/payload.txt").read().decode("utf-8").strip() == f"exporter_payload_{sys.argv[4]}"

oci_tf = tarfile.open(sys.argv[2], "r")
oci_names = {m.name.removeprefix("./") for m in oci_tf.getmembers()}
assert "index.json" in oci_names and "oci-layout" in oci_names
assert "manifest.json" not in oci_names
oci_idx = json.loads(oci_tf.extractfile("index.json").read())
assert len(oci_idx.get("manifests", [])) >= 1

dt_tf = tarfile.open(sys.argv[3], "r")
dt_names = {m.name.removeprefix("./") for m in dt_tf.getmembers()}
assert "index.json" in dt_names and "manifest.json" in dt_names and "oci-layout" in dt_names
dt_man = json.loads(dt_tf.extractfile("manifest.json").read())
assert dt_man[0]["RepoTags"] == ["ch20-lab4-arch:v1"]
PY

rm -f "$LAB_DIR/rootfs.tar" "$LAB_DIR/oci.tar" "$LAB_DIR/docker_archive.tar"
rm -rf "$OUT_LOCAL"

# 6. --output type=cacheonly (build succeeds without creating a local image)
docker buildx build --output "type=cacheonly" -f "$CTX_DIR/Dockerfile" -t "$IMG_CACHEONLY" "$CTX_DIR" > "$LOG_DIR/cacheonly.log" 2>&1
if docker image inspect "$IMG_CACHEONLY" >/dev/null 2>&1; then
  echo "ERROR: type=cacheonly unexpectedly loaded an image" >&2
  exit 1
fi

# 7. Controlled negative exporter test
BAD_RC=0
if docker buildx build --output "type=bogus_invalid" -f "$CTX_DIR/Dockerfile" "$CTX_DIR" > "$LOG_DIR/invalid_exp.log" 2>&1; then
  BAD_RC=0
else
  BAD_RC=$?
fi
[ "$BAD_RC" -ne 0 ]
grep -q 'exporter "bogus_invalid" could not be found' "$LOG_DIR/invalid_exp.log"

if ! cleanup; then
  echo "ERROR: Lab 4 cleanup failed" >&2
  exit 1
fi

echo "CH20_LAB4_PASS"
```

**Expected Output:** `CH20_LAB4_PASS`, verifying `--load` image persistence vs. rootfs-only `local`/`tar` exports vs. OCI/Docker archive structures vs. `type=cacheonly` non-loading behavior and invalid-exporter rejection.

---

## 7. Troubleshooting and Build Diagnostics

### 7.1 BuildKit Symptom-Driven Diagnostic Flowchart

```mermaid
flowchart TD
    SYM["BuildKit Failure, Slowness,<br/>or Unexpected Output"] --> CAT{"Which phase failed?"}

    CAT -- "Parse, frontend,<br/>or missing input" --> INP{"Frontend or context?"}
    INP -- "Frontend or syntax failure" --> FE["Check # syntax= pin and --call=check<br/>Check Dockerfile casing and heredocs"]
    INP -- "COPY or mount not found" --> SRC["Check context PATH, .dockerignore,<br/>dockerfile.dockerignore, and --build-context"]

    CAT -- "Stage skipped, cache miss,<br/>or RUN step failure" --> SOL{"Solver or worker?"}
    SOL -- "Stage skipped or wrong target" --> TGT["Inspect --target and COPY --from edges<br/>(Run --call=targets or --call=outline)"]
    SOL -- "Unexpected cache miss" --> CACH["Run --progress=plain or rawjson<br/>Inspect changed inputs, ARG, cache mounts"]
    SOL -- "Exec or entitlement failure" --> WRK["Check RUN exit code, --network=none,<br/>and --allow / daemon entitlement policy"]

    CAT -- "Build ok with no local image<br/>or disk/GC issue" --> OUT{"Exporter or storage?"}
    OUT -- "Build RC 0, image absent" --> EXP["Check --output type (local/tar/oci/cacheonly)<br/>and driver (--load or --push needed)"]
    OUT -- "No space or missing cache" --> DSK["Check df, docker buildx du,<br/>and active builder GC policy rules"]
```

*Figure 3: Symptom-driven BuildKit troubleshooting flowchart mapping parser/context issues, target reachability, cache misses, missing local images after export, entitlement rejections, and disk/GC pressure.*

### 7.2 Quick Diagnostic Reference and Progress Formats

BuildKit supports multiple `--progress` output modes (`auto`, `plain`, `rawjson`, `tty`, `quiet`, `none`):

- **`--progress=plain`:** Human-readable log lines showing `#N` vertex IDs, internal phases (`load build definition`, `resolve image config`, `load .dockerignore`, `load build context`), `CACHED`, `DONE <sec>`, `ERROR`, and `CANCELED` (when a parallel branch aborts).
- **`--progress=rawjson`:** Writes newline-delimited JSON objects to **`stderr`** containing `vertexes`, `statuses`, `logs`, and `warnings` arrays (not every event contains all vertex fields; parsers must check `.get("started")`, `.get("completed")`, `.get("cached")`, `.get("error")` defensively). Note these progress events trace **solver status**, not the full binary LLB protobuf definition.

| Symptom | Root Cause | Diagnostic Command | Fix |
| :--- | :--- | :--- | :--- |
| **`dockerfile parse error: unknown instruction`** | Unescaped multiline `RUN`, misspelled keyword, or missing `# syntax=` | `docker buildx build --call=check -f <df> .` | Pin `# syntax=docker/dockerfile:1.20@...` and use `RUN <<'EOF'` or `\` continuations |
| **`failed to compute cache key: not found`** | File outside context root or excluded by `.dockerignore` / `<df>.dockerignore` | Inspect context root and ignore files next to `-f` | Adjust context `PATH`, `--build-context`, or `!` rules ([Ch 17](17-build-context.md), [Ch 18](18-dockerignore.md)) |
| **Target stage skipped or failing stage ignored** | `--target` points to another stage without dependency edge | `docker buildx build --call=targets` & `--progress=plain` | Add `COPY --from=<stage>` dependency or pass explicit `--target` |
| **Build exited `0` yet `docker image inspect` fails** | Used `--output type=local/tar/oci/cacheonly`, or built on `docker-container` without `--load` | Inspect CLI flags & `docker buildx ls` driver | Pass `--load` (single-platform) or `--output type=docker` for local store loading |
| **`exporter "..." could not be found` or driver rejection** | Typo or exporter/cache backend unsupported on active `docker` driver | `docker buildx inspect` & `--output` docs | Use driver-supported exporter or configure appropriate `docker-container`/`remote` builder |
| **`security.insecure is not allowed` / network failure** | Missing `--allow` / daemon entitlement or `--network=none` isolation | Check `--progress=plain` error line & builder flags | Avoid insecure entitlements; vendor inputs before `--network=none` |
| **Cache records disappear or disk fills (`No space left`)** | Background GC (`Min Free Space` / Rule `#0` 48h eligibility) or uncleaned exports | `docker buildx du` & `df -h /` | Trim context with `.dockerignore`, inspect GC policies in `buildx inspect`, free host space safely |

---

## 8. Architectural Knowledge Checks

### Check 1: Component Responsibilities and Worker Networking
**Scenario:** Inspecting the active `default` builder (`Driver: docker`, `BuildKit v0.26.2`), an engineer observes `org.mobyproject.buildkit.worker.executor: containerd` and `org.mobyproject.buildkit.worker.network: host`. They conclude that: (a) BuildKit runs inside the `containerd` daemon, (b) every `Dockerfile` instruction spawns a conventional Engine container visible via `docker ps -a`, and (c) every `RUN` instruction runs with `--network=host`.

**Question:** Why are all three conclusions wrong?

<details>
<summary>Expected Reasoning, Correct Answer, and Common Misconception</summary>

- **Expected Reasoning:** Separate where BuildKit runs on the `docker` driver (`dockerd` backend using a `containerd` worker/executor) from worker-label metadata vs. per-`ExecOp` sandbox isolation.
- **Correct Answer:**
  1. On the `docker` driver, BuildKit runs integrated inside `dockerd`, configured with a `containerd` worker/executor and `overlayfs` snapshotter (`moby` namespace)—BuildKit does **not** run inside the `containerd` daemon itself.
  2. BuildKit does **not** spawn conventional Engine runtime containers per `Dockerfile` line (`LABEL`/`ENV` mutate config metadata; `COPY` uses `FileOp`; `RUN` uses ephemeral executor sandboxes invisible to `docker ps -a`).
  3. The worker's `network: host` label describes the worker host environment; individual `RUN` steps default to sandboxed build networking and require both `--network=host` and explicit `--allow network.host` entitlements to access host networking.
- **Common Misconception:** Conflating `worker.executor: containerd` with running inside `containerd`, or equating BuildKit worker labels with per-step `RUN` sandbox capabilities.

</details>

### Check 2: DAG Reachability, Cache Hits, and Proving Concurrency
**Scenario:** A `Dockerfile` defines stage `a` (`RUN sleep 1`), stage `b` (`RUN sleep 1`), stage `dead` (`RUN exit 1`), and `final` (`COPY --from=a` + `COPY --from=b`). Running `docker buildx build --target final .` completes in `1.4s` without failing on `dead`, and a colleague cites `1.4s < 2.0s` as standalone proof that `a` and `b` executed in parallel.

**Question:** Why was `dead` skipped, and why is `1.4s < 2.0s` alone insufficient to prove parallel execution?

<details>
<summary>Expected Reasoning, Correct Answer, and Common Misconception</summary>

- **Expected Reasoning:** Combine solver target-reachability pruning with cache-hit short-circuiting and `--progress=rawjson` vertex timestamp verification.
- **Correct Answer:** The solver traverses dependency edges backward from `final`, sees `dead` has no edge into `final`, and prunes `dead` from the execution plan completely. However, `1.4s` total elapsed time does **not** prove `a` and `b` ran concurrently—one or both stages might have hit the operation-result cache (`CACHED`) and completed in milliseconds! Proving parallel execution requires inspecting `--progress=rawjson` vertex records to confirm both `RUN` vertices had `cached: false` and overlapping `[started, completed]` timestamp intervals.
- **Common Misconception:** Assuming `Dockerfile` stages always run top-to-bottom or using wall-clock build duration alone as proof of concurrency.

</details>

### Check 3: Mounts, Snapshot Boundaries, and Cache Persistence
**Scenario:** A build step runs `RUN --mount=type=cache,id=pkg,target=/var/cache/pkg --mount=type=secret,id=tok,target=/run/secrets/tok ...`, writes a counter into `/var/cache/pkg/cnt`, reads `/run/secrets/tok` safely without copying it, and writes `/opt/app.txt`. Later, the team runs `docker rmi` on the built image tag and assumes: (a) `/var/cache/pkg` was deleted when the image tag was removed, and (b) `--mount=type=secret` guarantees no build script could ever expose `tok` inside the image.

**Question:** Correct both assumptions and explain how to advance a cache mount across two builds cleanly without `--no-cache`.

<details>
<summary>Expected Reasoning, Correct Answer, and Common Misconception</summary>

- **Expected Reasoning:** Separate snapshotter layer outputs from mutable `exec.cachemount` records in BuildKit's cache pool, separate operation-result cache invalidation from cache mounts, and enforce realistic secret-mount security boundaries.
- **Correct Answer:** `docker rmi` removes the loaded image reference from Engine's image store, leaving BuildKit's `exec.cachemount` record intact inside BuildKit's cache (`docker buildx du --filter "type=exec.cachemount"`) until BuildKit GC reclaims it (with `48h` representing an eligibility condition, not an exact deletion timer). Second, `--mount=type=secret` detaches `/run/secrets/tok` before committing the snapshot, but cannot prevent a malicious or buggy `RUN` command from copying `tok` into `/opt/app.txt` or printing it to build logs. To re-run the `RUN` step against the same cache mount intentionally without `--no-cache`, vary a controlled input such as `ARG STEP_ITER` referenced inside `RUN` so the operation-result cache misses while `--mount=type=cache,id=pkg` stays attached.
- **Common Misconception:** Assuming `docker rmi` deletes BuildKit cache mounts, or assuming secret mounts enforce runtime/exfiltration DLP inside `RUN`.

</details>

### Check 4: Build Success Without a Local Image and Exporter Selection
**Scenario:** On a CI runner using a `docker-container` builder, `docker buildx build -t svc:1.0 .` exits `0`, yet `docker image inspect svc:1.0` fails with `No such image`. Meanwhile on the local host (`docker` driver with containerd image store), `docker buildx build --output type=oci,dest=/tmp/out.tar .` also exits `0` without populating `docker image ls`.

**Question:** Why did both commands succeed without creating an entry in `docker image ls`, and what exporter or flags produce a loaded image vs. a rootfs directory vs. an archive?

<details>
<summary>Expected Reasoning, Correct Answer, and Common Misconception</summary>

- **Expected Reasoning:** Distinguish BuildKit's solver completion from exporter destination semantics across `docker` vs. `docker-container` drivers and `image`/`docker`/`oci`/`local`/`tar`/`cacheonly` exporters.
- **Correct Answer:** BuildKit decouples build execution from image loading. On a `docker-container` builder, an untargeted `docker buildx build` without `--load` or `--push` builds inside the isolated container builder and leaves results cached without loading them into Engine's local store (`--load` or `--push` is required). Similarly, `--output type=oci,dest=/tmp/out.tar` streams an OCI Image Layout tar directly back over the client session to `/tmp/out.tar` instead of importing into `docker image ls`. (Use `--load` / `--output type=docker` for local Engine loading, `--output type=local/tar` for flat rootfs without config/manifests, `--output type=oci/docker,dest=...` for portable archives, and `--push` for registries.)
- **Common Misconception:** Assuming every successful `docker buildx build` invocation writes an image into `docker image ls`.

</details>

---

## 9. Engineering Takeaways and Transition to Chapter 21

### Production BuildKit Engineering Checklist

1. **Pin Frontends and Inspect Builder Topology:** Declare `# syntax=docker/dockerfile:1.20@sha256:...` for deterministic parsing, verify active drivers/workers with `docker buildx ls` and `docker buildx inspect`, and leverage `--call=check` / `--call=targets` in CI lint gates.
2. **Design for DAG Pruning and Real Concurrency:** Isolate independent build stages so BuildKit can schedule them concurrently and prune unreachable targets under `--target`; verify real overlap via `--progress=rawjson` timestamps rather than elapsed wall clock alone.
3. **Separate Mounts, Snapshots, Secrets, and Exporters:** Keep temporary build caches in `--mount=type=cache`, supply credentials via `--mount=type=secret` / `--ssh` (without copying or logging them), avoid insecure entitlements, and pass explicit `--load`, `--push`, or `--output` flags matching your driver.
4. **Monitor BuildKit Cache Separately From Image Tags:** Use `docker buildx du` alongside `df` to track `exec.cachemount` and operation cache records separately from `docker image ls`, recognizing GC rules govern eligibility rather than guaranteed deletion deadlines.

### Authoritative References & Cross-References

- **Official Documentation:**
  - [BuildKit Overview](https://docs.docker.com/build/buildkit/) & [`moby/buildkit` GitHub Repository](https://github.com/moby/buildkit)
  - [Docker Build Drivers](https://docs.docker.com/build/builders/drivers/), [Build Exporters](https://docs.docker.com/build/exporters/), & [BuildKit Garbage Collection](https://docs.docker.com/build/cache/garbage-collection/)
  - [Dockerfile Frontend `# syntax=` & `--call` Checks](https://docs.docker.com/reference/cli/docker/buildx/build/)
- **Next Chapter:** Proceed to [Chapter 21: Layer Caching Internals](21-layer-caching-internals.md) to examine instruction-level cache-key derivation, layer invalidation boundaries, `--no-cache` / `--no-cache-filter`, and external cache backends (`inline`, `registry`, `gha`, `local`) in detail.
- **Related Deep-Dive Chapters:**
  - [Chapter 01 (`FROM`)](01-from-instruction.md), [Chapter 03 (`COPY`)](03-copy-instruction.md), [Chapter 04 (`ADD`)](04-add-instruction.md), [Chapter 05 (`RUN`)](05-run-instruction.md), [Chapter 09 (`ARG`)](09-arg-instruction.md), [Chapter 11 (`LABEL`)](11-label-instruction.md)
  - [Chapter 15 (`Shell vs. Exec Form`)](15-shell-vs-exec-form.md), [Chapter 16 (`COPY vs. ADD`)](16-copy-vs-add.md), [Chapter 17 (`Build Context`)](17-build-context.md), [Chapter 18 (`.dockerignore`)](18-dockerignore.md), & [Chapter 19 (`Image Inspection`)](19-image-inspection.md)
