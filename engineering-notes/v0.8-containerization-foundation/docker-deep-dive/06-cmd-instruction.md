# CMD Explained: Runtime Defaults, Image Configuration, PID 1, and Signal Semantics

---

## 1. CMD — Overview and Mental Model

### 1.1 Build-Time Configuration vs. Runtime Execution

During `docker build`, the `CMD` instruction **never executes an application process**. Instead, the Dockerfile frontend writes default command or argument metadata into the image's configuration object (`Config.Cmd` in Docker inspect; `config.Cmd` in OCI Image Configuration) and appends a metadata-only history entry (`"empty_layer": true`). That stored default stays dormant until a container runtime (`containerd` / `runc`) creates and starts a container from the image.

> [!IMPORTANT]
> **Metadata Mutates Image Identity Even Without Executing:** Although `CMD` does not start a container or add a filesystem layer during `docker build`, changing `CMD` still alters the persisted image configuration JSON and therefore changes the image configuration digest (`ID`) whenever the resulting metadata differs. Derived stages (`FROM <stage>`) also inherit `Config.Cmd`.

```dockerfile
# syntax=docker/dockerfile:1.20
FROM alpine:3.20

# Build-time execution: runs during docker build and writes /app/banner.txt into a filesystem layer
RUN mkdir -p /app && printf 'service-ready\n' > /app/banner.txt

# Runtime configuration: writes Config.Cmd=["/bin/cat","/app/banner.txt"]; does NOT run during build
CMD ["/bin/cat", "/app/banner.txt"]
```

### 1.2 The Three Syntactic Roles of `CMD`

According to the [Dockerfile `CMD` specification](https://docs.docker.com/reference/dockerfile/#cmd), `CMD` accepts three syntactic patterns:

```dockerfile
# 1. Exec form (JSON array — recommended standalone default executable + args)
CMD ["executable", "param1", "param2"]

# 2. Default arguments form (JSON array — supplies default parameters to exec ENTRYPOINT)
CMD ["param1", "param2"]

# 3. Shell form (whitespace command string — prefixed with active SHELL at build time)
CMD command param1 param2
```

- **Standalone Default Command:** When `ENTRYPOINT` is unset (`null`), `CMD` defines the entire default command executed at container start (either an exec-form `argv` array or a build-time shell-prefixed array).
- **Default Arguments for `ENTRYPOINT`:** When `ENTRYPOINT` is defined in exec form (e.g., `ENTRYPOINT ["/bin/echo"]`), `CMD` supplies default parameters appended to `ENTRYPOINT` unless replaced at runtime via `docker run IMAGE ...`.
- **Single Effective `CMD` Per Stage:** Multiple `CMD` lines are syntactically valid, but **only the final `CMD`** remains active in `Config.Cmd` (earlier `CMD` lines still appear in build history).

### 1.3 Comparing `CMD`, `RUN`, and `ENTRYPOINT`

| Dimension | `RUN` | `CMD` | `ENTRYPOINT` |
| :--- | :--- | :--- | :--- |
| **Execution Phase** | Executed during `docker build` | Read at container creation/start | Read at container creation/start |
| **Filesystem Impact** | Commits filesystem snapshot changes on exit `0` | Zero filesystem diff layers (`empty_layer: true`) | Zero filesystem diff layers (`empty_layer: true`) |
| **Primary Intent** | Build artifacts, install dependencies, configure OS state | Default runtime command or default args to `ENTRYPOINT` | Fixed container executable or wrapper entrypoint |
| **Positional `docker run IMAGE ...` Effect** | Not applicable at runtime | Completely replaced by CLI positional args | Preserved (when exec form); receives CLI args instead of `CMD` |
| **Cross-Chapter Scope** | [Chapter 05 (`RUN`)](05-run-instruction.md) | **Owned here** | [Chapter 07 (`ENTRYPOINT`)](07-entrypoint-instruction.md) |

---

## 2. Visual Configuration and Runtime Execution Model

### 2.1 End-to-End Lifecycle Architecture

Understanding `CMD` pitfalls requires keeping four lifecycle stages strictly separated: **build-time frontend compilation** (where `SHELL` prefixing happens), **persisted image configuration**, **container creation and runtime override resolution**, and **in-namespace PID 1 execution and signal delivery**.

![Docker CMD Build-Time Configuration, Runtime Resolution, PID 1, and Signal Lifecycle](assets/cmd/cmd-configuration-and-runtime-resolution.svg)

1. **Build Time (Dockerfile Frontend):** The frontend resolves base-stage inheritance, `ENTRYPOINT`-induced `CMD` resets, and multiple `CMD` overrides. Critically, if `CMD` or `ENTRYPOINT` uses shell form, the frontend prepends the active `SHELL` array (`["/bin/sh", "-c"]` by default on Linux) **at build time**.
2. **Persisted Image Config:** BuildKit writes the resolved string arrays into `Config.Entrypoint` and `Config.Cmd` (plus `Config.Shell` if customized) and records `"empty_layer": true` in image `history` without modifying `rootfs.diff_ids`.
3. **Container Creation & Runtime Overrides (`docker create` / `docker run`):** Runtime arguments replace `Config.Cmd` (or `--entrypoint` replaces `Entrypoint` and clears `Config.Cmd`) **without reapplying Dockerfile `SHELL`**. Docker combines effective `Entrypoint + Cmd` into the flattened OCI runtime `process.args` array (`.Path` + `.Args`). CLI parse errors and pre-start daemon failures commonly exit `125` (unknown CLI flags fail prior to container creation, whereas creation-time daemon errors may leave a `Created` container record).
4. **Runtime Execution, PID 1 & Shutdown (`docker start` / `docker stop`):** The kernel starts `process.args[0]` inside the container's PID namespace. Container lifetime matches PID 1 lifetime, and `SIGTERM` vs `SIGKILL` shutdown depends on Linux `pid_namespaces(7)` rules and active signal handlers or `--init`.

### 2.2 Command and Argument Resolution Flow

```mermaid
flowchart TD
    S["Build Time: Dockerfile Frontend"] --> INH["FROM Base Image<br/>Inherits base Config.Entrypoint and Config.Cmd"]
    INH --> EPCHECK{"Current stage sets<br/>ENTRYPOINT?"}
    EPCHECK -->|"No"| CMDSET{"Current stage sets CMD?<br/>(last CMD wins)"}
    EPCHECK -->|"Yes"| EPRESET["Resets inherited base CMD to null;<br/>same-stage CMD before ENTRYPOINT stays"]
    EPRESET --> CMDSET
    CMDSET -->|"No new CMD (keep inherited / null)"| STORE["Persist Config.Entrypoint &amp; Config.Cmd<br/>(no build-time SHELL added)"]
    CMDSET -->|"Exec JSON array"| STORE
    CMDSET -->|"Shell form"| SHPRE["Build-time SHELL prefix applied<br/>e.g. /bin/sh -c saved into Config"]
    SHPRE --> STORE
    STORE --> RT["Container Creation: Runtime Overrides"]
    RT -->|"No CLI / orchestrator overrides"| MERGE["Concatenate Config.Entrypoint + Config.Cmd"]
    RT -->|"docker run IMAGE args...<br/>(or K8s args / Compose command)"| ARGOVR["Keep Config.Entrypoint; replace Config.Cmd<br/>(does NOT reapply Dockerfile SHELL)"]
    RT -->|"docker run --entrypoint X args...<br/>(or Compose entrypoint / K8s command)"| EPOVR["Override Entrypoint; clear Config.Cmd<br/>(apply runtime args if given)"]
    MERGE --> FIN["Resolved OCI process.args<br/>(.Path + .Args; sh -c prefix gives $0, $1, $@)"]
    ARGOVR --> FIN
    EPOVR --> FIN
```

---

## 3. Instruction Forms and Command Resolution

### 3.1 Exec Form vs. Shell Form and Environment Expansion

- **Exec Form (`CMD ["/bin/echo", "$MY_ENV"]`):** Passes `["/bin/echo", "$MY_ENV"]` directly into `Config.Cmd`. No shell runs at container start unless the executable itself is a shell, so **`$MY_ENV` stays literal** rather than expanding runtime environment variables.
- **Explicit Shell Invocation (`CMD ["/bin/sh", "-c", "printf '%s\n' \"$MY_ENV\""]`):** Uses JSON exec array syntax while intentionally launching `/bin/sh -c` so runtime `ENV` values (`-e MY_ENV=...`), redirections, and pipelines work predictably.
- **Shell Form (`CMD echo "$MY_ENV"`):** At build time, the Dockerfile frontend rewrites this into `["/bin/sh", "-c", "echo \"$MY_ENV\""]` (using active `SHELL`). On Linux, Docker Engine's default is `["/bin/sh", "-c"]`; on Windows, `["cmd", "/S", "/C"]` ([`SHELL` reference](https://docs.docker.com/reference/dockerfile/#shell)).
- *(For a full cross-instruction matrix comparing `RUN`, `CMD`, and `ENTRYPOINT`, see [Chapter 15: Shell vs. Exec Form](15-shell-vs-exec-form.md), and for variable scoping see [Chapter 08 (`ENV`)](08-env-instruction.md) and [Chapter 09 (`ARG`)](09-arg-instruction.md).)*

### 3.2 Strict JSON Rules, the Single-Quote Trap, and Malformed Syntax

Exec-form `CMD` requires valid JSON double quotes (`"..."`), with backslashes escaped (`\\`). How the parser handles invalid JSON varies between strict syntax errors and shell-form fallbacks:

- **Empirical Observation (`docker/dockerfile:1.20` on `BuildKit v0.26.2`):**
  1. Single-quoted JSON-like arrays such as `CMD ['/bin/echo', 'sq']` are **not valid JSON**. BuildKit emits a `JSONArgsRecommended` build warning, parses the entire line as **shell form** (`Config.Cmd = ["/bin/sh", "-c", "['/bin/echo', 'sq']"]`), succeeds during `docker build`, and fails at runtime with exit `127` (`/bin/sh: [/bin/echo,: not found`).
  2. Unclosed brackets such as `CMD ["/bin/echo"` also fell back locally to shell form (`Config.Cmd = ["/bin/sh", "-c", "[\"/bin/echo\""]`) with a `JSONArgsRecommended` warning and runtime exit `127` (`/bin/sh: [/bin/echo: not found`), while a completely empty `CMD` still built (`EMPTY_CMD_RC=0`). Always inspect `Config.Cmd` rather than assuming every malformed bracket fails at build time across all frontends or linters.

### 3.3 Build-Time `SHELL` Prefixing vs. Runtime Overrides

A common architectural error is placing `SHELL` in the mental path of `docker run` overrides:
- **Build Time Only:** When a Dockerfile declares `SHELL ["/bin/sh", "-eu", "-c"]` followed by shell-form `CMD echo hello`, BuildKit persists `Config.Shell = ["/bin/sh", "-eu", "-c"]` and **bakes the prefix directly into `Config.Cmd = ["/bin/sh", "-eu", "-c", "echo hello"]`**.
- **Runtime Bypass:** When an operator later runs `docker run myimg /bin/echo "hi"`, Docker replaces `Config.Cmd` cleanly (`Path="/bin/echo"`, `Args=["hi"]`) and **never wraps the runtime override in `Config.Shell`**. To run a custom shell command at runtime, invoke the shell explicitly (`docker run myimg /bin/sh -c '...'`).

### 3.4 Shell-Form `ENTRYPOINT` and Shell Positional Parameters (`$0`, `$1`, `$#`, `"$@"`, `"$*"`)

Official documentation states that shell-form `ENTRYPOINT` prevents `CMD` or `docker run` arguments from being passed as application arguments because it runs through `/bin/sh -c`. Look closely at **why** this happens at the OCI argument-vector level:

- Because `ENTRYPOINT for a in "$@"; do ...` is compiled at build time into `Config.Entrypoint = ["/bin/sh", "-c", "for a in \"$@\"; do ..."]`, **the runtime sees a standard `Entrypoint` string array**—there is no special runtime flag "detecting" shell form.
- When `CMD ["first arg", "second item"]` is present (or `docker run ... "alpha one" "beta two" "gamma three"` is passed), Docker concatenates them into `Args = ["-c", "<script>", "alpha one", "beta two", "gamma three"]`. Inside POSIX `sh -c <script> <p0> <p1>...`:
  - **`$0`** binds to the *first* trailing token (`alpha one`), excluded from `"$@"` and `$#`!
  - **`$1`** receives `beta two`, **`$#`** equals `2`, iterating **`"$@"`** preserves individual positional parameter boundaries (`[beta two]`, `[gamma three]`), whereas **`"$*"`** joins positional parameters into a single field separated by the first character of `IFS` (a space under the default `IFS` used in our verified laboratory, producing `beta two gamma three`).
- Unless the `ENTRYPOINT` command itself is a shell script explicitly reading `$0`/`"$@"`, trailing tokens sit unused in the `sh -c` argument vector rather than reaching the target binary inside the command string. *(Full wrapper-script architecture is covered in [Chapter 07 (`ENTRYPOINT`)](07-entrypoint-instruction.md).)*

### 3.5 Runtime Overrides: Docker CLI, Docker Compose, and Kubernetes

| Interface & Field | Relation to `Entrypoint` & `Cmd` | Expansion & Shell Rules | Null / Empty / Reset Behavior |
| :--- | :--- | :--- | :--- |
| **`docker run IMAGE arg...`** | Keeps `Config.Entrypoint`; replaces `Config.Cmd` | Host shell expands unquoted `$VAR` *before* Docker CLI; quoted `'$VAR'` stays literal unless container invokes a shell; no Dockerfile `SHELL` applied | `docker create` resolves & persists `Path` + `Args`; `docker start` runs them |
| **`docker run --entrypoint X IMAGE arg...`** | Replaces `Entrypoint` with `[X]`; **clears `Config.Cmd`** (`Args` holds only `arg...`) | `X` is a single executable string (use `-c` args if `X` is `/bin/sh`) | Passing `--entrypoint ""` clears `Entrypoint` completely |
| **Compose `command`** ([Compose Services Spec](https://docs.docker.com/reference/compose-file/services/)) | Replaces image `CMD`; leaves image `ENTRYPOINT` intact | String-form `command` does **not** inherit Dockerfile `SHELL` or wrap automatically in `/bin/sh -c`; use explicit `command: ["/bin/sh", "-c", "echo $$HOSTNAME"]` when shell features are needed. YAML `$VAR` interpolates at Compose parse time (`$$VAR` passes literal `$VAR` to container) | `null` keeps image `CMD`; `[]` or `""` overrides image `CMD` to empty; omitting keeps image default |
| **Compose `entrypoint`** | Replaces image `ENTRYPOINT` AND **ignores image `CMD`** unless `command` is also specified | Same string/list & YAML `$$VAR` interpolation rules as `command` | `null` keeps image `ENTRYPOINT`; `[]` or `""` clears it |
| **Kubernetes `command` / `args`** ([K8s Command/Args Docs](https://kubernetes.io/docs/tasks/inject-data-application/define-command-argument-container/)) | K8s `command` maps to `Entrypoint`; K8s `args` maps to `Cmd`. **If `command` is set without `args`, BOTH image `Entrypoint` and `Cmd` are overridden** (matching `--entrypoint` / Compose `entrypoint`-only); `args` alone overrides only image `Cmd` (matching `docker run args` / Compose `command`-only) | Uses `$(VAR_NAME)` Pod env substitution cleanly without a shell; plain `$VAR` is literal unless passed into an explicit shell command | Setting `command: []` falls back to image `Entrypoint` rather than clearing like Compose `[]` |

---

## 4. Image Configuration, Inheritance and Layer Semantics

### 4.1 OCI Image Config and History vs. Filesystem Diff Layers

Per the [OCI Image Specification (`config.md`)](https://github.com/opencontainers/image-spec/blob/main/config.md):
- `CMD` modifies `config.Cmd` (`string[]`) and appends an entry to `history` with `"empty_layer": true`.
- Because `CMD` writes metadata only, `rootfs.diff_ids` (the ordered list of filesystem tar layer digests) **does not grow** when adding or modifying `CMD`.
- **Docker Inspect vs. OCI Config vs. Runtime Process Args:** `docker image inspect` prints Docker's `.Config.Cmd` and `.Config.Entrypoint` matching OCI `config.Cmd` and `config.Entrypoint`, whereas `docker container inspect` adds resolved `.Path`, `.Args` (corresponding to flattened OCI runtime [`process.args`](https://github.com/opencontainers/runtime-spec/blob/main/config.md)), `.State.ExitCode`, `.State.Error`, and `.State.OOMKilled`.
- **Cache Reuse & Config Identity:** When an upstream `COPY` and `RUN` precede a modified `CMD`, BuildKit can reuse those upstream `COPY`/`RUN` vertices from cache (`CACHED`) while emitting a new image configuration digest (`ID`). Note, however, that identical source builds are not guaranteed to yield identical image IDs across different platforms, build timestamps (unless pinned via `SOURCE_DATE_EPOCH` where supported), provenance/attestation settings, or exporters. *(See [Chapter 19 (`Image Inspection`)](19-image-inspection.md), [Chapter 21 (`Layer Caching`)](21-layer-caching-internals.md), and [Chapter 27 (`OCI Image Spec`)](27-oci-image-specification.md).)*

### 4.2 Inheritance Rules vs. `ENTRYPOINT` Reset and Same-Stage Ordering

Never assume a base image begins with empty startup metadata—for example, our pinned `alpine:3.20` base image defines `Config.Cmd = ["/bin/sh"]` and `Config.Entrypoint = null`! Moreover, **resetting an inherited `CMD` behaves differently from declaring `CMD` before `ENTRYPOINT` inside the same build stage** (verified empirically on `docker/dockerfile:1.20`):

| Case | Parent Image State | Current Stage Instructions | Verified `Config.Entrypoint` & `Config.Cmd` |
| :--- | :--- | :--- | :--- |
| **1. Base Inherit** | `EP=null`, `CMD=["/bin/sh"]` | `LABEL c=1` (no `EP`/`CMD`) | `EP=null`, `CMD=["/bin/sh"]` (inherited intact) |
| **2. Redefine `ENTRYPOINT` Over Inherited `CMD`** | `EP=null`, `CMD=["/bin/sh"]` | `ENTRYPOINT ["/bin/echo"]` | `EP=["/bin/echo"]`, **`CMD=null`** (inherited base `CMD` cleared!) |
| **3. Current-Stage `CMD` *Before* `ENTRYPOINT`** | `EP=null`, `CMD=["/bin/sh"]` | `CMD ["before_ep"]` then `ENTRYPOINT ["/bin/echo"]` | `EP=["/bin/echo"]`, **`CMD=["before_ep"]`** *(same-stage `CMD` was preserved!)* |
| **4. Current-Stage `CMD` *After* `ENTRYPOINT`** | `EP=null`, `CMD=["/bin/sh"]` | `ENTRYPOINT ["/bin/echo"]` then `CMD ["after_ep"]` | `EP=["/bin/echo"]`, `CMD=["after_ep"]` |
| **5. Multiple `CMD` in Stage** | `EP=null`, `CMD=["/bin/sh"]` | `CMD ["one"]` then `CMD ["two"]` | `EP=null`, `CMD=["two"]` (last `CMD` wins; both in history) |
| **6. Derived Multi-Stage Inheritance** | `s1`: `EP=["/bin/echo"]`, `CMD=["from_s1"]` | `FROM s1` then `LABEL s=2` | `EP=["/bin/echo"]`, `CMD=["from_s1"]` (inherited from `s1`) |
| **7. Runtime `--entrypoint` Override** | `EP=["/bin/sh",...]`, `CMD=["one","two"]` | `docker run --entrypoint /bin/pwd ...` | Overrides runtime `Path="/bin/pwd"`, clears image `CMD` (`Args=[]`; with CLI args `Args=[arg...]`) |

> [!TIP]
> **Best Practice on Ordering:** Even though current-stage `CMD` placed before `ENTRYPOINT` retained `["before_ep"]` under `docker/dockerfile:1.20`, always place `CMD` **after** `ENTRYPOINT` for human readability and explicit intent—and verify inherited base `Config.Cmd` whenever switching `ENTRYPOINT`.

---

## 5. Process Lifecycle, PID 1 and Signal Handling

### 5.1 PID 1 in Linux PID Namespaces and Signal Semantics

When a container starts, the process launched from `process.args[0]` receives **PID 1** inside the container's PID namespace ([`pid_namespaces(7)`](https://man7.org/linux/man-pages/man7/pid_namespaces.7.html)). Linux combines PID-namespace init delivery restrictions with standard signal dispositions ([`signal(7)`](https://man7.org/linux/man-pages/man7/signal.7.html)):

1. **Namespace `init` Handler Delivery Requirement vs. Default Dispositions:** In an ordinary process, `SIGTERM` has default disposition `Term` (terminates the process even without a handler). Inside a PID namespace, however, **signals for which PID 1 has not established an explicit signal handler are not delivered** from other processes in the namespace—including signals left at `SIG_DFL` or set to `SIG_IGN`—so even privileged same-namespace processes cannot deliver unhandled `SIGTERM`, `SIGKILL`, or `SIGSTOP` to PID 1.
2. **Ancestor-Namespace Delivery & `SIGKILL`/`SIGSTOP` Exceptions:** Signals originating from an **ancestor PID namespace** (such as the host engine executing `docker stop` or `docker kill`) are likewise delivered to PID 1 only if PID 1 has registered a handler for that signal—**except `SIGKILL` and `SIGSTOP`**, which are forcibly delivered from an ancestor namespace, cannot be caught or ignored, and execute their default dispositions (`Term` and `Stop`, respectively). Do not assume PID 1 "ignores every signal unconditionally": ancestor `SIGKILL`/`SIGSTOP` always bypass handlers, and established handlers can still fail or stall.
3. **Exec Form Does Not Guarantee Graceful Shutdown; Handlers Alone Do Not Guarantee Timely Exit:**
   - Using exec form (`CMD ["/bin/sleep", "30"]`) removes any wrapper shell, yet if the binary registers **no `SIGTERM` handler**, ancestor `SIGTERM` from `docker stop` is not delivered, the container waits until the stop grace timeout (`10s` default), and the engine sends ancestor `SIGKILL` (often exiting `137`, which is consistent with `128 + SIGKILL`, though applications can also return `137` explicitly).
   - Even when a binary or shell script *does* install a `SIGTERM` handler, timely graceful shutdown is **not guaranteed**: a blocked or slow cleanup routine that exceeds `--timeout` still triggers ancestor `SIGKILL` escalation. Conversely, a shell-form command can handle signals if it registers `trap` handlers cleanly or uses **`exec`** (`CMD exec /app/server`) so the target application replaces `/bin/sh` as PID 1—and shells such as BusyBox `ash` may automatically tail-`exec` a simple single command without keeping a persistent shell parent.

### 5.2 Foreground Execution, Stop Escalation, and `--init`

- **Foreground Process Ties Container Lifetime:** A container stays `Running` only while PID 1 lives. Running `CMD /bin/sh -c 'sleep 20 &'` puts `sleep 20` in the background, exits `/bin/sh` immediately with status `0`, and stops the container while terminating its process-namespace descendants (exiting `0` without guaranteeing child cleanup).
- **Stop Sequence (`docker stop` vs. `docker kill`):** [`docker container stop`](https://docs.docker.com/reference/cli/docker/container/stop/) sends `SIGTERM` (or custom `STOPSIGNAL` / `--stop-signal`), waits `--timeout` seconds (`-t`, default `10s`), and escalates to ancestor `SIGKILL` if PID 1 is still alive. [`docker container kill`](https://docs.docker.com/reference/cli/docker/container/kill/) bypasses the grace window and delivers `SIGKILL` (or `--signal`) immediately.
- **Optional Init (`docker run --init`) & Zombie Reaping:** When a parent process spawns backgrounded sub-processes whose direct parent exits, PID 1 adopts those orphaned descendants and must `wait()` on terminated children to prevent **zombie (`Z`) processes**. Wrapping with [`--init`](https://docs.docker.com/reference/cli/docker/container/run/#init) inserts a lightweight init (`tini v0.19.0` locally at `/sbin/docker-init`) as PID 1, which assists with zombie reaping and forwarding signals such as `SIGTERM` to its child process. However, **`--init` does not guarantee graceful application shutdown**: while `tini` prevents PID 1 handler immunity from blocking `SIGTERM` to an uncaught child (returning `143`, consistent with the `128 + SIGTERM` convention, rather than timing out to `137`), actual application-level cleanup still depends entirely on whether the child handles `SIGTERM` and completes shutdown before `--timeout`. Exit `0` or `143` alone does not prove application cleanup succeeded. *(See [Chapter 26 (`Container Lifecycle`)](26-container-lifecycle.md) and [Chapter 29 (`Linux Namespaces`)](29-linux-namespaces.md).)*

---

## 6. Hands-on Engineering Laboratories

All four laboratories run sequentially under `bash -euo pipefail`, pin cached `alpine:3.20@sha256:d9e853e87e55526f6b2917df91a2115c36dd7c696a35be12163d44e6e2a4b6bc` and `# syntax=docker/dockerfile:1.20@sha256:26147acbda4f14c5add9946e2fd2ed543fc402884fd75146bd342a7f6271dc1d`, enforce a `>= 2.5 GiB` root storage floor, isolate build logs outside build contexts in `/tmp`, track exact container/image names without wildcard cleanup or global `prune`, preserve original failure exit codes in `cleanup()` traps while reporting cleanup errors cleanly, and use standalone assertions.

### Lab 1: `CMD` Forms, JSON Traps, `SHELL` Boundaries, and Runtime Overrides

**Goal:** Verify exec vs shell vs explicit-shell `CMD`, literal `$VAR` vs runtime `ENV` expansion, multiple `CMD` last-wins, single-quote and unclosed-bracket fallback diagnostics on `docker/dockerfile:1.20`, custom `SHELL` persisted into `Config.Shell`/`Config.Cmd` vs ignored during positional runtime overrides (`Path`/`Args`), and `docker create` vs `docker start`.

```bash
set -euo pipefail
RUN_ID="lab1-$(date +%s)-$$"
LAB_DIR=$(mktemp -d "/tmp/ch06-run-${RUN_ID}-XXXXXX")
LOG_DIR="$LAB_DIR/logs"
CTX_DIR="$LAB_DIR/ctx"
mkdir -p "$LOG_DIR" "$CTX_DIR"

BASE_IMG="alpine:3.20@sha256:d9e853e87e55526f6b2917df91a2115c36dd7c696a35be12163d44e6e2a4b6bc"
SYNTAX_LINE="# syntax=docker/dockerfile:1.20@sha256:26147acbda4f14c5add9946e2fd2ed543fc402884fd75146bd342a7f6271dc1d"

IMG_EXEC="ch06-lab1-exec-${RUN_ID}:v1"
IMG_SHELL="ch06-lab1-shell-${RUN_ID}:v1"
IMG_EXPLICIT="ch06-lab1-exp-${RUN_ID}:v1"
IMG_CUSTOMSH="ch06-lab1-csh-${RUN_ID}:v1"
IMG_MULTI="ch06-lab1-multi-${RUN_ID}:v1"
IMG_SQ="ch06-lab1-sq-${RUN_ID}:v1"
IMG_BADJSON="ch06-lab1-badjson-${RUN_ID}:v1"

CTR_CS="ch06-lab1-cs-${RUN_ID}"
CTR_OVR="ch06-lab1-ovr-${RUN_ID}"
CTR_OVREXP="ch06-lab1-ovrexp-${RUN_ID}"

cleanup() {
  local rc=$? cleanup_err=0
  cd /tmp || true
  for c in "$CTR_CS" "$CTR_OVR" "$CTR_OVREXP"; do
    if docker container inspect "$c" >/dev/null 2>&1; then
      docker rm -f "$c" >/dev/null || { echo "CLEANUP_WARN: failed rm container $c" >&2; cleanup_err=1; }
    fi
  done
  for img in "$IMG_EXEC" "$IMG_SHELL" "$IMG_EXPLICIT" "$IMG_CUSTOMSH" "$IMG_MULTI" "$IMG_SQ" "$IMG_BADJSON"; do
    if docker image inspect "$img" >/dev/null 2>&1; then
      docker rmi "$img" >/dev/null || { echo "CLEANUP_WARN: failed rmi image $img" >&2; cleanup_err=1; }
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

cat > "$CTX_DIR/Dockerfile.exec" <<DOCKERFILE
${SYNTAX_LINE}
FROM ${BASE_IMG}
ENV DEMO_ENV=RUNTIME_VAL_${RUN_ID}
CMD ["/bin/echo", "\$DEMO_ENV"]
DOCKERFILE

cat > "$CTX_DIR/Dockerfile.shell" <<DOCKERFILE
${SYNTAX_LINE}
FROM ${BASE_IMG}
ENV DEMO_ENV=RUNTIME_VAL_${RUN_ID}
CMD printf 'SHELL_OUT:%s\n' "\$DEMO_ENV"
DOCKERFILE

cat > "$CTX_DIR/Dockerfile.explicit" <<DOCKERFILE
${SYNTAX_LINE}
FROM ${BASE_IMG}
ENV DEMO_ENV=RUNTIME_VAL_${RUN_ID}
CMD ["/bin/sh", "-c", "printf 'EXPLICIT:%s\n' \"\$DEMO_ENV\""]
DOCKERFILE

cat > "$CTX_DIR/Dockerfile.customsh" <<DOCKERFILE
${SYNTAX_LINE}
FROM ${BASE_IMG}
ENV DEMO_ENV=CUSTOM_VAL_${RUN_ID}
SHELL ["/bin/sh", "-eu", "-c"]
CMD printf 'CUSTOM_SHELL:%s\n' "\$DEMO_ENV"
DOCKERFILE

cat > "$CTX_DIR/Dockerfile.multi" <<DOCKERFILE
${SYNTAX_LINE}
FROM ${BASE_IMG}
CMD ["/bin/echo", "FIRST_CMD_${RUN_ID}"]
CMD ["/bin/echo", "SECOND_CMD_${RUN_ID}"]
DOCKERFILE

cat > "$CTX_DIR/Dockerfile.sq" <<DOCKERFILE
${SYNTAX_LINE}
FROM ${BASE_IMG}
CMD ['/bin/echo', 'sq_trap_${RUN_ID}']
DOCKERFILE

cat > "$CTX_DIR/Dockerfile.badjson" <<DOCKERFILE
${SYNTAX_LINE}
FROM ${BASE_IMG}
CMD ["/bin/echo"
DOCKERFILE

docker build --no-cache --progress=plain -f "$CTX_DIR/Dockerfile.exec" -t "$IMG_EXEC" "$CTX_DIR" > "$LOG_DIR/exec.log" 2>&1
docker build --no-cache --progress=plain -f "$CTX_DIR/Dockerfile.shell" -t "$IMG_SHELL" "$CTX_DIR" > "$LOG_DIR/shell.log" 2>&1
docker build --no-cache --progress=plain -f "$CTX_DIR/Dockerfile.explicit" -t "$IMG_EXPLICIT" "$CTX_DIR" > "$LOG_DIR/exp.log" 2>&1
docker build --no-cache --progress=plain -f "$CTX_DIR/Dockerfile.customsh" -t "$IMG_CUSTOMSH" "$CTX_DIR" > "$LOG_DIR/csh.log" 2>&1
docker build --no-cache --progress=plain -f "$CTX_DIR/Dockerfile.multi" -t "$IMG_MULTI" "$CTX_DIR" > "$LOG_DIR/multi.log" 2>&1
docker build --no-cache --progress=plain -f "$CTX_DIR/Dockerfile.sq" -t "$IMG_SQ" "$CTX_DIR" > "$LOG_DIR/sq.log" 2>&1
docker build --no-cache --progress=plain -f "$CTX_DIR/Dockerfile.badjson" -t "$IMG_BADJSON" "$CTX_DIR" > "$LOG_DIR/badjson.log" 2>&1

# 1. Inspect persisted Config.Cmd & Config.Shell arrays + test outputs
[ "$(docker image inspect -f '{{json .Config.Cmd}}' "$IMG_EXEC")" = '["/bin/echo","$DEMO_ENV"]' ]
OUT_EXEC=$(docker run --rm "$IMG_EXEC")
[ "$OUT_EXEC" = '$DEMO_ENV' ]

[ "$(docker image inspect -f '{{json .Config.Cmd}}' "$IMG_SHELL")" = '["/bin/sh","-c","printf '\''SHELL_OUT:%s\\n'\'' \"$DEMO_ENV\""]' ]
OUT_SHELL=$(docker run --rm "$IMG_SHELL")
[ "$OUT_SHELL" = "SHELL_OUT:RUNTIME_VAL_${RUN_ID}" ]

OUT_EXPLICIT=$(docker run --rm "$IMG_EXPLICIT")
[ "$OUT_EXPLICIT" = "EXPLICIT:RUNTIME_VAL_${RUN_ID}" ]

OUT_MULTI=$(docker run --rm "$IMG_MULTI")
[ "$OUT_MULTI" = "SECOND_CMD_${RUN_ID}" ]

# 2. Verify custom SHELL persisted into Config.Shell & Config.Cmd, yet bypassed on positional runtime override
CSH_SHELL=$(docker image inspect -f '{{json .Config.Shell}}' "$IMG_CUSTOMSH")
[ "$CSH_SHELL" = '["/bin/sh","-eu","-c"]' ]
CSH_CMD=$(docker image inspect -f '{{json .Config.Cmd}}' "$IMG_CUSTOMSH")
[ "$CSH_CMD" = '["/bin/sh","-eu","-c","printf '\''CUSTOM_SHELL:%s\\n'\'' \"$DEMO_ENV\""]' ]
OUT_CSH_DEFAULT=$(docker run --rm "$IMG_CUSTOMSH")
[ "$OUT_CSH_DEFAULT" = "CUSTOM_SHELL:CUSTOM_VAL_${RUN_ID}" ]

# Direct positional override on IMG_CUSTOMSH runs /bin/echo directly without Config.Shell [-eu -c]
docker run --name "$CTR_OVR" "$IMG_CUSTOMSH" /bin/echo "POS_OVR_${RUN_ID}" > "$LOG_DIR/ovr.out"
[ "$(cat "$LOG_DIR/ovr.out")" = "POS_OVR_${RUN_ID}" ]
[ "$(docker container inspect -f '{{.Path}}|{{json .Args}}' "$CTR_OVR")" = "/bin/echo|[\"POS_OVR_${RUN_ID}\"]" ]

# Explicit runtime shell invocation control on IMG_CUSTOMSH expands $DEMO_ENV cleanly
docker run --name "$CTR_OVREXP" "$IMG_CUSTOMSH" /bin/sh -c 'printf "EXP_SH:%s\n" "$DEMO_ENV"' > "$LOG_DIR/ovrexp.out"
[ "$(cat "$LOG_DIR/ovrexp.out")" = "EXP_SH:CUSTOM_VAL_${RUN_ID}" ]
[ "$(docker container inspect -f '{{.Path}}|{{json .Args}}' "$CTR_OVREXP")" = '/bin/sh|["-c","printf \"EXP_SH:%s\\n\" \"$DEMO_ENV\""]' ]

# 3. Verify docker create separates container configuration from docker start execution
docker create --name "$CTR_CS" "$IMG_EXEC" /bin/echo "CREATE_START_${RUN_ID}" >/dev/null
[ "$(docker container inspect -f '{{.State.Status}}' "$CTR_CS")" = "created" ]
CS_OUT=$(docker start -a "$CTR_CS")
[ "$CS_OUT" = "CREATE_START_${RUN_ID}" ]
[ "$(docker container inspect -f '{{.State.Status}}|{{.State.ExitCode}}' "$CTR_CS")" = "exited|0" ]

# 4. Negative controls: single-quote JSON and unclosed bracket fallback to shell form with JSONArgsRecommended warning
grep -q "JSONArgsRecommended" "$LOG_DIR/sq.log"
grep -q "JSONArgsRecommended" "$LOG_DIR/badjson.log"

set +e
SQ_ERR=$(docker run --rm "$IMG_SQ" 2>&1)
SQ_RC=$?
BADJSON_ERR=$(docker run --rm "$IMG_BADJSON" 2>&1)
BADJSON_RC=$?
set -e
[ "$SQ_RC" -eq 127 ]
echo "$SQ_ERR" | grep -q '/bin/sh: \[/bin/echo,: not found'
[ "$BADJSON_RC" -eq 127 ]
echo "$BADJSON_ERR" | grep -q '/bin/sh: \[/bin/echo: not found'

echo "CH06_LAB1_PASS"
```

### Lab 2: `CMD` Inheritance, Stage Ordering, OCI Metadata, and Build Cache Reuse

**Goal:** Verify all planned inheritance/ordering cases against inspected `alpine:3.20` defaults (`Cmd=["/bin/sh"]`, `Entrypoint=null`), inspect exported OCI config `history[].empty_layer` and `rootfs.diff_ids`, and prove via exact per-log BuildKit vertex matching that modifying `CMD` downstream reuses upstream `COPY` and `RUN` cache vertices cleanly.

```bash
set -euo pipefail
RUN_ID="lab2-$(date +%s)-$$"
LAB_DIR=$(mktemp -d "/tmp/ch06-run-${RUN_ID}-XXXXXX")
LOG_DIR="$LAB_DIR/logs"
CTX_DIR="$LAB_DIR/ctx"
EXP_DIR="$LAB_DIR/export"
mkdir -p "$LOG_DIR" "$CTX_DIR" "$EXP_DIR"

BASE_IMG="alpine:3.20@sha256:d9e853e87e55526f6b2917df91a2115c36dd7c696a35be12163d44e6e2a4b6bc"
SYNTAX_LINE="# syntax=docker/dockerfile:1.20@sha256:26147acbda4f14c5add9946e2fd2ed543fc402884fd75146bd342a7f6271dc1d"

IMG_C1="ch06-lab2-c1-${RUN_ID}:v1"
IMG_C2="ch06-lab2-c2-${RUN_ID}:v1"
IMG_C3="ch06-lab2-c3-${RUN_ID}:v1"
IMG_C4="ch06-lab2-c4-${RUN_ID}:v1"
IMG_C5="ch06-lab2-c5-${RUN_ID}:v1"
IMG_C6="ch06-lab2-c6-${RUN_ID}:v1"
IMG_CACHE_A="ch06-lab2-cachea-${RUN_ID}:v1"
IMG_CACHE_B="ch06-lab2-cacheb-${RUN_ID}:v1"

cleanup() {
  local rc=$? cleanup_err=0
  cd /tmp || true
  for img in "$IMG_C1" "$IMG_C2" "$IMG_C3" "$IMG_C4" "$IMG_C5" "$IMG_C6" "$IMG_CACHE_A" "$IMG_CACHE_B"; do
    if docker image inspect "$img" >/dev/null 2>&1; then
      docker rmi "$img" >/dev/null || { echo "CLEANUP_WARN: failed rmi image $img" >&2; cleanup_err=1; }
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

# Confirm base image non-empty Cmd beforehand
[ "$(docker image inspect -f '{{json .Config.Cmd}}|{{json .Config.Entrypoint}}' "$BASE_IMG")" = '["/bin/sh"]|null' ]

# Inheritance & ordering cases 1-6 (Case 7 runtime --entrypoint verified in Lab 4)
printf '%s\nFROM %s\nLABEL c=inherit\n' "$SYNTAX_LINE" "$BASE_IMG" > "$CTX_DIR/D.c1"
printf '%s\nFROM %s\nENTRYPOINT ["/bin/echo"]\n' "$SYNTAX_LINE" "$BASE_IMG" > "$CTX_DIR/D.c2"
printf '%s\nFROM %s\nCMD ["before_ep"]\nENTRYPOINT ["/bin/echo"]\n' "$SYNTAX_LINE" "$BASE_IMG" > "$CTX_DIR/D.c3"
printf '%s\nFROM %s\nENTRYPOINT ["/bin/echo"]\nCMD ["after_ep"]\n' "$SYNTAX_LINE" "$BASE_IMG" > "$CTX_DIR/D.c4"
printf '%s\nFROM %s\nCMD ["one"]\nCMD ["two"]\n' "$SYNTAX_LINE" "$BASE_IMG" > "$CTX_DIR/D.c5"
printf '%s\nFROM %s AS s1\nENTRYPOINT ["/bin/echo"]\nCMD ["from_s1"]\nFROM s1\nLABEL s=2\n' "$SYNTAX_LINE" "$BASE_IMG" > "$CTX_DIR/D.c6"

docker build -q -f "$CTX_DIR/D.c1" -t "$IMG_C1" "$CTX_DIR" >/dev/null
docker build -q -f "$CTX_DIR/D.c2" -t "$IMG_C2" "$CTX_DIR" >/dev/null
docker build -q -f "$CTX_DIR/D.c3" -t "$IMG_C3" "$CTX_DIR" >/dev/null
docker build -q -f "$CTX_DIR/D.c4" -t "$IMG_C4" "$CTX_DIR" >/dev/null
docker build -q -f "$CTX_DIR/D.c5" -t "$IMG_C5" "$CTX_DIR" >/dev/null
docker build -q -f "$CTX_DIR/D.c6" -t "$IMG_C6" "$CTX_DIR" >/dev/null

[ "$(docker image inspect -f '{{json .Config.Entrypoint}}|{{json .Config.Cmd}}' "$IMG_C1")" = 'null|["/bin/sh"]' ]
[ "$(docker image inspect -f '{{json .Config.Entrypoint}}|{{json .Config.Cmd}}' "$IMG_C2")" = '["/bin/echo"]|null' ]
[ "$(docker image inspect -f '{{json .Config.Entrypoint}}|{{json .Config.Cmd}}' "$IMG_C3")" = '["/bin/echo"]|["before_ep"]' ]
[ "$(docker image inspect -f '{{json .Config.Entrypoint}}|{{json .Config.Cmd}}' "$IMG_C4")" = '["/bin/echo"]|["after_ep"]' ]
[ "$(docker image inspect -f '{{json .Config.Entrypoint}}|{{json .Config.Cmd}}' "$IMG_C5")" = 'null|["two"]' ]
[ "$(docker image inspect -f '{{json .Config.Entrypoint}}|{{json .Config.Cmd}}' "$IMG_C6")" = '["/bin/echo"]|["from_s1"]' ]
[ "$(docker run --rm "$IMG_C3")" = "before_ep" ]
[ "$(docker run --rm "$IMG_C6")" = "from_s1" ]

# Cache & OCI metadata experiment: unique COPY seed + deterministic RUN upstream of changing CMD
printf 'SEED_%s\n' "$RUN_ID" > "$CTX_DIR/seed.txt"
cat > "$CTX_DIR/D.cacheA" <<DOCKERFILE
${SYNTAX_LINE}
FROM ${BASE_IMG}
COPY seed.txt /etc/seed.txt
RUN sh -c 'cat /etc/seed.txt > /etc/run_out && echo done_${RUN_ID} >> /etc/run_out'
CMD ["/bin/echo", "CMD_A_${RUN_ID}"]
DOCKERFILE

cat > "$CTX_DIR/D.cacheB" <<DOCKERFILE
${SYNTAX_LINE}
FROM ${BASE_IMG}
COPY seed.txt /etc/seed.txt
RUN sh -c 'cat /etc/seed.txt > /etc/run_out && echo done_${RUN_ID} >> /etc/run_out'
CMD ["/bin/echo", "CMD_B_${RUN_ID}"]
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
assert vid is not None, f"vertex matching {substr!r} not found in {logfile}"
statuses = [l for l in lines if re.match(rf'^#{vid}\s+(CACHED|DONE\b)', l)]
assert statuses, f"no completion status for #{vid} in {logfile}"
actual_cached = any(s.strip().endswith("CACHED") for s in statuses)
if expected == "CACHED":
    assert actual_cached, f"expected #{vid} ({substr}) CACHED, got {statuses}"
else:
    assert not actual_cached, f"expected #{vid} ({substr}) DONE, got {statuses}"
print(f"VERTEX_CHECK {logfile.split('/')[-1]} #{vid} {substr!r} -> {expected} OK")
PY
}

docker build --progress=plain -f "$CTX_DIR/D.cacheA" -t "$IMG_CACHE_A" "$CTX_DIR" > "$LOG_DIR/ca.log" 2>&1
docker build --progress=plain -f "$CTX_DIR/D.cacheB" -t "$IMG_CACHE_B" "$CTX_DIR" > "$LOG_DIR/cb.log" 2>&1

assert_vertex_state "$LOG_DIR/ca.log" "COPY seed.txt /etc/seed.txt" "DONE"
assert_vertex_state "$LOG_DIR/ca.log" "done_${RUN_ID}" "DONE"
assert_vertex_state "$LOG_DIR/cb.log" "COPY seed.txt /etc/seed.txt" "CACHED"
assert_vertex_state "$LOG_DIR/cb.log" "done_${RUN_ID}" "CACHED"

# Verify config ID changed while RootFS layers remained identical
ID_A=$(docker image inspect -f '{{.Id}}' "$IMG_CACHE_A")
ID_B=$(docker image inspect -f '{{.Id}}' "$IMG_CACHE_B")
[ "$ID_A" != "$ID_B" ]
LAYERS_A=$(docker image inspect -f '{{json .RootFS.Layers}}' "$IMG_CACHE_A")
LAYERS_B=$(docker image inspect -f '{{json .RootFS.Layers}}' "$IMG_CACHE_B")
[ "$LAYERS_A" = "$LAYERS_B" ]

# Export image B and inspect actual OCI archive layout, diff_ids, and history[].empty_layer
docker save -o "$EXP_DIR/cb.tar" "$IMG_CACHE_B"
mkdir -p "$EXP_DIR/cb_ext"
tar -xf "$EXP_DIR/cb.tar" -C "$EXP_DIR/cb_ext"
python3 - "$EXP_DIR/cb_ext" "$RUN_ID" <<'PY'
import json, os, sys
root, run_id = sys.argv[1], sys.argv[2]
assert os.path.exists(os.path.join(root, "manifest.json")), "expected manifest.json in docker save archive"
manifest = json.load(open(os.path.join(root, "manifest.json")))[0]
cfg = json.load(open(os.path.join(root, manifest["Config"])))
diff_ids = cfg["rootfs"]["diff_ids"]
assert len(diff_ids) == len(manifest["Layers"]), "diff_ids length != exported Layers length"
cmd_hist = [h for h in cfg.get("history", []) if f"CMD_B_{run_id}" in h.get("created_by", "")]
assert len(cmd_hist) == 1, f"expected single CMD_B history record, got {cmd_hist}"
assert cmd_hist[0].get("empty_layer") is True, f"expected empty_layer=True on CMD history: {cmd_hist[0]}"
print(f"LAB2_OCI_OK diff_ids={len(diff_ids)} history_total={len(cfg['history'])} cmd_empty_layer={cmd_hist[0]['empty_layer']}")
PY

echo "CH06_LAB2_PASS"
```

### Lab 3: Container Process Lifecycle, PID 1 Identity, Signals, and `--init`

**Goal:** Compare exec form, compound persistent shell wrapper, BusyBox `ash` single-command tail optimization, explicit `CMD exec`, foreground vs immediate background exit, handled `SIGTERM` (trap installed before `READY`), unhandled `SIGTERM` timeout escalation (`137`), scoped `docker kill` (`137`), and `docker run --init` (`tini`, `143`), verifying container-local `/proc/1/cmdline` alongside host `docker top`.

```bash
set -euo pipefail
RUN_ID="lab3-$(date +%s)-$$"
LAB_DIR=$(mktemp -d "/tmp/ch06-run-${RUN_ID}-XXXXXX")
LOG_DIR="$LAB_DIR/logs"
CTX_DIR="$LAB_DIR/ctx"
mkdir -p "$LOG_DIR" "$CTX_DIR"

BASE_IMG="alpine:3.20@sha256:d9e853e87e55526f6b2917df91a2115c36dd7c696a35be12163d44e6e2a4b6bc"
SYNTAX_LINE="# syntax=docker/dockerfile:1.20@sha256:26147acbda4f14c5add9946e2fd2ed543fc402884fd75146bd342a7f6271dc1d"

IMG_SIG="ch06-lab3-sig-${RUN_ID}:v1"
CTR_OPT="ch06-lab3-opt-${RUN_ID}"
CTR_COMP="ch06-lab3-comp-${RUN_ID}"
CTR_EXEC="ch06-lab3-exec-${RUN_ID}"
CTR_BG="ch06-lab3-bg-${RUN_ID}"
CTR_H="ch06-lab3-h-${RUN_ID}"
CTR_UNH="ch06-lab3-unh-${RUN_ID}"
CTR_KILL="ch06-lab3-kill-${RUN_ID}"
CTR_INIT="ch06-lab3-init-${RUN_ID}"

cleanup() {
  local rc=$? cleanup_err=0
  cd /tmp || true
  for c in "$CTR_OPT" "$CTR_COMP" "$CTR_EXEC" "$CTR_BG" "$CTR_H" "$CTR_UNH" "$CTR_KILL" "$CTR_INIT"; do
    if docker container inspect "$c" >/dev/null 2>&1; then
      docker rm -f "$c" >/dev/null || { echo "CLEANUP_WARN: failed rm container $c" >&2; cleanup_err=1; }
    fi
  done
  if docker image inspect "$IMG_SIG" >/dev/null 2>&1; then
    docker rmi "$IMG_SIG" >/dev/null || { echo "CLEANUP_WARN: failed rmi image $IMG_SIG" >&2; cleanup_err=1; }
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

cat > "$CTX_DIR/handled.sh" <<'SCRIPT'
#!/bin/sh
# Install signal trap BEFORE emitting readiness marker
trap 'echo CAUGHT_SIGTERM; exit 0' TERM
echo READY_HANDLE
while :; do
  sleep 1 &
  wait $!
done
SCRIPT

cat > "$CTX_DIR/unhandled.sh" <<'SCRIPT'
#!/bin/sh
echo READY_UNHANDLED
exec /bin/sleep 20
SCRIPT

chmod 0755 "$CTX_DIR/handled.sh" "$CTX_DIR/unhandled.sh"
cat > "$CTX_DIR/Dockerfile" <<DOCKERFILE
${SYNTAX_LINE}
FROM ${BASE_IMG}
COPY handled.sh /handled.sh
COPY unhandled.sh /unhandled.sh
CMD ["/handled.sh"]
DOCKERFILE

docker build --no-cache -q -f "$CTX_DIR/Dockerfile" -t "$IMG_SIG" "$CTX_DIR" > "$LOG_DIR/build.log"

wait_ready() {
  local ctr="$1" marker="$2"
  for _ in $(seq 1 30); do
    if docker logs "$ctr" 2>/dev/null | grep -qx "$marker"; then
      return 0
    fi
    sleep 0.1
  done
  echo "FAIL: container $ctr did not emit readiness marker $marker in time" >&2
  return 1
}

# 1. BusyBox ash single-command tail optimization vs persistent compound shell wrapper vs explicit exec
docker run -d --name "$CTR_OPT" "$IMG_SIG" /bin/sh -c 'echo READY_OPT; /bin/sleep 20' >/dev/null
wait_ready "$CTR_OPT" "READY_OPT"
OPT_CMDLINE=$(docker exec "$CTR_OPT" sh -c 'tr "\0" " " < /proc/1/cmdline')
echo "$OPT_CMDLINE" | grep -q '/bin/sleep 20'
! echo "$OPT_CMDLINE" | grep -q '/bin/sh'
docker rm -f "$CTR_OPT" >/dev/null

docker run -d --name "$CTR_COMP" "$IMG_SIG" /bin/sh -c 'echo READY_COMP; /bin/sleep 20 && true' >/dev/null
wait_ready "$CTR_COMP" "READY_COMP"
COMP_CMDLINE=$(docker exec "$CTR_COMP" sh -c 'tr "\0" " " < /proc/1/cmdline')
echo "$COMP_CMDLINE" | grep -q '/bin/sh -c'
docker top "$CTR_COMP" > "$LOG_DIR/top_comp.txt"
docker exec "$CTR_COMP" ps -eo pid,ppid,comm | grep -qE '^\s*1\s+0\s+sh'
docker rm -f "$CTR_COMP" >/dev/null

docker run -d --name "$CTR_EXEC" "$IMG_SIG" /bin/sh -c 'echo READY_EXEC; exec /bin/sleep 20' >/dev/null
wait_ready "$CTR_EXEC" "READY_EXEC"
EXEC_CMDLINE=$(docker exec "$CTR_EXEC" sh -c 'tr "\0" " " < /proc/1/cmdline')
echo "$EXEC_CMDLINE" | grep -q '/bin/sleep 20'
docker rm -f "$CTR_EXEC" >/dev/null

# 2. Backgrounded main process exits immediately
docker run --name "$CTR_BG" "$IMG_SIG" /bin/sh -c '/bin/sleep 20 &' >/dev/null
[ "$(docker container inspect -f '{{.State.Status}}|{{.State.ExitCode}}' "$CTR_BG")" = "exited|0" ]

# 3. Handled SIGTERM (trap installed before READY_HANDLE) -> exits 0 promptly
docker run -d --name "$CTR_H" "$IMG_SIG" >/dev/null
wait_ready "$CTR_H" "READY_HANDLE"
T0=$(date +%s)
docker stop -t 4 "$CTR_H" >/dev/null
T1=$(date +%s)
docker logs "$CTR_H" | grep -qx "CAUGHT_SIGTERM"
[ "$(docker container inspect -f '{{.State.ExitCode}}|{{.State.OOMKilled}}' "$CTR_H")" = "0|false" ]
[ $((T1 - T0)) -le 3 ]

# 4. Unhandled SIGTERM PID 1 -> ignored until grace timeout, escalated to SIGKILL (137, OOMKilled=false)
docker run -d --name "$CTR_UNH" "$IMG_SIG" /unhandled.sh >/dev/null
wait_ready "$CTR_UNH" "READY_UNHANDLED"
T0=$(date +%s)
docker stop -t 2 "$CTR_UNH" >/dev/null
T1=$(date +%s)
[ "$(docker container inspect -f '{{.State.ExitCode}}|{{.State.OOMKilled}}' "$CTR_UNH")" = "137|false" ]
[ $((T1 - T0)) -ge 1 ]

# 5. Scoped docker kill -> immediate SIGKILL (137, OOMKilled=false)
docker run -d --name "$CTR_KILL" "$IMG_SIG" /unhandled.sh >/dev/null
wait_ready "$CTR_KILL" "READY_UNHANDLED"
docker kill "$CTR_KILL" >/dev/null
docker wait "$CTR_KILL" >/dev/null
[ "$(docker container inspect -f '{{.State.ExitCode}}|{{.State.OOMKilled}}' "$CTR_KILL")" = "137|false" ]

# 6. docker run --init -> verifies actual init binary identity & forwarded SIGTERM exit (143)
docker run -d --init --name "$CTR_INIT" "$IMG_SIG" /unhandled.sh >/dev/null
wait_ready "$CTR_INIT" "READY_UNHANDLED"
INIT_CMDLINE=$(docker exec "$CTR_INIT" sh -c 'tr "\0" " " < /proc/1/cmdline')
echo "$INIT_CMDLINE" | grep -q '/sbin/docker-init'
INIT_VER=$(docker exec "$CTR_INIT" /sbin/docker-init --version)
echo "$INIT_VER" | grep -q 'tini version'
docker stop -t 2 "$CTR_INIT" >/dev/null
[ "$(docker container inspect -f '{{.State.ExitCode}}|{{.State.OOMKilled}}' "$CTR_INIT")" = "143|false" ]

echo "LAB3_DETAILS init=($INIT_VER) opt_pid1=($OPT_CMDLINE) comp_pid1=($COMP_CMDLINE)"
echo "CH06_LAB3_PASS"
```

### Lab 4: `CMD` and `ENTRYPOINT` Interaction, Shell Parameters, `--entrypoint`, and Diagnostics

**Goal:** Verify exec `ENTRYPOINT` + exec/shell `CMD`, shell-form `ENTRYPOINT` persisted array (`["/bin/sh", "-c", ...]`) passing space-containing `CMD`/CLI tokens as `$0`, `$1`, `$#`, `"$@"`, and `"$*"` (verified with `.Path`/`.Args`), `--entrypoint` both with and without args (Case 7), and locally observed exit diagnostics: missing executable (`127`), non-executable `0644` script (`126`), missing `#!` interpreter (`255` on `runc`), tested invalid CLI flag (`125` with no container created), and application exit `42`.

```bash
set -euo pipefail
RUN_ID="lab4-$(date +%s)-$$"
LAB_DIR=$(mktemp -d "/tmp/ch06-run-${RUN_ID}-XXXXXX")
LOG_DIR="$LAB_DIR/logs"
CTX_DIR="$LAB_DIR/ctx"
mkdir -p "$LOG_DIR" "$CTX_DIR"

BASE_IMG="alpine:3.20@sha256:d9e853e87e55526f6b2917df91a2115c36dd7c696a35be12163d44e6e2a4b6bc"
SYNTAX_LINE="# syntax=docker/dockerfile:1.20@sha256:26147acbda4f14c5add9946e2fd2ed543fc402884fd75146bd342a7f6271dc1d"

IMG_MAIN="ch06-lab4-main-${RUN_ID}:v1"
IMG_SHEP="ch06-lab4-shep-${RUN_ID}:v1"
IMG_SHCMD="ch06-lab4-shcmd-${RUN_ID}:v1"

CTR_E1="ch06-lab4-e1-${RUN_ID}"
CTR_E2="ch06-lab4-e2-${RUN_ID}"
CTR_SHEP="ch06-lab4-shep-${RUN_ID}"
CTR_MISS="ch06-lab4-miss-${RUN_ID}"
CTR_NOEXEC="ch06-lab4-noexec-${RUN_ID}"
CTR_BADSB="ch06-lab4-badsb-${RUN_ID}"
CTR_BADFLAG="ch06-lab4-badflag-${RUN_ID}"
CTR_APP="ch06-lab4-app-${RUN_ID}"

cleanup() {
  local rc=$? cleanup_err=0
  cd /tmp || true
  for c in "$CTR_E1" "$CTR_E2" "$CTR_SHEP" "$CTR_MISS" "$CTR_NOEXEC" "$CTR_BADSB" "$CTR_BADFLAG" "$CTR_APP"; do
    if docker container inspect "$c" >/dev/null 2>&1; then
      docker rm -f "$c" >/dev/null || { echo "CLEANUP_WARN: failed rm container $c" >&2; cleanup_err=1; }
    fi
  done
  for img in "$IMG_MAIN" "$IMG_SHEP" "$IMG_SHCMD"; do
    if docker image inspect "$img" >/dev/null 2>&1; then
      docker rmi "$img" >/dev/null || { echo "CLEANUP_WARN: failed rmi image $img" >&2; cleanup_err=1; }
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

printf '#!/bin/sh\necho noexec\n' > "$CTX_DIR/noexec.sh"
printf '#!/no/such/interp_%s\necho badsb\n' "$RUN_ID" > "$CTX_DIR/badinterp.sh"
chmod 0644 "$CTX_DIR/noexec.sh"
chmod 0755 "$CTX_DIR/badinterp.sh"

cat > "$CTX_DIR/Dockerfile.main" <<DOCKERFILE
${SYNTAX_LINE}
FROM ${BASE_IMG}
COPY noexec.sh /noexec.sh
COPY badinterp.sh /badinterp.sh
ENTRYPOINT ["/bin/sh", "-c", "printf 'ARGS:%s\\n' \"\$*\"", "_"]
CMD ["one", "two"]
DOCKERFILE

{
  printf '%s\nFROM %s\n' "$SYNTAX_LINE" "$BASE_IMG"
  cat <<'DOCKERFILE_BODY'
ENTRYPOINT for a in "$@"; do printf '[%s]' "$a"; done; printf '|0=%s|1=%s|#=%s|STAR=%s\n' "$0" "$1" "$#" "$*"
CMD ["first arg", "second item"]
DOCKERFILE_BODY
} > "$CTX_DIR/Dockerfile.shep"

cat > "$CTX_DIR/Dockerfile.shcmd" <<DOCKERFILE
${SYNTAX_LINE}
FROM ${BASE_IMG}
ENTRYPOINT ["/bin/echo", "EP"]
CMD echo SHCMD_${RUN_ID}
DOCKERFILE

docker build -q -f "$CTX_DIR/Dockerfile.main" -t "$IMG_MAIN" "$CTX_DIR" >/dev/null
docker build -q -f "$CTX_DIR/Dockerfile.shep" -t "$IMG_SHEP" "$CTX_DIR" >/dev/null
docker build -q -f "$CTX_DIR/Dockerfile.shcmd" -t "$IMG_SHCMD" "$CTX_DIR" >/dev/null

# 1. Exec ENTRYPOINT + exec CMD + positional replacement + exec ENTRYPOINT with shell-form CMD
[ "$(docker run --rm "$IMG_MAIN")" = "ARGS:one two" ]
[ "$(docker run --rm "$IMG_MAIN" alpha beta)" = "ARGS:alpha beta" ]
[ "$(docker run --rm "$IMG_SHCMD")" = "EP /bin/sh -c echo SHCMD_${RUN_ID}" ]

# 2. Shell-form ENTRYPOINT: inspect resolved Path & Args and separate $0, $1, $#, "$@" boundaries vs "$*"
SHEP_DEF=$(docker run --rm "$IMG_SHEP")
[ "$SHEP_DEF" = '[second item]|0=first arg|1=second item|#=1|STAR=second item' ]

docker run --name "$CTR_SHEP" "$IMG_SHEP" "alpha one" "beta two" "gamma three" > "$LOG_DIR/shep.out"
[ "$(cat "$LOG_DIR/shep.out")" = '[beta two][gamma three]|0=alpha one|1=beta two|#=2|STAR=beta two gamma three' ]
[ "$(docker container inspect -f '{{.Path}}|{{json .Args}}' "$CTR_SHEP")" = '/bin/sh|["-c","for a in \"$@\"; do printf '\''[%s]'\'' \"$a\"; done; printf '\''|0=%s|1=%s|#=%s|STAR=%s\\n'\'' \"$0\" \"$1\" \"$#\" \"$*\"","alpha one","beta two","gamma three"]' ]

# 3. Runtime --entrypoint controls (without args vs with args; clears image CMD)
docker run --name "$CTR_E1" --entrypoint /bin/pwd "$IMG_MAIN" > "$LOG_DIR/e1.out"
[ "$(cat "$LOG_DIR/e1.out")" = "/" ]
[ "$(docker container inspect -f '{{.Path}}|{{json .Args}}' "$CTR_E1")" = '/bin/pwd|[]' ]

docker run --name "$CTR_E2" --entrypoint /bin/echo "$IMG_MAIN" "OVR_${RUN_ID}" > "$LOG_DIR/e2.out"
[ "$(cat "$LOG_DIR/e2.out")" = "OVR_${RUN_ID}" ]
[ "$(docker container inspect -f '{{.Path}}|{{json .Args}}' "$CTR_E2")" = "/bin/echo|[\"OVR_${RUN_ID}\"]" ]

# 4. Exit status & diagnostics: missing executable (127), non-executable (126), missing shebang (255), invalid CLI flag (125), explicit app exit (42)
set +e
docker run --name "$CTR_MISS" --entrypoint "/no/such/bin_${RUN_ID}" "$IMG_MAIN" 2> "$LOG_DIR/miss.err"
MISS_RC=$?
docker run --name "$CTR_NOEXEC" --entrypoint /noexec.sh "$IMG_MAIN" 2> "$LOG_DIR/noexec.err"
NOEXEC_RC=$?
docker run --name "$CTR_BADSB" --entrypoint /badinterp.sh "$IMG_MAIN" 2> "$LOG_DIR/badsb.err"
BADSB_RC=$?
docker run --no-such-flag --name "$CTR_BADFLAG" "$IMG_MAIN" 2> "$LOG_DIR/badflag.err"
BADFLAG_RC=$?
docker run --name "$CTR_APP" --entrypoint /bin/sh "$IMG_MAIN" -c 'exit 42'
APP_RC=$?
set -e

[ "$MISS_RC" -eq 127 ]
[ "$(docker container inspect -f '{{.State.ExitCode}}' "$CTR_MISS")" -eq 127 ]
grep -q "stat /no/such/bin_${RUN_ID}: no such file or directory" "$LOG_DIR/miss.err"

[ "$NOEXEC_RC" -eq 126 ]
[ "$(docker container inspect -f '{{.State.ExitCode}}' "$CTR_NOEXEC")" -eq 126 ]
grep -q 'exec: "/noexec.sh": permission denied' "$LOG_DIR/noexec.err"

[ "$BADSB_RC" -eq 255 ]
[ "$(docker container inspect -f '{{.State.ExitCode}}' "$CTR_BADSB")" -eq 255 ]
grep -q 'exec /badinterp.sh: no such file or directory' "$LOG_DIR/badsb.err"

[ "$BADFLAG_RC" -eq 125 ]
if docker container inspect "$CTR_BADFLAG" >/dev/null 2>&1; then
  echo "FAIL: invalid CLI flag should fail before container creation"
  exit 1
fi
grep -q "unknown flag: --no-such-flag" "$LOG_DIR/badflag.err"

[ "$APP_RC" -eq 42 ]
[ "$(docker container inspect -f '{{.State.ExitCode}}|{{.State.OOMKilled}}' "$CTR_APP")" = "42|false" ]

echo "CH06_LAB4_PASS"
```

---

## 7. Troubleshooting and Diagnostic Workflow

### 7.1 Container Startup and Termination Diagnostic Tree

```mermaid
flowchart TD
    ST["Container startup or shutdown failure"] --> PH{"Where did failure happen?"}
    PH -->|"Failed before container started"| PRE["Inspect Docker CLI / daemon error<br/>e.g. CLI flag error 125 (pre-create has no container;<br/>creation-time daemon errors may leave Created state)"]
    PH -->|"Creation / launch error or instant exit"| INIT{"Inspect .State.ExitCode, .State.Error, .Path/.Args"}
    INIT -->|"Exit 127 + stat no such file"| E127["Missing binary or dynamic loader<br/>Verify PATH, executable path, libc/loader"]
    INIT -->|"Exit 126 + permission denied"| E126["Non-executable file or wrong mode<br/>Check chmod +x / filesystem mount flags"]
    INIT -->|"Exec script failed (255 on local runc)"| E255["Missing #! shebang interpreter or exec error<br/>Verify script line 1 interpreter exists"]
    INIT -->|"Shell error (e.g. 127 on single-quote text)"| ESQ["Unintended shell form from bad quoting<br/>Switch to strict double-quoted JSON exec array"]
    INIT -->|"Exited 0 immediately"| EX0["Backgrounded daemon or no-op exited<br/>Run foreground server or inspect logs"]
    PH -->|"Hung on stop or killed"| SIG{"Inspect .State.ExitCode, OOMKilled, events"}
    SIG -->|"Exit 137 (OOMKilled=false)"| UNH["Consistent with 128+SIGKILL (app can also exit 137)<br/>Docker recorded no OOM kill in container state;<br/>corroborate stop/kill events, memory/dmesg, and logs"]
    SIG -->|"Exit 137 (OOMKilled=true)"| OOM["Docker recorded an OOM kill in container state<br/>Check memory limits, RSS metrics, and kernel logs"]
    SIG -->|"Exit 0 or 143"| OK["0 or 143 (consistent with 128+SIGTERM)<br/>App may also return 143; neither proves cleanup<br/>Corroborate events and application logs"]
```

### 7.2 Exit Status and Diagnostic Reference

A numeric exit code alone never proves a termination cause—applications can also return values such as `137` or `143` explicitly. Corroborate `.State.ExitCode` against `docker events`, stop/kill command history, `.State.Error`, `.State.OOMKilled`, `.Path`/`.Args`, memory metrics/kernel logs where available, and application logs:

| Observed Signal / Status | Typical Origin & Layer | Verification Command | Primary Root Causes & Diagnostic Limits |
| :--- | :--- | :--- | :--- |
| **CLI exit `125`** | Docker CLI or daemon setup error | Check CLI `stderr` & `docker container inspect` | Unknown CLI flags fail prior to container creation (no inspect record), while daemon/setup errors (e.g. invalid mount) may leave a `Created` container |
| **Exit `126`** (`permission denied` locally) | OCI runtime create / task start (`runc`) | `docker container inspect -f '{{.State.ExitCode}} {{.State.Error}} {{.Path}}' <ctr>` | Script lacks `+x` permissions (`chmod 0644`), mounted `noexec`, or non-executable directory target |
| **Exit `127`** (`no such file` / `not found` locally) | OCI runtime init or `/bin/sh` command lookup | `docker logs <ctr>` & `docker inspect .Path .Args` | Missing binary/`PATH` entry, missing dynamic linker (`ld-musl`/`ld-linux`), or single-quoted JSON fallback run via `/bin/sh` |
| **Exit `255`** (`exec <script>: no such file` on local `runc 1.4.0`) | `runc` container script interpreter resolution (locally observed) | Inspect CLI `stderr` + script line 1 shebang (`head -n1`) | Missing `#!` interpreter (e.g., `#!/bin/bash` in an image lacking Bash); exact exit code/empty `.State.Error` are runtime-dependent |
| **Exit `137`** (consistent with `128 + 9` `SIGKILL`) | Ancestor `SIGKILL`, kernel OOM kill, or explicit app exit `137` | `docker container inspect -f '{{.State.ExitCode}} {{.State.OOMKilled}}' <ctr>`, `docker events`, kernel/app logs | `OOMKilled=true` indicates Docker recorded an OOM kill; `OOMKilled=false` means Docker did **not** record an OOM kill in container state (not categorical proof against all memory failures—still check cgroup/RSS/`dmesg`). Use events and logs to separate stop-timeout escalation, `docker kill`, unhandled `SIGTERM`, slow shutdown, or app exit `137` |
| **Exit `143`** (consistent with `128 + 15` `SIGTERM`) | Process terminated by `SIGTERM` (e.g., `--init` child or non-PID-1) or explicit app exit `143` | `docker exec <ctr> tr '\0' ' ' < /proc/1/cmdline`, `docker events` & `docker logs` | Consistent with `128 + SIGTERM`, **not** standalone proof of signal termination or completed cleanup—corroborate stop events and app logs before concluding graceful shutdown |

---

## 8. Architectural Knowledge Checks

### Check 1: `CMD`, `ENTRYPOINT`, and the Build-Time `SHELL` Misconception
**Scenario:** A Dockerfile configures `SHELL ["/bin/sh", "-eu", "-c"]`, `ENTRYPOINT ["/usr/local/bin/worker"]`, and `CMD ["--mode=fast"]`. During testing, an engineer runs `docker run myimg "echo $HOME && id"`. Meanwhile, another team swaps `ENTRYPOINT /usr/local/bin/worker` into shell form while keeping `CMD ["--mode=fast"]` expecting `--mode=fast` to pass cleanly to `worker`.

**Question:** What exact `process.args` execute in both cases, does `docker run` apply the Dockerfile's `SHELL`, and where do `--mode=fast` args end up under shell-form `ENTRYPOINT`?

<details>
<summary>Expected Reasoning, Correct Answer, and Common Misconception</summary>

- **Expected Reasoning:** Separate build-time `SHELL` resolution (applied only to shell-form Dockerfile lines) from runtime override concatenation (`Entrypoint + Args`), and trace how `/bin/sh -c "<script>"` parses trailing arguments (`$0`, `$1`, `$@`).
- **Correct Answer:**
  1. In the first case, `docker run` replaces `Config.Cmd` with the literal CLI argument `"echo $HOME && id"` (with `$HOME` expanded by the **host shell** before Docker sees it because double quotes were used!), yielding `process.args = ["/usr/local/bin/worker", "echo ... && id"]`. Dockerfile `SHELL` is **never** reapplied to runtime overrides.
  2. In the second case, shell-form `ENTRYPOINT` saved `Config.Entrypoint = ["/bin/sh", "-eu", "-c", "/usr/local/bin/worker"]`. Docker concatenates `Config.Cmd`, yielding `["/bin/sh", "-eu", "-c", "/usr/local/bin/worker", "--mode=fast"]`. Because `/bin/sh -c` binds `"--mode=fast"` to shell positional parameter **`$0`** (and `/usr/local/bin/worker` does not read `$0`), the flag never reaches `worker` unless a script explicitly reads positional parameters.
- **Common Misconception:** Assuming Dockerfile `SHELL` wraps runtime `docker run` arguments or that shell-form `ENTRYPOINT` automatically forwards `CMD` tokens to the inner binary.

</details>

---

### Check 2: Inherited `CMD`, Same-Stage Ordering, and Metadata Identity
**Scenario:** Base image `base:v1` (`alpine:3.20` with `Config.Cmd=["/bin/sh"]`) installs packages in expensive `COPY` + `RUN` steps. Image `app:v1` uses `FROM base:v1`, defines `ENTRYPOINT ["/usr/local/bin/srv"]` without a `CMD`, and later Image `app:v2` adds `CMD ["--port=8080"]` after `ENTRYPOINT`, while Image `app:v3` places `CMD ["--port=8080"]` *before* `ENTRYPOINT ["/usr/local/bin/srv"]` inside the same Dockerfile stage.

**Question:** What are the resulting `Config.Cmd` arrays in `app:v1`, `app:v2`, and `app:v3`, how do OCI `history[].empty_layer` and `rootfs.diff_ids` behave across `app:v1` vs `app:v2`, and what happens to upstream `COPY`/`RUN` BuildKit vertices?

<details>
<summary>Expected Reasoning, Correct Answer, and Common Misconception</summary>

- **Expected Reasoning:** Distinguish cross-stage inheritance resets (when `ENTRYPOINT` replaces an inherited base `CMD`) from intra-stage declaration behavior verified empirically on `docker/dockerfile:1.20`, and separate OCI metadata config changes from `rootfs` layer diffs.
- **Correct Answer:**
  1. `app:v1` resets the inherited `/bin/sh` `CMD` to **`null`**. `app:v2` has `Config.Cmd = ["--port=8080"]`. Empirically on `docker/dockerfile:1.20`, `app:v3` preserves same-stage `CMD` declared before `ENTRYPOINT` (`Config.Cmd = ["--port=8080"]`).
  2. `app:v2` adds an `empty_layer: true` entry to OCI `history`, leaves `rootfs.diff_ids` completely unchanged, and updates the image configuration digest (`ID`) because `config.Cmd` changed.
  3. Upstream `COPY` and `RUN` BuildKit vertices stay cache-eligible (`CACHED` in identical context rebuilds), though image ID reproducibility still depends on metadata, platform, and exporter controls.
- **Common Misconception:** Assuming `CMD` creates a new filesystem tarball layer, or assuming same-stage `CMD` before `ENTRYPOINT` always wipes `CMD` identically to inherited base `CMD` reset.

</details>

---

### Check 3: PID 1 Signal Semantics, Stop Escalation, and Exit `137` Interpretation
**Scenario:** A statically compiled server binary runs as exec-form `CMD ["/srv/app"]` without installing any signal handlers. When `docker stop myctr` executes, the stop command hangs for the full `10s` grace timeout and the container finishes with `ExitCode=137` and `OOMKilled=false`.

**Question:** Why did using exec form still leave `/srv/app` unresponsive to `SIGTERM`, what Linux kernel rules governed the `10s` wait, what does `OOMKilled=false` actually tell us, and can `ExitCode=137` alone prove stop-timeout `SIGKILL` escalation?

<details>
<summary>Expected Reasoning, Correct Answer, and Common Misconception</summary>

- **Expected Reasoning:** Apply `pid_namespaces(7)` namespace-init handler delivery rules alongside `signal(7)` default dispositions, separate ancestor-origin `SIGKILL`/`SIGSTOP` exceptions from `SIGTERM`, recognize why `ExitCode=137` is not exclusive proof of `SIGKILL`, and accurately bound `State.OOMKilled=false`.
- **Correct Answer:**
  1. Exec form places `/srv/app` directly at namespace PID 1 (removing wrapper shell indirection), **yet under `pid_namespaces(7)`, a signal sent to namespace PID 1—including `SIGTERM` from an ancestor namespace—is only delivered if PID 1 has established an explicit signal handler**. Because `/srv/app` installed no handler, `SIGTERM` does not terminate it (`docker stop` waits the full `10s` grace period before escalating to ancestor `SIGKILL`, which bypasses handler checks along with `SIGSTOP`). Note also that **neither exec form, installing a `SIGTERM` handler alone, nor wrapping with `--init` guarantees graceful shutdown**: a slow handler can still exceed `--timeout`, and `--init` (`tini`) only assists with signal forwarding and zombie reaping while application cleanup remains the application's responsibility.
  2. `ExitCode=137` is **consistent with** the conventional `128 + 9` (`SIGKILL`) status, **not conclusive proof on its own**: an application could exit `137` explicitly, or an ancestor/kernel `SIGKILL` could terminate it. Likewise, `OOMKilled=false` indicates only that **Docker has not recorded an OOM kill in the inspected container state**—it does **not** categorically rule out every memory-related failure, distinguish stop-timeout `SIGKILL` escalation from manual `docker kill`, or distinguish an unhandled `SIGTERM` from a handler that stalled beyond `--timeout`. Corroborate `137` (or `143`, which is similarly only consistent with `128 + SIGTERM` and never proves cleanup completed) with `docker events`, stop/kill command history, memory metrics and kernel `dmesg` logs where available, and application logs.
- **Common Misconception:** Believing exec form or `--init` guarantees graceful shutdown, that exit `137` or `143` alone proves signal termination or completed cleanup, or that `OOMKilled=false` categorically rules out all memory-related failures or uniquely identifies stop-timeout escalation.

</details>

---

### Check 4: Runtime Overrides Across Docker CLI, Compose, and Kubernetes
**Scenario:** A container image defines `ENTRYPOINT ["/usr/bin/app"]` and `CMD ["--config=/etc/default.conf"]`. Three deployment configs are proposed:
1. Docker CLI: `docker run --entrypoint /bin/sh myimg -c 'echo "$ENV_NAME"'`
2. Docker Compose: `entrypoint: ["/bin/custom"]` (with `command` omitted) vs `command: "echo $$ENV_NAME"`
3. Kubernetes Pod: `command: ["/bin/custom"]` (with `args` omitted) vs `args: ["--config=$(CFG_PATH)"]`

**Question:** What executes in each scenario, how do Compose `command: "echo $$ENV_NAME"` and Kubernetes `args` handle variable expansion, and how do Kubernetes `command`-only vs Compose `entrypoint`-only compare?

<details>
<summary>Expected Reasoning, Correct Answer, and Common Misconception</summary>

- **Expected Reasoning:** Map each orchestrator's override fields accurately onto OCI `Entrypoint` and `Cmd`, separating YAML/Pod env substitution from runtime shell invocation.
- **Correct Answer:**
  1. Docker CLI `--entrypoint /bin/sh` replaces `Entrypoint`, **clears `Config.Cmd`** (`--config=/etc/default.conf` is discarded), and executes `/bin/sh -c 'echo "$ENV_NAME"'`, expanding `$ENV_NAME` inside the container shell.
  2. Compose `entrypoint: ["/bin/custom"]` (without `command`) behaves equivalently to `--entrypoint` and Kubernetes `command`-only: it replaces `Entrypoint` and **clears/ignores image `CMD`**. Compose string `command: "echo $$ENV_NAME"` does **not** invoke `/bin/sh -c` or inherit Dockerfile `SHELL`—`echo` prints literal `$ENV_NAME` (`$$` escapes Compose YAML interpolation) unless written as `command: ["/bin/sh", "-c", "echo $$ENV_NAME"]`. (`command: null` preserves image `CMD`, whereas `command: []` clears it.)
  3. Kubernetes `command` maps to `Entrypoint` (overriding both image `Entrypoint` and `Cmd` when `args` is omitted); setting `args` alone preserves image `Entrypoint` and overrides only `Cmd`. Kubernetes expands `$(CFG_PATH)` using Pod environment variables before execution without needing a shell.
- **Common Misconception:** Equating Compose `command` with Kubernetes `command` (Kubernetes `command` actually maps to `ENTRYPOINT`), or assuming Compose string `command` wraps in `/bin/sh -c`.

</details>

---

## 9. Engineering Takeaways and Transition to ENTRYPOINT

### Production `CMD` Engineering Checklist

1. **Always Use Double-Quoted Exec Form for Long-Running Services:** Write `CMD ["/path/to/binary", "--flag"]` to keep process hierarchy direct and avoid shell wrapper issues or single-quote `sh -c` fallbacks.
2. **Use Explicit Shell Invocation When Expansion or Pipelines Are Required:** When runtime `$ENV` expansion or shell logic is needed, use `CMD ["/bin/sh", "-c", "exec ... \"$VAR\""]` explicitly rather than relying on implicit shell form, and never expect Dockerfile `SHELL` to apply to `docker run`, Compose, or Kubernetes overrides.
3. **Treat PID 1 Signal Handling and Cleanup Explicitly:** Verify your PID 1 binary handles `SIGTERM` and finishes cleanup within `--timeout` (or uses `exec` in wrapper scripts / `--init` `tini` for signal forwarding and zombie reaping while still verifying shutdown logic); neither exec form, installing a handler alone, nor `--init` guarantees graceful shutdown.
4. **Declare `CMD` After `ENTRYPOINT` & Check Inherited Base Defaults:** Inspect base image `Config.Cmd` / `Config.Entrypoint` (`docker image inspect`) before chaining stages, and always follow `ENTRYPOINT` with explicit `CMD` when updating the entrypoint.
5. **Pair Exit Codes With Events, State, and Logs:** Treat exit `137` and `143` as *consistent with* `128 + SIGKILL` and `128 + SIGTERM`—never as standalone proof of signal death, completed cleanup, or (with `OOMKilled=false`) the absence of all memory-related failures; corroborate `125`, `126`, `127`, `137`, `143`, or `255` with `docker events`, stop/kill history, `.State`, `.Path`/`.Args`, kernel/memory telemetry where available, and `docker logs`.

### Cross-References & Next Chapter

- **Next Instruction:** Proceed to [Chapter 07: The ENTRYPOINT Instruction](07-entrypoint-instruction.md) to examine fixed executable entrypoints, wrapper-script `exec "$@"` patterns, and runtime `--entrypoint` workflows in detail.
- **Related Deep-Dive Chapters:**
  - [Chapter 05: RUN](05-run-instruction.md) — build-time execution vs runtime `CMD` and complete `SHELL` mechanics.
  - [Chapter 08: ENV](08-env-instruction.md) & [Chapter 09: ARG](09-arg-instruction.md) — variable expansion at build vs runtime.
  - [Chapter 15: Shell vs. Exec Form](15-shell-vs-exec-form.md) — cross-instruction syntax matrix.
  - [Chapter 19: Image Inspection](19-image-inspection.md), [Chapter 21: Layer Caching](21-layer-caching-internals.md) & [Chapter 27: OCI Image Spec](27-oci-image-specification.md).
  - [Chapter 25: Debugging Containers](25-debugging-containers.md), [Chapter 26: Container Lifecycle](26-container-lifecycle.md), [Chapter 28: containerd and runc](28-containerd-and-runc.md) & [Chapter 29: Linux Namespaces](29-linux-namespaces.md).
