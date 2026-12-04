# ENTRYPOINT Explained: Initialization Wrappers, Dispatch, Process Replacement, and Runtime Security

---

## 1. ENTRYPOINT — Overview and Mental Model

### 1.1 Executable Identity vs. Default Arguments

`ENTRYPOINT` configures the container's **primary executable or wrapper entrypoint** inside the image's configuration metadata (`Config.Entrypoint` in `docker image inspect`; `config.Entrypoint` in the [OCI Image Specification](https://github.com/opencontainers/image-spec/blob/main/config.md)). During `docker build`, `ENTRYPOINT` never launches a process and never writes a filesystem diff layer—it writes a string array to the image config JSON and records an `"empty_layer": true` entry in `history`.

Whereas `CMD` defaults the *entire* command when `ENTRYPOINT` is unset (`null`), pairing `ENTRYPOINT` with `CMD` turns the image into a **fixed startup interface** where `ENTRYPOINT` fixes the executable (or initialization wrapper) and `CMD` supplies default parameters:

```dockerfile
# syntax=docker/dockerfile:1.20
FROM alpine:3.20

COPY entrypoint.sh /usr/local/bin/entrypoint.sh
RUN chmod 0755 /usr/local/bin/entrypoint.sh

# Fixed wrapper interface (Config.Entrypoint); never executes during docker build
ENTRYPOINT ["/usr/local/bin/entrypoint.sh"]

# Default subcommand passed as $@ unless overridden via docker run IMAGE ...
CMD ["serve", "--port=8080"]
```

> [!NOTE]
> **Metadata Mutates Image Identity Without Filesystem Layers:** Changing `ENTRYPOINT` leaves `rootfs.diff_ids` completely unchanged, yet updates `config.Entrypoint` in the image configuration JSON and changes the image config digest (`ID`) when resulting metadata differs. Upstream `COPY` and `RUN` layers stay cache-eligible in BuildKit rebuilds (see [Chapter 06 (`CMD`)](06-cmd-instruction.md) and [Chapter 21 (`Layer Caching`)](21-layer-caching-internals.md)).

### 1.2 Comparing `RUN`, `CMD`, and `ENTRYPOINT`

| Dimension | `RUN` | `CMD` | `ENTRYPOINT` |
| :--- | :--- | :--- | :--- |
| **Lifecycle Phase** | Executed during `docker build` | Read at container creation/start | Read at container creation/start |
| **Layer Impact** | Commits filesystem changes when exit is `0` | Zero diff layers (`empty_layer: true`) | Zero diff layers (`empty_layer: true`) |
| **Primary Purpose** | Install packages, compile binaries, prepare image state | Default command or default arguments to `ENTRYPOINT` | Fixed executable, CLI tool binary, or init wrapper |
| **`docker run IMAGE arg...`** | Not applicable at runtime | Replaced by CLI `arg...` | Preserved (exec form); receives CLI `arg...` as `$@` |
| **Resetting at Runtime** | Immutable in built layers | Replaced positionally via `docker run IMAGE arg...` | Requires explicit `--entrypoint` flag (clears `CMD`) |
| **Chapter Scope** | [Chapter 05 (`RUN`)](05-run-instruction.md) | [Chapter 06 (`CMD`)](06-cmd-instruction.md) | **Owned here** |

### 1.3 When to Use `ENTRYPOINT` vs. Direct `CMD`

- **Use `ENTRYPOINT` when:** the image models a dedicated CLI binary, requires runtime environment validation or config generation before startup, supports multiple modes (`serve`, `migrate`, `check`), or needs deterministic `exec "$@"` handoff.
- **Keep `ENTRYPOINT` unset (use `CMD` alone) when:** the image is a general-purpose base runtime (`alpine`, `python`, `node`) where callers routinely specify completely arbitrary commands via `docker run IMAGE <cmd>`.

---

## 2. Visual Configuration and Runtime Execution Model

Understanding `ENTRYPOINT` in production means tracing configuration resolution separately from wrapper execution, failure gates, and `exec "$@"` process replacement:

![ENTRYPOINT Initialization, Dispatch, and Process Replacement Architecture](assets/entrypoint/entrypoint-initialization-and-execution-lifecycle.svg)

```mermaid
flowchart TD
    CFG["Build-Time Config<br/>ENTRYPOINT + CMD (+ inherit/clear)"] --> RT{"Runtime Override?"}
    RT -->|"No CLI override"| DEF["Concatenate Config.Entrypoint + Config.Cmd"]
    RT -->|"docker run IMAGE arg..."| POS["Keep Config.Entrypoint; replace CMD with arg..."]
    RT -->|"docker run --entrypoint X arg..."| OVR["Replace Entrypoint with X; clear image CMD<br/>(--entrypoint &quot;&quot; clears Entrypoint)"]
    DEF --> ARGV["Flattened OCI process.args (.Path + .Args)"]
    POS --> ARGV
    OVR --> ARGV

    ARGV --> LAUNCH{"Runtime Launch Check"}
    LAUNCH -->|"Missing +x"| E126["Exit 126 (permission denied)"]
    LAUNCH -->|"No #! / bad #! / CRLF"| E255["Exit 255 on local runc<br/>(exec format error / no such file)"]
    LAUNCH -->|"Valid binary / script"| INIT["Entrypoint Wrapper Initialization<br/>set -eu, validate env, idempotent setup"]

    INIT -->|"Validation / perm failure"| IFAIL["Non-zero exit BEFORE app starts"]
    INIT -->|"Init OK"| DISP{"Conditional Dispatch<br/>case &quot;${1:-}&quot;"}

    DISP -->|"Exec handoff: exec &quot;$@&quot;"| REP["execve() replaces /bin/sh at PID 1<br/>App receives intact argv &amp; ExitCode"]
    DISP -->|"No exec: &quot;$@&quot; + trailing step"| WRAP["/bin/sh stays PID 1; app is child PID<br/>Unforwarded SIGTERM stalls stop -> 137"]
```

---

## 3. Execution Forms, Resolution, and Orchestrator Integration

### 3.1 Exec Form vs. Shell Form vs. Explicit Shell

Per the [Dockerfile `ENTRYPOINT` reference](https://docs.docker.com/reference/dockerfile/#entrypoint), `ENTRYPOINT` accepts exec form (recommended) or shell form:

- **Exec Form (`ENTRYPOINT ["/usr/local/bin/entrypoint.sh"]`):** Saves the exact JSON string array into `Config.Entrypoint`. No shell wraps the binary unless the executable itself starts one, allowing `CMD` tokens and `docker run IMAGE arg...` flags to reach the entrypoint cleanly as `argv`. Only the **final** `ENTRYPOINT` instruction in a build stage applies.
- **Shell Form (`ENTRYPOINT /app/start.sh`):** Prefixed at build time with active `SHELL` (`["/bin/sh", "-c"]` by default on Linux) into `Config.Entrypoint = ["/bin/sh", "-c", "/app/start.sh"]`. As documented by Docker, shell form **prevents normal `CMD` or `docker run` arguments from reaching `/app/start.sh`** because POSIX `sh -c <script> <p0> <p1>...` assigns the first trailing argument to `$0` and places remaining tokens into `"$@"` for the `-c` command string rather than `/app/start.sh` (unless the `-c` string explicitly forwards `"$@"`). *(See [Chapter 06 §3.4](06-cmd-instruction.md) for the verified `$0`/`$1`/`$#`/`"$@"`/`"$*"` mechanics.)*
- **Explicit Shell Wrapper (`ENTRYPOINT ["/bin/sh", "-c", "exec /app/bin \"$@\"", "_"]`):** Uses JSON exec array syntax with a dummy `"_"` `$0` placeholder so runtime arguments start cleanly at `$1` and `"$@"`.

### 3.2 Combining with `CMD`, Clearing, Inheritance, and `--entrypoint`

| Operation / Scenario | Effect on `Config.Entrypoint` / Runtime `.Path` | Effect on `Config.Cmd` / Runtime `.Args` | Verified Local Behavior (`Engine 29.1.3` / `BuildKit v0.26.2`) |
| :--- | :--- | :--- | :--- |
| **`ENTRYPOINT ["/ep"]` + `CMD ["a"]`** | `EP=["/ep"]` | `CMD=["a"]` | Default run executes `["/ep", "a"]`; `docker run img b` executes `["/ep", "b"]` |
| **Base `CMD` reset on new `ENTRYPOINT`** | New `EP` overrides inherited `EP` | Inherited parent `CMD` resets to `null` | Declaring `ENTRYPOINT ["/bin/echo"]` over `alpine:3.20` (`Cmd=["/bin/sh"]`) clears `CMD` to `null` unless redeclared in-stage *(see [Ch 06 §4.2](06-cmd-instruction.md))* |
| **Build-time reset: `ENTRYPOINT []`** | Clears `Config.Entrypoint` to `null` | Resets inherited parent `CMD` to `null` (unless stage declares `CMD` afterward) | `FROM alpine:3.20` + `ENTRYPOINT []` yields `EP=null`, `CMD=null`; following with `CMD ["/bin/echo","OK"]` sets `CMD` cleanly |
| **Runtime `--entrypoint X`** | Runtime `.Path=X` | Clears image `CMD` (`Args=[]` if no CLI args passed) | `docker run --entrypoint /bin/pwd img` sets `Path="/bin/pwd"`, `Args=[]`; trailing CLI tokens populate `.Args` |
| **Runtime `--entrypoint ""`** | Clears `Entrypoint` at container create | Clears image `CMD` | Running without CLI args fails pre-start (`RC=125`: `no command specified`); passing `/bin/echo OK` runs `/bin/echo OK` (`RC=0`) |

> [!WARNING]
> **`ENTRYPOINT` Is Not a Security Boundary:** Any user permitted to invoke `docker run` can replace or clear an image's `ENTRYPOINT` using `--entrypoint /bin/sh` or `--entrypoint ""`. Enforce privilege limits with non-root `USER`, capabilities, and admission/orchestrator policies rather than relying on `ENTRYPOINT` as access control (see [Chapter 23 (`Container Security`)](23-container-security.md)).

### 3.3 Integration Across Docker CLI, Compose, and Kubernetes

The table below distinguishes documented Compose and Kubernetes field mapping ([Compose Services](https://docs.docker.com/reference/compose-file/services/), [Kubernetes Command & Args](https://kubernetes.io/docs/tasks/inject-data-application/define-command-argument-container/)) from Docker Engine behavior verified locally:

| Platform Field | Equivalent Dockerfile Concept | Interaction With Image `ENTRYPOINT` & `CMD` | Empty / Null Semantics (Documented) |
| :--- | :--- | :--- | :--- |
| **Docker CLI `--entrypoint`** | Overrides `ENTRYPOINT` (single binary path) | Replaces `Entrypoint` and **clears image `CMD`**; trailing positional args supply new `.Args` | `--entrypoint ""` clears `Entrypoint` (requiring a runtime command) |
| **Docker Compose `entrypoint`** | Overrides `ENTRYPOINT` | Replaces image `ENTRYPOINT` and **ignores image `CMD`** unless `command` is also set; string form does not inherit Dockerfile `SHELL` | `null` preserves image `ENTRYPOINT`; `[]` or `""` clears it |
| **Docker Compose `command`** | Overrides `CMD` | Passes new arguments to image `ENTRYPOINT` when `entrypoint` is unset | `null` keeps image `CMD`; `[]` or `""` clears it |
| **Kubernetes `command`** | Maps to `ENTRYPOINT` | Replaces **both** image `ENTRYPOINT` and image `CMD` if `args` is omitted; supports `$(VAR)` Pod env substitution | `command: []` falls back to image `ENTRYPOINT` (differs from Compose `[]`!) |
| **Kubernetes `args`** | Maps to `CMD` | Preserves image `ENTRYPOINT` (or Pod `command`) and replaces arguments | `args: []` falls back to image `CMD` |

---

## 4. Entrypoint Scripts and Initialization Patterns

Using a dedicated POSIX `#!/bin/sh` wrapper (`entrypoint.sh`) lets one container image validate runtime configuration, prepare dynamic files cleanly, dispatch operational subcommands, and still hand PID 1 directly to the application.

### 4.1 Production-Oriented Entrypoint Script Anatomy

A reliable entrypoint wrapper follows strict fail-fast, idempotent, and boundary-preserving structure:

```sh
#!/bin/sh
set -eu

# 1. Fail-fast environment validation BEFORE modifying state or launching app
: "${APP_PORT:?APP_PORT must be set}"
if [ -z "${APP_TOKEN:-}" ]; then
  echo "ERROR: APP_TOKEN must be non-empty" >&2
  exit 1
fi

# 2. Safe, idempotent runtime initialization (safe across container restarts)
STATE_DIR="${APP_STATE_DIR:-/var/lib/app}"
CFG_FILE="${STATE_DIR}/runtime.cfg"
TMP_CFG="${STATE_DIR}/runtime.cfg.tmp.$$"

mkdir -p "$STATE_DIR"
cat > "$TMP_CFG" <<EOF
port=${APP_PORT}
mode=${APP_MODE:-production}
EOF
mv "$TMP_CFG" "$CFG_FILE"

# 3. Handle zero args safely under `set -u` and dispatch by subcommand
cmd="${1:-serve}"
case "$cmd" in
  serve)
    shift $(( $# > 0 ? 1 : 0 ))
    # 4. Replace shell PID 1 with target binary while preserving "$@" boundaries
    exec /usr/local/bin/app-server --config "$CFG_FILE" "$@"
    ;;
  check)
    exec /usr/local/bin/app-server --check --config "$CFG_FILE"
    ;;
  *)
    # Pass through ad-hoc binaries or flags intact (never eval or $*)
    exec "$@"
    ;;
esac
```

### 4.2 Core Design Rules Explained

1. **Zero-Argument Guard Under `set -u`:** Under `set -eu`, referencing bare `$1` when `CMD` was cleared (`--entrypoint` or empty args) aborts with `1: parameter not set`. Use `${1:-}` or `${1:-default}` and guard `shift` when `$#` can be `0`.
2. **Idempotent Initialization Against Persisted State:** Containers frequently restart against the **same** writable directory or mounted volume (`docker restart`, crash loops, rolling recreate). Never unconditionally append lines (`echo ... >> file`) on every boot or fail when a directory/symlink already exists; write atomically (`tmp` -> `mv`) or check state markers first.
3. **Why `exec "$@"` Matters (PID 1 & Argument Boundaries):**
   - `exec` invokes `execve()` in place, replacing the `/bin/sh` wrapper process cleanly at PID 1 with the target application and propagating its exact exit status back to containerd/Docker.
   - Quoting **`"$@"`** preserves individual positional parameter boundaries (spaces, quotes, flags with spaces such as `"alpha one" "beta two"` stay two separate `argv` entries). In contrast, **`"$*"`** joins all parameters into a single string separated by the first character of `IFS` (a space under default `IFS`, merging `alpha one` and `beta two` into one broken argument). Leaving `$@` or `$*` unquoted additionally triggers field splitting and pathname globbing (`*`).
4. **Fail Fast & Exit-Status Propagation:** Always enable `set -eu` (or check explicit exit codes before `exec`). If validation or config generation fails, exit non-zero immediately with a diagnostic message on `stderr` **before** reaching `exec`, preventing a misconfigured application from booting.
5. **Avoid Stray Background Processes & Early Script Exit:** If an entrypoint script ends cleanly without launching a foreground service via `exec`, PID 1 terminates (`ExitCode=0`) and Docker stops the container immediately. Do not leave unmanaged `app &` background processes behind a short-lived script.
6. **Prerequisites in Image Builds:** Ensure the script has execute permissions (`chmod 0755`), an intact `#!` shebang matching an interpreter actually installed in the image (`#!/bin/sh` when Bash is absent on minimal Alpine), and Unix `LF` line endings (Windows `CRLF` leaves `#!/bin/sh\r`, which fails to exec on Linux).
7. **Non-Root Execution (`USER`):** When [`USER`](10-user-instruction.md) drops privileges (e.g., `USER 10001:10001`), the entrypoint script also runs unprivileged. Ensure dynamic config paths and runtime sockets/PID files live in directories pre-created and `chown`ed during `docker build` (or `/tmp`) rather than root-owned `/etc` paths. *(If privileged setup such as binding low ports or dropping privileges at runtime is unavoidable, evaluate carefully in [Chapter 10 (`USER`)](10-user-instruction.md) and [Chapter 23 (`Container Security`)](23-container-security.md).)*

---

## 5. Process Lifecycle, Reliability, and Security

### 5.1 Process Replacement vs. Persistent Wrapper Execution

- **With `exec "$@"`:** `/proc/1/cmdline` inside the container becomes the target application directly. Signals sent via `docker stop` (`SIGTERM`) reach the application itself without an intermediate shell blocking or swallowing them.
- **Without `exec` (Persistent Wrapper):** Even when a wrapper omits `exec`, shells such as BusyBox `ash` *may* tail-optimize the last simple command (`"$@"` at EOF). However, whenever **any** statement follows `"$@"` (logging, cleanup, `rc=$?`, trapping), `/bin/sh` stays alive at PID 1 above a child application (`PPID=1`). Under Linux [`pid_namespaces(7)`](https://man7.org/linux/man-pages/man7/pid_namespaces.7.html), an unhandled `SIGTERM` sent to `/bin/sh` at PID 1 is not delivered to `/bin/sh` or forwarded automatically to the child—stalling `docker stop` until timeout escalation to ancestor `SIGKILL` (`137`).
- **Accurate Shutdown Boundaries:** Using exec form (`ENTRYPOINT ["/app/bin"]`), `exec "$@"`, or [`--init`](https://docs.docker.com/reference/cli/docker/container/run/#init) (`tini`) removes shell indirection or helps forward `SIGTERM` and reap zombie children—**none of these guarantees timely graceful shutdown on its own**. The application still needs proper `SIGTERM` handling that completes within `--timeout`, and exit `0` or `143` never substitutes for checking application shutdown logs *(see [Chapter 06 §5](06-cmd-instruction.md) for complete PID 1 signal delivery rules)*.

### 5.2 Security Hygiene: Injection, Arguments, and Secrets

- **`exec "$@"` Is Not Input Validation:** Quoting `"$@"` stops shell word splitting and `sh` metacharacter execution when invoking the target executable directly, **but** arbitrary positional arguments still reach that binary (and `case` dispatch fallbacks `exec "$@"` intentionally permit any command inside the image unless restricted).
- **Never Construct Strings With `eval` or `sh -c "... $UNTRUSTED ..."`:** Interpolating environment variables or user arguments into `eval` or a nested `sh -c` string enables command injection (`$(...)`, `; cmd`). Pass validated data via explicit quoted flags (`exec "$BIN" --opt="$VAL"`) or file/env interfaces instead.
- **Keep Secrets Out of `CMD` and Command-Line Arguments:** Container command lines (`ENTRYPOINT + CMD`) are readable in `docker image inspect`, `docker container inspect .Path .Args`, host `ps` output, and `/proc/<pid>/cmdline`. Pass secrets via mounted secret files (`--mount=type=secret` / runtime volume mounts) or controlled environment variables (without echoing `$SECRET` values in entrypoint validation errors).

---

## 6. Hands-on Engineering Laboratories

All four laboratories run sequentially under `bash -euo pipefail`, use the verified `alpine:3.20` base digest (`sha256:d9e853e87e55526f6b2917df91a2115c36dd7c696a35be12163d44e6e2a4b6bc`) and Dockerfile frontend (`docker/dockerfile:1.20@sha256:26147acbda4f14c5add9946e2fd2ed543fc402884fd75146bd342a7f6271dc1d`), enforce `>= 2.5 GiB` root free space, isolate fixtures and build logs in `/tmp`, preserve original failure exit codes in `cleanup()`, remove exact named resources only, and avoid duplicating Chapter 06 signal/OCI internals.

### Lab 1: ENTRYPOINT Configuration, Inheritance Reset, `ENTRYPOINT []`, and `--entrypoint`

**Goal:** Inspect exec and shell `ENTRYPOINT` configs (`empty_layer: true`, unchanged `RootFS.Layers`), `CMD` combination and positional CLI overrides, inherited base `CMD` reset, build-time `ENTRYPOINT []` clearing, and runtime `--entrypoint` overrides including `--entrypoint ""`.

```bash
set -euo pipefail
RUN_ID="lab1-$(date +%s)-$$"
LAB_DIR=$(mktemp -d "/tmp/ch07-run-${RUN_ID}-XXXXXX")
LOG_DIR="$LAB_DIR/logs"
CTX_DIR="$LAB_DIR/ctx"
EXP_DIR="$LAB_DIR/exp"
mkdir -p "$LOG_DIR" "$CTX_DIR" "$EXP_DIR"

BASE_IMG="alpine:3.20@sha256:d9e853e87e55526f6b2917df91a2115c36dd7c696a35be12163d44e6e2a4b6bc"
SYNTAX_LINE="# syntax=docker/dockerfile:1.20@sha256:26147acbda4f14c5add9946e2fd2ed543fc402884fd75146bd342a7f6271dc1d"

IMG_EX="ch07-lab1-ex-${RUN_ID}:v1"
IMG_SH="ch07-lab1-sh-${RUN_ID}:v1"
IMG_RST="ch07-lab1-rst-${RUN_ID}:v1"
IMG_EMP="ch07-lab1-emp-${RUN_ID}:v1"
CTR_E1="ch07-lab1-e1-${RUN_ID}"
CTR_E2="ch07-lab1-e2-${RUN_ID}"

cleanup() {
  local rc=$? cleanup_err=0
  cd /tmp || true
  for c in "$CTR_E1" "$CTR_E2"; do
    if docker container inspect "$c" >/dev/null 2>&1; then
      docker rm -f "$c" >/dev/null || { echo "CLEANUP_WARN: failed rm container $c" >&2; cleanup_err=1; }
    fi
  done
  for img in "$IMG_EX" "$IMG_SH" "$IMG_RST" "$IMG_EMP"; do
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

printf '%s\nFROM %s\nENTRYPOINT ["/bin/echo", "EP_EX"]\nCMD ["DEF_CMD_%s"]\n' \
  "$SYNTAX_LINE" "$BASE_IMG" "$RUN_ID" > "$CTX_DIR/D.ex"
printf '%s\nFROM %s\nENTRYPOINT /bin/echo EP_SH_%s\nCMD ["IGNORED_CMD"]\n' \
  "$SYNTAX_LINE" "$BASE_IMG" "$RUN_ID" > "$CTX_DIR/D.sh"
printf '%s\nFROM %s\nENTRYPOINT ["/bin/echo", "BASE_RST"]\n' \
  "$SYNTAX_LINE" "$BASE_IMG" > "$CTX_DIR/D.rst"
printf '%s\nFROM %s\nENTRYPOINT ["/bin/echo", "FIRST"]\nENTRYPOINT []\nCMD ["/bin/echo", "AFTER_EMPTY_%s"]\n' \
  "$SYNTAX_LINE" "$BASE_IMG" "$RUN_ID" > "$CTX_DIR/D.emp"

docker build -q -f "$CTX_DIR/D.ex" -t "$IMG_EX" "$CTX_DIR" >/dev/null
docker build -q -f "$CTX_DIR/D.sh" -t "$IMG_SH" "$CTX_DIR" >/dev/null
docker build -q -f "$CTX_DIR/D.rst" -t "$IMG_RST" "$CTX_DIR" >/dev/null
docker build -q -f "$CTX_DIR/D.emp" -t "$IMG_EMP" "$CTX_DIR" >/dev/null

# 1. Verify metadata-only persistence (zero new RootFS layers vs alpine base; empty_layer=true in OCI history)
[ "$(docker image inspect -f '{{json .RootFS.Layers}}' "$IMG_EX")" = "$(docker image inspect -f '{{json .RootFS.Layers}}' "$BASE_IMG")" ]
docker save -o "$EXP_DIR/ex.tar" "$IMG_EX"
mkdir -p "$EXP_DIR/ex" && tar -xf "$EXP_DIR/ex.tar" -C "$EXP_DIR/ex"
python3 - "$EXP_DIR/ex" <<'PY'
import json, os, sys
root = sys.argv[1]
manifest = json.load(open(os.path.join(root, "manifest.json")))[0]
cfg = json.load(open(os.path.join(root, manifest["Config"])))
ep_hist = [h for h in cfg.get("history", []) if "ENTRYPOINT" in h.get("created_by", "")]
assert len(ep_hist) == 1 and ep_hist[0].get("empty_layer") is True, f"unexpected history: {ep_hist}"
assert len(cfg["rootfs"]["diff_ids"]) == len(manifest["Layers"]) == 1
PY

# 2. Exec EP + CMD default vs positional override; shell-form EP ignores CMD
[ "$(docker image inspect -f '{{json .Config.Entrypoint}}|{{json .Config.Cmd}}' "$IMG_EX")" = "[\"/bin/echo\",\"EP_EX\"]|[\"DEF_CMD_${RUN_ID}\"]" ]
[ "$(docker run --rm "$IMG_EX")" = "EP_EX DEF_CMD_${RUN_ID}" ]
[ "$(docker run --rm "$IMG_EX" "OVR_1" "OVR_2")" = "EP_EX OVR_1 OVR_2" ]

[ "$(docker image inspect -f '{{json .Config.Entrypoint}}' "$IMG_SH")" = "[\"/bin/sh\",\"-c\",\"/bin/echo EP_SH_${RUN_ID}\"]" ]
[ "$(docker run --rm "$IMG_SH")" = "EP_SH_${RUN_ID}" ]

# 3. Inherited base CMD reset + build-time ENTRYPOINT [] reset
[ "$(docker image inspect -f '{{json .Config.Entrypoint}}|{{json .Config.Cmd}}' "$IMG_RST")" = '["/bin/echo","BASE_RST"]|null' ]
[ "$(docker image inspect -f '{{json .Config.Entrypoint}}|{{json .Config.Cmd}}' "$IMG_EMP")" = "null|[\"/bin/echo\",\"AFTER_EMPTY_${RUN_ID}\"]" ]
[ "$(docker run --rm "$IMG_EMP")" = "AFTER_EMPTY_${RUN_ID}" ]

# 4. Runtime --entrypoint overrides (without args, with args, and --entrypoint "" clearing)
docker run --name "$CTR_E1" --entrypoint /bin/pwd "$IMG_EX" > "$LOG_DIR/e1.out"
[ "$(cat "$LOG_DIR/e1.out")" = "/" ]
[ "$(docker container inspect -f '{{.Path}}|{{json .Args}}' "$CTR_E1")" = '/bin/pwd|[]' ]

docker run --name "$CTR_E2" --entrypoint /bin/echo "$IMG_EX" "EP_OVR_ARG_${RUN_ID}" > "$LOG_DIR/e2.out"
[ "$(cat "$LOG_DIR/e2.out")" = "EP_OVR_ARG_${RUN_ID}" ]
[ "$(docker container inspect -f '{{.Path}}|{{json .Args}}' "$CTR_E2")" = "/bin/echo|[\"EP_OVR_ARG_${RUN_ID}\"]" ]

set +e
CLR_NOARG=$(docker run --rm --entrypoint "" "$IMG_EX" 2>&1)
CLR_NOARG_RC=$?
set -e
[ "$CLR_NOARG_RC" -eq 125 ]
echo "$CLR_NOARG" | grep -qi "no command specified"
[ "$(docker run --rm --entrypoint "" "$IMG_EX" /bin/echo "CLEARED_${RUN_ID}")" = "CLEARED_${RUN_ID}" ]

echo "CH07_LAB1_PASS"
```

### Lab 2: Reliable Entrypoint Scripts — Validation, Idempotent State, Dispatch, and `exec "$@"`

**Goal:** Build a POSIX `#!/bin/sh` wrapper (`set -eu`, zero-arg safe `${1:-}`, fail-fast env checks without leaking secret values, atomic idempotent config generation against the **same persisted state directory** across restarts, `serve` vs. `check` vs. fallback `exec "$@"` dispatch, intact `"$@"` space-containing arguments, and exit propagation).

```bash
set -euo pipefail
RUN_ID="lab2-$(date +%s)-$$"
LAB_DIR=$(mktemp -d "/tmp/ch07-run-${RUN_ID}-XXXXXX")
LOG_DIR="$LAB_DIR/logs"
CTX_DIR="$LAB_DIR/ctx"
STATE_DIR="$LAB_DIR/state"
mkdir -p "$LOG_DIR" "$CTX_DIR" "$STATE_DIR"
chmod 0777 "$STATE_DIR"

BASE_IMG="alpine:3.20@sha256:d9e853e87e55526f6b2917df91a2115c36dd7c696a35be12163d44e6e2a4b6bc"
SYNTAX_LINE="# syntax=docker/dockerfile:1.20@sha256:26147acbda4f14c5add9946e2fd2ed543fc402884fd75146bd342a7f6271dc1d"

IMG_APP="ch07-lab2-app-${RUN_ID}:v1"
CTR_PID="ch07-lab2-pid-${RUN_ID}"

cleanup() {
  local rc=$? cleanup_err=0
  cd /tmp || true
  if docker container inspect "$CTR_PID" >/dev/null 2>&1; then
    docker rm -f "$CTR_PID" >/dev/null || { echo "CLEANUP_WARN: failed rm container $CTR_PID" >&2; cleanup_err=1; }
  fi
  if docker image inspect "$IMG_APP" >/dev/null 2>&1; then
    docker rmi "$IMG_APP" >/dev/null || { echo "CLEANUP_WARN: failed rmi image $IMG_APP" >&2; cleanup_err=1; }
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

cat > "$CTX_DIR/app-bin.sh" <<'SCRIPT'
#!/bin/sh
set -eu
cfg="$1"
shift
args_fmt=""
for a in "$@"; do
  args_fmt="${args_fmt}[${a}]"
done
pid1_cmd=$(tr '\0' ' ' < /proc/1/cmdline)
printf 'APP_OK|PID=%s|ARGC=%s|ARGS=%s|CFG=%s|PID1=(%s)\n' \
  "$$" "$#" "$args_fmt" "$(tr '\n' ';' < "$cfg")" "$pid1_cmd"
SCRIPT

cat > "$CTX_DIR/entrypoint.sh" <<'SCRIPT'
#!/bin/sh
set -eu

: "${APP_PORT:?APP_PORT must be set}"
if [ -z "${APP_SECRET:-}" ]; then
  echo "ERR: APP_SECRET missing" >&2
  exit 11
fi

sdir="${APP_STATE_DIR:-/var/lib/app}"
cfg="${sdir}/runtime.cfg"
tmp="${sdir}/runtime.cfg.tmp.$$"
init_marker="${sdir}/boot.once"

mkdir -p "$sdir"
if [ ! -f "$init_marker" ]; then
  printf 'initialized\n' > "$init_marker"
else
  # Prove idempotent re-entry never duplicates boot marker lines
  :
fi

cat > "$tmp" <<EOF
port=${APP_PORT}
mode=${APP_MODE:-prod}
EOF
mv "$tmp" "$cfg"

cmd="${1:-}"
case "$cmd" in
  ""|serve)
    shift $(( $# > 0 ? 1 : 0 ))
    exec /usr/local/bin/app-bin "$cfg" "$@"
    ;;
  check)
    printf 'CHECK_OK port=%s\n' "$APP_PORT"
    exit 0
    ;;
  *)
    exec "$@"
    ;;
esac
SCRIPT

chmod 0755 "$CTX_DIR/app-bin.sh" "$CTX_DIR/entrypoint.sh"
cat > "$CTX_DIR/Dockerfile" <<DOCKERFILE
${SYNTAX_LINE}
FROM ${BASE_IMG}
COPY app-bin.sh /usr/local/bin/app-bin
COPY entrypoint.sh /usr/local/bin/entrypoint.sh
ENTRYPOINT ["/usr/local/bin/entrypoint.sh"]
CMD ["serve", "default token"]
DOCKERFILE

docker build -q -f "$CTX_DIR/Dockerfile" -t "$IMG_APP" "$CTX_DIR" >/dev/null

# 1. Fail-fast env validation (missing APP_PORT / APP_SECRET never reaches app and never logs secret)
set +e
MISS_OUT=$(docker run --rm -e APP_SECRET=supersecret -v "$STATE_DIR:/var/lib/app" "$IMG_APP" 2>&1)
MISS_RC=$?
MISS_SEC=$(docker run --rm -e APP_PORT=8080 -v "$STATE_DIR:/var/lib/app" "$IMG_APP" 2>&1)
MISS_SEC_RC=$?
set -e
[ "$MISS_RC" -ne 0 ]
echo "$MISS_OUT" | grep -q "APP_PORT must be set"
[ "$MISS_SEC_RC" -eq 11 ]
[ ! -f "$STATE_DIR/runtime.cfg" ]

# 2. Idempotency across persisted state restarts + default CMD + zero-arg safety + preserved "$@" tokens
SECRET_VAL="secret_${RUN_ID}"
RUN1=$(docker run --name "$CTR_PID" -e APP_PORT=9000 -e "APP_SECRET=${SECRET_VAL}" -v "$STATE_DIR:/var/lib/app" \
  "$IMG_APP" serve "alpha one" "beta two")
echo "$RUN1" | grep -qF "APP_OK|PID=1|ARGC=2|ARGS=[alpha one][beta two]|CFG=port=9000;mode=prod;|PID1=(/bin/sh /usr/local/bin/app-bin "
docker rm -f "$CTR_PID" >/dev/null

# Second run reuses exact SAME $STATE_DIR via default CMD ["serve", "default token"] cleanly
RUN2=$(docker run --rm -e APP_PORT=9001 -e APP_MODE=staging -e "APP_SECRET=${SECRET_VAL}" -v "$STATE_DIR:/var/lib/app" \
  "$IMG_APP")
echo "$RUN2" | grep -qF "APP_OK|PID=1|ARGC=1|ARGS=[default token]|CFG=port=9001;mode=staging;|"

# Third run reuses SAME $STATE_DIR with zero arguments (--entrypoint clears CMD) validating set -u safety
RUN3=$(docker run --rm --entrypoint /usr/local/bin/entrypoint.sh -e APP_PORT=9002 -e APP_MODE=prod -e "APP_SECRET=${SECRET_VAL}" \
  -v "$STATE_DIR:/var/lib/app" "$IMG_APP")
echo "$RUN3" | grep -qF "APP_OK|PID=1|ARGC=0|ARGS=|CFG=port=9002;mode=prod;|"
[ "$(wc -l < "$STATE_DIR/boot.once")" -eq 1 ]
[ "$(wc -l < "$STATE_DIR/runtime.cfg")" -eq 2 ]
! echo "$RUN2" | grep -qF "$SECRET_VAL"
! echo "$RUN3" | grep -qF "$SECRET_VAL"

# 3. Conditional check dispatch, arbitrary passthrough via exec "$@", and exact non-zero exit propagation
[ "$(docker run --rm -e APP_PORT=8080 -e "APP_SECRET=${SECRET_VAL}" -v "$STATE_DIR:/var/lib/app" "$IMG_APP" check)" = "CHECK_OK port=8080" ]
[ "$(docker run --rm -e APP_PORT=8080 -e "APP_SECRET=${SECRET_VAL}" -v "$STATE_DIR:/var/lib/app" "$IMG_APP" /bin/echo "PASSTHROUGH_${RUN_ID}")" = "PASSTHROUGH_${RUN_ID}" ]

set +e
docker run --rm -e APP_PORT=8080 -e "APP_SECRET=${SECRET_VAL}" -v "$STATE_DIR:/var/lib/app" "$IMG_APP" /bin/sh -c 'exit 17'
PROP_RC=$?
set -e
[ "$PROP_RC" -eq 17 ]

echo "CH07_LAB2_PASS"
```

### Lab 3: Process Lifecycle — `exec "$@"` vs. Persistent Non-`exec` Wrapper

**Goal:** Prove process identity (`/proc/1/cmdline` & `ps -eo pid,ppid,comm`), signal delivery, and exit propagation by comparing an `exec "$@"` wrapper against a persistent non-`exec` wrapper designed so BusyBox `ash` cannot tail-`exec` optimize it.

```bash
set -euo pipefail
RUN_ID="lab3-$(date +%s)-$$"
LAB_DIR=$(mktemp -d "/tmp/ch07-run-${RUN_ID}-XXXXXX")
LOG_DIR="$LAB_DIR/logs"
CTX_DIR="$LAB_DIR/ctx"
mkdir -p "$LOG_DIR" "$CTX_DIR"

BASE_IMG="alpine:3.20@sha256:d9e853e87e55526f6b2917df91a2115c36dd7c696a35be12163d44e6e2a4b6bc"
SYNTAX_LINE="# syntax=docker/dockerfile:1.20@sha256:26147acbda4f14c5add9946e2fd2ed543fc402884fd75146bd342a7f6271dc1d"

IMG_L3="ch07-lab3-${RUN_ID}:v1"
CTR_EXEC="ch07-lab3-exec-${RUN_ID}"
CTR_WRAP="ch07-lab3-wrap-${RUN_ID}"

cleanup() {
  local rc=$? cleanup_err=0
  cd /tmp || true
  for c in "$CTR_EXEC" "$CTR_WRAP"; do
    if docker container inspect "$c" >/dev/null 2>&1; then
      docker rm -f "$c" >/dev/null || { echo "CLEANUP_WARN: failed rm container $c" >&2; cleanup_err=1; }
    fi
  done
  if docker image inspect "$IMG_L3" >/dev/null 2>&1; then
    docker rmi "$IMG_L3" >/dev/null || { echo "CLEANUP_WARN: failed rmi image $IMG_L3" >&2; cleanup_err=1; }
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

cat > "$CTX_DIR/server.sh" <<'SCRIPT'
#!/bin/sh
# Install SIGTERM trap BEFORE emitting readiness marker
trap 'echo SERVER_CAUGHT_SIGTERM; exit 0' TERM
echo READY_SERVER
while :; do
  sleep 1 &
  wait $!
done
SCRIPT

cat > "$CTX_DIR/ep-exec.sh" <<'SCRIPT'
#!/bin/sh
set -eu
exec "$@"
SCRIPT

cat > "$CTX_DIR/ep-wrap.sh" <<'SCRIPT'
#!/bin/sh
set -eu
# Commands after "$@" prevent BusyBox ash from tail-exec optimizing /bin/sh out of PID 1
set +e
"$@"
rc=$?
echo "WRAPPER_CHILD_EXITED:$rc"
exit "$rc"
SCRIPT

chmod 0755 "$CTX_DIR/server.sh" "$CTX_DIR/ep-exec.sh" "$CTX_DIR/ep-wrap.sh"
cat > "$CTX_DIR/Dockerfile" <<DOCKERFILE
${SYNTAX_LINE}
FROM ${BASE_IMG}
COPY server.sh /app/server.sh
COPY ep-exec.sh /ep-exec.sh
COPY ep-wrap.sh /ep-wrap.sh
ENTRYPOINT ["/ep-exec.sh"]
CMD ["/app/server.sh"]
DOCKERFILE

docker build -q -f "$CTX_DIR/Dockerfile" -t "$IMG_L3" "$CTX_DIR" >/dev/null

wait_ready() {
  local ctr="$1"
  for _ in $(seq 1 30); do
    if docker logs "$ctr" 2>/dev/null | grep -qx "READY_SERVER"; then
      return 0
    fi
    sleep 0.1
  done
  echo "FAIL: $ctr did not emit READY_SERVER" >&2
  return 1
}

# 1. exec "$@" wrapper: server.sh becomes PID 1 directly and handles SIGTERM (logs + exit 0)
docker run -d --name "$CTR_EXEC" "$IMG_L3" >/dev/null
wait_ready "$CTR_EXEC"
EXEC_PID1=$(docker exec "$CTR_EXEC" sh -c 'tr "\0" " " < /proc/1/cmdline')
echo "$EXEC_PID1" | grep -q '/app/server.sh'
! echo "$EXEC_PID1" | grep -q '/ep-exec.sh'
docker stop -t 3 "$CTR_EXEC" >/dev/null
docker logs "$CTR_EXEC" | grep -qx "SERVER_CAUGHT_SIGTERM"
[ "$(docker container inspect -f '{{.State.ExitCode}}|{{.State.OOMKilled}}' "$CTR_EXEC")" = "0|false" ]

# 2. Persistent wrapper: /ep-wrap.sh stays PID 1 (ppid=0) with server.sh as child (ppid=1); stop escalates (137)
docker run -d --entrypoint /ep-wrap.sh --name "$CTR_WRAP" "$IMG_L3" /app/server.sh >/dev/null
wait_ready "$CTR_WRAP"
WRAP_PID1=$(docker exec "$CTR_WRAP" sh -c 'tr "\0" " " < /proc/1/cmdline')
echo "$WRAP_PID1" | grep -q '/ep-wrap.sh'
WRAP_PS=$(docker exec "$CTR_WRAP" ps -eo pid,ppid,args)
echo "$WRAP_PS" | grep -qE '^\s*1\s+0\s+(\{ep-wrap\.sh\} )?/bin/sh /ep-wrap\.sh'
echo "$WRAP_PS" | grep -qE '^\s*[2-9][0-9]*\s+1\s+(\{server\.sh\} )?/bin/sh /app/server\.sh'
docker stop -t 2 "$CTR_WRAP" >/dev/null
! docker logs "$CTR_WRAP" | grep -qx "SERVER_CAUGHT_SIGTERM"
[ "$(docker container inspect -f '{{.State.ExitCode}}|{{.State.OOMKilled}}' "$CTR_WRAP")" = "137|false" ]

# 3. Direct exit code propagation through exec wrapper
set +e
docker run --rm "$IMG_L3" /bin/sh -c 'exit 42'
PROP_RC=$?
set -e
[ "$PROP_RC" -eq 42 ]

echo "LAB3_DETAILS exec_pid1=($EXEC_PID1) wrap_pid1=($WRAP_PID1)"
echo "CH07_LAB3_PASS"
```

### Lab 4: Troubleshooting Entrypoint Failures, Non-Root Initialization, and Safe Argument Handling

**Goal:** Reproduce distinct startup failure diagnostics (`0644` -> `126`; missing shebang vs. bad interpreter vs. CRLF -> `255` on local `runc`; fail-fast init exit `23` before app launch), non-root `USER 10001:10001` permission boundaries, and isolated safe `"$@"` vs. unsafe `eval` / `sh -c "$VAR"` command injection checks.

```bash
set -euo pipefail
RUN_ID="lab4-$(date +%s)-$$"
LAB_DIR=$(mktemp -d "/tmp/ch07-run-${RUN_ID}-XXXXXX")
LOG_DIR="$LAB_DIR/logs"
CTX_DIR="$LAB_DIR/ctx"
mkdir -p "$LOG_DIR" "$CTX_DIR"

BASE_IMG="alpine:3.20@sha256:d9e853e87e55526f6b2917df91a2115c36dd7c696a35be12163d44e6e2a4b6bc"
SYNTAX_LINE="# syntax=docker/dockerfile:1.20@sha256:26147acbda4f14c5add9946e2fd2ed543fc402884fd75146bd342a7f6271dc1d"

IMG_FAIL="ch07-lab4-fail-${RUN_ID}:v1"
IMG_SEC="ch07-lab4-sec-${RUN_ID}:v1"

cleanup() {
  local rc=$? cleanup_err=0
  cd /tmp || true
  for img in "$IMG_FAIL" "$IMG_SEC"; do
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

printf '#!/bin/sh\necho NOEXEC\n' > "$CTX_DIR/noexec.sh"
printf 'echo MISSING_SHEBANG\n' > "$CTX_DIR/noshebang.sh"
printf '#!/no/such/interp_%s\necho BAD_INTERP\n' "$RUN_ID" > "$CTX_DIR/nointerp.sh"
printf '#!/bin/sh\r\necho CRLF\r\n' > "$CTX_DIR/crlf.sh"
cat > "$CTX_DIR/initfail.sh" <<'SCRIPT'
#!/bin/sh
set -eu
echo "INIT_FAILED: missing DB_DSN" >&2
exit 23
# Never reached if init failed above:
touch /tmp/app_started
exec "$@"
SCRIPT

cat > "$CTX_DIR/nonroot-ep.sh" <<'SCRIPT'
#!/bin/sh
set -eu
mode="${1:-ok}"
if [ "$mode" = "ro_etc" ]; then
  printf 'x\n' > /etc/protected.conf
fi
printf 'uid=%s\n' "$(id -u)" > /var/run/app/user.cfg
exec /bin/cat /var/run/app/user.cfg
SCRIPT

cat > "$CTX_DIR/inj-ep.sh" <<'SCRIPT'
#!/bin/sh
set -eu
mode="${1:?mode}"
shift
case "$mode" in
  safe)
    # Quoted "$@" prevents shell parsing/splitting of untrusted token
    /bin/echo "$1"
    [ ! -e /tmp/pwned_marker ] && echo "SAFE_NO_PWNED"
    ;;
  unsafe)
    # Anti-pattern demonstration inside disposable container: interpolating untrusted input into sh -c
    /bin/sh -c "echo $1"
    [ -e /tmp/pwned_marker ] && echo "UNSAFE_PWNED"
    ;;
  *)
    exit 2
    ;;
esac
SCRIPT

chmod 0644 "$CTX_DIR/noexec.sh"
chmod 0755 "$CTX_DIR/noshebang.sh" "$CTX_DIR/nointerp.sh" "$CTX_DIR/crlf.sh" \
           "$CTX_DIR/initfail.sh" "$CTX_DIR/nonroot-ep.sh" "$CTX_DIR/inj-ep.sh"

cat > "$CTX_DIR/Dockerfile.fail" <<DOCKERFILE
${SYNTAX_LINE}
FROM ${BASE_IMG}
COPY noexec.sh noshebang.sh nointerp.sh crlf.sh initfail.sh /
ENTRYPOINT ["/initfail.sh"]
DOCKERFILE

cat > "$CTX_DIR/Dockerfile.sec" <<DOCKERFILE
${SYNTAX_LINE}
FROM ${BASE_IMG}
RUN mkdir -p /var/run/app && chown 10001:10001 /var/run/app
COPY nonroot-ep.sh /nonroot-ep.sh
COPY inj-ep.sh /inj-ep.sh
USER 10001:10001
ENTRYPOINT ["/nonroot-ep.sh"]
DOCKERFILE

docker build -q -f "$CTX_DIR/Dockerfile.fail" -t "$IMG_FAIL" "$CTX_DIR" >/dev/null
docker build -q -f "$CTX_DIR/Dockerfile.sec" -t "$IMG_SEC" "$CTX_DIR" >/dev/null

# 1. Distinguish permission denied (126) vs local runc 255 causes vs init failure (23)
set +e
OUT_NOEXEC=$(docker run --rm --entrypoint /noexec.sh "$IMG_FAIL" 2>&1); RC_NOEXEC=$?
OUT_NOSB=$(docker run --rm --entrypoint /noshebang.sh "$IMG_FAIL" 2>&1); RC_NOSB=$?
OUT_NOINT=$(docker run --rm --entrypoint /nointerp.sh "$IMG_FAIL" 2>&1); RC_NOINT=$?
OUT_CRLF=$(docker run --rm --entrypoint /crlf.sh "$IMG_FAIL" 2>&1); RC_CRLF=$?
OUT_IFAIL=$(docker run --rm "$IMG_FAIL" 2>&1); RC_IFAIL=$?
set -e

[ "$RC_NOEXEC" -eq 126 ] && echo "$OUT_NOEXEC" | grep -qi "permission denied"
[ "$RC_NOSB" -eq 255 ] && echo "$OUT_NOSB" | grep -qi "exec format error"
[ "$RC_NOINT" -eq 255 ] && echo "$OUT_NOINT" | grep -qi "no such file"
[ "$RC_CRLF" -eq 255 ] && echo "$OUT_CRLF" | grep -qi "no such file"
[ "$RC_IFAIL" -eq 23 ] && echo "$OUT_IFAIL" | grep -q "INIT_FAILED"

# 2. Non-root initialization permission boundary (USER 10001:10001)
set +e
OUT_RO=$(docker run --rm "$IMG_SEC" ro_etc 2>&1); RC_RO=$?
set -e
[ "$RC_RO" -ne 0 ] && echo "$OUT_RO" | grep -qi "Permission denied"
[ "$(docker run --rm "$IMG_SEC" ok)" = "uid=10001" ]

# 3. Safe quoted exec/args vs unsafe shell interpolation using isolated synthetic token
SYNTH_ARG='safe; touch /tmp/pwned_marker'
OUT_SAFE=$(docker run --rm --entrypoint /inj-ep.sh "$IMG_SEC" safe "$SYNTH_ARG")
echo "$OUT_SAFE" | grep -qx 'safe; touch /tmp/pwned_marker'
echo "$OUT_SAFE" | grep -qx 'SAFE_NO_PWNED'

OUT_UNSAFE=$(docker run --rm --entrypoint /inj-ep.sh "$IMG_SEC" unsafe "$SYNTH_ARG")
echo "$OUT_UNSAFE" | grep -qx 'UNSAFE_PWNED'

echo "CH07_LAB4_PASS"
```

---

## 7. Troubleshooting and Diagnostic Workflow

### 7.1 Entrypoint Failure and Wrapper Diagnostic Tree

```mermaid
flowchart TD
    ST["ENTRYPOINT Container Failure"] --> STAGE{"Where did it stop?"}
    STAGE -->|"Failed before script body ran"| LAUNCH{"Inspect stderr, .State.ExitCode, script"}
    LAUNCH -->|"Exit 125 (no command specified)"| E125["--entrypoint &quot;&quot; or ENTRYPOINT [] with null CMD<br/>Supply runtime command or Dockerfile CMD"]
    LAUNCH -->|"Exit 126 (permission denied)"| E126["Missing +x bit on entrypoint script<br/>Fix with chmod 0755 in Dockerfile"]
    LAUNCH -->|"Exit 255 + exec format error (runc)"| E255F["Executable script lacks #! shebang line<br/>Prepend #!/bin/sh on line 1"]
    LAUNCH -->|"Exit 255 + no such file (runc)"| E255M["Missing interpreter or CRLF (/bin/sh^M)<br/>Convert CRLF->LF and verify interpreter"]

    STAGE -->|"Script ran, exited early"| EARLY{"Inspect container logs &amp; exit code"}
    EARLY -->|"Non-zero before exec"| INITERR["Init check / non-root write failed<br/>Fix env vars or chown writable state dir"]
    EARLY -->|"Exit 0 unexpectedly"| NOEXEC["Script ended cleanly without exec app<br/>Finish with exec &quot;$@&quot; on foreground process"]

    STAGE -->|"App started, wrong args or hung stop"| RUN{"Inspect /proc/1/cmdline &amp; events"}
    RUN -->|"Merged or split arguments"| ARGS["Unquoted $@ or &quot;$*&quot; used instead of &quot;$@&quot;,<br/>or shell-form ENTRYPOINT bound $0"]
    RUN -->|"Stop hung -&gt; 137 (OOMKilled=false)"| HANG["Wrapper kept /bin/sh PID 1 (no exec)<br/>or app SIGTERM handler missing/slow (Ch 06)"]
```

### 7.2 Entrypoint Failure Reference Table

| Symptom / Local `runc 1.4.0` Status | Underlying Failure | Verification Command | Remediation |
| :--- | :--- | :--- | :--- |
| **`RC=125` (`no command specified`)** | `--entrypoint ""` or `ENTRYPOINT []` without `CMD`/CLI command | `docker image inspect -f '{{.Config.Entrypoint}} {{.Config.Cmd}}' <img` | Pass explicit runtime command or define `CMD` after `ENTRYPOINT []` |
| **`RC=126` (`permission denied`)** | Script lacks execute bit (`0644`) or sits on `noexec` mount | `docker run --rm --entrypoint /bin/ls <img -l /entrypoint.sh` | `RUN chmod 0755 /entrypoint.sh` during image build |
| **`RC=255` (`exec format error`)** | Script lacks `#!` header line (kernel refuses plain-text `execve`) | `head -n1` inside container | Start script line 1 with `#!/bin/sh` |
| **`RC=255` (`no such file or directory`)** | Shebang points to missing binary (`#!/bin/bash` on Alpine) or Windows `CRLF` (`/bin/sh\r`) | `od -An -tx1 -N32 /entrypoint.sh` | Use `LF` (`\n`) line endings and POSIX `#!/bin/sh` (or install interpreter) |
| **Immediate exit `0` (`Completed`)** | Entrypoint finished setup without `exec "$@"` foreground handoff | `docker logs <ctr>` & `docker inspect .Path .Args` | End startup mode with `exec "$@"` launching foreground process |
| **Non-zero `stderr` `Permission denied`** | Non-root `USER` entrypoint writes to root-owned `/etc` or `/app` | Check `USER` vs directory `chown` ownership | Pre-create writable dirs with matching owner in `Dockerfile` |
| **Stop hangs (`137`)** | Missing `exec`, slow handler, or PID 1 signal issue | `docker exec <ctr> tr '\0' ' ' < /proc/1/cmdline` & `docker events` | Use `exec "$@"` cleanly; diagnose `137`/`143`/`OOMKilled` per [Ch 06 §7](06-cmd-instruction.md) |

---

## 8. Architectural Knowledge Checks

### Check 1: Runtime `--entrypoint` Override vs. Shell-Form Parameter Binding
**Scenario:** An image uses exec-form `ENTRYPOINT ["/usr/local/bin/entrypoint.sh"]` and `CMD ["serve", "--port=8080"]`. An operator executes `docker run --entrypoint /bin/sh myimg -c 'echo ok'`, while another builds a second image replacing `ENTRYPOINT` with shell form `ENTRYPOINT /usr/local/bin/entrypoint.sh` and keeping `CMD ["serve"]`.

**Question:** What happens to `--port=8080` under `--entrypoint /bin/sh`, and why does `/usr/local/bin/entrypoint.sh` fail to receive `"serve"` in shell form?

<details>
<summary>Expected Reasoning, Correct Answer, and Common Misconception</summary>

- **Expected Reasoning:** Separate runtime `--entrypoint` reset behavior (`Config.Cmd` cleared) from build-time shell-form compilation (`["/bin/sh", "-c", "/usr/local/bin/entrypoint.sh"]`).
- **Correct Answer:** `--entrypoint /bin/sh` replaces `Entrypoint` and **clears `Config.Cmd`**, so `serve --port=8080` is completely discarded and only `/bin/sh -c 'echo ok'` runs. In the shell-form build, `/bin/sh -c "/usr/local/bin/entrypoint.sh" "serve"` binds `"serve"` to **`$0`** of the outer `-c` script rather than forwarding it into `/usr/local/bin/entrypoint.sh`.
- **Common Misconception:** Assuming `--entrypoint` keeps image `CMD` arguments, or assuming shell-form `ENTRYPOINT` forwards `CMD` directly to the named script.

</details>

---

### Check 2: Entrypoint Wrapper Idempotency, Zero Args, and `"$@"` vs. `"$*"`
**Scenario:** A developer writes:
```sh
#!/bin/sh
set -eu
echo "boot=1" >> /var/lib/app/init.log
[ "$1" = "check" ] && exec /app/check
exec /app/srv $*
```
Later they run `docker run --entrypoint /ep.sh myimg` (no args), restart the container against a persisted `/var/lib/app` volume, and pass `"hello world"` to `srv`.

**Question:** List three distinct defects triggered across those runs and how each should be fixed cleanly.

<details>
<summary>Expected Reasoning, Correct Answer, and Common Misconception</summary>

- **Expected Reasoning:** Audit `set -u` parameter expansion, repeated state mutations on volume/container restarts, and positional argument expansion rules.
- **Correct Answer:**
  1. **Zero-arg crash under `set -u`:** Unconditional `$1` aborts with `1: parameter not set` when `$#` is `0`; guard with `cmd="${1:-}"` in `case` and bounded `shift`.
  2. **Non-idempotent `>>` append:** Restarting against the persisted state duplicates `boot=1` on every startup; perform existence checks or atomic `tmp` -> `mv` writes.
  3. **Broken `"hello world"` boundary:** Unquoted `$*` (and even quoted `"$*"`, which joins with first char of `IFS`) corrupts multi-word tokens (`hello` and `world` split instead of staying one argument); quote `"$@"` so boundaries remain exact.
- **Common Misconception:** Treating `"$@"` and `"$*"` as interchangeable in wrapper scripts.

</details>

---

### Check 3: Persistent Wrapper vs. `exec "$@"` Under `docker stop`
**Scenario:** A container wrapper omits `exec` because it adds telemetry afterward:
```sh
#!/bin/sh
/app/worker
echo "worker stopped"
```
`/app/worker` has a proper `SIGTERM` handler, yet `docker stop myctr` stalls for `10s` and ends with `ExitCode=137` (`OOMKilled=false`).

**Question:** Why did `/bin/sh` remain at PID 1, why did `worker` never catch `SIGTERM`, and can `ExitCode=137` with `OOMKilled=false` alone establish the stop-timeout cause?

<details>
<summary>Expected Reasoning, Correct Answer, and Common Misconception</summary>

- **Expected Reasoning:** Recognize when trailing statements block shell tail-exec optimization, apply `pid_namespaces(7)` PID 1 signal delivery rules ([Ch 06 §5](06-cmd-instruction.md)), and corroborate exit status `137`.
- **Correct Answer:** Because `echo "worker stopped"` follows `/app/worker`, the shell cannot tail-exec optimize and remains at PID 1 above child `/app/worker`. Under `pid_namespaces(7)`, `/bin/sh` has no `SIGTERM` handler, so `docker stop`'s `SIGTERM` is not delivered to `/bin/sh` or forwarded to `/app/worker`; `docker stop` then escalates to ancestor `SIGKILL`. Note that `ExitCode=137` is consistent with `128 + SIGKILL` (not exclusive proof—apps can return `137`), and `OOMKilled=false` only records no Docker OOM kill—still verify `docker events`, stop history, memory telemetry, and logs. Removing the trailing shell statement and using `exec /app/worker` hands PID 1 cleanly to `worker`.
- **Common Misconception:** Assuming a wrapper script automatically forwards `SIGTERM` to child processes, or assuming `--init` / `exec` guarantees graceful cleanup without testing shutdown handlers.

</details>

---

### Check 4: Untrusted Arguments, Secret Exposure, and Non-Root Startup Failures
**Scenario:** An entrypoint runs under `USER 10001:10001`:
```sh
#!/bin/sh
set -eu
echo "cfg=$API_SECRET" > /etc/app/secret.cfg
exec sh -c "/app/tool --tag $1"
```

**Question:** Identify three security or operational flaws in this three-line wrapper and explain their fixes.

<details>
<summary>Expected Reasoning, Correct Answer, and Common Misconception</summary>

- **Expected Reasoning:** Audit container runtime UID permissions, command-injection paths from interpolated `$1` inside `sh -c`, and credential leakage.
- **Correct Answer:**
  1. **Non-root write failure:** UID `10001` cannot write to root-owned `/etc/app/secret.cfg`; pre-create and `chown` a runtime state directory during image build (or mount secrets read-only).
  2. **Command injection via nested shell:** Interpolating `$1` inside `sh -c "/app/tool --tag $1"` lets metacharacters like `; cmd` execute in `sh`; eliminate `sh -c` and invoke `exec /app/tool --tag "$1"` directly.
  3. **Secret sprawl / validation risk:** Avoid generating plaintext secret files unnecessarily or printing secret values into stderr/argv (`CMD`/`Args` appear in `docker inspect` and `/proc/<pid>/cmdline`).
- **Common Misconception:** Believing `ENTRYPOINT` prevents runtime command overrides or that wrapping with `exec sh -c "... $1"` inherits `"$@"` safety.

</details>

---

## 9. Engineering Takeaways and Transition to ENV

### Production `ENTRYPOINT` Engineering Checklist

1. **Always Use Double-Quoted Exec Form:** Declare `ENTRYPOINT ["/path/to/entrypoint.sh"]` so `CMD` and runtime CLI tokens pass intact rather than shifting into outer `sh -c` `$0`.
2. **Keep Initialization Fast, Atomic, and Idempotent:** Under `set -eu`, validate inputs without printing secrets, prepare state cleanly on restarts against existing volumes, guard `${1:-}` when `$#` is zero, and exit non-zero before `exec` if setup fails.
3. **End Wrapper Dispatch With `exec "$@"`:** Preserve quoted argument boundaries, hand PID 1 cleanly to the target foreground executable, propagate exit codes transparently, and remember that `exec` / `--init` assist lifecycle plumbing without guaranteeing application cleanup.
4. **Never Interpolate Untrusted Input or Place Secrets in `CMD`:** Reject `eval` and nested `sh -c "... $VAR"`, respect non-root `USER` file ownership, and treat `ENTRYPOINT` as startup UX rather than a security barrier.

### Cross-References & Next Chapter

- **Next Instruction:** Proceed to [Chapter 08: The ENV Instruction](08-env-instruction.md) to examine build-time vs. runtime environment variables, shell interpolation scope, and dynamic configuration.
- **Related Deep-Dive Chapters:**
  - [Chapter 05 (`RUN`)](05-run-instruction.md), [Chapter 06 (`CMD`)](06-cmd-instruction.md), [Chapter 10 (`USER`)](10-user-instruction.md) & [Chapter 15 (`Shell vs. Exec Form`)](15-shell-vs-exec-form.md)
  - [Chapter 19 (`Image Inspection`)](19-image-inspection.md), [Chapter 21 (`Layer Caching`)](21-layer-caching-internals.md) & [Chapter 27 (`OCI Image Spec`)](27-oci-image-specification.md)
  - [Chapter 23 (`Container Security`)](23-container-security.md), [Chapter 25 (`Debugging Containers`)](25-debugging-containers.md) & [Chapter 26 (`Container Lifecycle`)](26-container-lifecycle.md)
