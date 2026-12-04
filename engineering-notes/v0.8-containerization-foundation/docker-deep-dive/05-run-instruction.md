# RUN Explained: Build-Time Execution, Snapshots, Caching, and Mount Boundaries

---

## 1. RUN — Overview and Mental Model

### 1.1 Build-Time Execution vs. Configuration State

Instructions in a `Dockerfile` shape container image configuration, build-time variable scope, working directory state, and filesystem snapshots in distinct ways rather than splitting cleanly into two mutually exclusive buckets: `FROM` establishes the initial stage base filesystem and inherited config, `WORKDIR` updates working-directory metadata **and creates the directory if missing**, `ARG` declares build-time variables that participate in variable scope and step execution definitions, `COPY` and `ADD` transfer artifacts into filesystem layers, and `RUN` executes commands **at image build time**, capturing resulting filesystem changes on exit status `0`.

> [!IMPORTANT]
> `RUN` executes during `docker build`, whereas `CMD` and `ENTRYPOINT` define the default process executed when a container starts via `docker run`. Shell variables, working-directory changes (`cd`), background processes, or in-memory daemons started inside one `RUN` step vanish when that step exits; only filesystem mutations committed on exit code `0` carry forward.

```dockerfile
# syntax=docker/dockerfile:1.20
FROM alpine:3.20
WORKDIR /app

# Shell-form RUN: executes through active SHELL (default ["/bin/sh", "-c"])
RUN echo "build-stage-init" > /app/status.txt

# Exec-form RUN (direct binary): executes /bin/chmod directly with NO shell
RUN ["/bin/chmod", "0644", "/app/status.txt"]

# Exec-form RUN explicitly invoking a shell: caller intentionally launches /bin/sh
RUN ["/bin/sh", "-c", "printf 'mode_set\n' >> /app/status.txt"]
```

A common source of confusion is equating a `RUN` step with launching a persistent container via `docker run`. In BuildKit, each `RUN` instruction compiles into an execution node inside an **LLB (Low-Level Builder)** graph, runs inside an ephemeral build sandbox attached to a parent filesystem snapshot, unmounts temporary build mounts, and commits its resulting filesystem snapshot on exit status zero.

### 1.2 Syntax Forms and the `SHELL` Instruction

`RUN` accepts three distinct syntactic patterns:

```dockerfile
# 1. Shell form (whitespace command passed to active SHELL)
RUN [OPTIONS] <command>

# 2. Exec / JSON-array form (no implicit shell invocation)
RUN [OPTIONS] ["<executable>", "<arg1>", ...]

# 3. Here-document form (multi-line script stream; stable since dockerfile:1.4)
RUN [OPTIONS] <<EOF
<commands or #!interpreter script>
EOF
```

| Aspect | Shell Form (`RUN cmd`) | Exec Form (`RUN ["bin", "arg"]`) | Here-Document (`RUN <<EOF`) |
| :--- | :--- | :--- | :--- |
| **Wrapper Binary** | Prepends active `SHELL` (Linux default `["/bin/sh", "-c"]`; Windows default `["cmd", "/S", "/C"]`) | None (`exec` directly with exact `argv`) | Active `SHELL` unless line 1 contains `#!interpreter` |
| **Variable Expansion (`$VAR`)** | Expanded by shell from `ENV`/`ARG` | Literal `$VAR` string unless binary (e.g., `/bin/sh`) expands it | Two distinct stages: unquoted `<<EOF` enables Dockerfile expansion whereas `<<'EOF'` disables Dockerfile expansion; any shell interpreter launched for `RUN` still performs execution-time `$VAR` expansion from active `ENV`/`ARG` |
| **Shell Operators (`&&`, `\|`, `>`)** | Interpreted by shell | Passed as literal CLI arguments | Interpreted by script interpreter |
| **JSON Quoting Rules** | Not required | Strict JSON double quotes (`"..."`); backslashes must be escaped | Not required |
| **`SHELL` Override Effect** | Uses latest preceding `SHELL` | Completely ignored (unless JSON array explicitly calls `/bin/sh`) | Used when no `#!` shebang is declared |

Because no standalone `SHELL` chapter exists in this handbook series, `SHELL` semantics are covered here for build-time instructions (for cross-instruction runtime comparison with `CMD` and `ENTRYPOINT`, see [Chapter 15: Shell vs. Exec Form](15-shell-vs-exec-form.md)):

- **Syntax constraint:** `SHELL` accepts **only JSON-array form** (`SHELL ["executable", "param1", ...]`). Introduced in Docker Engine `1.12`, its default on Linux is `["/bin/sh", "-c"]` and on Windows is `["cmd", "/S", "/C"]`.
- **Sequential & multi-stage inheritance:** `SHELL` applies to all subsequent shell-form `RUN`, `CMD`, and `ENTRYPOINT` instructions in the same stage until another `SHELL` instruction replaces it. An independent `FROM <base_image>` starts with whatever `SHELL` that base image configures, whereas a derived stage (`FROM <earlier_stage>`) **inherits the `SHELL` configuration carried by that earlier stage**.
- **Config impact:** Calling `SHELL` multiple times is additive-by-replacement (only the most recent `SHELL` applies to subsequent lines). Changing `SHELL` modifies the effective execution definition of downstream shell-form `RUN` steps and therefore invalidates their build cache.

### 1.3 `RUN` Options and Compatibility Reference

Modern `RUN` capabilities depend on the Dockerfile parser frontend declared via `# syntax=...` as well as BuildKit engine capabilities and daemon entitlements. Note that a feature appearing with a newer stable version in the official Dockerfile reference matrix does not mean it never existed in earlier `-labs` or experimental frontends. Conversely, `docker/dockerfile:1.20` (pinned by digest in this chapter's laboratories) reflects an exact build-tested frontend snapshot, whereas `# syntax=docker/dockerfile:1` floats within the v1 release line.

| Feature / Option | Official Docs `min_version` / Spec Status | Historical Introduction & Option Milestones | Backend / Entitlement Constraints | Verified Authoritative Reference |
| :--- | :--- | :--- | :--- | :--- |
| **`RUN` (shell & exec)** | Built-in core instruction | Core Dockerfile instruction across Engine & BuildKit | None beyond container runtime | [Dockerfile `RUN` reference](https://docs.docker.com/reference/dockerfile/#run) |
| **`SHELL`** | Engine `1.12` | Introduced in Docker Engine `1.12` (JSON-array only) | Target binary must exist in image rootfs | [Dockerfile `SHELL` reference](https://docs.docker.com/reference/dockerfile/#shell) |
| **`RUN --mount`** (`bind`, `cache`, `tmpfs`, `secret`, `ssh`) | Reference table lists `1.3` (`--mount` variable expansion added in `1.3`) | Core mount types stabilized in `docker/dockerfile:1.2.0` after earlier `-labs` builds; individual `type=bind,from=` / `type=cache,sharing=` / `type=tmpfs` sub-option milestones are not itemized separately in the top-level reference table | `type=ssh` requires build-client `--ssh` input (forwarded agent socket or key file) | [`RUN --mount` reference](https://docs.docker.com/reference/dockerfile/#run---mount) |
| **`RUN --mount=type=secret,env=`** | `docker/dockerfile:1.10.0` | `env=` target option introduced in `1.10.0` (`id=` / `target=` available since `1.2.0`) | Must supply `--secret id=...` when `required=true` (optional `required=false` omits target/env if absent) | [`RUN --mount=type=secret`](https://docs.docker.com/reference/dockerfile/#run---mounttypesecret) |
| **`RUN --network`** | `docker/dockerfile:1.3` (`default`, `none`, `host`) | Stabilized in `docker/dockerfile:1.3.0` (earlier experimental builds existed) | `--network=host` requires daemon `--allow-insecure-entitlement network.host` + CLI `--allow network.host` | [`RUN --network` reference](https://docs.docker.com/reference/dockerfile/#run---network) |
| **`RUN <<EOF` (Here-documents)** | `docker/dockerfile:1.4` | Introduced experimentally in `1.3-labs`; promoted to stable in `docker/dockerfile:1.4.0` | Non-shell interpreters declared on line 1 via `#!` must exist in image | [Here-documents reference](https://docs.docker.com/reference/dockerfile/#here-documents) |
| **`RUN --security`** (`sandbox`, `insecure`) | Reference table lists `1.20` | Earlier `-labs` availability existed (e.g., `1.1-labs`) prior to `1.20` table stabilization | `--security=insecure` requires daemon `--allow-insecure-entitlement security.insecure` + CLI `--allow security.insecure` | [`RUN --security` reference](https://docs.docker.com/reference/dockerfile/#run---security) |
| **`RUN --device`** | Reference table lists `1.27` (also earlier `1.14-labs`) | Experimental in `-labs` before stable reference promotion; **documentation-only in this chapter** | Requires BuildKit [`v0.20.0+`](https://github.com/moby/buildkit/releases/tag/v0.20.0), daemon `--allow-insecure-entitlement device`, CLI `--allow device`, and CDI devices | [`RUN --device` reference](https://docs.docker.com/reference/dockerfile/#run---device) |

> [!NOTE]
> **Version vs. Digest References:** A tag such as `docker/dockerfile:1.20` identifies a mutable tag line, whereas `docker/dockerfile:1.20@sha256:26147acbda4f14c5add9946e2fd2ed543fc402884fd75146bd342a7f6271dc1d` pins an immutable manifest digest. Where individual sub-option minor versions (such as `type=cache,sharing=` vs `type=tmpfs`) are omitted by upstream index tables, avoid guessing sub-versions and check release notes in [`moby/buildkit` releases](https://github.com/moby/buildkit/releases) or test against your target frontend image directly.

---

## 2. Visual Execution Model

Understanding why `RUN` exhibits specific caching, filesystem, and failure behaviors requires separating **graph compilation**, **solver cache resolution**, **sandboxed execution**, and **image export serialization** as distinct architectural stages.

![Docker RUN BuildKit Execution, Snapshot, and Export Lifecycle](assets/run/run-execution-and-snapshot-lifecycle.svg)

### 2.1 Execution Pipeline Breakdown

1. **Dockerfile Frontend:** Reads `# syntax=...`, resolves `SHELL`, `ENV`, `WORKDIR`, `USER`, `ARG`, and `RUN` syntax/flags, and translates each build step into an **LLB execution definition (`ExecOp`)** connected by dependency edges inside a Directed Acyclic Graph (DAG).
2. **BuildKit Solver & Cache Lookup:** Schedules ready DAG vertices and checks **available cache records** (local build cache, registry cache imports, inline cache) against representative inputs for the step—including parent filesystem state, execution command, effective `ENV`/`WORKDIR`/`USER`/`SHELL`/`ARG`, mount definitions, input edges, and execution flags (`--network`, `--security`). Cache records determine whether a matching previous result exists for reuse; they are lookup availability, not part of the definition hash itself.
3. **Cache-Hit Bypass:** If a valid cache record matches, BuildKit skips launching an execution sandbox altogether and links directly to the previously stored **Result Snapshot**, feeding subsequent instructions (`COPY`, `RUN`, `CMD`) as their parent state.
4. **Parent State, Execution Environment & Temporary Mounts (On Miss):** BuildKit mounts the immutable **parent filesystem state** alongside the step's execution environment and attaches any temporary `--mount` resources (`bind`, `cache`, `secret`, `ssh`, `tmpfs`) inside the step sandbox. Specific underlying runtimes or storage drivers (`containerd`, `runc`, `overlayfs`, `vfs`, etc.) are builder implementation details rather than fixed OCI guarantees across every BuildKit driver.
5. **Result Snapshot vs. Image Config:** Only if the executed process exits `0` does BuildKit detach all temporary mounts and commit a **Result Snapshot** for downstream steps; a non-zero exit fails the build without committing a successful result snapshot. Arbitrary in-memory shell variables, `cd`, or background processes do not persist across instructions; cross-step metadata changes require `WORKDIR`, `ENV`, `USER`, or `SHELL`.
6. **BuildKit Exporter Serialization vs. `docker save` Packaging:** After the LLB solver finishes, the selected **BuildKit exporter** (`docker`, `oci`, registry push, etc.) serializes layer changes into OCI layer blobs (or reuses existing cached blobs where available—snapshot diffs are not necessarily computed from scratch only at final export time), writes image `config` / `history` / `rootfs.diff_ids`, and emits the final image manifest. By contrast, `docker save` is an engine/CLI command that packages an **already-exported image** out of the local store into an archive—it is not itself BuildKit's export step. Moreover, no-op instructions such as `RUN true` vary in empty-layer/history encoding across builders and exporters (empirically observed locally on BuildKit `v0.26.2` as a 0-member `32`-byte compressed empty tar layer with `empty_layer=false`).

### 2.2 Syntax Dispatch Routing (`Shell`, `Exec`, `SHELL`, and `Heredoc`)

```mermaid
flowchart TD
    S["SHELL ['bin', '-flag']<br/>stage-inherited / overridable"] -.->|"Updates active SHELL prefix"| C
    A["Dockerfile RUN instruction"] --> B{"Syntax form"}
    B -->|"Shell form: RUN cmd"| C["Resolve active SHELL<br/>Linux default: /bin/sh -c"]
    B -->|"Heredoc block"| H{"Has shebang #! on line 1?"}
    H -->|"No shebang (or shell #!)"| C
    H -->|"Non-shell #! (e.g. #!/usr/bin/awk -f)"| I["Invoke declared interpreter directly"]
    B -->|"Exec form: RUN ['bin', 'arg']"| F["Direct exec argv (no implicit shell)"]
    C --> D["Pass raw/heredoc script to active shell"]
    D --> E["Execution-time shell expands $VAR, globs, pipes"]
    F --> G["$VAR, pipes, &amp;&amp; stay literal<br/>unless binary (like /bin/sh) parses them"]
```

---

## 3. Shell Execution and Failure Handling

### 3.1 POSIX Evolution, Alpine BusyBox `ash`, and `pipefail`

Older editions of the POSIX Shell Command Language did **not** standardize `set -o pipefail`, meaning an ordinary shell pipeline `cmd1 | cmd2` exited solely with the exit status of the **last command** (`cmd2`). That historical gap led many engineers to assume that `/bin/sh` or BusyBox `ash` universally lacks `pipefail`.

**Important Technical Distinction:** **POSIX.1-2024** (Austin Group Issue 8) formally added `pipefail` to the POSIX shell specification, and modern distributions vary in whether their `/bin/sh` supports it:

- **Local Empirical Probe (`alpine:3.20@sha256:d9e853e87e55526f6b2917df91a2115c36dd7c696a35be12163d44e6e2a4b6bc`):** Inspecting `/bin/sh` shows `/bin/sh -> /bin/busybox` running **`BusyBox v1.36.1`**. Running `set -o` lists `pipefail` explicitly among supported shell options, `sh -c 'set -o pipefail'` exits `0`, and `sh -c 'set -o pipefail; false | true'` exits `1`.
- **Contrast with Unsupported Options:** Always distinguish a shell *rejecting an unsupported option* (e.g., `sh: set: line 0: illegal option -o invalidopt` exiting non-zero immediately during shell option parsing) from a shell *accepting `-o pipefail` and catching an upstream pipeline failure*. An unsupported-option abort never verifies pipeline semantics; it only proves the shell lacks the flag. Do not assume `pipefail` availability without probing your base image's actual `/bin/sh` binary (`ash`, `dash`, `bash`, etc.).

### 3.2 `set -e` (`errexit`) Mechanics and Standard Exemptions

Developers frequently wrap multi-step `RUN` scripts in `set -e` expecting *any* failing command to abort the build. Under POSIX shell semantics, `set -e` has well-defined exemptions where a non-zero exit does **not** terminate the shell:

1. **Conditional Test Lists:** Commands forming the test expression of `if`, `elif`, `while`, or `until` (e.g., `if false | true` or failing commands inside an `if ...; then` condition block—even inside functions called from that condition in many POSIX shells).
2. **Compound `&&` and `||` Lists (Non-Final Positions):** Any command in an `AND-OR` list *except* the last one (e.g., `false && echo skipped || echo recovered` exits `0` under `set -e`).
3. **Negated Commands (`!`):** Pipelines prefixed with `!`, such as `! grep pattern file`.

**Engineering Rule:** Enable `set -euo pipefail` (where `pipefail` is verified supported by the target shell) rather than `set -e` alone, test explicit compound failure paths, and keep critical prerequisite checks outside `if` / `&&` / `||` exemption contexts when their failure must abort the build.

### 3.3 Shell-Form Chains, Exec-Form Literal Arguments, and Heredocs

- **Why `&&` vs. `;` matters:** Separating commands with `;` (`cmd1; cmd2`) executes `cmd2` regardless of `cmd1`'s exit status; only `cmd2`'s exit status returns to Docker unless `set -e` (outside exemptions) halts execution first. Chaining with `&&` short-circuits immediately when `cmd1` fails.
- **Exec-Form Misconceptions:** Because exec-form `RUN ["cmd", "arg"]` passes `argv` directly without invoking `/bin/sh -c`:
  - Shell syntax tokens (`$VAR`, `*`, `&&`, `||`, `|`, `>`) stay **literal characters** unless the invoked binary itself parses them (such as `RUN ["/bin/sh", "-c", ...]`).
  - Exec form does **not** necessarily trigger a build error if the target executable accepts literal strings cleanly: `RUN ["/bin/echo", "$HOME", "&&", "false"]` exits `0` printing literal `$HOME && false`! Conversely, invoking an executable that does not exist (e.g., `RUN ["/nonexistent/binary"]`) fails immediately at launch.
  - When a `scratch` or standard runtime distroless image contains no `/bin/sh`, shell-form `RUN` fails; **only exec-form `RUN`** referencing an existing binary can execute in that stage (note that *debug variants* of distroless images do include a BusyBox shell, so inspect the actual image rather than assuming every distroless tag lacks a shell).
- **`SHELL` Overrides:** Switching `SHELL` (e.g., `SHELL ["/bin/sh", "-eo", "pipefail", "-c"]` on verified shells or `SHELL ["/bin/bash", "-euo", "pipefail", "-c"]` where Bash is installed) applies to all subsequent shell-form `RUN` lines in that stage (and any child stage deriving `FROM` it). Beware that overriding `SHELL` with `-e` or non-POSIX shells can break copied snippets expecting default `sh` behavior, and setting `SHELL` invalidates downstream shell-form `RUN` cache.
- **Here-Documents (`RUN <<EOF`):** Eliminates fragile `\` line-continuation bugs in long shell scripts, preserves natural indentation, and supports custom first-line `#!` interpreters (such as `#!/usr/bin/awk -f` on minimal images). Distinguish **Dockerfile-level heredoc expansion** (`<<EOF` evaluates frontend variables vs `<<'EOF'` suppresses frontend variable substitution, critical when writing literal scripts with `COPY <<'EOF'`) from **execution-time interpreter expansion**: if a `RUN <<'EOF'` script runs inside `/bin/sh`, the executing shell itself still expands `$VAR` from active `ENV`/`ARG` variables inside the sandbox unless single-quoted or parsed by a non-shell interpreter.

---

## 4. Filesystem Layers and Cache Mechanics

### 4.1 Immutable Layers and OCI Whiteouts (`.wh.*`)

Each filesystem layer exported in an OCI/Docker image is **immutable** once finalized. Deleting a file created in an earlier `RUN` instruction does not shrink or rewrite the earlier layer—instead, the later `RUN` layer records an **OCI whiteout** entry ([OCI Image Layer Specification](https://github.com/opencontainers/image-spec/blob/main/layer.md)):

- **Ordinary Whiteout (`.wh.<filename>`):** Zero-byte marker placed inside the deleting layer to hide a specific regular file, symlink, or directory present in lower layers (e.g., deleting `/opt/blob.bin` emits `opt/.wh.blob.bin`).
- **Opaque Directory Whiteout (`.wh..wh..opq`):** Special marker inside a directory indicating that *all* lower-layer children of that directory are hidden before any new files from the upper layer are applied.

**Empirical Observation on `docker save` & `docker history`:**
Never rely solely on `docker history` to reason about layer deletion or whiteouts: `docker history` hides file-level tar contents and estimates sizes (`8.19kB`, `4.1kB`) rather than revealing `.wh.*` entries. On Docker Engine `29.1.3` / BuildKit `v0.26.2`, exporting via `docker save` writes an OCI-layout `manifest.json` pointing to `blobs/sha256/<digest>` layer tar archives, where inspecting the tarballs directly exposes both the retained `opt/blob.bin` in Layer 1 and `opt/.wh.blob.bin` in Layer 2.

### 4.2 Six Distinct Storage & Size Metrics

Teams frequently misdiagnose image bloat because six different numbers are casually called "image size":

| Storage Metric | What It Actually Measures | Why It Differs From the Others |
| :--- | :--- | :--- |
| **1. Merged Filesystem Size (`du -sh /` vs `--apparent-size`)** | Default `du -sh` sums **allocated filesystem blocks** on the active merged view; `du -sh --apparent-size` sums logical byte lengths | Hides files created in Layer $N$ and deleted via `.wh.*` in Layer $N+1$ (running `du` on a deleted path fails with an error rather than returning `0`) |
| **2. `docker history` Size Column** | Per-instruction delta estimate recorded by image config/engine metadata | Reports heuristic metadata estimates (e.g., `4.1kB` on local `RUN true`) rather than true compressed registry transfer bytes |
| **3. Uncompressed File Payload vs. Tar Stream Size** | Raw byte sum of files vs full tar archive bytes (which include tar headers, metadata, and 512-byte padding) | A `2,097,152`-byte file yields a slightly larger uncompressed tar stream after tar headers/padding |
| **4. Compressed Blob Size vs. Registry Network Transfer** | Compressed OCI blob bytes (`gzip`/`zstd`) vs actual bytes moved during `push`/`pull` | Network transfer can be **much smaller** than total compressed image size when shared base/unchanged layer blobs are **deduplicated** and skipped by the registry |
| **5. `docker save` Archive Size** | Uncompressed/packaged archive generated from an existing local image bundling manifest, config, and layer blobs | Represents local image-store packaging—not BuildKit export itself and not identical to compressed registry network transfer |
| **6. Docker Accounting (`docker system df`) vs. Physical Disk Allocation** | Docker/BuildKit inventory of image layers, containers, volumes, and cache records vs kernel physical blocks | Deduplication, CoW snapshotter sharing, sparse blocks, and `docker rmi` leaving BuildKit build cache intact mean freeing image tags rarely reclaims identical physical bytes immediately |

> [!WARNING]
> **Compressibility Trap in Synthetic Tests:** Creating a zero-filled `2 MiB` file via `dd if=/dev/zero` adds `2,097,152` file payload bytes (slightly more in uncompressed tar headers/padding), yet compresses down to `2,168` bytes in our measured gzipped OCI layer blob. Never equate zero-filled uncompressed sizes with compressed registry transfer bytes—and avoid assuming uniform compression ratios for real compiled binaries without measuring them.

### 4.3 Multi-Factor Cache Keys, Cache Records, and Build Flags

BuildKit's solver decides whether to reuse a cached `RUN` vertex by matching two distinct concepts:
1. **Cache-Key / Definition Inputs:** The exact execution graph node—parent filesystem snapshot, LLB command/args, effective environment (`ENV`, `WORKDIR`, `USER`, `SHELL`), active `ARG` scope values (**even `ARG` variables never referenced inside the `RUN` command string**), mount specifications and input digests (e.g., `bind` file metadata), execution flags (`--network`, `--security`), and frontend LLB output.
2. **Cache-Record Availability:** Whether a matching result entry already exists in local BuildKit storage or imported remote cache (`--cache-from`). Availability determines *reusability*—cache records are **not** inputs hashed into the step definition.

Furthermore, upstream invalidation does not blindly mean every unrelated vertex re-runs under all BuildKit graphs: independent multi-stage branches or isolated mounts not depending on the invalidated stage can still resolve from cache, while linear dependent steps cascade downstream misses.

| Mechanism / Flag | Effect on Instruction-Result Cache | Effect on `--mount=type=cache` Contents | Effect on Base Image / Remote State |
| :--- | :--- | :--- | :--- |
| **`docker build` (normal)** | Reuses matching `RUN` result snapshots | Persists & reuses cache directory contents | Uses locally cached base image metadata unless stale/missing |
| **`--pull`** | Re-evaluates steps only if pulled base/frontend digest actually changes | Unchanged | Checks remote registry for newer base/frontend manifests |
| **`--no-cache`** | Bypasses instruction-result cache reuse across build steps | **Does NOT invoke global builder cache pruning**; on our tested BuildKit `v0.26.2` (`docker` driver), `--no-cache` initialized the matched vertex's cache mount cleanly at `1` during that invocation while leaving unrelated persistent cache IDs intact (`1 -> 2`). **Do not assume cache mount contents universally survive `--no-cache` unchanged or generalize this behavior to every BuildKit version/driver** | Does not automatically refresh external base tags unless combined with `--pull` |
| **`--no-cache-filter=<stage>`** | Bypasses instruction cache reuse only for named target stage(s) | Same per-vertex bypass on filtered stage(s) without globally pruning unrelated cache mounts | Leaves other unrelated stages cache-eligible |
| **`--mount=type=secret` (bytes changed)** | **Secret byte changes do NOT invalidate instruction cache** (changing secret `id=`/`target=`/`env=` *does*); use `ARG CACHEBUST` when fresh execution is required | N/A | N/A |
| **`--mount=type=cache`** | Stores intermediate artifacts outside snapshot layers; **not guaranteed durable** (subject to builder GC) | Reused across builds by `id=` and `sharing=` mode | Independent of upstream OS package repo drift unless `RUN` re-executes |

---

## 5. BuildKit Mounts and Execution Controls

Build-time mounts (`RUN --mount`) expose external or ephemeral directories **only for the duration of a single `RUN` vertex**. Unlike Dockerfile instructions that write into the target filesystem, mount points themselves are unmounted before BuildKit snapshots the result—*however*, temporary attachment must never be confused with security isolation or storage durability.

### 5.1 Comparing All Five `RUN --mount` Types

| Mount Type | Typical Options | Backing Storage Lifetime | Layer Persistence Behavior | Key Caveats & Trade-offs |
| :--- | :--- | :--- | :--- | :--- |
| **`type=bind`** | `source=`, `target=`, `from=` (stage/image), `rw` (default `ro`) | Build context or prior stage snapshot; `rw` writes live only in transient sandbox | Zero persistence (`rw` mutations discarded after step; copy explicitly to persist) | Default `ro` raises `Read-only file system` on writes; invalidates step on source file metadata changes (excluding `mtime`) |
| **`type=cache`** | `id=`, `target=`, `from=`, `source=`, `sharing=shared\|private\|locked`, `uid=`, `gid=`, `mode=` | Builder-managed persistent cache volume | Not serialized into output image layers | **No durability guarantee** (can be evicted under BuildKit GC); `sharing=locked` prevents concurrent corruption (`apt`), `shared` allows concurrent access (`go`/`pip`), `private` forks on contention |
| **`type=tmpfs`** | `target=`, `size=` | Kernel `tmpfs` mount (virtual memory; swap-backed unless configured otherwise) | Never serialized into image layers | Ideal for scratch archives unpacked & built mid-step; do not assume all host configurations guarantee physical RAM-only residency without swap controls |
| **`type=secret`** | `id=`, `target=` (`/run/secrets/<id>` default), `env=` (`dockerfile:1.10.0+`), `required=true\|false` (default `false`), `mode=`, `uid=`, `gid=` | Host build CLI `--secret` input; ephemeral attachment (`required=false` omits absent secret without failing; `required=true` aborts pre-exec) | Not mounted in final image **unless command writes/exposes data outside mount** | **Does NOT prevent exfiltration through `stdout`/`stderr` build logs, filesystem writes/copies, persistent `--mount=type=cache` directories, exported layers, or build artifacts/attestations**; audit all artifacts rather than inspecting `/run/secrets` alone |
| **`type=ssh`** *(docs-only here)* | `id=`, `target=`, `required=true\|false`, `mode=`, `uid=`, `gid=` | Client `--ssh` input (forwarded SSH agent socket `--ssh default` **or** client key/PEM file via `--ssh id=<path>`) | Ephemeral socket access; never baked into layers automatically | Bound to client agent keys or supplied key files; do not confuse build-time `--ssh` with baking private keys into contexts, and avoid exposing SSH access to untrusted build steps |

> [!CAUTION]
> **Critical Distinction — Build-Time vs. Runtime Mounts:** `RUN --mount` exists strictly at `docker build` time inside BuildKit and leaves no volume declaration or runtime bind mount in the exported image. Container runtime mounts (`docker run -v` / `--mount`) are covered separately in [Chapter 31: Bind Mount vs. Volume](31-bind-mount-vs-volume.md).

### 5.2 Network Isolation (`--network`), Security Sandboxes (`--security`), and Devices (`--device`)

- **`RUN --network=<mode>`** (`dockerfile:1.3+`):
  - `default`: Uses BuildKit's standard container build networking (outbound/bridge connectivity per builder setup).
  - `none`: Restricts the step to loopback networking inside an isolated network namespace so external/bridge network requests fail inside that step (exact diagnostic timing and failure error depend on the client tool and whether DNS lookup or TCP connect fails first). Useful for hermetic steps building vendored inputs, though **network isolation alone is never a complete security boundary**.
  - `host` *(docs-only here)*: Executes inside the **builder daemon/container's** network namespace (for containerized drivers such as `docker-container`, that means the builder container's network namespace rather than necessarily the outer host's root namespace). Requires explicit daemon opt-in (`--allow-insecure-entitlement network.host`) plus CLI `--allow network.host`—avoid outside audited environments.
- **`RUN --security=<mode>`** (`dockerfile:1.20` in reference table; earlier `-labs` history):
  - `sandbox` (default): Executes inside BuildKit's default sandboxed build container whose exact privileges, capabilities, seccomp/AppArmor profiles, and user-namespace mapping depend on builder/daemon configuration (rootful vs. rootless).
  - `insecure`: Removes sandbox containment (akin to privileged execution). Fails immediately with `security.insecure is not allowed` unless both daemon entitlement and `--allow security.insecure` are granted. Never enable globally on shared builders.
- **`RUN --device=<name>`** (`dockerfile:1.27` in reference table; `1.14-labs` history; BuildKit `v0.20.0+`; *docs-only here*):
  - Exposes Container Device Interface (CDI) hardware (e.g., GPUs) at build time when enabled via daemon `--allow-insecure-entitlement device` and CLI `--allow device`. Not executed locally because our pinned `docker/dockerfile:1.20` frontend predates `1.27` and no CDI device entitlement is configured on the builder.

---

## 6. Hands-on Engineering Laboratories

Every laboratory below is independently executable under `bash -euo pipefail`, pins the verified base image `alpine:3.20@sha256:d9e853e87e55526f6b2917df91a2115c36dd7c696a35be12163d44e6e2a4b6bc` and frontend `# syntax=docker/dockerfile:1.20@sha256:26147acbda4f14c5add9946e2fd2ed543fc402884fd75146bd342a7f6271dc1d`, isolates per-run files and logs in unique `/tmp` directories, validates a `2.5 GiB` root filesystem safety floor before proceeding, captures genuine exit codes (`rc`), verifies exact diagnostic failure messages, and removes only its own tagged test containers/images without running any global `prune` commands (note that builder-managed cache records and cache mounts may remain in BuildKit storage after tag removal).

> [!NOTE]
> **Local Synthetics vs. Network/Digest Resolution:** These laboratories generate tiny local synthetic payloads (maximum `2 MiB`) and avoid external package repositories (`apk add` / `apt-get`). However, Docker builds can still contact registry metadata endpoints when resolving or validating remote manifest digests unless the daemon operates in strict offline cache mode—therefore describe them as **self-contained local fixtures**, not unconditionally offline across uncached hosts.

### Lab 1: Shell Identity, `pipefail`, `set -e` Exemptions, `SHELL`, Exec Form, and Heredocs

**Goal:** Empirically inspect `/bin/sh` (`BusyBox v1.36.1`), distinguish unsupported shell option diagnostics from real `pipefail` exits, test `set -e` exemptions (`if`, `&&`/`||`, `!`), prove exec-form literal execution directly from BuildKit vertex stdout, verify `SHELL` overrides and resets (`errexit` and `pipefail`), verify heredoc `#!` interpreter dispatch, and contrast `RUN cd` vs `WORKDIR`.

```bash
set -euo pipefail
RUN_ID="lab1-$(date +%s)-$$"
LAB_DIR=$(mktemp -d "/tmp/ch05-run-${RUN_ID}-XXXXXX")
LOG_DIR="$LAB_DIR/logs"
CTX_DIR="$LAB_DIR/ctx"
mkdir -p "$LOG_DIR" "$CTX_DIR"

BASE_IMG="alpine:3.20@sha256:d9e853e87e55526f6b2917df91a2115c36dd7c696a35be12163d44e6e2a4b6bc"
SYNTAX_LINE="# syntax=docker/dockerfile:1.20@sha256:26147acbda4f14c5add9946e2fd2ed543fc402884fd75146bd342a7f6271dc1d"
IMG_POS="ch05-lab1-pos-${RUN_ID}:v1"
IMG_PIPEFAIL="ch05-lab1-pf-${RUN_ID}:v1"
IMG_BADEXEC="ch05-lab1-badexec-${RUN_ID}:v1"

cleanup() {
  local rc=$? cleanup_err=0
  cd /tmp || true
  if [ -n "${LAB_DIR:-}" ] && [ -e "$LAB_DIR" ]; then
    rm -rf "$LAB_DIR" || { echo "CLEANUP_WARN: failed removing $LAB_DIR" >&2; cleanup_err=1; }
  fi
  for img in "$IMG_POS" "$IMG_PIPEFAIL" "$IMG_BADEXEC"; do
    if docker image inspect "$img" >/dev/null 2>&1; then
      docker rmi "$img" >/dev/null || { echo "CLEANUP_WARN: failed removing image $img" >&2; cleanup_err=1; }
    fi
  done
  [ "$rc" -ne 0 ] && return "$rc"
  return "$cleanup_err"
}
trap cleanup EXIT

AVAIL_BYTES=$(df -B1 --output=avail / | tail -n 1 | tr -d ' ')
[ "$AVAIL_BYTES" -ge 2684354560 ] || { echo "ABORT: / below 2.5 GiB ($AVAIL_BYTES bytes)"; exit 1; }

cat > "$CTX_DIR/Dockerfile.pos" <<DOCKERFILE
${SYNTAX_LINE}
FROM ${BASE_IMG}
ENV LAB_VAR=ENV_VALUE_${RUN_ID}

# 1. Inspect /bin/sh symlink, BusyBox version, and supported shell options
RUN ls -l /bin/sh > /etc/sh_link && busybox | head -n 1 > /etc/bb_ver && set -o > /etc/sh_opts

# 2. Shell-form expansion vs Exec-form literal args & explicit shell invocation
RUN sh -c 'printf "%s\n" "\$LAB_VAR"' > /etc/shell_exp
RUN ["/bin/echo", "\$LAB_VAR", "&&", "false"]
RUN ["/bin/sh", "-c", "printf 'EXPLICIT:%s\n' \"\$LAB_VAR\" > /etc/exec_explicit"]

# 3. Distinguish unsupported option failure vs valid pipefail behavior
RUN set +e; sh -c 'set -o bogusopt' > /etc/badopt.out 2>&1; echo "badopt_rc=\$?" > /etc/opt_diag; \
    sh -c 'set -o pipefail' >/dev/null 2>&1; echo "pf_support_rc=\$?" >> /etc/opt_diag; \
    sh -c 'false | true'; echo "default_pipe_rc=\$?" >> /etc/opt_diag; \
    sh -c 'set -o pipefail; false | true'; echo "pipefail_rc=\$?" >> /etc/opt_diag

# 4. set -e exemptions (if, &&/|| non-final, !) + && vs ; semantics
RUN set -e; \
    if false; then echo never > /etc/bad; fi; \
    false && echo never > /etc/bad || true; \
    ! false; \
    echo "SETE_EXEMPT_OK" > /etc/sete_ok

RUN sh -c 'false; echo semicolon_ran > /etc/semi_ok' && echo "AND_CHAIN_OK" > /etc/and_ok

# 5. Multiple SHELL overrides & inheritance + RUN cd non-persistence vs WORKDIR
SHELL ["/bin/sh", "-eo", "pipefail", "-c"]
RUN set -o | grep -E 'errexit|pipefail' > /etc/shell1_opts
SHELL ["/bin/sh", "-c"]
RUN set -o | grep -E 'errexit|pipefail' > /etc/shell2_opts
RUN cd /tmp && pwd > /etc/cd_in_run
RUN pwd > /etc/after_cd_run
WORKDIR /opt
RUN pwd > /etc/after_workdir

# 6. Multi-line heredoc + non-shell interpreter selection (#!)
RUN <<SCRIPT
set -eu
LINE_ONE="heredoc_ok"
echo "\$LINE_ONE" > /etc/heredoc_sh
SCRIPT

RUN <<AWKSCRIPT
#!/usr/bin/awk -f
BEGIN { print "awk_interp_ok" > "/etc/heredoc_awk" }
AWKSCRIPT
DOCKERFILE

docker build --no-cache --progress=plain -f "$CTX_DIR/Dockerfile.pos" -t "$IMG_POS" "$CTX_DIR" > "$LOG_DIR/pos.log" 2>&1

# Inspect container filesystem evidence from built positive image
OUT_CHECK=$(docker run --rm "$IMG_POS" /bin/sh -c '
  set -eu
  grep -q "/bin/busybox" /etc/sh_link
  grep -q "BusyBox" /etc/bb_ver
  grep -q "pipefail" /etc/sh_opts
  grep -qx "ENV_VALUE_'"$RUN_ID"'" /etc/shell_exp
  grep -qx "EXPLICIT:ENV_VALUE_'"$RUN_ID"'" /etc/exec_explicit
  grep -q "illegal option -o bogusopt" /etc/badopt.out
  grep -qx "badopt_rc=1" /etc/opt_diag || grep -qx "badopt_rc=2" /etc/opt_diag
  grep -qx "pf_support_rc=0" /etc/opt_diag
  grep -qx "default_pipe_rc=0" /etc/opt_diag
  grep -qx "pipefail_rc=1" /etc/opt_diag
  test ! -e /etc/bad
  grep -qx "SETE_EXEMPT_OK" /etc/sete_ok
  grep -qx "semicolon_ran" /etc/semi_ok
  grep -qx "AND_CHAIN_OK" /etc/and_ok
  grep -q "errexit.*on" /etc/shell1_opts
  grep -q "pipefail.*on" /etc/shell1_opts
  grep -q "errexit.*off" /etc/shell2_opts
  grep -q "pipefail.*off" /etc/shell2_opts
  grep -qx "/tmp" /etc/cd_in_run
  grep -qx "/" /etc/after_cd_run
  grep -qx "/opt" /etc/after_workdir
  grep -qx "heredoc_ok" /etc/heredoc_sh
  grep -qx "awk_interp_ok" /etc/heredoc_awk
  cat /etc/bb_ver
')
echo "Lab 1 shell detected: $OUT_CHECK"

# Verify actual BuildKit container stdout from the exec-form echo vertex (not the instruction line)
python3 - "$LOG_DIR/pos.log" "$RUN_ID" <<'PY'
import re, sys
lines = open(sys.argv[1], encoding="utf-8", errors="replace").read().splitlines()
run_id = sys.argv[2]
vid = None
for l in lines:
    m = re.match(rf'^#(\d+)\s+\[.*?\]\s+RUN\s+\["/bin/echo",\s*"(?:ENV_VALUE_{re.escape(run_id)}|\$LAB_VAR)",\s*"&&",\s*"false"\]\s*$', l)
    if m:
        vid = m.group(1)
        break
assert vid is not None, "exec-form echo vertex not found in BuildKit log"
stdout_lines = []
for l in lines:
    m = re.match(rf'^#{vid}\s+\d+\.\d+\s+(.*)$', l)
    if m:
        stdout_lines.append(m.group(1))
assert "$LAB_VAR && false" in stdout_lines, f"expected exact stdout '$LAB_VAR && false' in vertex #{vid}, got {stdout_lines}"
print(f"EXEC_FORM_STDOUT_OK vertex=#{vid} output={stdout_lines}")
PY

# Negative control A: SHELL with -eo pipefail catches upstream false | true failure
cat > "$CTX_DIR/Dockerfile.pf" <<DOCKERFILE
${SYNTAX_LINE}
FROM ${BASE_IMG}
SHELL ["/bin/sh", "-eo", "pipefail", "-c"]
RUN false | true
DOCKERFILE

set +e
docker build --no-cache --progress=plain -f "$CTX_DIR/Dockerfile.pf" -t "$IMG_PIPEFAIL" "$CTX_DIR" > "$LOG_DIR/pf.log" 2>&1
PF_RC=$?
set -e
[ "$PF_RC" -ne 0 ] || { echo "FAIL: expected non-zero build under SHELL -eo pipefail"; exit 1; }
grep -q "did not complete successfully: exit code: 1" "$LOG_DIR/pf.log"

# Negative control B: Exec-form nonexistent executable fails with exact launch stat diagnostic
cat > "$CTX_DIR/Dockerfile.badexec" <<DOCKERFILE
${SYNTAX_LINE}
FROM ${BASE_IMG}
RUN ["/nonexistent/binary_${RUN_ID}", "--version"]
DOCKERFILE

set +e
docker build --no-cache --progress=plain -f "$CTX_DIR/Dockerfile.badexec" -t "$IMG_BADEXEC" "$CTX_DIR" > "$LOG_DIR/badexec.log" 2>&1
BADEXEC_RC=$?
set -e
[ "$BADEXEC_RC" -ne 0 ] || { echo "FAIL: expected non-zero failure for nonexistent binary"; exit 1; }
grep -q "stat /nonexistent/binary_${RUN_ID}: no such file or directory" "$LOG_DIR/badexec.log"
grep -q "did not complete successfully: exit code:" "$LOG_DIR/badexec.log"

echo "CH05_LAB1_COMPLETE"
```

### Lab 2: Filesystem Layers, Whiteouts (`.wh.*`), Same-Step Cleanup, and `docker save` Inspection

**Goal:** Compare split-layer deletion (`RUN dd` followed by `RUN rm`), single-step cleanup (`RUN dd && rm`), and a no-op (`RUN true`); inspect exported `docker save` tarballs relative to base layer count and image config history; verify `opt/blob.bin` member size; and distinguish summed file payload bytes, uncompressed tar stream size (with headers/padding), compressed blob bytes, and no-op history encoding on the tested exporter.

```bash
set -euo pipefail
RUN_ID="lab2-$(date +%s)-$$"
LAB_DIR=$(mktemp -d "/tmp/ch05-run-${RUN_ID}-XXXXXX")
LOG_DIR="$LAB_DIR/logs"
CTX_DIR="$LAB_DIR/ctx"
EXP_DIR="$LAB_DIR/export"
mkdir -p "$LOG_DIR" "$CTX_DIR" "$EXP_DIR"

BASE_IMG="alpine:3.20@sha256:d9e853e87e55526f6b2917df91a2115c36dd7c696a35be12163d44e6e2a4b6bc"
SYNTAX_LINE="# syntax=docker/dockerfile:1.20@sha256:26147acbda4f14c5add9946e2fd2ed543fc402884fd75146bd342a7f6271dc1d"
IMG_SPLIT="ch05-lab2-split-${RUN_ID}:v1"
IMG_CLEAN="ch05-lab2-clean-${RUN_ID}:v1"

cleanup() {
  local rc=$? cleanup_err=0
  cd /tmp || true
  if [ -n "${LAB_DIR:-}" ] && [ -e "$LAB_DIR" ]; then
    rm -rf "$LAB_DIR" || { echo "CLEANUP_WARN: failed removing $LAB_DIR" >&2; cleanup_err=1; }
  fi
  for img in "$IMG_SPLIT" "$IMG_CLEAN"; do
    if docker image inspect "$img" >/dev/null 2>&1; then
      docker rmi "$img" >/dev/null || { echo "CLEANUP_WARN: failed removing image $img" >&2; cleanup_err=1; }
    fi
  done
  [ "$rc" -ne 0 ] && return "$rc"
  return "$cleanup_err"
}
trap cleanup EXIT

AVAIL_BYTES=$(df -B1 --output=avail / | tail -n 1 | tr -d ' ')
[ "$AVAIL_BYTES" -ge 2684354560 ] || { echo "ABORT: / below 2.5 GiB ($AVAIL_BYTES bytes)"; exit 1; }

cat > "$CTX_DIR/Dockerfile.split" <<DOCKERFILE
${SYNTAX_LINE}
FROM ${BASE_IMG}
RUN dd if=/dev/zero of=/opt/blob.bin bs=1M count=2
RUN rm -f /opt/blob.bin
RUN true
DOCKERFILE

cat > "$CTX_DIR/Dockerfile.clean" <<DOCKERFILE
${SYNTAX_LINE}
FROM ${BASE_IMG}
RUN dd if=/dev/zero of=/opt/blob.bin bs=1M count=2 && rm -f /opt/blob.bin
DOCKERFILE

docker build --no-cache --progress=plain -f "$CTX_DIR/Dockerfile.split" -t "$IMG_SPLIT" "$CTX_DIR" > "$LOG_DIR/split.log" 2>&1
docker build --no-cache --progress=plain -f "$CTX_DIR/Dockerfile.clean" -t "$IMG_CLEAN" "$CTX_DIR" > "$LOG_DIR/clean.log" 2>&1

# Runtime check: /opt/blob.bin is absent in BOTH final containers
docker run --rm "$IMG_SPLIT" sh -c 'test ! -e /opt/blob.bin'
docker run --rm "$IMG_CLEAN" sh -c 'test ! -e /opt/blob.bin'

# Query actual base image layer count rather than assuming fixed layer count across base updates
BASE_LAYER_COUNT=$(docker image inspect -f '{{len .RootFS.Layers}}' "$BASE_IMG")

# Export both images to /tmp and inspect actual manifest, config history, and layer tarballs
docker save -o "$EXP_DIR/split.tar" "$IMG_SPLIT"
docker save -o "$EXP_DIR/clean.tar" "$IMG_CLEAN"
mkdir -p "$EXP_DIR/split_ext" "$EXP_DIR/clean_ext"
tar -xf "$EXP_DIR/split.tar" -C "$EXP_DIR/split_ext"
tar -xf "$EXP_DIR/clean.tar" -C "$EXP_DIR/clean_ext"

python3 - "$EXP_DIR/split_ext" "$EXP_DIR/clean_ext" "$BASE_LAYER_COUNT" <<'PY'
import gzip, json, os, sys, tarfile

def inspect_export(root):
    manifest = json.load(open(os.path.join(root, "manifest.json")))[0]
    cfg = json.load(open(os.path.join(root, manifest["Config"])))
    layers = []
    for lp in manifest["Layers"]:
        full = os.path.join(root, lp)
        comp_bytes = os.stat(full).st_size
        # Measure uncompressed tar stream bytes (headers + file payloads + padding) separately from file sums
        with open(full, "rb") as raw:
            magic = raw.read(2)
        if magic == b"\x1f\x8b":
            with gzip.open(full, "rb") as gz:
                stream_bytes = len(gz.read())
        else:
            stream_bytes = comp_bytes
        with tarfile.open(full) as tf:
            members = tf.getmembers()
            layers.append({
                "path": lp,
                "comp_bytes": comp_bytes,
                "stream_bytes": stream_bytes,
                "payload_bytes": sum(m.size for m in members),
                "members": {m.name.lstrip("./"): m.size for m in members},
                "names": [m.name.lstrip("./") for m in members],
            })
    return cfg, layers

split_cfg, split_layers = inspect_export(sys.argv[1])
clean_cfg, clean_layers = inspect_export(sys.argv[2])
base_count = int(sys.argv[3])

# Verify clean image adds 1 layer over base_count and contains neither opt/blob.bin nor whiteout
assert len(clean_layers) == base_count + 1, f"expected {base_count + 1} layers in clean image, got {len(clean_layers)}"
all_clean_names = [n for l in clean_layers for n in l["names"]]
assert "opt/blob.bin" not in all_clean_names, "blob.bin leaked into clean image layers"
assert "opt/.wh.blob.bin" not in all_clean_names, "whiteout leaked into clean image layers"

# Verify split layers dynamically relative to base_count: dd (+0), rm (+1), RUN true (+2 on tested exporter)
l_dd = split_layers[base_count]
l_rm = split_layers[base_count + 1]
assert "opt/blob.bin" in l_dd["names"], f"missing opt/blob.bin in {l_dd['names']}"
assert l_dd["members"]["opt/blob.bin"] == 2097152, f"expected exact 2097152B member, got {l_dd['members']['opt/blob.bin']}"
assert l_dd["stream_bytes"] > l_dd["payload_bytes"], "expected tar stream with headers/padding > raw payload sum"
assert l_dd["comp_bytes"] < 50000, f"expected zero-filled file to compress tightly, got {l_dd['comp_bytes']}"
assert "opt/.wh.blob.bin" in l_rm["names"], f"missing whiteout in {l_rm['names']}"

# Inspect RUN true history entry & layer association (acknowledging exporter variance)
true_hist = [h for h in split_cfg.get("history", []) if "RUN /bin/sh -c true" in h.get("created_by", "")]
assert len(true_hist) == 1, f"expected single RUN true history entry, got {true_hist}"
true_empty = true_hist[0].get("empty_layer", False)
if not true_empty:
    assert len(split_layers) == base_count + 3, f"expected exporter layer slot for non-empty history entry"
    l_noop = split_layers[base_count + 2]
    assert l_noop["payload_bytes"] == 0 and len(l_noop["names"]) == 0, f"unexpected files in RUN true layer: {l_noop}"
    noop_desc = f"empty_layer=False comp_bytes={l_noop['comp_bytes']} tar_stream={l_noop['stream_bytes']} members=0"
else:
    assert len(split_layers) == base_count + 2
    noop_desc = "empty_layer=True (omitted from layer list)"

print(
    f"LAB2_VERIFIED base_layers={base_count} blob_member={l_dd['members']['opt/blob.bin']} "
    f"tar_stream={l_dd['stream_bytes']} comp_blob={l_dd['comp_bytes']} whiteout={l_rm['names']} noop=({noop_desc})"
)
PY

echo "CH05_LAB2_COMPLETE"
```

### Lab 3: Multi-Factor `RUN` Cache, Unreferenced `ARG`, `--no-cache`, and Persistent Cache Mounts

**Goal:** Verify exact per-log BuildKit vertex ID pairing across identical rebuilds, unreferenced `ARG` invalidation, parent filesystem invalidation (verifying `/etc/seen_seed` before and after), persistent `--mount=type=cache` reuse (`1 -> 2 -> 3`), and `--no-cache` behavior on the tested BuildKit `v0.26.2` (`docker` driver) vs unrelated cache mount preservation (`CACHE_KEEP`). Note: `--no-cache` re-initialization of the rebuilt vertex's own cache mount reflects this observed builder behavior and is not asserted as an invariant across every BuildKit driver/version.

```bash
set -euo pipefail
RUN_ID="lab3-$(date +%s)-$$"
LAB_DIR=$(mktemp -d "/tmp/ch05-run-${RUN_ID}-XXXXXX")
LOG_DIR="$LAB_DIR/logs"
CTX_DIR="$LAB_DIR/ctx"
mkdir -p "$LOG_DIR" "$CTX_DIR"

BASE_IMG="alpine:3.20@sha256:d9e853e87e55526f6b2917df91a2115c36dd7c696a35be12163d44e6e2a4b6bc"
SYNTAX_LINE="# syntax=docker/dockerfile:1.20@sha256:26147acbda4f14c5add9946e2fd2ed543fc402884fd75146bd342a7f6271dc1d"
CACHE_MAIN="ch05-lab3-main-${RUN_ID}"
CACHE_KEEP="ch05-lab3-keep-${RUN_ID}"
IMG_CACHE="ch05-lab3-${RUN_ID}:v1"
IMG_KEEP="ch05-lab3-keep-${RUN_ID}:v1"

cleanup() {
  local rc=$? cleanup_err=0
  cd /tmp || true
  if [ -n "${LAB_DIR:-}" ] && [ -e "$LAB_DIR" ]; then
    rm -rf "$LAB_DIR" || { echo "CLEANUP_WARN: failed removing $LAB_DIR" >&2; cleanup_err=1; }
  fi
  for img in "$IMG_CACHE" "$IMG_KEEP"; do
    if docker image inspect "$img" >/dev/null 2>&1; then
      docker rmi "$img" >/dev/null || { echo "CLEANUP_WARN: failed removing image $img" >&2; cleanup_err=1; }
    fi
  done
  [ "$rc" -ne 0 ] && return "$rc"
  return "$cleanup_err"
}
trap cleanup EXIT

AVAIL_BYTES=$(df -B1 --output=avail / | tail -n 1 | tr -d ' ')
[ "$AVAIL_BYTES" -ge 2684354560 ] || { echo "ABORT: / below 2.5 GiB ($AVAIL_BYTES bytes)"; exit 1; }

printf 'SEED_A_%s\n' "$RUN_ID" > "$CTX_DIR/parent_seed.txt"

cat > "$CTX_DIR/Dockerfile" <<DOCKERFILE
${SYNTAX_LINE}
FROM ${BASE_IMG}
ARG UNUSED_META=v1
COPY parent_seed.txt /etc/parent_seed.txt
RUN --mount=type=cache,id=${CACHE_MAIN},target=/var/cache/lab3 sh -c ' \
  n=0; [ -f /var/cache/lab3/count ] && n=\$(cat /var/cache/lab3/count); \
  n=\$((n + 1)); echo "\$n" > /var/cache/lab3/count; \
  echo "\$n" > /etc/build_counter && cat /etc/parent_seed.txt > /etc/seen_seed'
DOCKERFILE

cat > "$CTX_DIR/Dockerfile.keep" <<DOCKERFILE
${SYNTAX_LINE}
FROM ${BASE_IMG}
ARG KEEP_STEP=1
RUN --mount=type=cache,id=${CACHE_KEEP},target=/var/cache/keep sh -c ' \
  n=0; [ -f /var/cache/keep/count ] && n=\$(cat /var/cache/keep/count); \
  n=\$((n + 1)); echo "\$n" > /var/cache/keep/count; \
  echo "\$n" > /etc/keep_counter'
DOCKERFILE

assert_vertex_state() {
  local logfile="$1" desc_substr="$2" expected="$3"
  python3 - "$logfile" "$desc_substr" "$expected" <<'PY'
import re, sys

logfile, substr, expected = sys.argv[1], sys.argv[2], sys.argv[3]
lines = open(logfile, encoding="utf-8", errors="replace").read().splitlines()
vid = None
for line in lines:
    m = re.match(r'^#(\d+)\s+(.*)$', line)
    if m and substr in m.group(2) and not line.strip().endswith(("CACHED", "DONE")) and "resolve " not in line:
        vid = m.group(1)
        break
assert vid is not None, f"vertex description matching {substr!r} not found in {logfile}"

statuses = [
    l for l in lines
    if re.match(rf'^#{vid}\s+(CACHED|DONE\b)', l)
]
assert statuses, f"no CACHED/DONE completion line for vertex #{vid} ({substr}) in {logfile}"
actual_cached = any(s.strip().endswith("CACHED") for s in statuses)
if expected == "CACHED":
    assert actual_cached, f"expected #{vid} ({substr}) CACHED, got {statuses}"
else:
    assert not actual_cached, f"expected #{vid} ({substr}) EXECUTED (DONE), got {statuses}"
print(f"VERTEX_CHECK {logfile.split('/')[-1]} #{vid} {substr!r} -> {expected} OK")
PY
}

# 0. Seed an independent cache mount (CACHE_KEEP=1) before main builds using unique per-run ARG
docker build --progress=plain --build-arg "KEEP_STEP=k1_${RUN_ID}" -f "$CTX_DIR/Dockerfile.keep" -t "$IMG_KEEP" "$CTX_DIR" > "$LOG_DIR/k1.log" 2>&1
assert_vertex_state "$LOG_DIR/k1.log" "RUN --mount=type=cache,id=${CACHE_KEEP}" "DONE"
[ "$(docker run --rm "$IMG_KEEP" cat /etc/keep_counter)" = "1" ]

# 1. Initial build -> main counter becomes 1, /etc/seen_seed is SEED_A
docker build --progress=plain --build-arg UNUSED_META=v1 -f "$CTX_DIR/Dockerfile" -t "$IMG_CACHE" "$CTX_DIR" > "$LOG_DIR/b1.log" 2>&1
assert_vertex_state "$LOG_DIR/b1.log" "COPY parent_seed.txt /etc/parent_seed.txt" "DONE"
assert_vertex_state "$LOG_DIR/b1.log" "RUN --mount=type=cache,id=${CACHE_MAIN}" "DONE"
[ "$(docker run --rm "$IMG_CACHE" cat /etc/build_counter)" = "1" ]
[ "$(docker run --rm "$IMG_CACHE" cat /etc/seen_seed)" = "SEED_A_${RUN_ID}" ]

# 2. Identical rebuild -> exact CACHED hit on both COPY and RUN, main counter stays 1
docker build --progress=plain --build-arg UNUSED_META=v1 -f "$CTX_DIR/Dockerfile" -t "$IMG_CACHE" "$CTX_DIR" > "$LOG_DIR/b2.log" 2>&1
assert_vertex_state "$LOG_DIR/b2.log" "COPY parent_seed.txt /etc/parent_seed.txt" "CACHED"
assert_vertex_state "$LOG_DIR/b2.log" "RUN --mount=type=cache,id=${CACHE_MAIN}" "CACHED"
[ "$(docker run --rm "$IMG_CACHE" cat /etc/build_counter)" = "1" ]
[ "$(docker run --rm "$IMG_CACHE" cat /etc/seen_seed)" = "SEED_A_${RUN_ID}" ]

# 3. Change unreferenced ARG UNUSED_META=v2 -> COPY remains CACHED, RUN executes & reuses persistent cache (1 -> 2)
docker build --progress=plain --build-arg UNUSED_META=v2 -f "$CTX_DIR/Dockerfile" -t "$IMG_CACHE" "$CTX_DIR" > "$LOG_DIR/b3.log" 2>&1
assert_vertex_state "$LOG_DIR/b3.log" "COPY parent_seed.txt /etc/parent_seed.txt" "CACHED"
assert_vertex_state "$LOG_DIR/b3.log" "RUN --mount=type=cache,id=${CACHE_MAIN}" "DONE"
[ "$(docker run --rm "$IMG_CACHE" cat /etc/build_counter)" = "2" ]
[ "$(docker run --rm "$IMG_CACHE" cat /etc/seen_seed)" = "SEED_A_${RUN_ID}" ]

# 4. Change parent filesystem file -> COPY executes and cascades downstream to RUN, reusing cache (2 -> 3), /etc/seen_seed becomes SEED_B
printf 'SEED_B_%s\n' "$RUN_ID" > "$CTX_DIR/parent_seed.txt"
docker build --progress=plain --build-arg UNUSED_META=v2 -f "$CTX_DIR/Dockerfile" -t "$IMG_CACHE" "$CTX_DIR" > "$LOG_DIR/b4.log" 2>&1
assert_vertex_state "$LOG_DIR/b4.log" "COPY parent_seed.txt /etc/parent_seed.txt" "DONE"
assert_vertex_state "$LOG_DIR/b4.log" "RUN --mount=type=cache,id=${CACHE_MAIN}" "DONE"
[ "$(docker run --rm "$IMG_CACHE" cat /etc/build_counter)" = "3" ]
[ "$(docker run --rm "$IMG_CACHE" cat /etc/seen_seed)" = "SEED_B_${RUN_ID}" ]

# 5. --no-cache forces instruction miss without deleting existing independent cache mounts
docker build --no-cache --progress=plain --build-arg UNUSED_META=v2 -f "$CTX_DIR/Dockerfile" -t "$IMG_CACHE" "$CTX_DIR" > "$LOG_DIR/b5.log" 2>&1
assert_vertex_state "$LOG_DIR/b5.log" "COPY parent_seed.txt /etc/parent_seed.txt" "DONE"
assert_vertex_state "$LOG_DIR/b5.log" "RUN --mount=type=cache,id=${CACHE_MAIN}" "DONE"
[ "$(docker run --rm "$IMG_CACHE" cat /etc/build_counter)" = "1" ]
[ "$(docker run --rm "$IMG_CACHE" cat /etc/seen_seed)" = "SEED_B_${RUN_ID}" ]

# 6. Normal invalidated rebuild after --no-cache reuses initialized cache (1 -> 2)
docker build --progress=plain --build-arg UNUSED_META=v3 -f "$CTX_DIR/Dockerfile" -t "$IMG_CACHE" "$CTX_DIR" > "$LOG_DIR/b6.log" 2>&1
assert_vertex_state "$LOG_DIR/b6.log" "COPY parent_seed.txt /etc/parent_seed.txt" "CACHED"
assert_vertex_state "$LOG_DIR/b6.log" "RUN --mount=type=cache,id=${CACHE_MAIN}" "DONE"
[ "$(docker run --rm "$IMG_CACHE" cat /etc/build_counter)" = "2" ]
[ "$(docker run --rm "$IMG_CACHE" cat /etc/seen_seed)" = "SEED_B_${RUN_ID}" ]

# 7. Verify independent builder cache mount CACHE_KEEP was preserved across --no-cache (1 -> 2)
docker build --progress=plain --build-arg "KEEP_STEP=k2_${RUN_ID}" -f "$CTX_DIR/Dockerfile.keep" -t "$IMG_KEEP" "$CTX_DIR" > "$LOG_DIR/k2.log" 2>&1
assert_vertex_state "$LOG_DIR/k2.log" "RUN --mount=type=cache,id=${CACHE_KEEP}" "DONE"
[ "$(docker run --rm "$IMG_KEEP" cat /etc/keep_counter)" = "2" ]

echo "CH05_LAB3_COMPLETE"
```

### Lab 4: Build Mounts (`bind`, `secret`, `tmpfs`), Leak Control, `--network=none`, and Security Entitlements

**Goal:** Verify `bind` (`ro` EROFS failure, `rw` discard, cross-stage `from=`, explicit copy persistence), `secret` (`env=` and `target=`, missing `required=true` diagnostic failure, exact vertex-matched secret-byte cache invariance, `ARG CACHEBUST`, bounded chunked full-stream inspection of exported layers & config JSON, and deliberate synthetic copy-leak control), `tmpfs` mount type and zero persistence, default vs `--network=none` against a bounded local bridge responder with exact vertex interface output verification, and non-privileged rejection of `--security=insecure` when entitlement is absent. Inspection conclusions apply strictly to the tested containers, exported layer blobs, image config JSON, and image history.

```bash
set -euo pipefail
RUN_ID="lab4-$(date +%s)-$$"
LAB_DIR=$(mktemp -d "/tmp/ch05-run-${RUN_ID}-XXXXXX")
LOG_DIR="$LAB_DIR/logs"
CTX_DIR="$LAB_DIR/ctx"
SEC_DIR="$LAB_DIR/secrets"
EXP_DIR="$LAB_DIR/export"
mkdir -p "$LOG_DIR" "$CTX_DIR" "$SEC_DIR" "$EXP_DIR"

BASE_IMG="alpine:3.20@sha256:d9e853e87e55526f6b2917df91a2115c36dd7c696a35be12163d44e6e2a4b6bc"
SYNTAX_LINE="# syntax=docker/dockerfile:1.20@sha256:26147acbda4f14c5add9946e2fd2ed543fc402884fd75146bd342a7f6271dc1d"
CNAME="ch05-lab4-net-${RUN_ID}"

IMG_SAFE="ch05-lab4-safe-${RUN_ID}:v1"
IMG_ROFAIL="ch05-lab4-rofail-${RUN_ID}:v1"
IMG_MISSING_SEC="ch05-lab4-nosec-${RUN_ID}:v1"
IMG_LEAK="ch05-lab4-leak-${RUN_ID}:v1"
IMG_NETOK="ch05-lab4-netok-${RUN_ID}:v1"
IMG_NETNONE="ch05-lab4-netnone-${RUN_ID}:v1"
IMG_SECDENY="ch05-lab4-secdeny-${RUN_ID}:v1"

cleanup() {
  local rc=$? cleanup_err=0
  cd /tmp || true
  if docker container inspect "$CNAME" >/dev/null 2>&1; then
    docker rm -f "$CNAME" >/dev/null 2>&1 || { echo "CLEANUP_WARN: failed removing container $CNAME" >&2; cleanup_err=1; }
  fi
  if [ -n "${LAB_DIR:-}" ] && [ -e "$LAB_DIR" ]; then
    rm -rf "$LAB_DIR" || { echo "CLEANUP_WARN: failed removing $LAB_DIR" >&2; cleanup_err=1; }
  fi
  for img in "$IMG_SAFE" "$IMG_ROFAIL" "$IMG_MISSING_SEC" "$IMG_LEAK" "$IMG_NETOK" "$IMG_NETNONE" "$IMG_SECDENY"; do
    if docker image inspect "$img" >/dev/null 2>&1; then
      docker rmi "$img" >/dev/null || { echo "CLEANUP_WARN: failed removing image $img" >&2; cleanup_err=1; }
    fi
  done
  [ "$rc" -ne 0 ] && return "$rc"
  return "$cleanup_err"
}
trap cleanup EXIT

AVAIL_BYTES=$(df -B1 --output=avail / | tail -n 1 | tr -d ' ')
[ "$AVAIL_BYTES" -ge 2684354560 ] || { echo "ABORT: / below 2.5 GiB ($AVAIL_BYTES bytes)"; exit 1; }

assert_vertex_state() {
  local logfile="$1" desc_substr="$2" expected="$3"
  python3 - "$logfile" "$desc_substr" "$expected" <<'PY'
import re, sys

logfile, substr, expected = sys.argv[1], sys.argv[2], sys.argv[3]
lines = open(logfile, encoding="utf-8", errors="replace").read().splitlines()
vid = None
for line in lines:
    m = re.match(r'^#(\d+)\s+(.*)$', line)
    if m and substr in m.group(2) and not line.strip().endswith(("CACHED", "DONE")) and "resolve " not in line:
        vid = m.group(1)
        break
assert vid is not None, f"vertex description matching {substr!r} not found in {logfile}"

statuses = [
    l for l in lines
    if re.match(rf'^#{vid}\s+(CACHED|DONE\b)', l)
]
assert statuses, f"no CACHED/DONE completion line for vertex #{vid} ({substr}) in {logfile}"
actual_cached = any(s.strip().endswith("CACHED") for s in statuses)
if expected == "CACHED":
    assert actual_cached, f"expected #{vid} ({substr}) CACHED, got {statuses}"
else:
    assert not actual_cached, f"expected #{vid} ({substr}) EXECUTED (DONE), got {statuses}"
print(f"VERTEX_CHECK {logfile.split('/')[-1]} #{vid} {substr!r} -> {expected} OK")
PY
}

# --- 4A & 4B & 4C Fixtures (synthetic values strictly) ---
printf 'CONTEXT_SEED_%s\n' "$RUN_ID" > "$CTX_DIR/host_fixture.txt"
DUMMY_ALPHA="SYNTHETIC_DUMMY_ALPHA_${RUN_ID}"
DUMMY_BETA="SYNTHETIC_DUMMY_BETA_${RUN_ID}"
printf '%s' "$DUMMY_ALPHA" > "$SEC_DIR/token.txt"
ALPHA_SHA=$(printf '%s' "$DUMMY_ALPHA" | sha256sum | awk '{print $1}')
BETA_SHA=$(printf '%s' "$DUMMY_BETA" | sha256sum | awk '{print $1}')

{
  printf '%s\nFROM %s AS builder\nRUN mkdir -p /stage_art && echo "FROM_STAGE_%s" > /stage_art/data.txt\n\nFROM %s\n' \
    "$SYNTAX_LINE" "$BASE_IMG" "$RUN_ID" "$BASE_IMG"
  cat <<'DOCKERFILE'
ARG CACHEBUST=1

# 1. Read-only bind visibility, rw bind discard, explicit copy, and cross-stage bind
RUN --mount=type=bind,source=host_fixture.txt,target=/mnt/ro_seed.txt \
    --mount=type=bind,source=.,target=/mnt/rw_ctx,rw \
    --mount=type=bind,from=builder,source=/stage_art,target=/mnt/stage \
    sh -c ' \
      cp /mnt/ro_seed.txt /etc/copied_seed && \
      echo "RW_MUTATION" > /mnt/rw_ctx/host_fixture.txt && \
      cp /mnt/stage/data.txt /etc/copied_stage'

# 2. Synthetic secret via file target AND env= option (1.10+)
RUN --mount=type=secret,id=tok,target=/run/secrets/custom_tok,required=true \
    --mount=type=secret,id=tok,env=ENV_TOK,required=true \
    <<'SEC_SCRIPT'
set -eu
test "$(cat /run/secrets/custom_tok)" = "$ENV_TOK"
printf '%s' "$ENV_TOK" | sha256sum | awk '{print $1}' > /etc/secret_sha
SEC_SCRIPT

# 3. tmpfs ephemeral scratch mount
RUN --mount=type=tmpfs,target=/mnt/ram \
    <<'TMPFS_SCRIPT'
set -eu
df -T /mnt/ram | awk 'NR==2 {print $2}' > /etc/ram_fstype
dd if=/dev/zero of=/mnt/ram/scratch.bin bs=1M count=1 >/dev/null 2>&1
test -f /mnt/ram/scratch.bin
TMPFS_SCRIPT
DOCKERFILE
} > "$CTX_DIR/Dockerfile.safe"

docker build --no-cache --progress=plain --build-arg CACHEBUST=1 \
  --secret "id=tok,src=${SEC_DIR}/token.txt" \
  -f "$CTX_DIR/Dockerfile.safe" -t "$IMG_SAFE" "$CTX_DIR" > "$LOG_DIR/safe_b1.log" 2>&1
assert_vertex_state "$LOG_DIR/safe_b1.log" "RUN --mount=type=secret,id=tok,target=/run/secrets/custom_tok" "DONE"

# Host fixture must remain unmodified despite rw bind mutation; final image matches explicit copies & tmpfs absence
grep -qx "CONTEXT_SEED_${RUN_ID}" "$CTX_DIR/host_fixture.txt"
docker run --rm "$IMG_SAFE" sh -c '
  set -eu
  grep -qx "CONTEXT_SEED_'"$RUN_ID"'" /etc/copied_seed
  grep -qx "FROM_STAGE_'"$RUN_ID"'" /etc/copied_stage
  grep -qx "'"$ALPHA_SHA"'" /etc/secret_sha
  grep -qx "tmpfs" /etc/ram_fstype
  test ! -e /mnt/ro_seed.txt
  test ! -e /mnt/rw_ctx/host_fixture.txt
  test ! -e /mnt/stage/data.txt
  test ! -e /run/secrets/custom_tok
  test ! -e /mnt/ram/scratch.bin
'

# Secret cache invariance: changing dummy secret bytes WITHOUT changing CACHEBUST keeps secret step CACHED
printf '%s' "$DUMMY_BETA" > "$SEC_DIR/token.txt"
docker build --progress=plain --build-arg CACHEBUST=1 \
  --secret "id=tok,src=${SEC_DIR}/token.txt" \
  -f "$CTX_DIR/Dockerfile.safe" -t "$IMG_SAFE" "$CTX_DIR" > "$LOG_DIR/safe_b2.log" 2>&1
assert_vertex_state "$LOG_DIR/safe_b2.log" "RUN --mount=type=secret,id=tok,target=/run/secrets/custom_tok" "CACHED"
STILL_ALPHA=$(docker run --rm "$IMG_SAFE" cat /etc/secret_sha)
[ "$STILL_ALPHA" = "$ALPHA_SHA" ]

# Bumping CACHEBUST refreshes secret step with BETA secret
docker build --progress=plain --build-arg CACHEBUST=2 \
  --secret "id=tok,src=${SEC_DIR}/token.txt" \
  -f "$CTX_DIR/Dockerfile.safe" -t "$IMG_SAFE" "$CTX_DIR" > "$LOG_DIR/safe_b3.log" 2>&1
assert_vertex_state "$LOG_DIR/safe_b3.log" "RUN --mount=type=secret,id=tok,target=/run/secrets/custom_tok" "DONE"
NOW_BETA=$(docker run --rm "$IMG_SAFE" cat /etc/secret_sha)
[ "$NOW_BETA" = "$BETA_SHA" ]

# Inspect exported safe image layers, config JSON, and history for absence of raw dummy secret and tmpfs scratch payload
docker save -o "$EXP_DIR/safe.tar" "$IMG_SAFE"
mkdir -p "$EXP_DIR/safe_ext" && tar -xf "$EXP_DIR/safe.tar" -C "$EXP_DIR/safe_ext"
docker history --no-trunc "$IMG_SAFE" > "$LOG_DIR/safe_history.txt"
if grep -q "SYNTHETIC_DUMMY_" "$LOG_DIR/safe_history.txt"; then
  echo "FAIL: raw dummy secret marker found in safe image history"
  exit 1
fi

python3 - "$EXP_DIR/safe_ext" <<'PY'
import json, os, sys, tarfile

root = sys.argv[1]
manifest = json.load(open(os.path.join(root, "manifest.json")))[0]
needle = b"SYNTHETIC_DUMMY_"

# Inspect full exported image configuration JSON
cfg_bytes = open(os.path.join(root, manifest["Config"]), "rb").read()
assert needle not in cfg_bytes, "raw dummy secret leaked in image config JSON"

# Bounded streaming scan (64 KiB chunks with overlap) across ALL regular files in all exported layers
for lp in manifest["Layers"]:
    with tarfile.open(os.path.join(root, lp)) as tf:
        for m in tf.getmembers():
            assert "scratch.bin" not in m.name, f"tmpfs file leaked into layer {lp}: {m.name}"
            if m.isfile():
                fobj = tf.extractfile(m)
                overlap = b""
                while True:
                    chunk = fobj.read(65536)
                    if not chunk:
                        break
                    buf = overlap + chunk
                    assert needle not in buf, f"raw dummy secret leaked in {lp}:{m.name}"
                    overlap = buf[-(len(needle) - 1):]
PY

# Negative bind control: writing to read-only bind fails build with EROFS diagnostic
cat > "$CTX_DIR/Dockerfile.rofail" <<DOCKERFILE
${SYNTAX_LINE}
FROM ${BASE_IMG}
RUN --mount=type=bind,source=host_fixture.txt,target=/mnt/ro.txt sh -c 'echo fail > /mnt/ro.txt'
DOCKERFILE
set +e
docker build --no-cache --progress=plain -f "$CTX_DIR/Dockerfile.rofail" -t "$IMG_ROFAIL" "$CTX_DIR" > "$LOG_DIR/rofail.log" 2>&1
RO_RC=$?
set -e
[ "$RO_RC" -ne 0 ]
grep -q "can't create /mnt/ro.txt: Read-only file system" "$LOG_DIR/rofail.log"

# Negative secret control: omitting required=true secret fails pre-execution with exact missing-secret error
cat > "$CTX_DIR/Dockerfile.nosec" <<DOCKERFILE
${SYNTAX_LINE}
FROM ${BASE_IMG}
RUN --mount=type=secret,id=missing_tok,required=true cat /run/secrets/missing_tok
DOCKERFILE
set +e
docker build --no-cache --progress=plain -f "$CTX_DIR/Dockerfile.nosec" -t "$IMG_MISSING_SEC" "$CTX_DIR" > "$LOG_DIR/nosec.log" 2>&1
NOSEC_RC=$?
set -e
[ "$NOSEC_RC" -ne 0 ]
grep -q "secret missing_tok: not found" "$LOG_DIR/nosec.log"

# Positive leak demonstration: deliberate copy of secret inside RUN leaks into disposable image & layer tar
cat > "$CTX_DIR/Dockerfile.leak" <<DOCKERFILE
${SYNTAX_LINE}
FROM ${BASE_IMG}
RUN --mount=type=secret,id=tok,required=true cp /run/secrets/tok /app_leaked_token.txt
DOCKERFILE
docker build --no-cache --progress=plain \
  --secret "id=tok,src=${SEC_DIR}/token.txt" \
  -f "$CTX_DIR/Dockerfile.leak" -t "$IMG_LEAK" "$CTX_DIR" > "$LOG_DIR/leak.log" 2>&1
LEAKED_VAL=$(docker run --rm "$IMG_LEAK" cat /app_leaked_token.txt)
[ "$LEAKED_VAL" = "$DUMMY_BETA" ]
docker save -o "$EXP_DIR/leak.tar" "$IMG_LEAK"
mkdir -p "$EXP_DIR/leak_ext" && tar -xf "$EXP_DIR/leak.tar" -C "$EXP_DIR/leak_ext"
python3 - "$EXP_DIR/leak_ext" "$DUMMY_BETA" <<'PY'
import json, os, sys, tarfile
root, needle = sys.argv[1], sys.argv[2].encode()
manifest = json.load(open(os.path.join(root, "manifest.json")))[0]
found = False
for lp in manifest["Layers"]:
    with tarfile.open(os.path.join(root, lp)) as tf:
        for m in tf.getmembers():
            if m.name.lstrip("./") == "app_leaked_token.txt":
                assert needle in tf.extractfile(m).read()
                found = True
assert found, "expected deliberate copy leak in exported image layer"
PY

# --- 4D: Disposable local HTTP responder (no host ports published) + --network=none ---
NET_BODY="CH05_NET_${RUN_ID}"
NET_LEN=$((${#NET_BODY} + 1))
docker run -d --name "$CNAME" "$BASE_IMG" \
  nc -lk -p 8080 -e /bin/sh -c "awk '/^\\r?\$/{exit}'; printf 'HTTP/1.1 200 OK\r\nContent-Length: ${NET_LEN}\r\nConnection: close\r\n\r\n${NET_BODY}\n'" \
  > /dev/null
CIP=$(docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' "$CNAME")
[ -n "$CIP" ]

# Bounded readiness check before build tests
READY=0
for _ in 1 2 3 4 5 6 7 8 9 10; do
  if docker run --rm "$BASE_IMG" wget -T 1 -qO- "http://${CIP}:8080" 2>/dev/null | grep -qx "$NET_BODY"; then
    READY=1
    break
  fi
  sleep 0.3
done
[ "$READY" -eq 1 ] || { echo "FAIL: disposable HTTP responder not ready"; exit 1; }

cat > "$CTX_DIR/Dockerfile.netok" <<DOCKERFILE
${SYNTAX_LINE}
FROM ${BASE_IMG}
RUN ls /sys/class/net > /etc/ifaces_default && \
    wget -T 2 -qO- "http://${CIP}:8080" > /etc/net_body && \
    grep -qx "${NET_BODY}" /etc/net_body
DOCKERFILE
docker build --no-cache --progress=plain -f "$CTX_DIR/Dockerfile.netok" -t "$IMG_NETOK" "$CTX_DIR" > "$LOG_DIR/netok.log" 2>&1
docker run --rm "$IMG_NETOK" sh -c 'grep -qx "'"$NET_BODY"'" /etc/net_body && grep -qx "lo" /etc/ifaces_default'

cat > "$CTX_DIR/Dockerfile.netnone" <<DOCKERFILE
${SYNTAX_LINE}
FROM ${BASE_IMG}
RUN --network=none sh -c 'echo IFACES_START; ls /sys/class/net; echo IFACES_END; wget -T 2 -qO- "http://${CIP}:8080"'
DOCKERFILE
set +e
docker build --no-cache --progress=plain -f "$CTX_DIR/Dockerfile.netnone" -t "$IMG_NETNONE" "$CTX_DIR" > "$LOG_DIR/netnone.log" 2>&1
NETNONE_RC=$?
set -e
[ "$NETNONE_RC" -ne 0 ]
grep -q "can't connect to remote host (${CIP}): Network unreachable" "$LOG_DIR/netnone.log"

# Verify actual execution stdout between IFACES_START and IFACES_END contains strictly ['lo']
python3 - "$LOG_DIR/netnone.log" <<'PY'
import re, sys
lines = open(sys.argv[1], encoding="utf-8", errors="replace").read().splitlines()
vid = None
for l in lines:
    m = re.match(r'^#(\d+)\s+\[.*?\]\s+RUN --network=none\b', l)
    if m:
        vid = m.group(1)
        break
assert vid is not None, "RUN --network=none vertex not found"
out = []
capture = False
for l in lines:
    m = re.match(rf'^#{vid}\s+\d+\.\d+\s+(.*)$', l)
    if m:
        val = m.group(1).strip()
        if val == "IFACES_START":
            capture = True
        elif val == "IFACES_END":
            capture = False
            break
        elif capture:
            out.append(val)
assert out == ["lo"], f"expected solely ['lo'] under --network=none, got {out}"
print(f"NETNONE_IFACES_OK vertex=#{vid} ifaces={out}")
PY

docker rm -f "$CNAME" >/dev/null

# --- 4E: Safe negative entitlement control (--security=insecure rejected without --allow) ---
cat > "$CTX_DIR/Dockerfile.secdeny" <<DOCKERFILE
${SYNTAX_LINE}
FROM ${BASE_IMG}
RUN --security=insecure id
DOCKERFILE
set +e
docker build --no-cache --progress=plain -f "$CTX_DIR/Dockerfile.secdeny" -t "$IMG_SECDENY" "$CTX_DIR" > "$LOG_DIR/secdeny.log" 2>&1
SECDENY_RC=$?
set -e
[ "$SECDENY_RC" -ne 0 ]
grep -q "security.insecure is not allowed" "$LOG_DIR/secdeny.log"

echo "CH05_LAB4_COMPLETE"
```

---

## 7. Troubleshooting and Diagnostic Workflow

When a `RUN` build fails or silently passes with wrong image artifacts, separate **pre-execution errors**, **in-step runtime failures**, and **silent success anomalies**:

```mermaid
flowchart TD
    S["RUN failure or unexpected outcome"] --> Q{"Where did anomaly appear?"}
    Q -->|"Failed before script ran"| B1{"Pre-exec error"}
    B1 -->|"Executable or shell missing"| R1["Missing shell or binary<br/>Check image rootfs &amp; SHELL path"]
    B1 -->|"security.insecure / host / device denied"| R2["Entitlement rejection<br/>Needs daemon opt-in + --allow"]
    B1 -->|"Missing --secret id or bind source path"| R3["Pre-exec mount setup failure<br/>Check context path &amp; --secret id"]
    Q -->|"Failed inside RUN script"| B2{"Runtime symptom"}
    B2 -->|"Read-only file system (EROFS)"| R4["Runtime write to ro mount<br/>Default type=bind is ro; pass rw"]
    B2 -->|"Unknown host / unreachable"| R5["Network isolation (--network=none)<br/>or unreachable upstream endpoint"]
    B2 -->|"Option error or compound exit"| R6["Shell option / set -e exception<br/>Verify shell capabilities &amp; SHELL flags"]
    Q -->|"Succeeded unexpectedly / bloat"| B3{"Silent anomaly"}
    B3 -->|"Upstream pipe cmd failed silently"| R7["Masked pipeline failure<br/>Enable -o pipefail if supported"]
    B3 -->|"Literal $VAR / &amp;&amp; ignored or printed"| R8["Incorrect shell interpretation<br/>Exec form bypasses shell; check SHELL"]
    B3 -->|"Stale layer reused or rebuilt"| R9["Cache reuse vs invalidation<br/>Check unreferenced ARG, --no-cache, secret ID"]
    B3 -->|"Registry push exceeds du -sh"| R10["Layer size &amp; whiteout retention<br/>Inspect exported layer blobs &amp; .wh.*"]
```

| Symptom / Log Signal | Root Cause Category | Diagnostic Verification Command | Corrective Action |
| :--- | :--- | :--- | :--- |
| `stat /bin/sh: no such file or directory` | Executable or shell missing | Check base stage filesystem (`scratch` / non-debug distroless) | Switch to exec-form `RUN ["/app/bin", "..."]` or execute setup inside an earlier builder stage |
| `echo $VAR` prints literal `$VAR` | Incorrect shell interpretation | Check Dockerfile for JSON array `RUN ["/bin/echo", "$VAR"]` | Use shell-form `RUN`, or wrap explicitly with `["/bin/sh", "-c", "echo \"$VAR\""]` |
| `illegal option -o pipefail` vs exit code `1` on pipe | Shell capability vs pipeline failure | Run `sh -c 'set -o'` on base image | Enable `-o pipefail` only where shell supports it; otherwise rewrite pipeline without masking upstream status |
| Downstream step misses cache unexpectedly | Cache reuse / invalidation drift | Inspect preceding `ARG`/`ENV`/`WORKDIR`/`USER`/`SHELL` changes under `--progress=plain` | Move volatile `ARG`/`ENV` declarations **below** expensive dependency installation layers |
| `secret <id>: not found` vs `Read-only file system` | Pre-exec mount setup vs runtime EROFS | Check CLI `--secret` / bind `source=` vs runtime write to default `ro` target | Pass required `--secret` / fix `source=` for pre-exec errors; add `rw` on `type=bind` when intentionally writing |
| Secret update stays `CACHED` | Secret byte exclusion | Check `ARG CACHEBUST` alongside `--mount=type=secret` | Pass an explicit `ARG CACHEBUST` when rotated secret bytes require re-running the step |
| `wget: can't connect ... Network unreachable` | Network isolation (`--network=none`) | Check `--network=none` flag or `--allow network.host` | Vendor artifacts via `COPY`/`ADD --checksum` prior to `--network=none`, or drop `--network=none` where outbound fetch is intentional |
| `failed to load LLB: security.insecure is not allowed` | Entitlement rejection | Verify builder entitlements & CLI `--allow` | Keep sandboxed builds unless `--allow security.insecure` is intentionally approved on daemon & CLI |
| Container `du -sh` small while image push stays huge | Layer size & whiteout retention | Unpack `docker save` `manifest.json` & tar blobs | Consolidate temporary creation + removal into a single `RUN` or write scratch files on `--mount=type=tmpfs` |

---

## 8. Architectural Knowledge Checks

### Check 1: Masked Pipeline Failure and `set -e` / `SHELL` Traps
**Scenario:** A Dockerfile compiles on an unfamiliar minimal base image using:
```dockerfile
FROM example/minimal:latest
RUN set -e; if fetch_archive | tar -xz -C /opt; then echo ok; fi
```
When `fetch_archive` crashes mid-stream with exit code `22`, `tar` also prints warnings or receives partial input, or worse—an upstream filter `curl -sSL ... | true` masks exit status `22` completely and the build exits `0`. Why does `set -e` fail to catch the failure in both patterns, and how should an engineer verify whether `SHELL ["/bin/sh", "-eo", "pipefail", "-c"]` will actually fix it?

<details>
<summary>Engineering Solution</summary>

1. **`set -e` Exemption in `if` Conditionals:** Under POSIX `errexit` rules, any command inside an `if` test list runs with `set -e` disabled—even multi-stage pipelines or compound helpers—so a failing command only determines branch execution unless handled explicitly.
2. **Ordinary Pipeline Exit Status:** Without `pipefail`, a pipeline returns strictly the exit code of its **final** command (`tar` or `true`). Only if the final command fails non-zero (and outside an `if`/`&&`/`||` exemption) does `set -e` trigger; if a downstream filter succeeds (`0`), the upstream failure is silently masked.
3. **Verify Shell Support First:** Do not blindly assume `pipefail` works—or blindly assume `/bin/sh` lacks it. Alpine `3.20` (`BusyBox v1.36.1` `ash`) supports `set -o pipefail`, whereas older or stricter POSIX `dash` versions may abort immediately at shell startup with `illegal option -o pipefail`. Always distinguish shell option rejection from an actual upstream pipeline non-zero exit code.

</details>

---

### Check 2: Cross-Layer Deletion Bloat vs. Compressed Transfer Size
**Scenario:** A container build downloads and unpacks a `200 MiB` compressed proprietary toolchain archive in `RUN #1`, builds an `8 MiB` binary, and runs `RUN rm -rf /opt/toolchain` in `RUN #2`. Inside a running container, `ls /opt` shows no `toolchain` directory (`du -sh /opt` reports minimal directory blocks, while `du -sh /opt/toolchain` fails with `No such file or directory`), and `docker history` displays small estimates around the `rm` line—yet pushing the fresh image transfers large layer blobs (when the extracted toolchain consists of compiled binaries). Explain the OCI layer contents and how to verify them.

<details>
<summary>Engineering Solution</summary>

1. **Whiteout Records Hide, Never Erase:** `RUN #2` writes OCI whiteout markers (`.wh.*` or `.wh..wh..opq`) into Layer 2 rather than deleting Layer 1's blocks. Both Layer 1 (full extracted toolchain contents) and Layer 2 (whiteout markers) remain in the image and are uploaded unless matching blobs already exist in the target registry.
2. **`docker history` vs. Export Inspection:** `docker history` summarizes step deltas without listing `.wh.*` members and is not a substitute for unpacking exported image tarballs via `tar`/`tarfile`. Also keep allocated `du` blocks, uncompressed tar stream size (with headers/padding), and compressed registry blob size distinct—zero-filled synthetic payloads compress tightly whereas real compiled binaries vary widely in compressibility.
3. **Architectural Fix:** Either extract and delete temporary files within the **same `RUN` instruction** (or onto `--mount=type=tmpfs`), or use a multi-stage build and `COPY --from=builder` only the `8 MiB` binary into a clean runtime stage.

</details>

---

### Check 3: Unreferenced `ARG`, `--no-cache`, and Persistent Secret Cache Invariance
**Scenario:** Engineers add `ARG GIT_SHA` right above a heavy `RUN --mount=type=cache,id=pkg,target=/var/cache/pkg ...` dependency install—even though `RUN` never references `$GIT_SHA`—and assume two things: (a) rotating `--secret id=registry_token` will force `RUN` to re-run whenever the token changes, and (b) passing `docker build --no-cache` triggers global cache-mount wiping across all builder cache volumes identically across every BuildKit version and driver. Audit every assumption.

<details>
<summary>Engineering Solution</summary>

1. **Unreferenced `ARG` Busts Downstream `RUN`:** Active `ARG` declarations in scope feed into subsequent `RUN` execution environments and cache definitions even when unreferenced by the command text. Changing `GIT_SHA` invalidates downstream dependency steps and forces unnecessary rebuilds unless `ARG GIT_SHA` is deferred until *after* stable layers.
2. **Secret Bytes Are Excluded From Cache Keys:** Changing the byte contents of `--secret id=registry_token` does **not** invalidate instruction cache; the step hits `CACHED` and continues reusing the old build result unless its secret definition (`id`/`env`/`target`) changes or an explicit `ARG CACHEBUST=...` invalidates it.
3. **Separating `--no-cache` From Global Pruning:** Passing `--no-cache` bypasses instruction-result cache reuse rather than invoking `docker builder prune` globally. However, **do not assume cache mount contents universally survive `--no-cache` unchanged**: empirically on BuildKit `v0.26.2` (`docker` driver), `--no-cache` initialized the matched vertex's cache mount cleanly at `1` during that run (which a subsequent normal build continued `1 -> 2`) while leaving unrelated persistent cache IDs untouched. Always distinguish per-vertex bypass, affected cache-mount re-initialization, unrelated cache preservation, and explicit global pruning—and avoid extrapolating one driver's behavior to every BuildKit version.

</details>

---

### Check 4: Secret Mount Leakage and Build-Time Trust Boundaries
**Scenario:** An engineer audits this Dockerfile snippet and claims it is completely safe because `--mount=type=secret` never writes secrets to final image layers:
```dockerfile
# syntax=docker/dockerfile:1.20
FROM alpine:3.20
RUN --mount=type=secret,id=api_key,target=/run/secrets/api_key \
    cp /run/secrets/api_key /etc/app_debug.key
```
Identify the flaw, how to verify it conclusively, and what network/security boundaries apply if an untrusted dependency script runs inside `RUN`.

<details>
<summary>Engineering Solution</summary>

1. **Mounts Do Not Police Exfiltration:** BuildKit keeps `/run/secrets/api_key` ephemeral and unmounted after the step exits, **but it does not stop user commands inside `RUN` from copying files, printing values to build logs (`stdout`/`stderr`), writing into persistent `--mount=type=cache` volumes, or embedding secrets into `/etc/app_debug.key` and exported artifacts/attestations**.
2. **Verification Method:** Never conclude total absence from uninspected logs, provenance attestations, or external build caches solely by checking `/run/secrets` at runtime; explicitly inspect built container filesystems, exported image config/layer blobs, and build logs.
3. **Defense-in-Depth Isolation:** For untrusted build steps, combine `--network=none` (to block exfiltration after vendoring inputs) with default `--security=sandbox` (never `--security=insecure` or `--network=host` unless strictly audited and explicitly authorized with daemon + `--allow` entitlements).

</details>

---

## 9. Engineering Takeaways and Transition to CMD

### Production `RUN` Checklist

1. **Order for Cache Stability:** Place base OS packages and lockfile-pinned dependency installs ahead of frequently changing `ARG`/`ENV` metadata and source `COPY` steps.
2. **Consolidate Cleanup, Keep Cache Granularity Intentional:** Delete downloaded installers and package caches inside the same `RUN` step (or use `--mount=type=tmpfs` / `--mount=type=cache,sharing=locked`) instead of adding trailing `RUN rm -rf` layers that emit `.wh.*` whiteouts while keeping earlier payloads intact.
3. **Refresh Indexes Together With Package Installs:** Never split `apt-get update` and `apt-get install` (or equivalent index refreshes) across separate `RUN` instructions—stale index layers bypass fresh security updates when only packages change.
4. **Pin Base Digests, Dependencies, and Reproducibility Controls:** Pin base images by immutable `@sha256:...` digest and lock application dependencies via lockfiles. Note that `SOURCE_DATE_EPOCH` helps clamp timestamps emitted by compatible toolchains and BuildKit image metadata/export steps, though full bit-for-bit reproducibility still requires deterministic tools, pinned inputs, and network-free or fixed-mirror builds.
5. **Respect Minimal Images & Shell Choice:** In `scratch` or non-debug distroless final stages, `/bin/sh` does not exist—run build steps in builder stages and copy binaries cleanly (note that *debug* distroless tags do include BusyBox `sh`). Where shell scripts run inside `RUN`, verify actual shell options (`-o pipefail`, `set -e` exemptions), prefer exec form when bypassing shell expansion intentionally, and use heredocs (`RUN <<EOF`) for readable multi-line scripts.
6. **Guard Secrets, Caches, and Entitlements:** Supply build tokens via `--mount=type=secret`, never copy raw secret files into image paths, rotate `ARG CACHEBUST` when fresh secret evaluation is required, choose `--mount=type=cache,sharing=...` matching your tool's concurrency safety, and treat `RUN --mount` strictly as a build-time boundary distinct from runtime mounts.

### Cross-References & Next Chapter

- **Next Instruction:** Proceed to [Chapter 06: The CMD Instruction](06-cmd-instruction.md) to shift from build-time image construction (`RUN`) to runtime container process defaults, exec-vs-shell PID 1 signal delivery, and interaction with `ENTRYPOINT`.
- **Related Deep-Dive Chapters:**
  - [Chapter 02: WORKDIR](02-workdir-instruction.md) — persistent path scoping vs `RUN cd`.
  - [Chapter 08: ENV](08-env-instruction.md) & [Chapter 09: ARG](09-arg-instruction.md) — variable lifetimes and build-cache interaction.
  - [Chapter 15: Shell vs. Exec Form](15-shell-vs-exec-form.md) — cross-instruction syntax behavior across `RUN`, `CMD`, and `ENTRYPOINT`.
  - [Chapter 20: BuildKit](20-buildkit.md), [Chapter 21: Layer Caching Internals](21-layer-caching-internals.md) & [Chapter 33: Dockerfile Cache Invalidation](33-dockerfile-cache-invalidation.md) — deep DAG execution and multi-stage cache strategy.
  - [Chapter 22: Dockerfile Best Practices](22-dockerfile-best-practices.md), [Chapter 23: Container Security](23-container-security.md), [Chapter 24: Image Optimization](24-image-optimization.md) & [Chapter 31: Bind Mount vs. Volume](31-bind-mount-vs-volume.md).
