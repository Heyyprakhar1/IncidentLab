# ARG Explained: Build-Time Scoping, Stage Inheritance, Caching, and Artifact Hygiene

---

## 1. ARG — Overview and Mental Model

### 1.1 Build-Time Parameterization Without Runtime Persistence

The `ARG` instruction declares a **build-time variable** that operators supply via `docker build --build-arg <name>=<value>`. Unlike `ENV` ([Chapter 08](08-env-instruction.md)), `ARG` does **not** write entries into the image's `Config.Env` array and does **not** persist into running containers launched from the final image unless explicitly promoted (for example, `ENV APP_VER=$APP_VER` or `LABEL`).

Instead, `ARG` feeds Dockerfile frontend substitution and build-step execution environments **from the line where it is declared until the end of that build stage**.

```dockerfile
# syntax=docker/dockerfile:1.20
ARG BASE_TAG=3.20
FROM alpine:${BASE_TAG}

# Global ARG is out of scope inside this stage until explicitly redeclared
ARG BASE_TAG
ARG APP_VERSION=1.0.0

LABEL org.opencontainers.image.version="${APP_VERSION}"
RUN printf 'building base=%s version=%s\n' "${BASE_TAG}" "${APP_VERSION}" > /etc/build.info
```

### 1.2 Comparing `ARG`, `ENV`, and BuildKit Secret Mounts

| Mechanism | Scope Lifetime | Present in `Config.Env` & Runtime | Cache Impact (`BuildKit v0.26.2`) | Exposure in `docker history` / `inspect` | Appropriate Usage |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`ARG`** | Declaration line to end of stage (or global pre-`FROM`) | **No** (unless promoted via `ENV`) | First consumption + later `RUN` steps | **Yes**, in `history[].created_by` when consumed/`LABEL`ed | Versions, `FROM` tags, targets, URLs, cache busting |
| **`ENV`** | Declaration line through stage + derived stages + runtime | **Yes** (`Config.Env`, `"empty_layer": true`) | Downstream `RUN` steps | **Yes**, in `Config.Env` and `history` | Non-sensitive defaults, paths, locales, runtime config |
| **`--mount=type=secret`** | Single `RUN` instruction only ([Ch 05](05-run-instruction.md)) | **No** | Secret bytes excluded from cache keys | **No** (unless script copies or logs them) | API tokens, SSH keys, private registry credentials |

---

## 2. Visual Configuration and Build Lifecycle

Understanding `ARG` requires keeping **pre-`FROM` global declarations**, **stage-boundary resets on `FROM`**, **build-step consumption**, **cache-key participation**, and **image metadata visibility** cleanly separated:

![Dockerfile ARG Scope, Stage Redeclaration, Cache Lookup, Platform/Proxy Rules, and Secret Lifecycle](assets/arg/arg-scope-and-build-lifecycle.svg)

```mermaid
flowchart TD
    INP["Pre-FROM ARG, Platform/Proxy Built-Ins, and CLI --build-arg"] --> FROM["FROM Base Image Starts Stage"]
    FROM -->|"Used in FROM"| BASE["Selects base image or platform"]
    FROM -->|"Stage boundary reset"| RST["Non-platform pre-FROM ARGs go out of scope"]

    RST --> DECL{"Redeclared in Stage?"}
    DECL -->|"No"| UNDEF["UndefinedVar warn on ref; unset in RUN"]
    DECL -->|"ARG NAME or ARG NAME=stage_def"| STG["Active from declaration line downward<br/>CLI --build-arg overrides stage default"]

    STG --> USE{"How is ARG used?"}
    USE -->|"WORKDIR, LABEL, ENV promotion"| FE["Frontend substitutes value at build step"]
    USE -->|"RUN step"| RUNENV["Active ARG enters RUN process env<br/>Invalidates cache on first use and later RUN"]

    FE --> ART["Output Image Metadata<br/>history and LABEL retain values;<br/>absent from Config.Env unless ENV promoted"]
    RUNENV --> ART
    PRX["Undeclared Predefined Proxy ARGs<br/>HTTP_PROXY..ALL_PROXY"] -->|"Available in RUN"| RUNENV
    PRX -->|"Excluded when undeclared"| SKIP["Excluded from default cache key and history"]
```

---

## 3. Syntax, Defaults, and Variable Expansion

### 3.1 `ARG <name>[=<default>]`, Bare `ARG`, Empty Values, and Host Forwarding

Per the [Dockerfile `ARG` reference](https://docs.docker.com/reference/dockerfile/#arg):

- **Single & Multi-Key Declarations:** Modern Dockerfiles on `docker/dockerfile:1.20` (`BuildKit v0.26.2`) accept single declarations (`ARG VER=1.0`) as well as multiple assignments in one instruction (`ARG M1=one M2=two`). Use `=` exclusively when setting defaults; avoid deprecated space syntax rules (`LegacyKeyValueFormat`).
- **Bare `ARG NAME` (No Default):** Starts **unset** inside the stage unless supplied with `--build-arg NAME=...`. Leaving a bare `ARG` unset does not fail the build unless your build script enforces it (for example, `set -u` or `: "${NAME:?required}"`).
- **Unset vs. Explicit Empty (`--build-arg EMP=""`):** Passing `--build-arg EMP=""` defines `EMP` as an **empty string** (`""`, so `${EMP+set}` is non-empty), whereas omitting `--build-arg` on a bare `ARG` leaves it completely unset.
- **Host Environment Forwarding (`--build-arg HOST_KEY` without `=`):** Passing `--build-arg H_KEY` resolves `H_KEY` from the client host shell environment: if set (or set empty) on the host, BuildKit receives that value; if genuinely unset on the host, the build argument remains **unset** inside the Dockerfile.
- **Build-Check Diagnostics (`docker/dockerfile:1.20`):** Referencing a variable not declared in scope (such as `LABEL bad="$MISSING"`) emits build warning **`UndefinedVar`**. Passing an extra unconsumed `--build-arg EXTRA=123` on BuildKit `v0.26.2` did not emit a warning locally.

### 3.2 Declaration Point, Frontend Substitution, and Shell vs. Exec `RUN`

- **Available Only From Declaration Point Downward:** An `ARG` cannot be referenced in instructions above its declaration line within a stage.
- **Dockerfile Frontend Substitution:** On instructions supporting [Environment Replacement](https://docs.docker.com/reference/dockerfile/#environment-replacement) (`WORKDIR`, `LABEL`, `COPY`, `ADD`, `ENV`, `USER`, `EXPOSE`, `VOLUME`, `STOPSIGNAL`, `FROM`, `ONBUILD`), the Dockerfile frontend expands `$VAR` and `${VAR:-fallback}` before constructing the step.
- **Shell-Form vs. Exec-Form `RUN`:**
  - `RUN echo "$MY_ARG"` launches `/bin/sh -c` with active `ARG`s injected into the `RUN` process environment—so the shell prints the value.
  - `RUN ["/bin/echo", "$MY_ARG"]` passes arguments directly to `/bin/echo` without spawning `/bin/sh`, printing **literal `$MY_ARG`** (just like exec-form `CMD` in [Chapter 06](06-cmd-instruction.md)).

---

## 4. Scope, Stage Inheritance, and ENV Interaction

### 4.1 Global Pre-`FROM` Declarations and Multi-Stage Scope

Variables declared **before** the first `FROM` occupy **global scope**:

1. **`FROM` Substitution:** Only global `ARG`s (and automatic BuildKit platform ARGs) can parameterize `FROM` lines (`FROM alpine:${ALPINE_VER}`).
2. **Stage Boundary Reset:** Every `FROM` starts a new build stage and resets pre-`FROM` global `ARG`s out of scope inside the stage body. Accessing an unredeclared global `ARG` inside `RUN` or `LABEL` triggers `UndefinedVar` and expands to empty/unset.
3. **Redeclaration Without vs. With Stage Defaults (Verified Locally):**
   - Redeclaring bare `ARG G1` inside a stage inherits the global `ARG G1=global_def` default (if no `--build-arg` was passed) OR the explicit `--build-arg G1=...` value.
   - Redeclaring with a stage default (`ARG G2=stage_def2`) overrides the global default `global_def2` when `--build-arg` is absent—**yet an explicit CLI `--build-arg G2=cli2` overrides the stage-level default** (`cli2`, not `stage_def2`).
4. **Independent vs. Derived Multi-Stage Builds:** An independent stage (`FROM alpine:3.20 AS stage_b`) does **not** inherit `ARG`s declared inside an earlier `builder` stage (`FROM alpine:3.20 AS builder`). In contrast, a derived stage (`FROM builder AS derived`) **does** inherit `ARG`s active in `builder`. *(See [Chapter 01 (`FROM`)](01-from-instruction.md) and [Chapter 34 (`Multi-Stage Patterns`)](34-multi-stage-patterns.md).)*

### 4.2 Controlled Four-Layer `ARG` / `ENV` Precedence Matrix

Docker's general documentation states that **`ENV` instructions always override `ARG` instructions of the same name**. Because Chapter 08 empirically observed an order-sensitive nuance on `docker/dockerfile:1.20` (`BuildKit v0.26.2`), we tested both instruction orders across four independent verification layers—**without** relying on BuildKit progress log text:

1. Frontend substitution via `LABEL sub="$X"`
2. Actual `RUN` process environment via `RUN printenv X`
3. Persisted image metadata via `docker image inspect` (`Config.Env`)
4. Default container runtime environment via `docker run --rm ... sh -c 'printenv X'`

| Case & Instruction Sequence | `--build-arg X=cli_value`? | `LABEL sub="$X"` (Frontend) | `RUN printenv X` (Build Process) | `Config.Env` (`docker inspect`) | Container Runtime `printenv X` |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Case A:** `ARG X=arg_default` then `ENV X=env_default` | No | `env_default` | `env_default` | `X=env_default` | `env_default` |
| **Case A:** `ARG X=arg_default` then `ENV X=env_default` | Yes (`cli_value`) | `env_default` | `env_default` | `X=env_default` | `env_default` |
| **Case B:** `ENV X=env_default` then `ARG X=arg_default` | No | **`arg_default`** | **`arg_default`** | `X=env_default` | `env_default` |
| **Case B:** `ENV X=env_default` then `ARG X=arg_default` | Yes (`cli_value`) | **`cli_value`** | **`cli_value`** | `X=env_default` | `env_default` |

> [!IMPORTANT]
> **Documented Rule vs. Observed Local Frontend Behavior (`docker/dockerfile:1.20`, `BuildKit v0.26.2`):** Case A matches the documented rule (`ENV` overwrites prior `ARG` everywhere). In Case B (`ENV` followed by same-named `ARG`), `docker/dockerfile:1.20` with `BuildKit v0.26.2` overrides `X` for subsequent frontend `LABEL` substitution and `RUN` process environments (`arg_default` or `cli_value`), while keeping OCI `Config.Env` and container runtime at `env_default`. Treat Case B strictly as an observed version-specific frontend behavior rather than a cross-builder guarantee—avoid reusing the same variable name across `ENV` and `ARG`, and promote values explicitly using distinct names (`ENV APP_VER=$BUILD_VER`).

---

## 5. BuildKit Cache, Platform Arguments, and Security

### 5.1 BuildKit Cache Invalidation and Ordering (`BuildKit v0.26.2`)

- **Definition vs. First Consumption:** Declaring `ARG FOO` alone does not trigger cache invalidation at that line; invalidation occurs at the first instruction consuming `$FOO`—**and crucially**, every `RUN` step below `ARG FOO` implicitly receives active `ARG`s in its build environment!
- **Unreferenced `ARG` Still Invalidates Later `RUN` Steps:** Even if `RUN echo static` never mentions `$CACHE_ARG`, changing `--build-arg CACHE_ARG=...` invalidates all `RUN` steps appearing after `ARG CACHE_ARG`. Defer volatile `ARG` declarations (`BUILD_DATE`, `GIT_SHA`) **below** heavy dependency-install `RUN` layers so upstream `RUN` steps stay `CACHED`. *(Exact cache rules depend on builder version; see [Chapter 21 (`Layer Caching`)](21-layer-caching-internals.md).)*
- **Metadata Only Unless Consumed by Filesystem Changes:** `ARG` itself never generates filesystem diff tar layers; filesystem changes occur only when instructions such as `RUN` or `COPY` write files.

### 5.2 Automatic Platform Arguments (`BuildKit`)

When building with BuildKit, Docker automatically populates eight global-scope platform variables ([Dockerfile `ARG` Docs](https://docs.docker.com/reference/dockerfile/#automatic-platform-args-in-the-global-scope)):

- **Host Build Machine:** `BUILDPLATFORM` (e.g. `linux/amd64`), `BUILDOS` (`linux`), `BUILDARCH` (`amd64`), `BUILDVARIANT` (`""` on `amd64`, e.g. `v7` on 32-bit ARM).
- **Target Output Platform:** `TARGETPLATFORM`, `TARGETOS`, `TARGETARCH`, `TARGETVARIANT` (matching `--platform`, or host platform when omitted).
- **Stage Scope Nuance (Verified Locally):** Just like user pre-`FROM` `ARG`s, automatic platform variables work directly in `FROM --platform=$BUILDPLATFORM ...`—**yet inside a stage's `RUN`, all eight variables are unset unless redeclared via `ARG` inside that stage** (for example, `ARG TARGETARCH TARGETOS`).
- **Cross-Compilation vs. Native Execution:** Multi-stage builds commonly run fast native compilers on `FROM --platform=$BUILDPLATFORM` while cross-compiling output binaries for `$TARGETOS`/`$TARGETARCH` rather than emulating foreign binaries under QEMU (`binfmt_misc`). Cross-architecture binary execution is untested locally (host verified natively on `linux/amd64`).

### 5.3 Predefined Proxy Build Arguments

Docker predefines ten case-insensitive proxy keys: `HTTP_PROXY`/`http_proxy`, `HTTPS_PROXY`/`https_proxy`, `FTP_PROXY`/`ftp_proxy`, `NO_PROXY`/`no_proxy`, and `ALL_PROXY`/`all_proxy`:

- **Undeclared Proxy Mode (Default):** Passing `--build-arg HTTP_PROXY=...` *without* an `ARG HTTP_PROXY` instruction makes both `HTTP_PROXY` and `http_proxy` available inside `RUN` steps, **excludes the proxy string from default `docker history`**, and keeps downstream `RUN` steps **`CACHED`** even when `--build-arg HTTP_PROXY` changes across builds.
- **Explicit Declaration Opt-In:** Writing `ARG HTTP_PROXY` explicitly in the Dockerfile brings `HTTP_PROXY` under normal `ARG` rules—recording it into `history` and invalidating downstream `RUN` cache when the value changes!
- **Watch Accidental Leaks:** Even without `ARG HTTP_PROXY`, any `RUN` command that writes proxy strings into config files, `/etc` outputs, or image `LABEL`s still bakes them into the image.

### 5.4 Image History, Provenance, and Secret Alternatives

- **Absent From `Config.Env` != Confidential:** Passing `--build-arg SYNTH_TOKEN=dummy_secret` without `ENV` keeps it out of `Config.Env`, **yet leaves it inspectable** in `docker history --no-trunc` / OCI `config` `history[].created_by` whenever consumed by a `RUN` command, or in `docker image inspect` when written to a `LABEL`. In addition, when BuildKit provenance attestations are enabled (`--provenance=mode=max`, subject to builder/exporter settings), build arguments can appear in exported attestation metadata as well (attestation manifests were not separately inspected here).
- **Use BuildKit Secret Mounts (`--mount=type=secret`):** Supply sensitive tokens via `RUN --mount=type=secret,id=...,target=...` ([Chapter 05 §5](05-run-instruction.md)) instead of `ARG`. Secret bytes stay excluded from `.Config.Env`, `docker history`, and instruction cache keys (use `--no-cache` or a non-secret `ARG CACHEBUST` when fresh evaluation of updated secret bytes is required). Always scope secret usage inside `RUN` carefully because mounts alone do not prevent a faulty command from copying or logging secrets into image layers.

---

## 6. Hands-on Engineering Laboratories

All four labs execute sequentially under `bash -euo pipefail`, pin `alpine:3.20@sha256:d9e853e87e55526f6b2917df91a2115c36dd7c696a35be12163d44e6e2a4b6bc` and `# syntax=docker/dockerfile:1.20@sha256:26147acbda4f14c5add9946e2fd2ed543fc402884fd75146bd342a7f6271dc1d`, enforce a `>= 2.5 GiB` free disk floor, emit `CH09_LAB*_PASS` **only after** assertions and exact resource cleanup succeed, and propagate any cleanup or assertion failures directly.

### Lab 1: `ARG` Syntax, Defaults, Unset vs. Empty, Frontend Substitution, and Expansion

**Goal:** Verify bare vs. defaulted vs. multi-key `ARG`, `--build-arg` overrides, explicit empty `""` vs. unset, host-forwarded `--build-arg`, `UndefinedVar` warning on undeclared reference, frontend substitution in `WORKDIR`/`LABEL`, shell-form vs. exec-form `RUN`, and absence of unpromoted `ARG` from `.Config.Env` and default container runtime `printenv`.

```bash
set -euo pipefail
RUN_ID="lab1-$(date +%s)-$$"
LAB_DIR=$(mktemp -d "/tmp/ch09-run-${RUN_ID}-XXXXXX")
LOG_DIR="$LAB_DIR/logs"
CTX_DIR="$LAB_DIR/ctx"
mkdir -p "$LOG_DIR" "$CTX_DIR"

BASE_IMG="alpine:3.20@sha256:d9e853e87e55526f6b2917df91a2115c36dd7c696a35be12163d44e6e2a4b6bc"
SYNTAX_LINE="# syntax=docker/dockerfile:1.20@sha256:26147acbda4f14c5add9946e2fd2ed543fc402884fd75146bd342a7f6271dc1d"

IMG_EX="ch09-lab1-${RUN_ID}:v1"

cleanup() {
  local rc=$? cleanup_err=0
  cd /tmp || true
  if docker image inspect "$IMG_EX" >/dev/null 2>&1; then
    docker rmi "$IMG_EX" >/dev/null || { echo "CLEANUP_WARN: failed rmi image $IMG_EX" >&2; cleanup_err=1; }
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

cat > "$CTX_DIR/Dockerfile" <<DOCKERFILE
${SYNTAX_LINE}
FROM ${BASE_IMG}
ARG DEF_V=default_${RUN_ID}
ARG OVR_V=initial
ARG BARE_V
ARG EMPTY_V
ARG H_SET
ARG H_UNSET
ARG M1=multi1_${RUN_ID} M2=multi2_${RUN_ID}
ARG WORK_DIR=/opt/work_${RUN_ID}
WORKDIR \${WORK_DIR}
LABEL app.ovr="\${OVR_V}" app.multi="\${M1}:\${M2}" app.undef="\${MISSING_VAR_X}"
RUN printf 'SH=%s\n' "\${OVR_V}" > /sh_run.out
RUN ["/bin/echo", "\$OVR_V"]
RUN sh -c 'printf "DEF=%s|OVR=%s|BARE=%s|EMPTY=[%s,%s]|HS=%s|HU=%s|M1=%s|M2=%s|PWD=%s\n" \
  "\${DEF_V}" "\${OVR_V}" "\${BARE_V-__U__}" "\${EMPTY_V-__U__}" "\${EMPTY_V+SET}" \
  "\${H_SET-__U__}" "\${H_UNSET-__U__}" "\${M1}" "\${M2}" "\$(pwd)" > /all.out'
DOCKERFILE

export H_SET="from_host_${RUN_ID}"
unset H_UNSET || true

docker build --no-cache --progress=plain \
  --build-arg OVR_V="cli_ovr_${RUN_ID}" \
  --build-arg EMPTY_V="" \
  --build-arg H_SET \
  --build-arg H_UNSET \
  -f "$CTX_DIR/Dockerfile" -t "$IMG_EX" "$CTX_DIR" > "$LOG_DIR/build.log" 2>&1

# 1. Verify UndefinedVar warning and exec-form RUN printing literal "$OVR_V" in build log
grep -q "UndefinedVar" "$LOG_DIR/build.log"
grep -q '^\#[0-9]\+ .* \$OVR_V$' "$LOG_DIR/build.log"

# 2. Verify WORKDIR and LABEL frontend substitutions
[ "$(docker image inspect -f '{{.Config.WorkingDir}}' "$IMG_EX")" = "/opt/work_${RUN_ID}" ]
[ "$(docker image inspect -f '{{index .Config.Labels "app.ovr"}}' "$IMG_EX")" = "cli_ovr_${RUN_ID}" ]
[ "$(docker image inspect -f '{{index .Config.Labels "app.multi"}}' "$IMG_EX")" = "multi1_${RUN_ID}:multi2_${RUN_ID}" ]

# 3. Verify defaults, unset vs empty, host forwarding, and shell-form RUN
[ "$(docker run --rm "$IMG_EX" cat /sh_run.out)" = "SH=cli_ovr_${RUN_ID}" ]
EXPECTED="DEF=default_${RUN_ID}|OVR=cli_ovr_${RUN_ID}|BARE=__U__|EMPTY=[,SET]|HS=from_host_${RUN_ID}|HU=__U__|M1=multi1_${RUN_ID}|M2=multi2_${RUN_ID}|PWD=/opt/work_${RUN_ID}"
[ "$(docker run --rm "$IMG_EX" cat /all.out)" = "$EXPECTED" ]

# 4. Verify unpromoted ARGs do NOT enter Config.Env or container runtime printenv
CFG_ENV=$(docker image inspect -f '{{json .Config.Env}}' "$IMG_EX")
! echo "$CFG_ENV" | grep -q "OVR_V="
! echo "$CFG_ENV" | grep -q "DEF_V="
[ "$(docker run --rm "$IMG_EX" sh -c 'printenv OVR_V || echo RT_UNSET')" = "RT_UNSET" ]

cleanup
trap - EXIT
echo "CH09_LAB1_PASS"
```

### Lab 2: Global Scope, Stage Inheritance, Promotion, and 4-Layer `ARG`/`ENV` Matrix

**Goal:** Verify pre-`FROM` global `ARG` selecting base image, out-of-scope reset inside stage until redeclaration (`ARG G1` vs `ARG G2=stage_def` both with and without `--build-arg`), independent vs. derived stage isolation, `ARG -> ENV` promotion, and all four layers (`LABEL`, `RUN printenv`, `Config.Env`, container runtime `printenv`) across Cases A & B.

```bash
set -euo pipefail
RUN_ID="lab2-$(date +%s)-$$"
LAB_DIR=$(mktemp -d "/tmp/ch09-run-${RUN_ID}-XXXXXX")
LOG_DIR="$LAB_DIR/logs"
CTX_DIR="$LAB_DIR/ctx"
mkdir -p "$LOG_DIR" "$CTX_DIR"

BASE_IMG="alpine:3.20@sha256:d9e853e87e55526f6b2917df91a2115c36dd7c696a35be12163d44e6e2a4b6bc"
SYNTAX_LINE="# syntax=docker/dockerfile:1.20@sha256:26147acbda4f14c5add9946e2fd2ed543fc402884fd75146bd342a7f6271dc1d"

IMG_S0="ch09-lab2-s0-${RUN_ID}:v1"
IMG_S1="ch09-lab2-s1-${RUN_ID}:v1"
IMG_IND="ch09-lab2-ind-${RUN_ID}:v1"
IMG_DRV="ch09-lab2-drv-${RUN_ID}:v1"
IMG_A0="ch09-lab2-a0-${RUN_ID}:v1"
IMG_A1="ch09-lab2-a1-${RUN_ID}:v1"
IMG_B0="ch09-lab2-b0-${RUN_ID}:v1"
IMG_B1="ch09-lab2-b1-${RUN_ID}:v1"

cleanup() {
  local rc=$? cleanup_err=0
  cd /tmp || true
  for img in "$IMG_S0" "$IMG_S1" "$IMG_IND" "$IMG_DRV" "$IMG_A0" "$IMG_A1" "$IMG_B0" "$IMG_B1"; do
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

# 1. Global scope, FROM selection, stage reset, redeclaration (bare vs stage default), stage isolation & inheritance
cat > "$CTX_DIR/D.stages" <<DOCKERFILE
${SYNTAX_LINE}
ARG BASE_REF=${BASE_IMG}
ARG G1=g1_def
ARG G2=g2_def
ARG G_LOST=lost_in_stage

FROM \${BASE_REF} AS base_st
ARG G1
ARG G2=g2_stage_def
ARG S_ONLY=from_base_st_${RUN_ID}
ARG PROM=prom_def
ENV PROMOTED=\$PROM
RUN printf 'LOST=%s|G1=%s|G2=%s|S=%s\n' "\${G_LOST-U}" "\${G1-U}" "\${G2-U}" "\${S_ONLY}" > /base_st.out

FROM ${BASE_IMG} AS ind_st
RUN printf 'IND_S=%s\n' "\${S_ONLY-U}" > /ind_st.out

FROM base_st AS drv_st
RUN printf 'DRV_S=%s\n' "\${S_ONLY-U}" > /drv_st.out
DOCKERFILE

docker build --no-cache -q --target base_st -f "$CTX_DIR/D.stages" -t "$IMG_S0" "$CTX_DIR" >/dev/null
docker build --no-cache -q --target base_st --build-arg G1=cli_g1 --build-arg G2=cli_g2 --build-arg PROM="cli_p_${RUN_ID}" \
  -f "$CTX_DIR/D.stages" -t "$IMG_S1" "$CTX_DIR" >/dev/null
docker build --no-cache -q --target ind_st -f "$CTX_DIR/D.stages" -t "$IMG_IND" "$CTX_DIR" >/dev/null
docker build --no-cache -q --target drv_st -f "$CTX_DIR/D.stages" -t "$IMG_DRV" "$CTX_DIR" >/dev/null

[ "$(docker run --rm "$IMG_S0" cat /base_st.out)" = "LOST=U|G1=g1_def|G2=g2_stage_def|S=from_base_st_${RUN_ID}" ]
[ "$(docker run --rm "$IMG_S1" cat /base_st.out)" = "LOST=U|G1=cli_g1|G2=cli_g2|S=from_base_st_${RUN_ID}" ]
[ "$(docker run --rm "$IMG_S1" printenv PROMOTED)" = "cli_p_${RUN_ID}" ]
[ "$(docker run --rm "$IMG_IND" cat /ind_st.out)" = "IND_S=U" ]
[ "$(docker run --rm "$IMG_DRV" cat /drv_st.out)" = "DRV_S=from_base_st_${RUN_ID}" ]

# 2. Complete 4-layer ARG/ENV interaction matrix (Case A: ARG before ENV; Case B: ENV before ARG)
cat > "$CTX_DIR/D.caseA" <<DOCKERFILE
${SYNTAX_LINE}
FROM ${BASE_IMG}
ARG X=arg_def
ENV X=env_def
LABEL sub="\$X"
RUN printenv X > /run_x
DOCKERFILE

cat > "$CTX_DIR/D.caseB" <<DOCKERFILE
${SYNTAX_LINE}
FROM ${BASE_IMG}
ENV X=env_def
ARG X=arg_def
LABEL sub="\$X"
RUN printenv X > /run_x
DOCKERFILE

docker build --no-cache -q -f "$CTX_DIR/D.caseA" -t "$IMG_A0" "$CTX_DIR" >/dev/null
docker build --no-cache -q --build-arg X=cli_val -f "$CTX_DIR/D.caseA" -t "$IMG_A1" "$CTX_DIR" >/dev/null
docker build --no-cache -q -f "$CTX_DIR/D.caseB" -t "$IMG_B0" "$CTX_DIR" >/dev/null
docker build --no-cache -q --build-arg X=cli_val -f "$CTX_DIR/D.caseB" -t "$IMG_B1" "$CTX_DIR" >/dev/null

check_matrix() {
  local img="$1" exp_lbl="$2" exp_run="$3" exp_cfg="$4" exp_rt="$5"
  [ "$(docker image inspect -f '{{index .Config.Labels "sub"}}' "$img")" = "$exp_lbl" ]
  [ "$(docker run --rm "$img" cat /run_x)" = "$exp_run" ]
  docker image inspect -f '{{range .Config.Env}}{{println .}}{{end}}' "$img" | grep -qx "X=${exp_cfg}"
  [ "$(docker run --rm "$img" printenv X)" = "$exp_rt" ]
}

check_matrix "$IMG_A0" "env_def"     "env_def"     "env_def" "env_def"
check_matrix "$IMG_A1" "env_def"     "env_def"     "env_def" "env_def"
check_matrix "$IMG_B0" "arg_def"     "arg_def"     "env_def" "env_def"
check_matrix "$IMG_B1" "cli_val"     "cli_val"     "env_def" "env_def"

cleanup
trap - EXIT
echo "CH09_LAB2_PASS"
```

### Lab 3: BuildKit Cache Invalidation, Proxy Exclusions, and Platform Arguments

**Goal:** Prove via exact BuildKit `--progress=plain` vertex matching that unreferenced `ARG` preserves upstream `RUN` `CACHED` hits while invalidating downstream `RUN` steps, verify predefined `HTTP_PROXY` excludes itself from history and cache unless explicitly declared via `ARG HTTP_PROXY` (offline `.invalid` URLs only), and inspect automatic platform arguments inside a stage (`FROM --platform=$BUILDPLATFORM`, unset until stage-redeclared).

```bash
set -euo pipefail
RUN_ID="lab3-$(date +%s)-$$"
LAB_DIR=$(mktemp -d "/tmp/ch09-run-${RUN_ID}-XXXXXX")
LOG_DIR="$LAB_DIR/logs"
CTX_DIR="$LAB_DIR/ctx"
mkdir -p "$LOG_DIR" "$CTX_DIR"

BASE_IMG="alpine:3.20@sha256:d9e853e87e55526f6b2917df91a2115c36dd7c696a35be12163d44e6e2a4b6bc"
SYNTAX_LINE="# syntax=docker/dockerfile:1.20@sha256:26147acbda4f14c5add9946e2fd2ed543fc402884fd75146bd342a7f6271dc1d"

IMG_C1="ch09-lab3-c1-${RUN_ID}:v1"
IMG_C2="ch09-lab3-c2-${RUN_ID}:v1"
IMG_PRX1="ch09-lab3-prx1-${RUN_ID}:v1"
IMG_PRX2="ch09-lab3-prx2-${RUN_ID}:v1"
IMG_PRX3="ch09-lab3-prx3-${RUN_ID}:v1"
IMG_PLAT="ch09-lab3-plat-${RUN_ID}:v1"

cleanup() {
  local rc=$? cleanup_err=0
  cd /tmp || true
  for img in "$IMG_C1" "$IMG_C2" "$IMG_PRX1" "$IMG_PRX2" "$IMG_PRX3" "$IMG_PLAT"; do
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

# 1. Upstream RUN stays CACHED when later ARG changes, yet unreferenced downstream RUN invalidates
cat > "$CTX_DIR/D.cache" <<DOCKERFILE
${SYNTAX_LINE}
FROM ${BASE_IMG}
RUN echo "up_${RUN_ID}" > /up.out
ARG UNREF_ARG=v1_${RUN_ID}
RUN echo "down_${RUN_ID}" > /down.out
DOCKERFILE

docker build --progress=plain --build-arg UNREF_ARG="a_${RUN_ID}" -f "$CTX_DIR/D.cache" -t "$IMG_C1" "$CTX_DIR" > "$LOG_DIR/c1.log" 2>&1
docker build --progress=plain --build-arg UNREF_ARG="b_${RUN_ID}" -f "$CTX_DIR/D.cache" -t "$IMG_C2" "$CTX_DIR" > "$LOG_DIR/c2.log" 2>&1

assert_vertex_state "$LOG_DIR/c1.log" "up_${RUN_ID}" "DONE"
assert_vertex_state "$LOG_DIR/c1.log" "down_${RUN_ID}" "DONE"
assert_vertex_state "$LOG_DIR/c2.log" "up_${RUN_ID}" "CACHED"
assert_vertex_state "$LOG_DIR/c2.log" "down_${RUN_ID}" "DONE"

# 2. Predefined proxy ARG behavior (offline): undeclared stays CACHED & off history; declared ARG records & invalidates
cat > "$CTX_DIR/D.prx_undecl" <<DOCKERFILE
${SYNTAX_LINE}
FROM ${BASE_IMG}
RUN printf 'TAG_${RUN_ID}|UP=%s|LO=%s\n' "\${HTTP_PROXY-U}" "\${http_proxy-U}" > /prx.out
DOCKERFILE

cat > "$CTX_DIR/D.prx_decl" <<DOCKERFILE
${SYNTAX_LINE}
FROM ${BASE_IMG}
ARG HTTP_PROXY
RUN printf 'DECL_${RUN_ID}|UP=%s\n' "\${HTTP_PROXY-U}" > /prx_d.out
DOCKERFILE

docker build --progress=plain --build-arg HTTP_PROXY="http://p1.invalid:3128" \
  -f "$CTX_DIR/D.prx_undecl" -t "$IMG_PRX1" "$CTX_DIR" > "$LOG_DIR/prx1.log" 2>&1
docker build --progress=plain --build-arg HTTP_PROXY="http://p2.invalid:8080" \
  -f "$CTX_DIR/D.prx_undecl" -t "$IMG_PRX2" "$CTX_DIR" > "$LOG_DIR/prx2.log" 2>&1

assert_vertex_state "$LOG_DIR/prx1.log" "TAG_${RUN_ID}" "DONE"
assert_vertex_state "$LOG_DIR/prx2.log" "TAG_${RUN_ID}" "CACHED"
[ "$(docker run --rm "$IMG_PRX1" cat /prx.out)" = "TAG_${RUN_ID}|UP=http://p1.invalid:3128|LO=http://p1.invalid:3128" ]
! docker history --no-trunc "$IMG_PRX1" | grep -q "p1.invalid"

# Explicit ARG HTTP_PROXY invalidates cache when changed
docker build --progress=plain --build-arg HTTP_PROXY="http://p1.invalid:3128" \
  -f "$CTX_DIR/D.prx_decl" -t "$IMG_PRX3" "$CTX_DIR" > "$LOG_DIR/prx3a.log" 2>&1
docker build --progress=plain --build-arg HTTP_PROXY="http://p2.invalid:8080" \
  -f "$CTX_DIR/D.prx_decl" -t "$IMG_PRX3" "$CTX_DIR" > "$LOG_DIR/prx3b.log" 2>&1
assert_vertex_state "$LOG_DIR/prx3b.log" "DECL_${RUN_ID}" "DONE"

# 3. Automatic platform ARGs: global FROM --platform=$BUILDPLATFORM and stage redeclaration requirement
cat > "$CTX_DIR/D.plat" <<DOCKERFILE
${SYNTAX_LINE}
FROM --platform=\$BUILDPLATFORM ${BASE_IMG} AS host_builder
RUN printf 'UNDECL=%s/%s\n' "\${BUILDPLATFORM-U}" "\${TARGETARCH-U}" > /undecl.out
ARG BUILDPLATFORM TARGETPLATFORM BUILDOS BUILDARCH BUILDVARIANT TARGETOS TARGETARCH TARGETVARIANT
RUN printf 'DECL|BP=%s|BO=%s|BA=%s|BV=[%s]|TP=%s|TO=%s|TA=%s|TV=[%s]\n' \
  "\${BUILDPLATFORM}" "\${BUILDOS}" "\${BUILDARCH}" "\${BUILDVARIANT}" \
  "\${TARGETPLATFORM}" "\${TARGETOS}" "\${TARGETARCH}" "\${TARGETVARIANT}" > /decl.out
DOCKERFILE

docker build --no-cache -q -f "$CTX_DIR/D.plat" -t "$IMG_PLAT" "$CTX_DIR" >/dev/null
[ "$(docker run --rm "$IMG_PLAT" cat /undecl.out)" = "UNDECL=U/U" ]
[ "$(docker run --rm "$IMG_PLAT" cat /decl.out)" = "DECL|BP=linux/amd64|BO=linux|BA=amd64|BV=[]|TP=linux/amd64|TO=linux|TA=amd64|TV=[]" ]

cleanup
trap - EXIT
echo "CH09_LAB3_PASS"
```

### Lab 4: Image Metadata, Synthetic Secret Exposure, and Secure Alternatives

**Goal:** Prove synthetic `--build-arg` exposure in `docker history --no-trunc`, exported OCI config JSON `history[].created_by`, and `LABEL` metadata despite absence from `.Config.Env`, verify unchanged `rootfs.diff_ids` for `ARG`/`LABEL`-only metadata, and contrast with BuildKit `RUN --mount=type=secret` using `--no-cache`.

```bash
set -euo pipefail
RUN_ID="lab4-$(date +%s)-$$"
LAB_DIR=$(mktemp -d "/tmp/ch09-run-${RUN_ID}-XXXXXX")
LOG_DIR="$LAB_DIR/logs"
CTX_DIR="$LAB_DIR/ctx"
EXP_DIR="$LAB_DIR/exp"
SEC_DIR="$LAB_DIR/sec"
mkdir -p "$LOG_DIR" "$CTX_DIR" "$EXP_DIR" "$SEC_DIR"

BASE_IMG="alpine:3.20@sha256:d9e853e87e55526f6b2917df91a2115c36dd7c696a35be12163d44e6e2a4b6bc"
SYNTAX_LINE="# syntax=docker/dockerfile:1.20@sha256:26147acbda4f14c5add9946e2fd2ed543fc402884fd75146bd342a7f6271dc1d"

IMG_EXPOSED="ch09-lab4-exp-${RUN_ID}:v1"
IMG_SECURE="ch09-lab4-sec-${RUN_ID}:v1"

cleanup() {
  local rc=$? cleanup_err=0
  cd /tmp || true
  for img in "$IMG_EXPOSED" "$IMG_SECURE"; do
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

SYNTH_ARG="dummy_arg_cred_${RUN_ID}"
SYNTH_SEC="dummy_secret_mount_${RUN_ID}"
printf '%s' "$SYNTH_SEC" > "$SEC_DIR/tok"

cat > "$CTX_DIR/D.exposed" <<DOCKERFILE
${SYNTAX_LINE}
FROM ${BASE_IMG}
ARG SYNTH_ARG
LABEL meta.leak="\${SYNTH_ARG}"
RUN printf 'len=%s\n' "\${#SYNTH_ARG}" > /arg_len.out
DOCKERFILE

cat > "$CTX_DIR/D.secure" <<DOCKERFILE
${SYNTAX_LINE}
FROM ${BASE_IMG}
RUN --mount=type=secret,id=tok,target=/run/secrets/tok \
  sha256sum /run/secrets/tok | awk '{print \$1}' > /etc/sec_digest
DOCKERFILE

docker build --no-cache -q --build-arg "SYNTH_ARG=${SYNTH_ARG}" -f "$CTX_DIR/D.exposed" -t "$IMG_EXPOSED" "$CTX_DIR" >/dev/null
docker build --no-cache -q --secret "id=tok,src=$SEC_DIR/tok" -f "$CTX_DIR/D.secure" -t "$IMG_SECURE" "$CTX_DIR" >/dev/null

# 1. Verify SYNTH_ARG absent from Config.Env, YET visible in docker history, LABEL, and exported OCI history
! docker image inspect -f '{{json .Config.Env}}' "$IMG_EXPOSED" | grep -q "$SYNTH_ARG"
[ "$(docker image inspect -f '{{index .Config.Labels "meta.leak"}}' "$IMG_EXPOSED")" = "$SYNTH_ARG" ]
docker history --no-trunc "$IMG_EXPOSED" | grep -q "$SYNTH_ARG"

docker save -o "$EXP_DIR/exp.tar" "$IMG_EXPOSED"
mkdir -p "$EXP_DIR/exp" && tar -xf "$EXP_DIR/exp.tar" -C "$EXP_DIR/exp"
python3 - "$EXP_DIR/exp" "$SYNTH_ARG" <<'PY'
import json, os, sys
root, synth = sys.argv[1], sys.argv[2]
assert os.path.exists(os.path.join(root, "manifest.json")), "expected manifest.json"
manifest = json.load(open(os.path.join(root, "manifest.json")))[0]
cfg = json.load(open(os.path.join(root, manifest["Config"])))
assert not any(synth in e for e in cfg["config"].get("Env", [])), "unpromoted ARG leaked into Config.Env"
assert any(synth in h.get("created_by", "") for h in cfg.get("history", [])), "expected SYNTH_ARG in config history"
assert len(cfg["rootfs"]["diff_ids"]) == len(manifest["Layers"])
print(f"LAB4_OCI_OK history_entries={len(cfg['history'])} diff_ids={len(cfg['rootfs']['diff_ids'])}")
PY

# 2. Verify BuildKit secret mount value absent from inspected Config.Env, Labels, and docker history
! docker image inspect -f '{{json .Config}}' "$IMG_SECURE" | grep -q "$SYNTH_SEC"
! docker history --no-trunc "$IMG_SECURE" | grep -q "$SYNTH_SEC"
EXPECTED_DIGEST=$(printf '%s' "$SYNTH_SEC" | sha256sum | awk '{print $1}')
[ "$(docker run --rm "$IMG_SECURE" cat /etc/sec_digest)" = "$EXPECTED_DIGEST" ]

cleanup
trap - EXIT
echo "CH09_LAB4_PASS"
```

---

## 7. Troubleshooting and Diagnostic Workflow

### 7.1 Build Argument Diagnostic Tree

```mermaid
flowchart TD
    ST["Unexpected Build Arg Value or Cache Miss"] --> WHER{"Where did the problem appear?"}
    WHER -->|"Variable empty inside stage or FROM"| SCP{"Check ARG declaration scope"}
    SCP -->|"Used after FROM without redeclare"| RE["FROM resets pre-FROM global ARGs<br/>Add bare ARG NAME inside stage body"]
    SCP -->|"Empty inside same stage above ARG"| ORD["ARG active only from line declared<br/>Move ARG above first reference"]
    SCP -->|"UndefinedVar warning in build log"| UDW["Misspelled variable or missing ARG<br/>Declare matching ARG in scope"]

    WHER -->|"Unexpected value or missing at runtime"| ENV{"Check ARG/ENV and execution form"}
    ENV -->|"Missing in docker run env"| PRO["Unpromoted ARG stays build-only<br/>Use ENV KEY=ARG or runtime -e"]
    ENV -->|"Literal string ARG printed in RUN"| EX["Exec-form RUN skips /bin/sh<br/>Use shell-form RUN or explicit sh -c"]
    ENV -->|"Same-named ENV and ARG conflict"| MAT["Separate build ENV from Config.Env<br/>Use distinct names when promoting"]

    WHER -->|"Unexpected cache miss or secret leak"| CSEC{"Check cache key or docker history"}
    CSEC -->|"Downstream RUN missed cache"| UNR["Changed ARG affects all later RUN<br/>Defer volatile ARG below heavy RUN"]
    CSEC -->|"Proxy ARG leaked or busted cache"| PRX["Explicit ARG HTTP_PROXY disabled skip<br/>Remove ARG HTTP_PROXY unless needed"]
    CSEC -->|"Credential visible in docker history"| HLEAK["--build-arg baked into image history<br/>Switch to secret mount, rebuild, rotate"]
```

### 7.2 `ARG` Diagnostic Reference Table

| Symptom | Root Cause | Verification Command | Remediation |
| :--- | :--- | :--- | :--- |
| **`UndefinedVar` warning; blank `$VAR` after `FROM`** | Global pre-`FROM` `ARG` or `TARGETARCH` not redeclared inside stage | `docker build --progress=plain ...` | Redeclare `ARG NAME` (without value) inside consuming stage |
| **Stage-level default used instead of global default** | `ARG G=stage_def` overrides pre-`FROM` default unless `--build-arg` set | Compare build with and without `--build-arg` | Use bare `ARG G` if stage should inherit global default |
| **`RUN` step caches unexpectedly miss** | Volatile `ARG` sits above `RUN` (enters all downstream `RUN` envs) | Inspect vertex lines in `--progress=plain` | Move volatile `ARG` below heavy `COPY`/`RUN` dependency installs |
| **Unpromoted `ARG` missing in `docker run`** | `ARG` does not persist into `Config.Env` | `docker image inspect -f '{{.Config.Env}}' <img>` | Promote explicitly via `ENV VER=$VER` or pass runtime `-e` |
| **Synthetic/sensitive `--build-arg` found in `docker history`** | `--build-arg` consumed in `RUN` / `LABEL` persisted in history metadata | `docker history --no-trunc <img>` | Use `RUN --mount=type=secret`, remove leaked images, **rotate secret** |

---

## 8. Architectural Knowledge Checks

### Check 1: Pre-`FROM` Global `ARG` Disappearing Inside a Build Stage
**Scenario:** A Dockerfile starts cleanly with:
```dockerfile
ARG ALPINE_VER=3.20
ARG APP_REL=1.2.3
FROM alpine:${ALPINE_VER}
RUN printf 'rel=%s base=%s\n' "${APP_REL}" "${ALPINE_VER}" > /info
```
During build, `FROM alpine:3.20` succeeds, yet `/info` prints `rel= base=` alongside two `UndefinedVar` warnings.

**Question:** Why did `ALPINE_VER` resolve in `FROM` yet vanish inside `RUN`, and how should the stage consume both cleanly without shadowing CLI `--build-arg` values?

<details>
<summary>Expected Reasoning, Correct Answer, and Common Misconception</summary>

- **Expected Reasoning:** Apply `FROM` stage-boundary scoping for pre-`FROM` global `ARG`s and compare bare redeclaration (`ARG X`) against redeclaration with defaults.
- **Correct Answer:** Global `ARG`s defined before `FROM` apply to `FROM` lines, then immediately leave scope when `FROM` begins the stage. Adding bare **`ARG ALPINE_VER APP_REL`** inside the stage brings both back into scope while preserving global defaults and letting CLI `--build-arg` overrides win.
- **Common Misconception:** Assuming pre-`FROM` `ARG` instructions behave like global `ENV` variables available inside every stage automatically.

</details>

---

### Check 2: Same-Named `ARG` / `ENV` Order and Runtime Expectations
**Scenario:** A team inspects two Dockerfiles built with `docker/dockerfile:1.20` (`BuildKit v0.26.2`) passing `--build-arg PORT=9090`:
- Build 1: `ARG PORT=8000` followed by `ENV PORT=8080`, then `LABEL port="$PORT"` and `RUN printenv PORT > /p`.
- Build 2: `ENV PORT=8080` followed by `ARG PORT=8000`, then `LABEL port="$PORT"` and `RUN printenv PORT > /p`.

**Question:** What do `LABEL port`, `/p`, `.Config.Env`, and `docker run myimg printenv PORT` contain in Build 1 vs. Build 2?

<details>
<summary>Expected Reasoning, Correct Answer, and Common Misconception</summary>

- **Expected Reasoning:** Contrast documented `ENV` precedence (Case A) with locally verified `dockerfile:1.20` / `BuildKit v0.26.2` order behavior (Case B), separating build-time frontend/`RUN` env from persisted `Config.Env`.
- **Correct Answer:** In Build 1 (Case A), all four layers observe **`8080`**. In Build 2 (Case B), on `dockerfile:1.20` / `BuildKit v0.26.2`, `LABEL port` and `RUN printenv` observe **`9090`** (`cli_value`), whereas `.Config.Env` and container runtime `printenv PORT` retain **`8080`** because `ARG` never mutates `Config.Env`. Never share identical names across `ENV` and `ARG` expecting uniform cross-builder results; promote via distinct names.
- **Common Misconception:** Assuming `ARG PORT=8000` after `ENV PORT=8080` also updates container runtime `PORT=9090`, or assuming general docs guarantee `8080` in `RUN` across every frontend version.

</details>

---

### Check 3: Unreferenced `ARG` Cache Bust vs. Predefined `HTTP_PROXY`
**Scenario:** An image runs a heavy dependency install `RUN apk add curl` before setting `ARG GIT_SHA` at the bottom—that build hits cache cleanly on every commit. A teammate moves `ARG GIT_SHA` *above* `RUN apk add curl` (never referencing `$GIT_SHA` inside `RUN`) and simultaneously adds `ARG HTTP_PROXY` at the top so CI proxy usage stays explicit.

**Question:** Why do *both* edits cause `RUN apk add curl` cache misses across CI runs when `--build-arg GIT_SHA=...` or `--build-arg HTTP_PROXY=...` changes?

<details>
<summary>Expected Reasoning, Correct Answer, and Common Misconception</summary>

- **Expected Reasoning:** Apply BuildKit's implicit `RUN` environment cache capture for in-scope `ARG`s and Docker's explicit-declaration rule for predefined proxy `ARG`s.
- **Correct Answer:** Every `RUN` step below an active `ARG` receives that `ARG` in its build environment, invalidating downstream `RUN` cache even when `$GIT_SHA` never appears in command text. Meanwhile, predefined `HTTP_PROXY` skips cache and `history` **only when undeclared**; adding an explicit `ARG HTTP_PROXY` opts it into cache-key invalidation and history recording.
- **Common Misconception:** Assuming unreferenced `ARG` declarations or explicit `ARG HTTP_PROXY` definitions have zero effect on BuildKit `RUN` caches.

</details>

---

### Check 4: Why Unpromoted `--build-arg` Secrets Still Leak
**Scenario:** An engineer builds an image with `docker build --build-arg NPM_TOKEN=dummy_secret .` consumed inside `RUN`, then checks `docker image inspect -f '{{.Config.Env}}' img` and sees no `NPM_TOKEN`. They conclude the image is safe to push publicly.

**Question:** Where can `NPM_TOKEN` still be discovered inside the published image artifact, and what safe replacement should replace `--build-arg`?

<details>
<summary>Expected Reasoning, Correct Answer, and Common Misconception</summary>

- **Expected Reasoning:** Separate runtime `Config.Env` from OCI `history[].created_by`, `LABEL`s, and build provenance attestations, then apply BuildKit secret mounts.
- **Correct Answer:** Even without entering `Config.Env`, consumed build arguments are observable in **`docker history --no-trunc`**, image config JSON **`history[].created_by`**, any **`LABEL`** referencing them, and provenance attestations when enabled. Remove `ARG NPM_TOKEN`, switch to **`RUN --mount=type=secret,id=npm_tok,...`**, rebuild/replace any published artifacts, and rotate the exposed credential.
- **Common Misconception:** Assuming absence from `Config.Env` equals confidentiality inside a published container image.

</details>

---

## 9. Engineering Takeaways and Transition to USER

### Production `ARG` Engineering Checklist

1. **Scope `ARG` Tightly and Defer Volatile Arguments:** Declare pre-`FROM` global `ARG`s only for `FROM` tags/platforms, redeclare bare `ARG NAME` cleanly inside each consuming stage, and place fast-changing `ARG`s (`GIT_SHA`, `BUILD_DATE`) **below** expensive `RUN` dependency installs.
2. **Keep `ENV` and `ARG` Names Distinct When Promoting:** Do not rely on order-dependent same-name shadowing between `ENV` and `ARG`; promote non-sensitive build metadata explicitly via `ENV APP_VER=$BUILD_VER` or OCI `LABEL`s.
3. **Leverage Automatic Platform & Undeclared Proxy Built-Ins Properly:** Redeclare `ARG BUILDPLATFORM TARGETARCH` inside stages only when cross-compiling, use `FROM --platform=$BUILDPLATFORM` for native build stages, and leave predefined proxy variables undeclared unless intentional cache invalidation is required.
4. **Never Pass Credentials via `ARG`:** Keep tokens out of `--build-arg`; use BuildKit `RUN --mount=type=secret` with non-secret `CACHEBUST` / `--no-cache` when rotated secrets must re-evaluate.

### Cross-References & Next Chapter

- **Next Instruction:** Proceed to [Chapter 10: The USER Instruction](10-user-instruction.md) to configure least-privilege runtime UID/GID execution, non-root file ownership during builds, and permission boundaries.
- **Related Deep-Dive Chapters:**
  - [Chapter 01 (`FROM`)](01-from-instruction.md), [Chapter 05 (`RUN`)](05-run-instruction.md), [Chapter 06 (`CMD`)](06-cmd-instruction.md), [Chapter 08 (`ENV`)](08-env-instruction.md) & [Chapter 34 (`Multi-Stage Patterns`)](34-multi-stage-patterns.md)
  - [Chapter 19 (`Image Inspection`)](19-image-inspection.md), [Chapter 21 (`Layer Caching`)](21-layer-caching-internals.md) & [Chapter 23 (`Container Security`)](23-container-security.md)
