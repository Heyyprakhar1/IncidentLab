# ENV Explained: Build Substitution, Configuration Persistence, Precedence, and Runtime Hygiene

---

## 1. ENV — Overview and Mental Model

### 1.1 Image-Persisted Environment Configuration

The `ENV` instruction writes persistent `KEY=value` entries into the image's configuration (`Config.Env` in Docker inspect; `config.Env` in the [OCI Image Specification](https://github.com/opencontainers/image-spec/blob/main/config.md)). Unlike an ordinary shell variable (`FOO=bar`) or `export FOO=bar` executed inside a single `RUN` shell—which vanishes when that `RUN` step exits—`ENV` fulfills **two** roles simultaneously:

1. **Build-Time Availability:** Subsequent Dockerfile instructions and `RUN` build steps in the same stage (and stages derived from it via `FROM`) read the variable during image construction.
2. **Runtime Persistence:** Every container launched from the image inherits those `Config.Env` entries into PID 1 (unless overridden at container creation or `exec` time), and `docker build` records an `"empty_layer": true` entry in `history` without writing a filesystem diff tarball layer.

```dockerfile
# syntax=docker/dockerfile:1.20
FROM alpine:3.20

# Modern KEY=value syntax (recommended); persists into Config.Env and build steps
ENV APP_HOME="/opt/app" \
    LOG_LEVEL="info"

WORKDIR $APP_HOME
```

### 1.2 Syntax Forms, Multi-Key Assignment, Quoting, and Escaping

Per the [Dockerfile `ENV` reference](https://docs.docker.com/reference/dockerfile/#env):

- **Modern `ENV KEY=value` Syntax:** Supports setting one or multiple keys per `ENV` instruction (`ENV A=1 B=2` or backslash-continued lines). Double quotes preserve whitespace (`ENV MSG="hello world"`), and backslashes escape literal characters (`\$VAR` writes literal `$VAR`, `\"` writes a literal quote). Notice that **leading spaces inside multiline quoted strings are retained**, so trim indentation carefully.
- **Legacy `ENV KEY value` Syntax (Deprecated):** Treats the first space as key/value separator and binds only **one** variable per line (including leading spaces on continuation lines). Under `docker/dockerfile:1.20` (`BuildKit v0.26.2`), this emits build check warning `LegacyKeyValueFormat`. Always use `ENV KEY=value`.

### 1.3 Comparing Shell Variables, `RUN export`, `ARG`, and `ENV`

| Mechanism | Build-Time Visibility | Persisted in `Config.Env` | Runtime Visibility | Typical Use Case |
| :--- | :--- | :--- | :--- | :--- |
| **Unexported `VAR=1` in `RUN`** | Current subshell only | No | No | Temporary script calculations inside one `RUN` |
| **`export VAR=1` in `RUN`** | Current `RUN` process tree only | No | No | Passing env to child build tools within one `RUN` step |
| **`ARG VAR=1`** | Build stage scope ([Ch 09](09-arg-instruction.md)) | No | No (unless promoted via `ENV`) | Build versions, mirrors, platform selectors |
| **`ENV VAR=1`** | Build stage + derived stages | **Yes** (`"empty_layer": true`) | **Yes** (overrideable at runtime) | Non-sensitive defaults, paths (`PATH`), locales, runtime toggles |

---

## 2. Visual Configuration and Environment Lifecycle

Separating Dockerfile substitution, OCI `Config.Env` persistence, BuildKit cache inputs, runtime override precedence, and process-local state resolves most environment bugs quickly:

![Docker ENV Configuration, Build Scope, Precedence, and Runtime Lifecycle](assets/env/env-configuration-and-runtime-lifecycle.svg)

```mermaid
flowchart TD
    DEC["Dockerfile ENV and ARG<br/>Same-line ENV reads prior state"] --> SUB{"Where is variable used?"}
    SUB -->|"WORKDIR, COPY, ENV, USER, LABEL"| FE["Dockerfile frontend substitutes<br/>using VAR and brace modifiers"]
    SUB -->|"RUN step"| RUNSH["Build step receives active ENV<br/>RUN export dies when step finishes"]

    DEC --> CFG["OCI Image Config.Env<br/>empty_layer=true metadata"]
    CFG --> BK["BuildKit Cache Key<br/>Changed ENV invalidates later RUN"]

    CFG --> RT{"Container Creation Override?"}
    RT -->|"No override"| BASEENV["Inherit Config.Env defaults"]
    RT -->|"env-file / -e K=V / -e HOST_K"| OVR["Precedence: last -e wins over env-file<br/>Unset host var stays unset"]
    RT -->|"Compose or K8s"| ORCH["Compose: run -e over env/env_file over Image<br/>K8s: env over later envFrom over Image"]

    BASEENV --> PROC["PID 1 inherits container env<br/>Child processes inherit PID 1 env"]
    OVR --> PROC
    ORCH --> PROC

    PROC --> EXECCHK{"docker exec later?"}
    EXECCHK -->|"Yes"| CREENV["Reads container creation env plus exec -e<br/>Does NOT see PID 1 runtime exports"]
```

---

## 3. Syntax, Expansion, and Variable Scope

### 3.1 Frontend Variable Replacement vs. Runtime Shell Expansion

Environment handling crosses two distinct layers that engineers routinely confuse:

1. **Dockerfile Frontend Replacement:** Per [Dockerfile Environment Replacement docs](https://docs.docker.com/reference/dockerfile/#environment-replacement), the Dockerfile frontend performs `$VAR` and `${VAR}` substitution specifically on `ADD`, `COPY`, `ENV`, `EXPOSE`, `FROM`, `LABEL`, `STOPSIGNAL`, `USER`, `VOLUME`, `WORKDIR`, and `ONBUILD`. Supported bash-like brace modifiers include `${VAR:-word}` (substitute `word` if unset or empty), `${VAR-word}` (only if unset), `${VAR:+word}` (substitute `word` if set and non-empty), `${VAR+word}`, and simple prefix/suffix/pattern replacements—**not** general POSIX command execution (`$(...)`) or arbitrary shell scripts.
2. **Command-Line Shell Execution (`RUN`, `CMD`, `ENTRYPOINT`):**
   - **Exec Form (`CMD ["/bin/echo", "$APP_ENV"]`):** No shell runs automatically; `"/bin/echo"` prints literal `"$APP_ENV"`. (Compiled binaries reading `os.Getenv("APP_ENV")` / `getenv()` directly still receive the environment variable cleanly without needing a shell!)
   - **Shell Form (`RUN echo "$APP_ENV"` / `CMD echo "$APP_ENV"`):** Launches `/bin/sh -c` (or active `SHELL`), so the shell expands runtime `$APP_ENV`. *(See [Chapter 06 §3.1](06-cmd-instruction.md) and [Chapter 15 (`Shell vs. Exec Form`)](15-shell-vs-exec-form.md).)*

### 3.2 Same-Instruction Evaluation vs. Consecutive `ENV` Instructions

On `docker/dockerfile:1.20` (`BuildKit v0.26.2`), all right-hand expressions inside a single `ENV` instruction evaluate against the environment state **prior to that instruction**:

```dockerfile
ENV A=old
ENV A=new B=$A
ENV C=$A
```

- First line sets `A=old`.
- Second line evaluates `$A` **before** `A=new` takes effect—resulting in `A=new` and **`B=old`**!
- Third line evaluates `$A` against the updated environment—resulting in **`C=new`**.

When later variables depend on an assignment made earlier, place them in a separate `ENV` line.

### 3.3 Shell Export Isolation, Child Inheritance, and `docker exec` Boundaries

- **Why `RUN export` Does Not Persist:** Every `RUN` instruction launches an ephemeral build container (`ExecOp`) that exits when its process finishes. Exporting variables (`export JAVA_HOME=/opt/jdk`) changes only that process's kernel environment block and vanishes immediately on exit; subsequent `RUN` steps and `Config.Env` never see it.
- **Process Inheritance Inside Containers:** PID 1 receives the container's initial environment array (`Config.Env` plus runtime overrides) and passes copies down to every forked child process.
- **Container Configuration vs. Process-Local Mutations (`docker exec`):** If PID 1 dynamically runs `export LOCAL_ONLY=1` or mutates an environment variable in memory at runtime, **only PID 1 and children spawned by PID 1 see that mutation**. A separate `docker exec` session attaches to the container's runtime namespace using the **container-creation environment** (configured at `docker create`/`docker run`) plus any `docker exec -e` overrides—never PID 1's subsequent in-memory exports.

---

## 4. Inheritance, ARG Interaction, and Runtime Precedence

### 4.1 Base Inheritance and Multi-Stage Build Scoping

- **Base Image Inheritance:** `FROM alpine:3.20` inherits `PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin` automatically. When modifying `PATH`, always preserve existing entries (`ENV PATH="/opt/bin:${PATH}"`) so standard utilities keep working.
- **Multi-Stage Isolation:** Each independent `FROM <image>` stage resets `Config.Env` back to that new stage's base image (discarding `ENV` declared in earlier unrelated builder stages). Conversely, a stage derived via `FROM builder AS final` inherits all `Config.Env` entries accumulated in `builder`.

### 4.2 `ENV` vs. `ARG` Precedence and Promotion

Although detailed `ARG` scoping belongs to [Chapter 09 (`ARG`)](09-arg-instruction.md), three `ENV`–`ARG` boundaries matter here:

1. **ARG-to-ENV Promotion:** `ARG` never persists into `Config.Env`. To retain a `--build-arg` into runtime containers, promote it explicitly (`ARG BUILD_VER=1.0` followed by `ENV APP_VER=$BUILD_VER`).
2. **`ARG` Declared Before `ENV`:** `ENV` overwrites an earlier `ARG` of the same name (`ARG X=a` then `ENV X=b` with `--build-arg X=cli` yields `X=b` in both `RUN` and `Config.Env`).
3. **`ARG` Re-Declared After `ENV` (`docker/dockerfile:1.20` behavior):** Declaring `ARG P2=arg_after` *after* `ENV P2=env_def` leaves `Config.Env` at `P2=env_def` (since `ARG` never writes `Config.Env`), yet subsequent `RUN` steps see the post-`ENV` `ARG` value (`arg_after` or `--build-arg P2=cli2`). Avoid reusing the exact same name across `ARG` and `ENV` unless deliberately promoting via a distinct name.

### 4.3 Empty vs. Unset Values and Docker CLI Precedence

At runtime (`docker run` / `docker create`), Docker evaluates flags in explicit precedence without modifying or rebuilding the image:

1. **CLI `-e KEY=val` / `--env KEY=val`:** Highest CLI precedence. Repeating `-e K=first -e K=second` applies **last-one-wins** (`K=second`), overriding both `--env-file` and image `Config.Env`.
2. **`--env-file <path>`:** Overrides image `Config.Env`, evaluated before explicit `-e` flags (if multiple `--env-file` options are given, later files override earlier ones). Key-only lines (`HOST_KEY`) forward host values when set/empty; `KEY=` defines an explicit empty value; lines starting with `#` are comments.
3. **Host Environment Forwarding (`-e HOST_KEY` without `=`):** Locally verified across three states:
   - Set on host (`HOST_SET=host_val`) -> container receives `HOST_SET=host_val`.
   - Set empty on host (`HOST_EMPTY=""`) -> container receives `HOST_EMPTY=""` (defined empty).
   - **Genuinely unset on host** (`unset HOST_UNSET`) -> remains **completely unset** inside the container (not coerced to `""`!), matching `${VAR+set}` false and differing critically from explicit `-e K=""`.

### 4.4 Docker Compose and Kubernetes Integration (Documented Semantics)

*(The summaries below reflect official [Compose Environment Precedence](https://docs.docker.com/compose/how-tos/environment-variables/env-environment-variables/) and [Kubernetes Container Env Docs](https://kubernetes.io/docs/tasks/inject-data-application/define-environment-variable-container/); Compose and Kubernetes execution tests were not run locally.)*

| Orchestrator Source | Precedence (Highest -> Lowest) | Interpolation vs. Container Injection & Key Rules |
| :--- | :--- | :--- |
| **Docker Compose** | `docker compose run -e` > values in `environment`/`env_file` interpolated from shell/CLI `--env-file`/`.env` > literal `environment:` > `env_file:` (later files override earlier) > Dockerfile `ENV` | Project `.env` (or CLI `--env-file`) performs **Compose YAML substitution** (`${VAR}`) before rendering `compose.yaml`; service `env_file:` injects variables **directly into the container environment**. |
| **Kubernetes Pod** | Explicit container `env` / `env[].valueFrom` (`ConfigMapKeyRef`/`SecretKeyRef`) > later `envFrom` entries (`ConfigMapRef`/`SecretRef`) > earlier `envFrom` entries > image `Config.Env` | `env` overrides any duplicate key imported by `envFrom`; `envFrom` merges later entries over earlier entries on duplicate keys. |

---

## 5. Build Cache, Production Configuration, and Security

### 5.1 OCI Metadata, Config Identity, and BuildKit Cache Invalidation

- **OCI Image Structure vs. Diff Layers:** Adding `ENV` writes a `"KEY=val"` string into `config.Env` and appends an `"empty_layer": true` record to `history`, leaving `rootfs.diff_ids` (filesystem tar layer digests) unchanged while mutating the image config digest (`ID`). Note that identical source builds do not guarantee identical image sizes or byte-for-byte archive exports across different platforms, build metadata/provenance settings, or exporter formats (for example, modern Docker `save` archives may bundle OCI `index.json`/`blobs/` alongside `manifest.json`).
- **BuildKit `RUN` Cache Coupling (`docker/dockerfile:1.20` on `BuildKit v0.26.2`):** Because BuildKit incorporates effective environment variables into each downstream `ExecOp` cache lookup key:
  - Changing an `ENV` placed **above** an expensive `RUN` invalidates that `RUN` and everything downstream of it (`DONE`), even though `ENV` added zero filesystem diff tar layers!
  - Placing volatile `ENV` settings (`BUILD_SHA`, runtime log defaults) **below** stable package/dependency `RUN` layers lets upstream `RUN` vertices stay `CACHED`. *(Exact cache behavior depends on builder implementation and cache exporter configuration; see [Chapter 21 (`Layer Caching`)](21-layer-caching-internals.md).)*

### 5.2 Immutable Images, Secret Hygiene, and Fail-Fast Configuration

- **One Image Across Environments:** Bake sensible non-sensitive defaults into `ENV` (`APP_ENV=production`, `APP_PORT=8080`), inject environment-specific overrides via `-e`, `--env-file`, Compose, or ConfigMaps without rebuilding images, and enforce required vars cleanly inside your entrypoint (`: "${APP_PORT:?must be set}"`) **without echoing sensitive values to stdout/stderr**. *(See [Chapter 07 §4](07-entrypoint-instruction.md).)*
- **Never Embed Credentials in `ENV` or `ARG`:** Even with synthetic credentials, values written via `ENV` remain readable in `docker image inspect`, `docker container inspect`, and `docker history`. Overriding `-e SYNTH_TOKEN=safe` at runtime hides it from that one container's process tree, **not** from the underlying image manifest/config/history!
- **Safer Alternatives and Boundaries:**
  - **Build-Time Secrets:** Use BuildKit `RUN --mount=type=secret,id=...,target=...` ([Chapter 05 §5](05-run-instruction.md)) so build secrets never enter `Config.Env` or image history—remembering that secret mounts do not automatically stop a build script from accidentally copying or printing a secret into a filesystem layer or build log.
  - **Runtime Secret Delivery:** Supply runtime credentials via orchestrator secret mounts (`Secret` volumes, Docker Swarm secrets) or strictly scoped runtime env/files, enforcing least-privilege Linux permissions, non-root `USER`, and restricted inspect/exec RBAC because container processes can inspect `/proc/<pid>/environ` and readable secret files ([Chapter 23 (`Container Security`)](23-container-security.md)).
  - **If an `ENV` Secret Was Committed to an Image:** Removing `ENV` and overriding at runtime is insufficient if old digests remain in caches or registries—remove the secret from source, **rebuild and replace** every compromised image artifact, and **rotate the exposed credential**.

---

## 6. Hands-on Engineering Laboratories

All four labs run sequentially under `bash -euo pipefail`, pin `alpine:3.20@sha256:d9e853e87e55526f6b2917df91a2115c36dd7c696a35be12163d44e6e2a4b6bc` and `# syntax=docker/dockerfile:1.20@sha256:26147acbda4f14c5add9946e2fd2ed543fc402884fd75146bd342a7f6271dc1d`, enforce a `>= 2.5 GiB` root filesystem floor, isolate fixtures in `/tmp`, preserve original failure exit codes in `cleanup()`, and clean up exact temporary resources.

### Lab 1: ENV Persistence, Syntax, Substitution, and Scope Boundaries

**Goal:** Verify `Config.Env` persistence, deprecated `LegacyKeyValueFormat` warning vs. modern multi-key quoting, same-instruction vs. consecutive `ENV` evaluation (`ENV A=old` -> `ENV A=new B=$A` -> `ENV C=$A`), frontend substitution modifiers in `WORKDIR`/`COPY`/`ENV`, shell vs. exec `$VAR` expansion, child process inheritance, and `RUN export` isolation.

```bash
set -euo pipefail
RUN_ID="lab1-$(date +%s)-$$"
LAB_DIR=$(mktemp -d "/tmp/ch08-run-${RUN_ID}-XXXXXX")
LOG_DIR="$LAB_DIR/logs"
CTX_DIR="$LAB_DIR/ctx"
mkdir -p "$LOG_DIR" "$CTX_DIR"

BASE_IMG="alpine:3.20@sha256:d9e853e87e55526f6b2917df91a2115c36dd7c696a35be12163d44e6e2a4b6bc"
SYNTAX_LINE="# syntax=docker/dockerfile:1.20@sha256:26147acbda4f14c5add9946e2fd2ed543fc402884fd75146bd342a7f6271dc1d"

IMG_EX="ch08-lab1-ex-${RUN_ID}:v1"
IMG_SH="ch08-lab1-sh-${RUN_ID}:v1"

cleanup() {
  local rc=$? cleanup_err=0
  cd /tmp || true
  for img in "$IMG_EX" "$IMG_SH"; do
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

printf 'asset-%s\n' "$RUN_ID" > "$CTX_DIR/data.txt"

cat > "$CTX_DIR/Dockerfile.ex" <<DOCKERFILE
${SYNTAX_LINE}
FROM ${BASE_IMG}
ENV LEG_KEY leg_val_${RUN_ID}
ENV A=old_${RUN_ID}
ENV A=new_${RUN_ID} B=\$A
ENV C=\$A
ENV APP_HOME="/opt/ch08_${RUN_ID}" EMPTY_K=""
ENV DEF_UNSET=\${NOTSET_X:-fb_unset} DEF_EMPTY=\${EMPTY_K:-fb_empty} ALT_SET=\${A:+alt_yes} ALT_UNSET=\${NOTSET_X:+alt_no}
WORKDIR \$APP_HOME
COPY data.txt \$APP_HOME/data.txt
RUN export EPHEM=lost_val && printf 'STEP1=%s\n' "\$EPHEM" > /step1.out
RUN printf 'STEP2=%s|C=%s|PWD=%s\n' "\${EPHEM:-MISSING}" "\$C" "\$(pwd)" > /step2.out
CMD ["/bin/echo", "\$C"]
DOCKERFILE

cat > "$CTX_DIR/Dockerfile.sh" <<DOCKERFILE
${SYNTAX_LINE}
FROM ${BASE_IMG}
ENV C=runtime_sh_${RUN_ID}
CMD printf 'SH_C=%s\n' "\$C"
DOCKERFILE

docker build --no-cache --progress=plain -f "$CTX_DIR/Dockerfile.ex" -t "$IMG_EX" "$CTX_DIR" > "$LOG_DIR/ex.log" 2>&1
docker build --no-cache -q -f "$CTX_DIR/Dockerfile.sh" -t "$IMG_SH" "$CTX_DIR" >/dev/null

# 1. Verify deprecated LegacyKeyValueFormat warning emitted for legacy ENV syntax
grep -q "LegacyKeyValueFormat" "$LOG_DIR/ex.log"

# 2. Verify Config.Env values including same-line A/B vs consecutive C and frontend modifiers
CFG_ENV=$(docker image inspect -f '{{range .Config.Env}}{{println .}}{{end}}' "$IMG_EX")
echo "$CFG_ENV" | grep -qx "LEG_KEY=leg_val_${RUN_ID}"
echo "$CFG_ENV" | grep -qx "A=new_${RUN_ID}"
echo "$CFG_ENV" | grep -qx "B=old_${RUN_ID}"
echo "$CFG_ENV" | grep -qx "C=new_${RUN_ID}"
echo "$CFG_ENV" | grep -qx "EMPTY_K="
echo "$CFG_ENV" | grep -qx "DEF_UNSET=fb_unset"
echo "$CFG_ENV" | grep -qx "DEF_EMPTY=fb_empty"
echo "$CFG_ENV" | grep -qx "ALT_SET=alt_yes"
echo "$CFG_ENV" | grep -qx "ALT_UNSET="

# 3. Verify WORKDIR + COPY resolution, RUN export isolation, child inheritance, and exec vs shell expansion
[ "$(docker run --rm --entrypoint /bin/cat "$IMG_EX" "/opt/ch08_${RUN_ID}/data.txt")" = "asset-${RUN_ID}" ]
[ "$(docker run --rm --entrypoint /bin/cat "$IMG_EX" /step1.out)" = "STEP1=lost_val" ]
[ "$(docker run --rm --entrypoint /bin/cat "$IMG_EX" /step2.out)" = "STEP2=MISSING|C=new_${RUN_ID}|PWD=/opt/ch08_${RUN_ID}" ]
[ "$(docker run --rm "$IMG_EX")" = '$C' ]
[ "$(docker run --rm --entrypoint /bin/sh "$IMG_EX" -c 'sh -c "printenv C"')" = "new_${RUN_ID}" ]
[ "$(docker run --rm "$IMG_SH")" = "SH_C=runtime_sh_${RUN_ID}" ]

echo "CH08_LAB1_PASS"
```

### Lab 2: Inheritance, Multi-Stage Scope, `ARG` Interaction, Precedence, and `exec` Boundary

**Goal:** Verify base `PATH` inheritance, independent vs. derived stage `ENV`, `ARG -> ENV` promotion, `ARG` vs. `ENV` ordering difference (build step vs. persisted `Config.Env`), runtime precedence (`-e` last-wins > `--env-file` > image `Config.Env`), genuine unset vs. explicit empty forwarding, and `docker exec` seeing container creation env rather than PID 1's later exports.

```bash
set -euo pipefail
RUN_ID="lab2-$(date +%s)-$$"
LAB_DIR=$(mktemp -d "/tmp/ch08-run-${RUN_ID}-XXXXXX")
LOG_DIR="$LAB_DIR/logs"
CTX_DIR="$LAB_DIR/ctx"
mkdir -p "$LOG_DIR" "$CTX_DIR"

BASE_IMG="alpine:3.20@sha256:d9e853e87e55526f6b2917df91a2115c36dd7c696a35be12163d44e6e2a4b6bc"
SYNTAX_LINE="# syntax=docker/dockerfile:1.20@sha256:26147acbda4f14c5add9946e2fd2ed543fc402884fd75146bd342a7f6271dc1d"

IMG_FINAL="ch08-lab2-final-${RUN_ID}:v1"
IMG_IND="ch08-lab2-ind-${RUN_ID}:v1"
CTR_EXEC="ch08-lab2-exec-${RUN_ID}"

cleanup() {
  local rc=$? cleanup_err=0
  cd /tmp || true
  if docker container inspect "$CTR_EXEC" >/dev/null 2>&1; then
    docker rm -f "$CTR_EXEC" >/dev/null || { echo "CLEANUP_WARN: failed rm container $CTR_EXEC" >&2; cleanup_err=1; }
  fi
  for img in "$IMG_FINAL" "$IMG_IND"; do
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

cat > "$CTX_DIR/Dockerfile" <<DOCKERFILE
${SYNTAX_LINE}
FROM ${BASE_IMG} AS base_stage
ENV PATH="/opt/tools:\${PATH}" STAGE_TAG="from_base_${RUN_ID}" OVERRIDE_ME="parent_val"

FROM ${BASE_IMG} AS independent_stage
ENV IND_ONLY="ind_${RUN_ID}"

FROM base_stage AS final_stage
ARG PROM=def_prom
ENV OUT_PROM=\$PROM OVERRIDE_ME="child_val"
ARG P1=arg1_def
ENV P1=env1_ovr
ENV P2=env2_def
ARG P2=arg2_after
RUN printf 'RUN|P1=%s|P2=%s|PROM=%s\n' "\$P1" "\$P2" "\$PROM" > /build_arg_env.out
DOCKERFILE

docker build --no-cache -q --target independent_stage -f "$CTX_DIR/Dockerfile" -t "$IMG_IND" "$CTX_DIR" >/dev/null
docker build --no-cache -q --build-arg PROM="cli_prom_${RUN_ID}" --build-arg P1="cli_p1" --build-arg P2="cli_p2" \
  -f "$CTX_DIR/Dockerfile" -t "$IMG_FINAL" "$CTX_DIR" >/dev/null

# 1. Stage independence vs inheritance + PATH preservation + ARG promotion/precedence
IND_ENV=$(docker image inspect -f '{{range .Config.Env}}{{println .}}{{end}}' "$IMG_IND")
echo "$IND_ENV" | grep -qx "IND_ONLY=ind_${RUN_ID}"
! echo "$IND_ENV" | grep -q "STAGE_TAG="

FIN_ENV=$(docker image inspect -f '{{range .Config.Env}}{{println .}}{{end}}' "$IMG_FINAL")
echo "$FIN_ENV" | grep -q "^PATH=/opt/tools:/usr/local/sbin:"
echo "$FIN_ENV" | grep -qx "STAGE_TAG=from_base_${RUN_ID}"
echo "$FIN_ENV" | grep -qx "OVERRIDE_ME=child_val"
echo "$FIN_ENV" | grep -qx "OUT_PROM=cli_prom_${RUN_ID}"
echo "$FIN_ENV" | grep -qx "P1=env1_ovr"
echo "$FIN_ENV" | grep -qx "P2=env2_def"
! echo "$FIN_ENV" | grep -q "^PROM="
[ "$(docker run --rm "$IMG_FINAL" cat /build_arg_env.out)" = "RUN|P1=env1_ovr|P2=cli_p2|PROM=cli_prom_${RUN_ID}" ]

# 2. Runtime precedence, env-file, empty vs unset, and host forwarding (-e KEY without '=')
cat > "$CTX_DIR/app.env" <<'EOF'
# comment line ignored
OVERRIDE_ME=from_env_file
EF_EMPTY=
HOST_SET
HOST_EMPTY
HOST_UNSET
EOF

export HOST_SET="host_val_${RUN_ID}"
export HOST_EMPTY=""
unset HOST_UNSET || true

RT_OUT=$(docker run --rm --env-file "$CTX_DIR/app.env" -e OVERRIDE_ME="cli_wins_${RUN_ID}" \
  -e REP=one -e REP=two -e HOST_UNSET "$IMG_FINAL" \
  sh -c 'printf "OVR=%s|EF_EMPTY=[%s,%s]|HS=%s|HE=[%s,%s]|HU=%s|REP=%s\n" \
    "$OVERRIDE_ME" "$EF_EMPTY" "${EF_EMPTY+set}" "$HOST_SET" "$HOST_EMPTY" "${HOST_EMPTY+set}" "${HOST_UNSET-__UNSET__}" "$REP"')

[ "$RT_OUT" = "OVR=cli_wins_${RUN_ID}|EF_EMPTY=[,set]|HS=host_val_${RUN_ID}|HE=[,set]|HU=__UNSET__|REP=two" ]

# 3. docker exec reads container creation environment (plus exec -e), NOT subsequent PID 1 runtime export
docker run -d --name "$CTR_EXEC" -e CREATE_K="at_create_${RUN_ID}" "$IMG_FINAL" \
  sh -c 'export CREATE_K="mutated_in_pid1"; export PID1_ONLY="secret"; sleep 15' >/dev/null
EXEC_OUT=$(docker exec "$CTR_EXEC" sh -c 'printf "CK=%s|P1=%s\n" "${CREATE_K-UNSET}" "${PID1_ONLY-UNSET}"')
[ "$EXEC_OUT" = "CK=at_create_${RUN_ID}|P1=UNSET" ]
[ "$(docker exec -e CREATE_K=exec_ovr "$CTR_EXEC" sh -c 'printf "%s" "$CREATE_K"')" = "exec_ovr" ]

echo "CH08_LAB2_PASS"
```

### Lab 3: ENV Metadata, Exported OCI Config JSON, and BuildKit Cache Invalidation

**Goal:** Inspect actual exported image config JSON (`rootfs.diff_ids` and `history[].empty_layer` without hardcoding archive layout assumptions beyond verified `manifest.json` / OCI blobs) and prove via exact per-log BuildKit vertex matching (`docker/dockerfile:1.20` on `BuildKit v0.26.2`) that changing an upstream `ENV` invalidates downstream `RUN` while moving volatile `ENV` below `RUN` preserves upstream `RUN` `CACHED` hits.

```bash
set -euo pipefail
RUN_ID="lab3-$(date +%s)-$$"
LAB_DIR=$(mktemp -d "/tmp/ch08-run-${RUN_ID}-XXXXXX")
LOG_DIR="$LAB_DIR/logs"
CTX_DIR="$LAB_DIR/ctx"
EXP_DIR="$LAB_DIR/export"
mkdir -p "$LOG_DIR" "$CTX_DIR" "$EXP_DIR"

BASE_IMG="alpine:3.20@sha256:d9e853e87e55526f6b2917df91a2115c36dd7c696a35be12163d44e6e2a4b6bc"
SYNTAX_LINE="# syntax=docker/dockerfile:1.20@sha256:26147acbda4f14c5add9946e2fd2ed543fc402884fd75146bd342a7f6271dc1d"

IMG_A="ch08-lab3-a-${RUN_ID}:v1"
IMG_B="ch08-lab3-b-${RUN_ID}:v1"
IMG_C="ch08-lab3-c-${RUN_ID}:v1"

cleanup() {
  local rc=$? cleanup_err=0
  cd /tmp || true
  for img in "$IMG_A" "$IMG_B" "$IMG_C"; do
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

printf 'seed_%s\n' "$RUN_ID" > "$CTX_DIR/seed.txt"

cat > "$CTX_DIR/D.a" <<DOCKERFILE
${SYNTAX_LINE}
FROM ${BASE_IMG}
COPY seed.txt /etc/seed.txt
ENV CACHE_VAR="v1_${RUN_ID}"
RUN echo "heavy_step_${RUN_ID}" > /etc/heavy.out
ENV VOLATILE="meta_v1_${RUN_ID}"
DOCKERFILE

cat > "$CTX_DIR/D.b" <<DOCKERFILE
${SYNTAX_LINE}
FROM ${BASE_IMG}
COPY seed.txt /etc/seed.txt
ENV CACHE_VAR="v2_${RUN_ID}"
RUN echo "heavy_step_${RUN_ID}" > /etc/heavy.out
ENV VOLATILE="meta_v1_${RUN_ID}"
DOCKERFILE

cat > "$CTX_DIR/D.c" <<DOCKERFILE
${SYNTAX_LINE}
FROM ${BASE_IMG}
COPY seed.txt /etc/seed.txt
ENV CACHE_VAR="v1_${RUN_ID}"
RUN echo "heavy_step_${RUN_ID}" > /etc/heavy.out
ENV VOLATILE="meta_v2_${RUN_ID}"
DOCKERFILE

assert_vertex_state() {
  local logfile="$1" substr="$2" expected="$3"
  python3 - "$logfile" "$substr" "$expected" <<'PY'
import re, sys
logfile, substr, expected = sys.argv[1], sys.argv[2], sys.argv[3]
lines = open(logfile).read().splitlines()
vids = [m.group(1) for l in lines if (m := re.match(r'^#(\d+)\s+.*' + re.escape(substr), l))]
assert len(vids) == 1, f"expected 1 vertex matching {substr!r} in {logfile}, found {vids}"
vid = vids[0]
statuses = [l for l in lines if re.match(rf'^#{vid}\s+(DONE|CACHED)', l)]
assert statuses, f"missing DONE/CACHED status for #{vid} in {logfile}"
actual_cached = any(s.strip().endswith("CACHED") for s in statuses)
if expected == "CACHED":
    assert actual_cached, f"expected #{vid} ({substr}) CACHED, got {statuses}"
else:
    assert not actual_cached, f"expected #{vid} ({substr}) DONE, got {statuses}"
print(f"VERTEX_CHECK {logfile.split('/')[-1]} #{vid} {substr!r} -> {expected} OK")
PY
}

# Build A cleanly, then B (changed ENV above RUN), then C (unchanged upstream ENV, changed ENV below RUN)
docker build --progress=plain -f "$CTX_DIR/D.a" -t "$IMG_A" "$CTX_DIR" > "$LOG_DIR/a.log" 2>&1
docker build --progress=plain -f "$CTX_DIR/D.b" -t "$IMG_B" "$CTX_DIR" > "$LOG_DIR/b.log" 2>&1
docker build --progress=plain -f "$CTX_DIR/D.c" -t "$IMG_C" "$CTX_DIR" > "$LOG_DIR/c.log" 2>&1

assert_vertex_state "$LOG_DIR/a.log" "COPY seed.txt /etc/seed.txt" "DONE"
assert_vertex_state "$LOG_DIR/a.log" "heavy_step_${RUN_ID}" "DONE"

# In B: COPY stayed CACHED, yet changed upstream CACHE_VAR invalidated downstream RUN -> DONE
assert_vertex_state "$LOG_DIR/b.log" "COPY seed.txt /etc/seed.txt" "CACHED"
assert_vertex_state "$LOG_DIR/b.log" "heavy_step_${RUN_ID}" "DONE"

# In C: changing VOLATILE placed BELOW RUN kept heavy_step_${RUN_ID} CACHED!
assert_vertex_state "$LOG_DIR/c.log" "COPY seed.txt /etc/seed.txt" "CACHED"
assert_vertex_state "$LOG_DIR/c.log" "heavy_step_${RUN_ID}" "CACHED"

# Verify ENV-only change C vs A mutated image ID while keeping RootFS layer digests identical
[ "$(docker image inspect -f '{{.Id}}' "$IMG_A")" != "$(docker image inspect -f '{{.Id}}' "$IMG_C")" ]
[ "$(docker image inspect -f '{{json .RootFS.Layers}}' "$IMG_A")" = "$(docker image inspect -f '{{json .RootFS.Layers}}' "$IMG_C")" ]

# Inspect exported OCI image config JSON from docker save (manifest.json -> Config blob)
docker save -o "$EXP_DIR/c.tar" "$IMG_C"
mkdir -p "$EXP_DIR/c" && tar -xf "$EXP_DIR/c.tar" -C "$EXP_DIR/c"
python3 - "$EXP_DIR/c" "$RUN_ID" <<'PY'
import json, os, sys
root, run_id = sys.argv[1], sys.argv[2]
assert os.path.exists(os.path.join(root, "manifest.json")), "expected manifest.json in exported archive"
manifest = json.load(open(os.path.join(root, "manifest.json")))[0]
cfg = json.load(open(os.path.join(root, manifest["Config"])))
assert len(cfg["rootfs"]["diff_ids"]) == len(manifest["Layers"])
vol_hist = [h for h in cfg.get("history", []) if f"meta_v2_{run_id}" in h.get("created_by", "")]
assert len(vol_hist) == 1 and vol_hist[0].get("empty_layer") is True, f"unexpected history: {vol_hist}"
print(f"LAB3_OCI_OK diff_ids={len(cfg['rootfs']['diff_ids'])} env_empty_layer={vol_hist[0]['empty_layer']}")
PY

echo "CH08_LAB3_PASS"
```

### Lab 4: Production Configuration and Synthetic Secret Hygiene

**Goal:** Configure one immutable image across modes (`dev`/`staging`) with fail-fast validation without echoing secrets, demonstrate that synthetic `ENV` values remain exposed in `docker image inspect` and `docker history` even when overridden at runtime, and verify BuildKit `--mount=type=secret` and runtime read-only secret file mounts stay absent from `Config.Env` and `history`.

```bash
set -euo pipefail
RUN_ID="lab4-$(date +%s)-$$"
LAB_DIR=$(mktemp -d "/tmp/ch08-run-${RUN_ID}-XXXXXX")
LOG_DIR="$LAB_DIR/logs"
CTX_DIR="$LAB_DIR/ctx"
SEC_DIR="$LAB_DIR/secrets"
mkdir -p "$LOG_DIR" "$CTX_DIR" "$SEC_DIR"

BASE_IMG="alpine:3.20@sha256:d9e853e87e55526f6b2917df91a2115c36dd7c696a35be12163d44e6e2a4b6bc"
SYNTAX_LINE="# syntax=docker/dockerfile:1.20@sha256:26147acbda4f14c5add9946e2fd2ed543fc402884fd75146bd342a7f6271dc1d"

IMG_PROD="ch08-lab4-prod-${RUN_ID}:v1"
IMG_LEAK="ch08-lab4-leak-${RUN_ID}:v1"
IMG_BSEC="ch08-lab4-bsec-${RUN_ID}:v1"

cleanup() {
  local rc=$? cleanup_err=0
  cd /tmp || true
  for img in "$IMG_PROD" "$IMG_LEAK" "$IMG_BSEC"; do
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

# 1. Immutable image configured across runtime environments + fail-fast validation without logging secret
cat > "$CTX_DIR/ep.sh" <<'SCRIPT'
#!/bin/sh
set -eu
: "${APP_PORT:?APP_PORT required}"
if [ -r /run/secrets/runtime_api_key ]; then
  key_len=$(wc -c < /run/secrets/runtime_api_key | tr -d ' ')
  printf 'OK|ENV=%s|PORT=%s|SEC_BYTES=%s\n' "${APP_ENV}" "${APP_PORT}" "$key_len"
else
  echo "ERR: missing readable runtime secret file" >&2
  exit 12
fi
SCRIPT
chmod 0755 "$CTX_DIR/ep.sh"

cat > "$CTX_DIR/Dockerfile.prod" <<DOCKERFILE
${SYNTAX_LINE}
FROM ${BASE_IMG}
ENV APP_ENV=production APP_PORT=8080
COPY ep.sh /ep.sh
ENTRYPOINT ["/ep.sh"]
DOCKERFILE

docker build -q -f "$CTX_DIR/Dockerfile.prod" -t "$IMG_PROD" "$CTX_DIR" >/dev/null

SYNTH_RT_KEY="dummy_rt_secret_${RUN_ID}"
printf '%s' "$SYNTH_RT_KEY" > "$SEC_DIR/runtime_api_key"
chmod 0444 "$SEC_DIR/runtime_api_key"

# Missing secret file / missing APP_PORT fails fast cleanly without printing secret value
set +e
FAIL_PORT=$(docker run --rm -e APP_PORT= "$IMG_PROD" 2>&1); RC_PORT=$?
FAIL_SEC=$(docker run --rm "$IMG_PROD" 2>&1); RC_SEC=$?
set -e
[ "$RC_PORT" -ne 0 ]
[ "$RC_SEC" -eq 12 ]

# Same immutable image serves dev & staging via runtime overrides + mounted secret file (absent from Config.Env)
DEV_OUT=$(docker run --rm -e APP_ENV=dev -e APP_PORT=3000 -v "$SEC_DIR/runtime_api_key:/run/secrets/runtime_api_key:ro" "$IMG_PROD")
STG_OUT=$(docker run --rm -e APP_ENV=staging -e APP_PORT=8443 -v "$SEC_DIR/runtime_api_key:/run/secrets/runtime_api_key:ro" "$IMG_PROD")
EXPECTED_LEN=${#SYNTH_RT_KEY}
[ "$DEV_OUT" = "OK|ENV=dev|PORT=3000|SEC_BYTES=${EXPECTED_LEN}" ]
[ "$STG_OUT" = "OK|ENV=staging|PORT=8443|SEC_BYTES=${EXPECTED_LEN}" ]
! docker image inspect -f '{{json .Config.Env}}' "$IMG_PROD" | grep -q "$SYNTH_RT_KEY"

# 2. Prove synthetic ENV secret remains visible in BOTH inspect and docker history even when overridden at runtime
SYNTH_EMBED="dummy_baked_cred_${RUN_ID}"
cat > "$CTX_DIR/Dockerfile.leak" <<DOCKERFILE
${SYNTAX_LINE}
FROM ${BASE_IMG}
ENV SYNTH_TOKEN="${SYNTH_EMBED}"
CMD ["/bin/sh", "-c", "printenv SYNTH_TOKEN"]
DOCKERFILE
docker build -q -f "$CTX_DIR/Dockerfile.leak" -t "$IMG_LEAK" "$CTX_DIR" >/dev/null

[ "$(docker run --rm -e SYNTH_TOKEN=safe_override "$IMG_LEAK")" = "safe_override" ]
docker image inspect -f '{{json .Config.Env}}' "$IMG_LEAK" | grep -q "$SYNTH_EMBED"
docker history --no-trunc "$IMG_LEAK" | grep -q "$SYNTH_EMBED"

# 3. Contrast with BuildKit --mount=type=secret: secret stays absent from Config.Env and image history
SYNTH_BUILD="dummy_build_secret_${RUN_ID}"
printf '%s' "$SYNTH_BUILD" > "$SEC_DIR/build_tok"
cat > "$CTX_DIR/Dockerfile.bsec" <<DOCKERFILE
${SYNTAX_LINE}
FROM ${BASE_IMG}
RUN --mount=type=secret,id=synth_sec,target=/run/secrets/tok \
  sha256sum /run/secrets/tok | awk '{print \$1}' > /etc/tok.sha256
DOCKERFILE
# Pass --no-cache because BuildKit does not hash changed --secret file bytes into the RUN cache key cleanly without it
docker build --no-cache -q --secret "id=synth_sec,src=$SEC_DIR/build_tok" -f "$CTX_DIR/Dockerfile.bsec" -t "$IMG_BSEC" "$CTX_DIR" >/dev/null

! docker image inspect -f '{{json .Config.Env}}' "$IMG_BSEC" | grep -q "$SYNTH_BUILD"
! docker history --no-trunc "$IMG_BSEC" | grep -q "$SYNTH_BUILD"
EXPECTED_SHA=$(printf '%s' "$SYNTH_BUILD" | sha256sum | awk '{print $1}')
[ "$(docker run --rm "$IMG_BSEC" cat /etc/tok.sha256)" = "$EXPECTED_SHA" ]

echo "CH08_LAB4_PASS"
```

---

## 7. Troubleshooting and Diagnostic Workflow

### 7.1 Environment Failure and Scope Diagnostic Tree

```mermaid
flowchart TD
    ST["Unexpected ENV Value or Build Cache Miss"] --> LAYER{"Where was the discrepancy observed?"}
    LAYER -->|"Unexpected value or empty during RUN or build"| BLD{"Inspect Dockerfile ENV/ARG lines"}
    BLD -->|"Variable lost in next RUN"| REXP["RUN export dies when step finishes<br/>Promote persistent defaults via ENV"]
    BLD -->|"Wrong value in same-line assignment"| SAME["Same-line ENV reads prior step values<br/>Split dependent assignments across lines"]
    BLD -->|"LegacyKeyValueFormat warning"| LEG["Deprecated ENV KEY value spacing used<br/>Switch to modern ENV KEY=value"]
    BLD -->|"Downstream RUN cache miss"| CACH["Volatile ENV above RUN altered key<br/>Move volatile ENV below heavy RUN"]

    LAYER -->|"Runtime CMD/app sees literal or wrong value"| RT{"Inspect docker inspect .Config.Env and env"}
    RT -->|"App prints literal $VAR"| EXEC["Exec-form CMD/EP skips shell expansion<br/>Read getenv() in binary or wrap sh -c"]
    RT -->|"Host var -e K became unset"| HOST["Host variable K was unset on host<br/>Set K on host or pass -e K=value explicitly"]
    RT -->|"docker exec missing PID 1 var"| EXECP["exec reads container creation env<br/>Pass exec -e or bake default in image"]

    LAYER -->|"Credential leaked in image metadata"| SEC["Embedded ENV/ARG exposed in inspect/history<br/>Remove from Dockerfile, rebuild, rotate secret"]
```

### 7.2 Environment Diagnostic Reference Table

| Symptom | Root Cause | Verification Command | Fix |
| :--- | :--- | :--- | :--- |
| **Container prints literal `$VAR`** | Exec-form `CMD`/`ENTRYPOINT` does not invoke `/bin/sh` | `docker image inspect -f '{{.Config.Cmd}}' <img>` | Use explicit `sh -c` when shell expansion is required, or read `getenv()` directly |
| **`RUN export FOO=1` missing later** | Shell exports die when that `RUN` container exits | `docker history --no-trunc <img>` | Replace `RUN export` with `ENV FOO=1` when persistence across layers/runtime is needed |
| **`ENV A=new B=$A` sets `B=old`** | Same-instruction `ENV` evaluates RHS against pre-instruction env | `docker image inspect -f '{{.Config.Env}}' <img>` | Declare `ENV B=$A` in a **subsequent** `ENV` instruction |
| **`-e MY_VAR` appears unset inside container** | Host shell variable `MY_VAR` was unset (`export` never set) | `[ -n "${MY_VAR+set}" ] && echo SET` on host | Ensure `MY_VAR` is defined on the host or pass explicit `-e MY_VAR=val` |
| **Upstream `RUN` cache invalidates on `ENV` edit** | Volatile `ENV` sits above `RUN` in BuildKit DAG | `docker build --progress=plain ...` | Reorder stable `ENV` + `RUN` dependency steps above volatile `ENV` declarations |
| **Synthetic/old secret found in `docker history`** | Secret passed via `ENV` or `ARG` into image metadata | `docker inspect` & `docker history --no-trunc` | Use `--mount=type=secret` / runtime secret files, rebuild/remove leaked images, **rotate secret** |

---

## 8. Architectural Knowledge Checks

### Check 1: Same-Line Evaluation vs. Exec-Form Expansion
**Scenario:** A Dockerfile defines:
```dockerfile
FROM alpine:3.20
ENV MODE=v1
ENV MODE=v2 TAG=$MODE
CMD ["/bin/echo", "$TAG"]
```

**Question:** What are the persisted values of `MODE` and `TAG` in `Config.Env`, and what does `docker run` print?

<details>
<summary>Expected Reasoning, Correct Answer, and Common Misconception</summary>

- **Expected Reasoning:** Separate same-instruction RHS evaluation (which reads pre-instruction `MODE=v1`) from exec-form runtime execution (which launches `/bin/echo` directly without shell expansion).
- **Correct Answer:** `Config.Env` persists `MODE=v2` and **`TAG=v1`**. Running the container prints literal **`$TAG`** (not `v1`) because exec-form `CMD ["/bin/echo", "$TAG"]` skips `/bin/sh`.
- **Common Misconception:** Expecting left-to-right same-line assignment (`TAG=v2`) and automatic shell expansion inside JSON exec-form `CMD`.

</details>

---

### Check 2: Runtime Precedence, Host Forwarding, and Compose `.env` vs. `env_file`
**Scenario:** An image declares `ENV APP_ENV=prod`. An operator leaves `HOST_ONLY` unset on the host shell, exports `EMPTY_VAR=""`, runs `docker run --env-file app.env -e APP_ENV=qa -e HOST_ONLY -e EMPTY_VAR myimg`, where `app.env` specifies `APP_ENV=staging`.

**Question:** What does the container see for `APP_ENV`, `HOST_ONLY`, and `EMPTY_VAR`, and how do Compose's `.env` and `env_file` differ?

<details>
<summary>Expected Reasoning, Correct Answer, and Common Misconception</summary>

- **Expected Reasoning:** Apply Docker CLI precedence (`-e` > `--env-file` > image `ENV`), distinguish unset vs. defined-empty host forwarding, and apply Compose `.env` vs. `env_file` scoping.
- **Correct Answer:** `APP_ENV` resolves to **`qa`** (CLI `-e` overrides `--env-file` and image default); `HOST_ONLY` remains **completely unset** because it was unset on the host; `EMPTY_VAR` is **defined as `""`** (empty string). In Docker Compose, `.env` supplies **YAML variable interpolation** for `compose.yaml` (`${VAR}`), whereas service `env_file:` injects variables **into the container environment** (and `docker compose run -e` takes highest precedence).
- **Common Misconception:** Assuming `-e UNSET_VAR` initializes an empty string `""`, or confusing `.env` YAML substitution with `env_file:` container injection.

</details>

---

### Check 3: Metadata-Only `ENV` vs. BuildKit Downstream `RUN` Cache Invalidation
**Scenario:** A build Dockerfile installs dependencies cleanly in `RUN apk add curl`, preceded by `ENV BUILD_SHA=aaa`. When a CI commit bumps only `ENV BUILD_SHA=bbb` above `RUN apk add curl`, an engineer assumes `RUN apk add curl` will stay cached because "`ENV` is metadata-only with `empty_layer: true`."

**Question:** Does changing `ENV BUILD_SHA` above `RUN apk add curl` keep `RUN` cached under BuildKit, and how should the Dockerfile be ordered?

<details>
<summary>Expected Reasoning, Correct Answer, and Common Misconception</summary>

- **Expected Reasoning:** Separate OCI filesystem output (`ENV` adds zero diff tar layers) from BuildKit's cache key inputs for downstream `ExecOp` vertices.
- **Correct Answer:** **No.** Under `BuildKit v0.26.2`, effective environment variables form part of downstream `RUN` cache lookup inputs—so changing `ENV BUILD_SHA` above `RUN apk add curl` invalidates that `RUN` vertex and forces re-execution. Move volatile metadata like `ENV BUILD_SHA` **below** stable package-install `RUN` steps so upstream layers stay `CACHED`.
- **Common Misconception:** Confusing "metadata-only OCI history" with "zero BuildKit cache effect on subsequent `RUN` steps."

</details>

---

### Check 4: Compromised `ENV` Secret Remediation & `docker exec` Visibility
**Scenario:** A team previously pushed `myapp:1.0` built with `ENV DB_PASS=temp_cred` and tried to "fix" security in production by passing `docker run -e DB_PASS=rotated_runtime_secret myapp:1.0`. Later, another engineer attaches with `docker exec` expecting to read an `export SESSION_KEY=abc` variable created inside PID 1 after container start.

**Question:** Why is `-e DB_PASS=...` alone insufficient remediation for `myapp:1.0`, and why does `docker exec` miss `SESSION_KEY`?

<details>
<summary>Expected Reasoning, Correct Answer, and Common Misconception</summary>

- **Expected Reasoning:** Distinguish image artifact history (`docker inspect` / `docker history`) from runtime process overrides, and distinguish container creation config from PID 1 process-local exports.
- **Correct Answer:** Overriding `-e DB_PASS` hides `temp_cred` only inside that running container's process environment—any user pulling `myapp:1.0` can read `temp_cred` from image metadata (`docker image inspect`, `docker history`). Full remediation requires removing `ENV DB_PASS`, **rebuilding and replacing** all exposed image artifacts/caches, and **rotating the credential**. Meanwhile, `docker exec` initializes from the **container creation environment** (plus its own `exec -e` overrides), not runtime `export` mutations made inside PID 1.
- **Common Misconception:** Assuming `-e` erases image metadata secrets or that `docker exec` inherits runtime shell `export` statements executed inside PID 1.

</details>

---

## 9. Engineering Takeaways and Transition to ARG

### Production `ENV` Engineering Checklist

1. **Always Use Modern `ENV KEY=value` Syntax:** Avoid deprecated space-separated `ENV KEY value`, quote whitespace explicitly, and split dependent variable assignments across consecutive `ENV` lines.
2. **Design One Immutable Image With Safe Defaults:** Put non-sensitive defaults in `ENV`, validate required runtime keys cleanly at startup without printing values, and override per environment via `-e`, `--env-file`, Compose, or Kubernetes ConfigMaps.
3. **Order `ENV` for BuildKit Cache Stability:** Keep volatile `ENV` settings below heavy dependency-install `RUN` layers, while explicitly remembering that `ENV` changes still mutate config digest identity (`ID`).
4. **Keep Credentials Out of `ENV` and `ARG`:** Use `--mount=type=secret` at build time and access-controlled secret delivery at runtime; treat leaked `ENV` images as compromised artifacts requiring rebuild plus credential rotation.

### Cross-References & Next Chapter

- **Next Instruction:** Proceed to [Chapter 09: The ARG Instruction](09-arg-instruction.md) to examine build-time argument scope across `FROM` boundaries, predefined platform `ARG`s, defaults, and `ARG` cache invalidation.
- **Related Deep-Dive Chapters:**
  - [Chapter 05 (`RUN`)](05-run-instruction.md), [Chapter 06 (`CMD`)](06-cmd-instruction.md), [Chapter 07 (`ENTRYPOINT`)](07-entrypoint-instruction.md) & [Chapter 15 (`Shell vs. Exec Form`)](15-shell-vs-exec-form.md)
  - [Chapter 19 (`Image Inspection`)](19-image-inspection.md), [Chapter 21 (`Layer Caching`)](21-layer-caching-internals.md) & [Chapter 27 (`OCI Image Spec`)](27-oci-image-specification.md)
  - [Chapter 23 (`Container Security`)](23-container-security.md) & [Chapter 25 (`Debugging Containers`)](25-debugging-containers.md)
