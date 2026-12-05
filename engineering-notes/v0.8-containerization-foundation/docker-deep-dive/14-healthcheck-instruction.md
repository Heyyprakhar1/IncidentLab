# HEALTHCHECK Explained: Probe Scheduling, State Transitions, Diagnostics, and Orchestrator Boundaries

---

## 1. HEALTHCHECK — Overview and Mental Model

### 1.1 Process Existence vs. Application Health

A container whose primary process (PID 1) is still running is **not** automatically healthy. A web server can remain alive while deadlocked, out of database connections, stuck in initialization, or returning HTTP `503` errors to every request.

The `HEALTHCHECK` instruction embeds a **probe command and timing configuration** in the Docker image metadata (`.Config.Healthcheck`) so the Docker daemon can periodically test application-level health inside the running container:

```dockerfile
# syntax=docker/dockerfile:1.20
FROM alpine:3.20

HEALTHCHECK --interval=30s --timeout=5s --start-period=15s --start-interval=2s --retries=3 \
  CMD wget -O- -T 2 http://127.0.0.1:8000/health | grep -q '^OK$' || exit 1
```

Key boundaries to keep clear from the outset:

- **`HEALTHCHECK` Is Optional:** Images without `HEALTHCHECK` (or containers started with `--no-healthcheck`) have no health probe (`.State.Health` is `null`), and `docker ps` reports `Up ...` with no `(healthy)` or `(unhealthy)` suffix.
- **Container State vs. Health State:** Container lifecycle state (`running`, `exited`) tracks PID 1, whereas health state (`starting`, `healthy`, `unhealthy`) tracks probe exit status.
- **Monitoring Signal, Not Automatic Recovery:** `HEALTHCHECK` observes and reports health status; standalone Docker does **not** automatically stop or restart a container simply because it transitions to `unhealthy`.

### 1.2 Comparing `HEALTHCHECK`, `CMD`/`ENTRYPOINT`, `EXPOSE`, and Restart Policies

| Mechanism | Purpose | Runs During Build? | Affects Standalone Restart? | Standardized OCI Field? |
| :--- | :--- | :--- | :--- | :--- |
| **`HEALTHCHECK`** | Periodic in-container application probe | **No** (metadata only) | **No** (status + events only) | **No** (Docker config extension) |
| **`CMD` / `ENTRYPOINT`** ([Ch 06](06-cmd-instruction.md), [Ch 07](07-entrypoint-instruction.md)) | Launch primary container process (PID 1) | **No** | PID 1 exit triggers `--restart` | **Yes** (`config.Cmd` / `Entrypoint`) |
| **`EXPOSE`** ([Ch 12](12-expose-instruction.md)) | Document intended container ports | **No** | **No** | **Yes** (`config.ExposedPorts`) |
| **`--restart=...`** | Restart container when PID 1 exits | N/A (runtime flag) | **Yes** (reacts to exit, not `unhealthy`) | N/A (`HostConfig.RestartPolicy`) |

---

## 2. Visual Healthcheck Execution and State Lifecycle

Keep **image metadata configuration**, **daemon timer scheduling and grace-period rules**, **state-machine transitions**, and **orchestrator-specific consequences** cleanly separated:

![Dockerfile HEALTHCHECK Configuration, Probe Scheduling, State Machine, and Orchestrators](assets/healthcheck/healthcheck-execution-and-state-lifecycle.svg)

```mermaid
flowchart TD
    CFG["Dockerfile HEALTHCHECK or docker run --health-*<br/>Sets .Config.Healthcheck (Docker extension)"] --> STRT["Container Starts in starting State<br/>PID 1 runs independently"]

    STRT --> SCH{"Within start-period<br/>and still starting?"}
    SCH -->|"Yes"| SI["Poll every start-interval<br/>Failures logged; FailingStreak suppressed"]
    SCH -->|"No"| RI["Poll every interval<br/>after previous probe completes"]

    SI --> RES{"Probe Exit Code<br/>within timeout?"}
    RI --> RES

    RES -->|"Exit 0"| HLT["State transitions to healthy<br/>FailingStreak resets to 0"]
    RES -->|"Non-zero or Timeout (-1)"| FAIL{"Still starting inside<br/>start-period?"}
    FAIL -->|"Yes"| STRT
    FAIL -->|"No"| INC["Increment FailingStreak<br/>Record in last 5 Health.Log entries"]
    INC --> CHK{"FailingStreak >= retries?"}
    CHK -->|"No"| RI
    CHK -->|"Yes"| UNH["State transitions to unhealthy<br/>PID 1 keeps running; emits health_status event"]
    UNH -->|"Subsequent Exit 0"| HLT
```

---

## 3. Syntax, Image Configuration, and Inheritance

### 3.1 Forms, Defaults, Units, and Runtime Overrides

Per the [Dockerfile `HEALTHCHECK` reference](https://docs.docker.com/reference/dockerfile/#healthcheck), only two instruction forms exist:

```dockerfile
# 1. Configure probe (shell form or exec form)
HEALTHCHECK [OPTIONS] CMD <command>
HEALTHCHECK [OPTIONS] CMD ["executable", "param1", ...]

# 2. Disable any healthcheck inherited from a base image or earlier stage
HEALTHCHECK NONE
```

- **Shell Form vs. Exec Form:** `HEALTHCHECK CMD cmd ...` wraps the probe in `/bin/sh -c` and records `"Test": ["CMD-SHELL", "..."]` (enabling shell pipelines and `$ENV` expansion). `HEALTHCHECK CMD ["bin", "arg"]` invokes the executable directly without a shell (`"Test": ["CMD", "bin", "arg"]`). *(See [Chapter 15 (`Shell Form vs. Exec Form`)](15-shell-vs-exec-form.md).)*
- **Options, Defaults, and Units:**
  - `--interval=DURATION` (daemon default: `30s`) — wait time between probe completions during steady state.
  - `--timeout=DURATION` (daemon default: `30s`) — maximum runtime allowed for a single probe before aborting (`ExitCode: -1`).
  - `--start-period=DURATION` (daemon default: `0s`) — startup grace duration while `starting`.
  - `--start-interval=DURATION` (daemon default: `5s`, **requires Docker Engine `25.0+`**) — probe interval used while the container is `starting` within `--start-period`.
  - `--retries=N` (daemon default: `3`) — consecutive failed probes required to enter `unhealthy`.
- **Raw Config vs. Effective Daemon Defaults (`Docker 29.1.3`):** Inspecting an image built with `HEALTHCHECK CMD ...` (omitting flags) shows **only** `{"Test":["CMD-SHELL","..."]}` in `.Config.Healthcheck`; omitted duration fields are left out (or zero) in raw config JSON and filled by daemon defaults at runtime. When explicitly configured, Docker serializes durations in **nanoseconds** (e.g., `5s` -> `5000000000`, `1s` -> `1000000000`).
- **Precedence, Inheritance, and `NONE`:** Only the **last** `HEALTHCHECK` instruction in a stage takes effect. Derived stages (`FROM builder`) inherit `builder`'s `.Config.Healthcheck` unless overridden or cleared with `HEALTHCHECK NONE` (`{"Test":["NONE"]}`); independent stages (`FROM alpine:3.20`) start with the chosen base image's healthcheck config (`null` for `alpine:3.20`).
- **Runtime Overrides (`docker run`):** `--health-cmd`, `--health-interval`, `--health-timeout`, `--health-start-period`, `--health-start-interval`, and `--health-retries` override image defaults per container, while `--no-healthcheck` sets container `.Config.Healthcheck.Test` to `["NONE"]` and leaves `.State.Health` as `null` without mutating the source image.

### 3.2 Docker Extension vs. OCI Spec, Build-Time Non-Execution, and Identity

- **Docker Extension (Not Standard OCI):** Unlike `Env`, `Cmd`, `ExposedPorts`, or `Volumes`, `Healthcheck` is a **Docker image configuration extension** rather than a standardized field in the [OCI Image Configuration specification](https://github.com/opencontainers/image-spec/blob/main/config.md). Non-Docker runtimes or registries may ignore or strip `Config.Healthcheck`.
- **Never Executes at Build Time:** `docker build` records `HEALTHCHECK` into image config JSON without running the probe command.
- **History, Identity, and BuildKit Cache ([Chapter 11](11-label-instruction.md)):**
  - `HEALTHCHECK` produces a metadata-only history entry (`"empty_layer": true`) and leaves uncompressed `rootfs.diff_ids` unchanged.
  - Modifying only `HEALTHCHECK` keeps upstream and downstream `COPY`/`RUN` vertices **`CACHED`** on `BuildKit v0.26.2` (`dockerfile:1.20`), while changing the serialized `config` JSON digest, platform manifest digest, and outer `.Id` (`application/vnd.oci.image.index.v1+json`). Remember from Chapter 11 not to equate `.Id` universally with the inner serialized `config` digest.

---

## 4. Runtime Probe Execution and Health State Transitions

### 4.1 State Machine, Startup Grace Period, and Scheduling Nuances

1. **Initial `starting` State:** Immediately upon container startup (when a healthcheck is active), `.State.Health.Status` is `"starting"` and `FailingStreak` is `0`.
2. **Startup Grace Period (`--start-period` & `--start-interval`):** While the container remains in `starting` within the configured `--start-period`, Docker polls every `--start-interval` (default `5s` on Engine `25.0+`). Failed probes are logged in `.State.Health.Log`, yet **failure counting is suppressed** (`FailingStreak` remains `0` and the container does not transition to `unhealthy`).
3. **First Success & Early Failure Counting (Verified Locally):** The **first** probe returning exit `0` transitions the container from `starting` to **`healthy`** (`FailingStreak=0`). Crucially, once the container becomes `healthy`, **subsequent failures immediately increment `FailingStreak` and can mark the container `unhealthy` even if the configured `--start-period` duration has not yet elapsed**. In our local verification (`--start-period=12s --start-interval=1s --interval=2s --retries=2`), two failed probes during `start-period` kept `starting` (`FailingStreak=0`), a probe success at `~4s` moved to `healthy`, and two subsequent failures transitioned the container to `unhealthy` at `~8s` (well before `12s`). Do not describe this as "expiring" the `start-period` timer conceptually—rather, failure suppression applies only while the container is still `starting` inside the grace period.
4. **Scheduling Interval vs. Probe Duration:** Regular `--interval` waits after the previous probe *finishes* (or times out) before starting the next check; probes do not overlap.
5. **Unhealthy Transition & Recovery:** Once `FailingStreak >= --retries`, `.State.Health.Status` switches to `"unhealthy"`. Any subsequent probe exiting `0` immediately transitions the container back to `"healthy"` and resets `FailingStreak` to `0`.

### 4.2 Exit Codes, Execution Context, Logs, and Events

- **Exit Codes:**
  - **`0` (Success):** Application is healthy.
  - **`1` (Unhealthy):** Application failed the health check.
  - **`2` (Reserved):** Documented as **reserved** ("do not use") in the Dockerfile reference. On `Docker 29.1.3`, both reserved exit `2` and non-standard exit `3` were recorded in `Health.Log` and incremented `FailingStreak` toward `unhealthy`—treat non-`0`/`1` exit codes as non-portable rather than relying on undocumented handling.
- **Timeouts:** If a probe exceeds `--timeout`, Docker kills it, records `ExitCode: -1` and `"Health check exceeded timeout (...)"` in `.State.Health.Log`, and counts it as a failed probe.
- **Probe Execution Context:** Docker spawns each probe inside the running container (similar to `docker exec`), inheriting the container's configured `USER`, `WORKDIR`, and `Config.Env`. Probes do **not** inherit private environment variables exported internally inside PID 1's own process memory (`export SECRET=...` inside PID 1 remains `UNSET` in the probe).
- **Log Retention, Output Truncation & Events (`Docker 29.1.3`):** `.State.Health.Log` keeps the **most recent 5 probe entries** (`len == 5`), truncating individual probe outputs at `4096` bytes with `"..."` appended (`4099` characters observed locally for a `6000`-byte output). Health transitions emit `health_status: healthy` / `health_status: unhealthy` daemon events inspectable via `docker events --filter event=health_status --format '{{.Action}}'`.

---

## 5. Production Health Monitoring and Orchestrator Integration

### 5.1 Production Probe Engineering & Failure Modes

- **Restart Policies Do Not Restart Unhealthy Containers:** Standalone Docker `--restart=always` or `--restart=on-failure` reacts solely to **PID 1 exiting**, never to `.State.Health.Status == "unhealthy"`. Automated unhealthy replacement requires an orchestrator (or external supervisor).
- **Validate Real Application Behavior:** Prefer lightweight local HTTP requests checking both status (`200`) and expected response content (or protocol-native checks like `pg_isready`), rather than `pidof`/open-TCP checks that miss deadlocked request handlers.
- **Keep Probes Fast, Cheap, and Isolated:** Avoid heavy queries or blind checks of external databases/third-party APIs inside basic liveness probes, which can trigger cascading failures across healthy containers during transient upstream blips.
- **Minimal/Distroless Images & Common Traps:** Minimal images often omit `curl` or `wget` (causing `executable file not found` probe failures); ship a tiny static health probe binary, use language-runtime stdlib probes (`python3`/`node`), or adjust probe tooling cleanly. Always double-check port numbers, paths, shell quoting, and startup delays, and **never** embed secrets in healthcheck commands or stdout/stderr (which appear in `docker inspect` `.State.Health.Log`).

### 5.2 Docker Compose, Swarm, and Kubernetes (Documentation-Only)

- **Docker Compose ([Compose `healthcheck` & `depends_on` Docs](https://docs.docker.com/reference/compose-file/services/#healthcheck)):** Service `healthcheck:` supports `test` (`CMD` / `CMD-SHELL` / `NONE`), `interval`, `timeout`, `retries`, `start_period`, `start_interval`, and `disable: true`. Pairing `depends_on.<svc>.condition: service_healthy` delays starting dependent services until the dependency reaches `healthy`—this governs **startup ordering**, not continuous runtime restarts if the dependency becomes unhealthy later.
- **Docker Swarm:** Swarm managers monitor container health status and automatically tear down and reschedule tasks that transition to `unhealthy`.
- **Kubernetes ([Kubernetes Probes Docs](https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/)):** Dockerfile `HEALTHCHECK` is **ignored by Kubernetes** and never auto-creates Pod probes. Configure three distinct probe types explicitly in Pod manifests:
  - **`startupProbe`:** Protects slow-starting containers by disabling liveness/readiness probes until startup succeeds.
  - **`readinessProbe`:** Controls whether the Pod receives Service/EndpointSlice traffic (failing removes the Pod from load balancing without restarting it).
  - **`livenessProbe`:** Detects deadlocks; failing past `failureThreshold` instructs the kubelet to **kill and restart** the container per `restartPolicy`.

---

## 6. Hands-on Engineering Laboratories

All four labs run under `bash -euo pipefail`, pin `alpine:3.20@sha256:d9e853e87e55526f6b2917df91a2115c36dd7c696a35be12163d44e6e2a4b6bc` and `# syntax=docker/dockerfile:1.20@sha256:26147acbda4f14c5add9946e2fd2ed543fc402884fd75146bd342a7f6271dc1d`, enforce a `>= 2.5 GiB` disk floor, use bounded polling loops with deadlines, preserve `tws-labs-labs-1` and `freellmapi_freellmapi-data`, and emit `CH14_LAB*_PASS` only after scoped cleanup succeeds.

### Lab 1: Syntax, Metadata, Inheritance, and BuildKit

**Goal:** Verify shell-form (`CMD-SHELL`) and exec-form (`CMD`) `HEALTHCHECK`, omitted vs. explicit nanosecond durations, last-instruction precedence, derived inheritance vs. `HEALTHCHECK NONE` vs. independent stage reset, absence of build-time probe execution, runtime `--health-*` overrides and `--no-healthcheck`, `empty_layer: true` history and unchanged `diff_ids` in `docker save`, exact `COPY`/`RUN` `CACHED` vertices, and Chapter 11 image identity distinctions.

```bash
set -euo pipefail
RUN_ID="lab1-$(date +%s)-$$"
LAB_DIR=$(mktemp -d "/tmp/ch14-run-${RUN_ID}-XXXXXX")
LOG_DIR="$LAB_DIR/logs"
CTX_DIR="$LAB_DIR/ctx"
EXP1="$LAB_DIR/exp1"
EXP2="$LAB_DIR/exp2"
mkdir -p "$LOG_DIR" "$CTX_DIR" "$EXP1" "$EXP2"

BASE_IMG="alpine:3.20@sha256:d9e853e87e55526f6b2917df91a2115c36dd7c696a35be12163d44e6e2a4b6bc"
SYNTAX_LINE="# syntax=docker/dockerfile:1.20@sha256:26147acbda4f14c5add9946e2fd2ed543fc402884fd75146bd342a7f6271dc1d"

IMG_DEF="ch14-lab1-${RUN_ID}:def"
IMG_EXEC="ch14-lab1-${RUN_ID}:exec"
IMG_NONE="ch14-lab1-${RUN_ID}:none"
IMG_IND="ch14-lab1-${RUN_ID}:ind"
IMG_C1="ch14-lab1-${RUN_ID}:c1"
IMG_C2="ch14-lab1-${RUN_ID}:c2"
CTN_NOHC="ch14-lab1-${RUN_ID}-nohc"
CTN_OVR="ch14-lab1-${RUN_ID}-ovr"

cleanup() {
  local rc=$? cleanup_err=0
  cd /tmp || true
  for c in "$CTN_NOHC" "$CTN_OVR"; do
    if docker inspect "$c" >/dev/null 2>&1; then
      docker rm -f "$c" >/dev/null || { echo "CLEANUP_WARN: failed rm $c" >&2; cleanup_err=1; }
    fi
  done
  for img in "$IMG_DEF" "$IMG_EXEC" "$IMG_NONE" "$IMG_IND" "$IMG_C1" "$IMG_C2"; do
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

# 1. Shell form with omitted options + probe side-effect marker never executes during build
cat > "$CTX_DIR/Df.def" <<DOCKERFILE
${SYNTAX_LINE}
FROM ${BASE_IMG}
HEALTHCHECK CMD touch /build_probe_marker_${RUN_ID} || exit 1
DOCKERFILE
docker build --no-cache -f "$CTX_DIR/Df.def" -t "$IMG_DEF" "$CTX_DIR" > "$LOG_DIR/b_def.log" 2>&1
[ "$(docker image inspect -f '{{json .Config.Healthcheck}}' "$IMG_DEF")" = "{\"Test\":[\"CMD-SHELL\",\"touch /build_probe_marker_${RUN_ID} || exit 1\"]}" ]

set +e
docker run --rm --no-healthcheck "$IMG_DEF" test -e "/build_probe_marker_${RUN_ID}"
MARKER_RC=$?
set -e
[ "$MARKER_RC" -ne 0 ]

# 2. Multiple HEALTHCHECK (last wins), exec form with explicit options, derived vs NONE vs independent
cat > "$CTX_DIR/Df.stages" <<DOCKERFILE
${SYNTAX_LINE}
FROM ${BASE_IMG} AS builder
HEALTHCHECK --interval=9s CMD true
HEALTHCHECK --interval=5s --timeout=2s --start-period=10s --start-interval=1s --retries=4 CMD ["/bin/true"]

FROM builder AS derived_keep

FROM builder AS derived_none
HEALTHCHECK NONE

FROM ${BASE_IMG} AS independent
DOCKERFILE

docker build --no-cache --target derived_keep -f "$CTX_DIR/Df.stages" -t "$IMG_EXEC" "$CTX_DIR" > "$LOG_DIR/b_exec.log" 2>&1
docker build --no-cache --target derived_none -f "$CTX_DIR/Df.stages" -t "$IMG_NONE" "$CTX_DIR" > "$LOG_DIR/b_none.log" 2>&1
docker build --no-cache --target independent -f "$CTX_DIR/Df.stages" -t "$IMG_IND" "$CTX_DIR" > "$LOG_DIR/b_ind.log" 2>&1

HC_EXEC=$(docker image inspect -f '{{json .Config.Healthcheck}}' "$IMG_EXEC")
python3 - "$HC_EXEC" <<'PY'
import json, sys
hc = json.loads(sys.argv[1])
assert hc == {
    "Test": ["CMD", "/bin/true"],
    "Interval": 5000000000,
    "Timeout": 2000000000,
    "StartPeriod": 10000000000,
    "StartInterval": 1000000000,
    "Retries": 4,
}, hc
PY
[ "$(docker image inspect -f '{{json .Config.Healthcheck}}' "$IMG_NONE")" = '{"Test":["NONE"]}' ]
[ "$(docker image inspect -f '{{json .Config.Healthcheck}}' "$IMG_IND")" = 'null' ]

# 3. Runtime --no-healthcheck and --health-* overrides leave source image unchanged
docker create --name "$CTN_NOHC" --no-healthcheck "$IMG_EXEC" sleep 5 >/dev/null
[ "$(docker inspect -f '{{json .Config.Healthcheck.Test}}|{{json .State.Health}}' "$CTN_NOHC")" = '["NONE"]|null' ]
docker create --name "$CTN_OVR" --health-cmd="echo RT_OK" --health-interval=7s --health-retries=6 "$IMG_EXEC" sleep 5 >/dev/null
OVR_HC=$(docker inspect -f '{{json .Config.Healthcheck}}' "$CTN_OVR")
python3 - "$OVR_HC" <<'PY'
import json, sys
hc = json.loads(sys.argv[1])
assert hc["Test"] == ["CMD-SHELL", "echo RT_OK"], hc
assert hc["Interval"] == 7000000000 and hc["Retries"] == 6, hc
PY
[ "$(docker image inspect -f '{{json .Config.Healthcheck}}' "$IMG_EXEC")" = "$HC_EXEC" ]

# 4. Cache vertices and docker save identity when only HEALTHCHECK changes
printf 'seed_%s\n' "$RUN_ID" > "$CTX_DIR/seed.txt"
chmod 0644 "$CTX_DIR/seed.txt"

cat > "$CTX_DIR/Df.c1" <<DOCKERFILE
${SYNTAX_LINE}
FROM ${BASE_IMG}
HEALTHCHECK --interval=11s CMD true
COPY seed.txt /seed.txt
RUN sh -c 'cat /seed.txt > /out_${RUN_ID}.txt'
DOCKERFILE

cat > "$CTX_DIR/Df.c2" <<DOCKERFILE
${SYNTAX_LINE}
FROM ${BASE_IMG}
HEALTHCHECK --interval=12s CMD true
COPY seed.txt /seed.txt
RUN sh -c 'cat /seed.txt > /out_${RUN_ID}.txt'
DOCKERFILE

docker build --progress=plain -f "$CTX_DIR/Df.c1" -t "$IMG_C1" "$CTX_DIR" > "$LOG_DIR/c1.log" 2>&1
docker build --progress=plain -f "$CTX_DIR/Df.c2" -t "$IMG_C2" "$CTX_DIR" > "$LOG_DIR/c2.log" 2>&1

python3 - "$LOG_DIR/c2.log" "$RUN_ID" <<'PY'
import re, sys
txt, rid = open(sys.argv[1]).read(), sys.argv[2]
mc = re.search(r"^(#\d+) .*COPY seed\.txt /seed\.txt", txt, re.M)
mr = re.search(rf"^(#\d+) .*RUN .*out_{re.escape(rid)}\.txt", txt, re.M)
assert mc and mr, txt
assert re.search(rf"^{re.escape(mc.group(1))} CACHED$", txt, re.M), txt
assert re.search(rf"^{re.escape(mr.group(1))} CACHED$", txt, re.M), txt
PY

docker save "$IMG_C1" -o "$LAB_DIR/c1.tar"
docker save "$IMG_C2" -o "$LAB_DIR/c2.tar"
tar -xf "$LAB_DIR/c1.tar" -C "$EXP1"
tar -xf "$LAB_DIR/c2.tar" -C "$EXP2"

python3 - "$EXP1" "$EXP2" "$(docker image inspect -f '{{.Id}}' "$IMG_C1")" "$(docker image inspect -f '{{.Id}}' "$IMG_C2")" <<'PY'
import json, os, sys
def rd(d):
    if os.path.exists(os.path.join(d, "index.json")):
        idx = json.load(open(os.path.join(d, "index.json")))
        outer = idx["manifests"][0]["digest"]
        top = json.load(open(os.path.join(d, "blobs/sha256", outer.split(":")[1])))
        if "manifests" in top:
            plat = [m for m in top["manifests"] if m.get("platform", {}).get("os") == "linux"][0]["digest"]
            mb = json.load(open(os.path.join(d, "blobs/sha256", plat.split(":")[1])))
        else:
            plat = outer
            mb = top
        cd = mb["config"]["digest"]
        cfg = json.load(open(os.path.join(d, "blobs/sha256", cd.split(":")[1])))
        return outer, plat, cd, cfg
    cfg_rel = json.load(open(os.path.join(d, "manifest.json")))[0]["Config"]
    return None, None, cfg_rel, json.load(open(os.path.join(d, cfg_rel)))

o1, p1, c1, cfg1 = rd(sys.argv[1])
o2, p2, c2, cfg2 = rd(sys.argv[2])
id1, id2 = sys.argv[3], sys.argv[4]
assert id1 != id2
if o1 and o2:
    assert o1 == id1 and o2 == id2
    assert p1 != p2
assert c1 != c2
assert cfg1["rootfs"]["diff_ids"] == cfg2["rootfs"]["diff_ids"]
assert cfg1["config"]["Healthcheck"]["Interval"] == 11000000000
assert cfg2["config"]["Healthcheck"]["Interval"] == 12000000000
hh = [h for h in cfg2["history"] if "HEALTHCHECK " in h.get("created_by", "")]
assert len(hh) >= 1 and all(h.get("empty_layer") is True for h in hh), hh
PY

cleanup
trap - EXIT
echo "CH14_LAB1_PASS"
```

**Expected Output:** `CH14_LAB1_PASS`, verifying shell vs. exec config JSON, nanosecond serialization, build-time non-execution, stage inheritance & `NONE`, runtime overrides, `empty_layer: true` history with unchanged `diff_ids`, `CACHED` `COPY`/`RUN` vertices, and Chapter 11 identity distinctions.

---

### Lab 2: Health State Transitions and Recovery

**Goal:** Use a toggle-file fixture (`--health-interval=1s --health-retries=2 --restart=on-failure:3`) to verify initial `starting` state, transition to `healthy`, consecutive failures (`FailingStreak` reaching `2`) transitioning to `unhealthy`, recovery to `healthy` resetting `FailingStreak=0`, primary PID 1 remaining `Running=true` across unhealthy probes, and `RestartCount` staying `0` despite an active restart policy.

```bash
set -euo pipefail
RUN_ID="lab2-$(date +%s)-$$"
LAB_DIR=$(mktemp -d "/tmp/ch14-run-${RUN_ID}-XXXXXX")
LOG_DIR="$LAB_DIR/logs"
mkdir -p "$LOG_DIR"

BASE_IMG="alpine:3.20@sha256:d9e853e87e55526f6b2917df91a2115c36dd7c696a35be12163d44e6e2a4b6bc"
CTN_SM="ch14-lab2-${RUN_ID}-sm"

cleanup() {
  local rc=$? cleanup_err=0
  cd /tmp || true
  if docker inspect "$CTN_SM" >/dev/null 2>&1; then
    docker rm -f "$CTN_SM" >/dev/null || { echo "CLEANUP_WARN: failed rm $CTN_SM" >&2; cleanup_err=1; }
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

# Start initially healthy (flag created before exec sleep) under active --restart=on-failure:3
docker run -d --name "$CTN_SM" \
  --restart=on-failure:3 \
  --health-cmd='if test -f /tmp/healthy_ok; then echo "PROBE_PASS"; else echo "PROBE_FAIL" >&2; exit 1; fi' \
  --health-interval=1s \
  --health-timeout=2s \
  --health-retries=2 \
  "$BASE_IMG" sh -c 'touch /tmp/healthy_ok && exec sleep 60' >/dev/null

# Verify initial starting state (or verify active restart policy before transitions)
INIT_STATE=$(docker inspect -f '{{.HostConfig.RestartPolicy.Name}}:{{.HostConfig.RestartPolicy.MaximumRetryCount}}|{{.State.Health.Status}}' "$CTN_SM")
echo "$INIT_STATE" | grep -qE '^on-failure:3\|(starting|healthy)$'

# 1. Wait for healthy state (bounded polling)
REACHED_H=0
for _ in $(seq 1 30); do
  if [ "$(docker inspect -f '{{.State.Health.Status}}' "$CTN_SM")" = "healthy" ]; then
    REACHED_H=1
    break
  fi
  sleep 0.25
done
[ "$REACHED_H" -eq 1 ]
[ "$(docker inspect -f '{{.State.Health.FailingStreak}}' "$CTN_SM")" = "0" ]

# 2. Remove toggle file -> 2 consecutive failures -> unhealthy; observe extra unhealthy cycles
docker exec "$CTN_SM" rm /tmp/healthy_ok
REACHED_U=0
for _ in $(seq 1 40); do
  if [ "$(docker inspect -f '{{.State.Health.Status}}' "$CTN_SM")" = "unhealthy" ]; then
    REACHED_U=1
    break
  fi
  sleep 0.25
done
[ "$REACHED_U" -eq 1 ]

# Hold unhealthy for ~2.5s across additional probe cycles to prove standalone restart policy does not restart
sleep 2.5
UNH_SNAPSHOT=$(docker inspect -f '{{.State.Running}}|{{.RestartCount}}|{{.State.Health.Status}}|{{.State.Health.FailingStreak}}|{{json .State.Health.Log}}' "$CTN_SM")
python3 - "$UNH_SNAPSHOT" <<'PY'
import json, sys
running, restarts, status, streak, logs_raw = sys.argv[1].split("|", 4)
assert running == "true", running
assert int(restarts) == 0, restarts
assert status == "unhealthy", status
assert int(streak) >= 2, streak
logs = json.loads(logs_raw)
fail_logs = [l for l in logs if l["ExitCode"] == 1 and "PROBE_FAIL" in l["Output"]]
assert len(fail_logs) >= 2, logs
PY

# 3. Restore toggle file -> recover to healthy and verify FailingStreak resets to 0
docker exec "$CTN_SM" touch /tmp/healthy_ok
RECOVERED=0
for _ in $(seq 1 30); do
  if [ "$(docker inspect -f '{{.State.Health.Status}}' "$CTN_SM")" = "healthy" ]; then
    RECOVERED=1
    break
  fi
  sleep 0.25
done
[ "$RECOVERED" -eq 1 ]
[ "$(docker inspect -f '{{.State.Health.FailingStreak}}' "$CTN_SM")" = "0" ]
[ "$(docker inspect -f '{{.RestartCount}}' "$CTN_SM")" = "0" ]

cleanup
trap - EXIT
echo "CH14_LAB2_PASS"
```

**Expected Output:** `CH14_LAB2_PASS`, demonstrating `starting` -> `healthy` -> consecutive failures -> `unhealthy` -> `healthy` recovery with `FailingStreak` reset, while `State.Running` stays `true` and `RestartCount` stays `0` under `--restart=on-failure:3`.

---

### Lab 3: Startup Grace Period, Scheduling, and Timeouts

**Goal:** Verify (1) multiple failed probes during `--start-period=12s` under `--start-interval=1s` without incrementing `FailingStreak`, followed by early success transitioning to `healthy`, and then two consecutive failures at `--interval=2s` transitioning to `unhealthy` **before** the original `12s` `start-period` deadline; (2) probe timeout (`ExitCode: -1` + timeout diagnostic); (3) reserved exit code `2` observed on `Docker 29.1.3`; (4) probe execution context (`USER`, `WORKDIR`, `ENV` vs. private PID 1 export); and (5) `.State.Health.Log` 5-entry retention and `4096`-byte + `...` truncation.

```bash
set -euo pipefail
RUN_ID="lab3-$(date +%s)-$$"
LAB_DIR=$(mktemp -d "/tmp/ch14-run-${RUN_ID}-XXXXXX")
LOG_DIR="$LAB_DIR/logs"
CTX_DIR="$LAB_DIR/ctx"
mkdir -p "$LOG_DIR" "$CTX_DIR"

BASE_IMG="alpine:3.20@sha256:d9e853e87e55526f6b2917df91a2115c36dd7c696a35be12163d44e6e2a4b6bc"
SYNTAX_LINE="# syntax=docker/dockerfile:1.20@sha256:26147acbda4f14c5add9946e2fd2ed543fc402884fd75146bd342a7f6271dc1d"

IMG_CTX="ch14-lab3-${RUN_ID}:ctx"
CTN_SP="ch14-lab3-${RUN_ID}-sp"
CTN_TO="ch14-lab3-${RUN_ID}-to"
CTN_EX2="ch14-lab3-${RUN_ID}-ex2"
CTN_CTX="ch14-lab3-${RUN_ID}-ctx"
CTN_LOG="ch14-lab3-${RUN_ID}-log"

cleanup() {
  local rc=$? cleanup_err=0
  cd /tmp || true
  for c in "$CTN_SP" "$CTN_TO" "$CTN_EX2" "$CTN_CTX" "$CTN_LOG"; do
    if docker inspect "$c" >/dev/null 2>&1; then
      docker rm -f "$c" >/dev/null || { echo "CLEANUP_WARN: failed rm $c" >&2; cleanup_err=1; }
    fi
  done
  if docker image inspect "$IMG_CTX" >/dev/null 2>&1; then
    docker rmi "$IMG_CTX" >/dev/null || { echo "CLEANUP_WARN: failed rmi $IMG_CTX" >&2; cleanup_err=1; }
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

# 1. Start-period=12s, start-interval=1s, regular interval=2s, retries=2
#    Observe >=2 suppressed fails -> early healthy -> 2 regular fails -> unhealthy BEFORE 12s deadline
T_START=$(date +%s)
docker run -d --name "$CTN_SP" \
  --health-cmd='if test -f /tmp/ready; then echo "READY"; else echo "BOOTING" >&2; exit 1; fi' \
  --health-start-period=12s \
  --health-start-interval=1s \
  --health-interval=2s \
  --health-retries=2 \
  "$BASE_IMG" sleep 45 >/dev/null

# Wait until at least 2 probes have failed during start-period while status stays starting & streak=0
SAW_SUPPRESSED=0
for _ in $(seq 1 30); do
  SNAP=$(docker inspect -f '{{.State.Health.Status}}|{{.State.Health.FailingStreak}}|{{len .State.Health.Log}}' "$CTN_SP")
  ST=$(echo "$SNAP" | cut -d'|' -f1)
  STRK=$(echo "$SNAP" | cut -d'|' -f2)
  LCNT=$(echo "$SNAP" | cut -d'|' -f3)
  if [ "$ST" = "starting" ] && [ "$STRK" = "0" ] && [ "$LCNT" -ge 2 ]; then
    SAW_SUPPRESSED=1
    break
  fi
  sleep 0.25
done
[ "$SAW_SUPPRESSED" -eq 1 ]

# First success during start-period transitions immediately to healthy
docker exec "$CTN_SP" touch /tmp/ready
BECAME_H=0
for _ in $(seq 1 25); do
  if [ "$(docker inspect -f '{{.State.Health.Status}}' "$CTN_SP")" = "healthy" ]; then
    BECAME_H=1
    break
  fi
  sleep 0.25
done
[ "$BECAME_H" -eq 1 ]

# Subsequent failures count immediately and trigger unhealthy BEFORE the original 12s grace window expires
docker exec "$CTN_SP" rm /tmp/ready
BECAME_U=0
for _ in $(seq 1 35); do
  if [ "$(docker inspect -f '{{.State.Health.Status}}' "$CTN_SP")" = "unhealthy" ]; then
    BECAME_U=1
    break
  fi
  sleep 0.25
done
[ "$BECAME_U" -eq 1 ]
T_UNH=$(date +%s)
ELAPSED=$((T_UNH - T_START))
[ "$ELAPSED" -lt 12 ]
docker rm -f "$CTN_SP" >/dev/null

# 2. Timeout (ExitCode -1) and reserved exit code 2
docker run -d --name "$CTN_TO" \
  --health-cmd='sleep 3' --health-interval=1s --health-timeout=1s --health-retries=1 \
  "$BASE_IMG" sleep 15 >/dev/null
TO_UNH=0
for _ in $(seq 1 25); do
  if [ "$(docker inspect -f '{{.State.Health.Status}}' "$CTN_TO")" = "unhealthy" ]; then
    TO_UNH=1
    break
  fi
  sleep 0.25
done
[ "$TO_UNH" -eq 1 ]
TO_JSON=$(docker inspect -f '{{json .State.Health}}' "$CTN_TO")
python3 - "$TO_JSON" <<'PY'
import json, sys
h = json.loads(sys.argv[1])
assert h["Status"] == "unhealthy" and h["Log"][-1]["ExitCode"] == -1, h
assert "exceeded timeout" in h["Log"][-1]["Output"].lower(), h
PY
docker rm -f "$CTN_TO" >/dev/null

docker run -d --name "$CTN_EX2" \
  --health-cmd='echo EX2_RES; exit 2' --health-interval=1s --health-retries=1 \
  "$BASE_IMG" sleep 12 >/dev/null
EX2_UNH=0
for _ in $(seq 1 20); do
  if [ "$(docker inspect -f '{{.State.Health.Status}}' "$CTN_EX2")" = "unhealthy" ]; then
    EX2_UNH=1
    break
  fi
  sleep 0.25
done
[ "$EX2_UNH" -eq 1 ]
[ "$(docker inspect -f '{{(index .State.Health.Log 0).ExitCode}}' "$CTN_EX2")" = "2" ]
docker rm -f "$CTN_EX2" >/dev/null

# 3. Probe execution context: USER, WORKDIR, image ENV vs PID 1 private shell export
cat > "$CTX_DIR/Df.ctx" <<DOCKERFILE
${SYNTAX_LINE}
FROM ${BASE_IMG}
RUN addgroup -g 10001 appgrp \
 && adduser -D -u 10001 -G appgrp appuser \
 && mkdir -p /opt/hc_${RUN_ID} \
 && chown 10001:10001 /opt/hc_${RUN_ID}
WORKDIR /opt/hc_${RUN_ID}
ENV HC_ENV=img_${RUN_ID}
USER 10001:10001
HEALTHCHECK --interval=1s --retries=1 CMD sh -c 'printf "UID=%s|PWD=%s|ENV=%s|PRIV=%s\n" "\$(id -u)" "\$(pwd)" "\$HC_ENV" "\${PID1_PRIV:-UNSET}"'
DOCKERFILE
docker build --no-cache -f "$CTX_DIR/Df.ctx" -t "$IMG_CTX" "$CTX_DIR" > "$LOG_DIR/b_ctx.log" 2>&1

docker run -d --name "$CTN_CTX" "$IMG_CTX" sh -c 'export PID1_PRIV=private_val; exec sleep 15' >/dev/null
CTX_OK=0
for _ in $(seq 1 20); do
  if [ "$(docker inspect -f '{{.State.Health.Status}}' "$CTN_CTX")" = "healthy" ]; then
    CTX_OK=1
    break
  fi
  sleep 0.25
done
[ "$CTX_OK" -eq 1 ]
CTX_OUT=$(docker inspect -f '{{(index .State.Health.Log 0).Output}}' "$CTN_CTX")
[ "$CTX_OUT" = "UID=10001|PWD=/opt/hc_${RUN_ID}|ENV=img_${RUN_ID}|PRIV=UNSET" ]
docker rm -f "$CTN_CTX" >/dev/null

# 4. Log retention cap (5 entries) and output truncation (4096 bytes + "...")
docker run -d --name "$CTN_LOG" \
  --health-cmd="awk 'BEGIN{for(i=0;i<6000;i++)printf \"A\"; print \"\"}'" \
  --health-interval=1s --health-retries=1 \
  "$BASE_IMG" sleep 20 >/dev/null
sleep 6.5
LOG_CNT=$(docker inspect -f '{{len .State.Health.Log}}' "$CTN_LOG")
OUT_STR=$(docker inspect -f '{{(index .State.Health.Log 0).Output}}' "$CTN_LOG")
[ "$LOG_CNT" -eq 5 ]
[ "${#OUT_STR}" -eq 4099 ]
echo "$OUT_STR" | grep -q '\.\.\.$'

cleanup
trap - EXIT
echo "CH14_LAB3_PASS"
```

**Expected Output:** `CH14_LAB3_PASS`, confirming suppressed failures during `start-period`, early-success `healthy` transition followed by `unhealthy` *before* `12s` expires, timeout (`-1`), reserved exit `2`, probe `USER`/`WORKDIR`/`ENV` context excluding PID 1 exports, 5-entry log retention, and 4099-character truncation.

---

### Lab 4: Application-Level Health and Troubleshooting

**Goal:** Build an internal BusyBox HTTP health endpoint (no host port publishing) returning `200 OK` (`APP_OK_${RUN_ID}`) or `503 Service Unavailable`, verify HTTP content-aware probe success, toggle `503` while PID 1 stays running, capture bounded `health_status` Docker events without subscription races, recover back to `healthy`, and verify diagnostics for wrong port/path, missing executable, and runtime `--health-cmd` override.

```bash
set -euo pipefail
RUN_ID="lab4-$(date +%s)-$$"
LAB_DIR=$(mktemp -d "/tmp/ch14-run-${RUN_ID}-XXXXXX")
LOG_DIR="$LAB_DIR/logs"
CTX_DIR="$LAB_DIR/ctx"
mkdir -p "$LOG_DIR" "$CTX_DIR"

BASE_IMG="alpine:3.20@sha256:d9e853e87e55526f6b2917df91a2115c36dd7c696a35be12163d44e6e2a4b6bc"
SYNTAX_LINE="# syntax=docker/dockerfile:1.20@sha256:26147acbda4f14c5add9946e2fd2ed543fc402884fd75146bd342a7f6271dc1d"

IMG_HTTP="ch14-lab4-${RUN_ID}:http"
IMG_BROKEN="ch14-lab4-${RUN_ID}:broken"
CTN_HTTP="ch14-lab4-${RUN_ID}-http"
CTN_MISPATH="ch14-lab4-${RUN_ID}-mispath"
CTN_NOBIN="ch14-lab4-${RUN_ID}-nobin"
CTN_OVR="ch14-lab4-${RUN_ID}-ovr"

cleanup() {
  local rc=$? cleanup_err=0
  cd /tmp || true
  for c in "$CTN_HTTP" "$CTN_MISPATH" "$CTN_NOBIN" "$CTN_OVR"; do
    if docker inspect "$c" >/dev/null 2>&1; then
      docker rm -f "$c" >/dev/null || { echo "CLEANUP_WARN: failed rm $c" >&2; cleanup_err=1; }
    fi
  done
  for img in "$IMG_HTTP" "$IMG_BROKEN"; do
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

MARKER="APP_OK_${RUN_ID}"

cat > "$CTX_DIR/respond.sh" <<EOF
#!/bin/sh
IFS= read -r REQ_LINE || REQ_LINE=""
PATH_PART=\$(printf '%s' "\$REQ_LINE" | awk '{print \$2}')
MODE=\$(cat /tmp/app_mode 2>/dev/null || echo "200")
if [ "\$PATH_PART" = "/health" ] && [ "\$MODE" = "200" ]; then
  BODY="${MARKER}"
  LEN=\$(printf '%s\n' "\$BODY" | wc -c | tr -d ' ')
  printf 'HTTP/1.1 200 OK\r\nContent-Length: %s\r\nConnection: close\r\n\r\n%s\n' "\$LEN" "\$BODY"
elif [ "\$PATH_PART" = "/health" ]; then
  printf 'HTTP/1.1 503 Service Unavailable\r\nContent-Length: 9\r\nConnection: close\r\n\r\nAPP_DOWN\n'
else
  printf 'HTTP/1.1 404 Not Found\r\nContent-Length: 10\r\nConnection: close\r\n\r\nNOT_FOUND\n'
fi
EOF

cat > "$CTX_DIR/probe.sh" <<EOF
#!/bin/sh
OUT=\$(wget -O- -T 2 http://127.0.0.1:8000/health 2>&1) || {
  printf '%s\n' "\$OUT" >&2
  exit 1
}
printf '%s\n' "\$OUT" | grep -q '^${MARKER}\$' || {
  echo "UNEXPECTED_BODY=\$OUT" >&2
  exit 1
}
printf '%s\n' "${MARKER}"
EOF
chmod 0755 "$CTX_DIR/respond.sh" "$CTX_DIR/probe.sh"

cat > "$CTX_DIR/Df.http" <<DOCKERFILE
${SYNTAX_LINE}
FROM ${BASE_IMG}
COPY --chmod=0755 respond.sh /usr/local/bin/respond.sh
COPY --chmod=0755 probe.sh /usr/local/bin/probe.sh
HEALTHCHECK --interval=1s --timeout=2s --retries=2 CMD ["/usr/local/bin/probe.sh"]
CMD ["sh", "-c", "printf '200\n' > /tmp/app_mode && exec nc -lk -p 8000 -s 127.0.0.1 -e /usr/local/bin/respond.sh"]
DOCKERFILE

cat > "$CTX_DIR/Df.broken" <<DOCKERFILE
${SYNTAX_LINE}
FROM ${BASE_IMG}
COPY --chmod=0755 respond.sh /usr/local/bin/respond.sh
COPY --chmod=0755 probe.sh /usr/local/bin/probe.sh
HEALTHCHECK --interval=1s --timeout=2s --retries=1 CMD ["/usr/bin/nonexistent_curl", "-f", "http://127.0.0.1:8000/health"]
CMD ["sh", "-c", "printf '200\n' > /tmp/app_mode && exec nc -lk -p 8000 -s 127.0.0.1 -e /usr/local/bin/respond.sh"]
DOCKERFILE

docker build --no-cache -f "$CTX_DIR/Df.http" -t "$IMG_HTTP" "$CTX_DIR" > "$LOG_DIR/b_http.log" 2>&1
docker build --no-cache -f "$CTX_DIR/Df.broken" -t "$IMG_BROKEN" "$CTX_DIR" > "$LOG_DIR/b_brk.log" 2>&1

# 1. Start HTTP app + capture bounded event window start before transitions
T_START=$(date -u +%Y-%m-%dT%H:%M:%SZ)
docker run -d --name "$CTN_HTTP" "$IMG_HTTP" >/dev/null

OK_H=0
for _ in $(seq 1 30); do
  if [ "$(docker inspect -f '{{.State.Health.Status}}' "$CTN_HTTP")" = "healthy" ]; then
    OK_H=1
    break
  fi
  sleep 0.25
done
[ "$OK_H" -eq 1 ]
docker inspect -f '{{(index .State.Health.Log 0).Output}}' "$CTN_HTTP" | grep -q "^${MARKER}$"

# 2. Switch app to HTTP 503 while PID 1 stays running -> unhealthy with 503 diagnostic in Health.Log
docker exec "$CTN_HTTP" sh -c 'printf "503\n" > /tmp/app_mode'
OK_U=0
for _ in $(seq 1 30); do
  if [ "$(docker inspect -f '{{.State.Health.Status}}' "$CTN_HTTP")" = "unhealthy" ]; then
    OK_U=1
    break
  fi
  sleep 0.25
done
[ "$OK_U" -eq 1 ]
[ "$(docker inspect -f '{{.State.Running}}' "$CTN_HTTP")" = "true" ]
LAST_OUT=$(docker inspect -f '{{json .State.Health.Log}}' "$CTN_HTTP")
python3 - "$LAST_OUT" <<'PY'
import json, sys
logs = json.loads(sys.argv[1])
assert any("503 Service Unavailable" in l["Output"] for l in logs), logs
PY

# 3. Restore HTTP 200 -> recovers to healthy; inspect bounded health_status events
docker exec "$CTN_HTTP" sh -c 'printf "200\n" > /tmp/app_mode'
OK_REC=0
for _ in $(seq 1 30); do
  if [ "$(docker inspect -f '{{.State.Health.Status}}' "$CTN_HTTP")" = "healthy" ]; then
    OK_REC=1
    break
  fi
  sleep 0.25
done
[ "$OK_REC" -eq 1 ]

T_END=$(python3 -c 'import datetime; print((datetime.datetime.now(datetime.timezone.utc)+datetime.timedelta(seconds=2)).strftime("%Y-%m-%dT%H:%M:%SZ"))')
EV_OUT=$(docker events --since "$T_START" --until "$T_END" --filter "container=${CTN_HTTP}" --filter "event=health_status" --format '{{.Action}}')
echo "$EV_OUT" | grep -q '^health_status: unhealthy$'
echo "$EV_OUT" | grep -q '^health_status: healthy$'

# 4. Wrong endpoint (/wrong -> 404) & missing probe executable (/usr/bin/nonexistent_curl)
docker run -d --name "$CTN_MISPATH" --health-cmd='wget -O- -T 2 http://127.0.0.1:8000/wrong 2>&1' --health-interval=1s --health-retries=1 "$IMG_HTTP" >/dev/null
docker run -d --name "$CTN_NOBIN" "$IMG_BROKEN" >/dev/null

for c in "$CTN_MISPATH" "$CTN_NOBIN"; do
  WAIT_U=0
  for _ in $(seq 1 25); do
    if [ "$(docker inspect -f '{{.State.Health.Status}}' "$c")" = "unhealthy" ]; then
      WAIT_U=1
      break
    fi
    sleep 0.25
  done
  [ "$WAIT_U" -eq 1 ]
done
docker inspect -f '{{(index .State.Health.Log 0).Output}}' "$CTN_MISPATH" | grep -q '404 Not Found'
docker inspect -f '{{(index .State.Health.Log 0).Output}}' "$CTN_NOBIN" | grep -qiE 'not found|no such file'

# 5. Runtime --health-cmd override rescues broken-probe image without rebuilding
docker run -d --name "$CTN_OVR" --health-cmd='/usr/local/bin/probe.sh' --health-interval=1s --health-retries=2 "$IMG_BROKEN" >/dev/null
OVR_H=0
for _ in $(seq 1 30); do
  if [ "$(docker inspect -f '{{.State.Health.Status}}' "$CTN_OVR")" = "healthy" ]; then
    OVR_H=1
    break
  fi
  sleep 0.25
done
[ "$OVR_H" -eq 1 ]

cleanup
trap - EXIT
echo "CH14_LAB4_PASS"
```

**Expected Output:** `CH14_LAB4_PASS`, verifying HTTP response-content probing, `503` unhealthy diagnostics in `.State.Health.Log` while PID 1 stays running, recovery to `healthy`, bounded `health_status` events, `404` & missing-executable diagnostics, and runtime `--health-cmd` recovery.

---

## 7. Troubleshooting and Diagnostic Workflow

### 7.1 Healthcheck Troubleshooting Decision Tree

```mermaid
flowchart TD
    PRB["Unexpected Container Health Behavior"] --> CFG{"Check docker inspect .State.Health"}
    CFG -->|"Health is null"| NON["No HEALTHCHECK in image or --no-healthcheck set<br/>Add HEALTHCHECK in Dockerfile or --health-cmd at run"]
    CFG -->|"Status is starting too long or flips unhealthy early"| TIM{"Check start-period, interval, and logs"}
    TIM -->|"Fails before app initializes"| SP["Increase --start-period and tune --start-interval<br/>Ensure no premature early success ends grace state"]
    TIM -->|"ExitCode is -1 in Health.Log"| TO["Probe exceeded --timeout<br/>Increase --timeout or simplify expensive probe"]

    CFG -->|"Status is unhealthy with non-zero ExitCode"| LOG{"Inspect .State.Health.Log Output"}
    LOG -->|"not found or no such file"| BIN["Missing curl/wget or wrong exec path<br/>Use available binary or install static probe"]
    LOG -->|"Connection refused, 404, or 503"| APP["App crashed, wrong port/path, or degraded<br/>Check docker logs, listening port, and app health logic"]
    LOG -->|"Unhealthy container did not restart"| RST["Standalone --restart reacts to PID 1 exit only<br/>Use Swarm/Kubernetes livenessProbe if auto-restart needed"]
```

### 7.2 `HEALTHCHECK` Diagnostic Reference Table

| Symptom | Root Cause | Verification Command | Remediation |
| :--- | :--- | :--- | :--- |
| **`docker inspect .State.Health` is `null`** | Base image has no `HEALTHCHECK`, `HEALTHCHECK NONE`, or `--no-healthcheck` | `docker image inspect -f '{{json .Config.Healthcheck}}' <img>` | Add `HEALTHCHECK` in final stage or pass `--health-cmd` at `docker run` |
| **`unhealthy` with `not found` / `no such file`** | Probe invokes `curl` or shell not present in minimal image | `docker inspect -f '{{json .State.Health.Log}}' <ctn>` | Use an available tool (`wget`, language stdlib, static binary) and exec form |
| **`unhealthy` with `ExitCode: -1`** | Probe took longer than `--timeout` | `docker inspect -f '{{(index .State.Health.Log 0).Output}}' <ctn>` | Raise `--timeout` or make the health endpoint fast and local |
| **Marked `unhealthy` before expected slow startup completes** | Early transient success moved `starting` -> `healthy`, or `--start-period` too short | `docker inspect -f '{{json .State.Health.Log}}' <ctn>` | Ensure endpoint returns non-`0` until truly ready; size `--start-period` & `--retries` |
| **Probe fails seeing env var set by entrypoint** | Probe runs in `Config.Env`, not PID 1's private shell exports | Compare `Config.Env` vs probe output in `Health.Log` | Set shared config via `ENV` / `-e` or read a shared state file |
| **Container stays `Up (unhealthy)` with `RestartCount: 0`** | Standalone `--restart` policies ignore health status | `docker inspect -f '{{.RestartCount}}\|{{.State.Health.Status}}' <ctn>` | Use Swarm or Kubernetes `livenessProbe` for automated replacement |

---

## 8. Architectural Knowledge Checks

### Check 1: Unhealthy Container Under Standalone `--restart=unless-stopped`
**Scenario:** A production API runs on a single Docker host with `docker run -d --restart=unless-stopped ...`. The image specifies `HEALTHCHECK --interval=10s --retries=3 CMD curl -f http://localhost:8000/health || exit 1`, yet uses a slim image where `curl` was omitted. `docker ps` reports `Up 2 hours (unhealthy)` with `RestartCount: 0`.

**Question:** Why did the probe fail, and why did `--restart=unless-stopped` never restart the container?

<details>
<summary>Expected Reasoning, Correct Answer, and Common Misconception</summary>

- **Expected Reasoning:** Separate missing probe binary diagnostics from standalone Docker restart-policy triggers (PID 1 exit vs. health status).
- **Correct Answer:** First, `curl` is missing inside the container, so every probe exits non-zero (`not found`) even if the API works—switch to an installed client or static health binary. Second, standalone Docker `--restart` policies only restart a container when its **primary PID 1 process exits**; becoming `unhealthy` updates `.State.Health.Status` and emits `health_status` events without restarting the container (`RestartCount` stays `0`).
- **Common Misconception:** Assuming `--restart=unless-stopped` or `--restart=always` automatically restarts `unhealthy` standalone containers.

</details>

---

### Check 2: Early Probe Success Inside `--start-period`
**Scenario:** A Java service takes 45 seconds to warm caches, so the Dockerfile sets `--start-period=60s --start-interval=2s --interval=5s --retries=2`. At `t = 6s`, the HTTP server briefly answers `200 OK` while still warming an internal queue, then pauses for 12 seconds (`503` on the next two checks at `t = 11s` and `t = 16s`). Operators are surprised when `docker ps` marks it `unhealthy` at `t = 16s`—long before `60s` elapsed.

**Question:** Why did two failures at `11s` and `16s` mark the container `unhealthy` even though `--start-period=60s` had not finished?

<details>
<summary>Expected Reasoning, Correct Answer, and Common Misconception</summary>

- **Expected Reasoning:** Apply Docker's exact grace-period transition rule: failure suppression applies only while `starting`; first success transitions to `healthy`, after which failures count immediately.
- **Correct Answer:** Once the probe returned exit `0` at `t = 6s`, Docker transitioned the container from `starting` to `healthy`. From that point forward, failure counting (`--retries=2` at `--interval=5s`) became active even though `t < 60s`. Make the health endpoint return non-`0` until initialization is truly complete so premature `200 OK` responses do not leave `starting` early.
- **Common Misconception:** Believing `--start-period=60s` suppresses *all* failures for the entire 60-second wall-clock window even after a probe succeeds.

</details>

---

### Check 3: Over-Coupled External Dependency Checks & Secret Leaks
**Scenario:** An API's `/health` handler runs a full `SELECT` join against a shared external database and logs the database connection URI on error. When the database experiences a 10-second failover, every healthy API container fails `HEALTHCHECK` (`--timeout=2s --retries=1`), causing an upstream orchestrator to terminate and restart all API replicas simultaneously—and operators later discover DB credentials inside `docker inspect .State.Health.Log`.

**Question:** What two architectural mistakes caused the outage and credential exposure?

<details>
<summary>Expected Reasoning, Correct Answer, and Common Misconception</summary>

- **Expected Reasoning:** Separate local process liveness from external dependency availability, and recognize `.State.Health.Log` inspectability.
- **Correct Answer:** First, coupling container liveness/health to an external dependency turned a brief DB failover into a fleet-wide restart storm; keep liveness probes local and fast, and handle transient DB drops with readiness signals or client retries. Second, probe stdout/stderr (`4096` bytes max) is stored verbatim in `.State.Health.Log`—never print connection strings, tokens, or secrets in probe commands or output.
- **Common Misconception:** Thinking every `HEALTHCHECK` should test every downstream dependency, or treating probe stdout/stderr as ephemeral logs outside `docker inspect`.

</details>

---

### Check 4: Moving From Dockerfile `HEALTHCHECK` to Kubernetes
**Scenario:** A Dockerfile defines `HEALTHCHECK --interval=10s --timeout=3s --start-period=30s --retries=3 CMD wget -qO- http://127.0.0.1:8080/health`. An engineer deploys the image in a Kubernetes `Deployment` without any `startupProbe`, `readinessProbe`, or `livenessProbe` fields, expecting Kubernetes to withhold Service traffic during startup and restart deadlocked Pods.

**Question:** Why does Kubernetes not enforce the Dockerfile `HEALTHCHECK`, and how should those behaviors map to Kubernetes probes?

<details>
<summary>Expected Reasoning, Correct Answer, and Common Misconception</summary>

- **Expected Reasoning:** Distinguish Docker's `Config.Healthcheck` extension from Kubernetes Pod probe definitions (`startupProbe`, `readinessProbe`, `livenessProbe`).
- **Correct Answer:** Kubernetes does **not** read or translate Dockerfile `HEALTHCHECK` into kubelet probes. Configure **`startupProbe`** for slow initialization, **`readinessProbe`** to remove unready Pods from Service EndpointSlices without killing them, and **`livenessProbe`** to trigger container restarts on deadlocks.
- **Common Misconception:** Assuming Dockerfile `HEALTHCHECK` automatically configures Kubernetes liveness and readiness behavior.

</details>

---

## 9. Engineering Takeaways and Transition to Shell Form vs. Exec Form

### Production `HEALTHCHECK` Engineering Checklist

1. **Test Application Health, Not Just PID Existence:** Validate real local protocol/HTTP responses with binaries actually installed in the final image, keeping probes cheap, bounded (`--timeout`), and secret-free.
2. **Tune Grace and Retry Windows Intentionally:** Use `--start-period` and `--start-interval` (`25.0+`) for slow boots, ensure endpoints do not return `0` prematurely during initialization, and allow enough `--retries` to ride out brief GC or scheduling jitter.
3. **Understand Standalone vs. Orchestrator Semantics:** Standalone Docker reports `.State.Health` and `health_status` events without restarting unhealthy containers; use Compose `service_healthy` for startup order, Swarm for task replacement, or explicit Kubernetes `startupProbe`/`readinessProbe`/`livenessProbe`.
4. **Watch Probe Execution Context:** Probes run in `Config.Env` under image `USER` and `WORKDIR`—not PID 1's private shell exports—and write up to 5 truncated log records in `.State.Health.Log`.

### Cross-References & Next Chapter

- **Next Topic:** Proceed to [Chapter 15: Shell Form vs. Exec Form](15-shell-vs-exec-form.md) to examine how `/bin/sh -c` wrapping vs. direct `exec` affects signal delivery (`SIGTERM`), PID 1 behavior, and `$VAR` expansion across `RUN`, `CMD`, `ENTRYPOINT`, and `HEALTHCHECK`.
- **Related Deep-Dive Chapters:**
  - [Chapter 06 (`CMD`)](06-cmd-instruction.md), [Chapter 07 (`ENTRYPOINT`)](07-entrypoint-instruction.md), [Chapter 08 (`ENV`)](08-env-instruction.md), [Chapter 10 (`USER`)](10-user-instruction.md), [Chapter 11 (`LABEL`)](11-label-instruction.md) & [Chapter 12 (`EXPOSE`)](12-expose-instruction.md)
  - [Chapter 19 (`Image Inspection`)](19-image-inspection.md), [Chapter 26 (`Container Lifecycle`)](26-container-lifecycle.md), [Chapter 27 (`OCI Image Specification`)](27-oci-image-specification.md) & [Chapter 35 (`Production Checklist`)](35-production-docker-checklist.md)
