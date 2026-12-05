# LABEL Explained: Image Metadata, OCI Standards, Configuration Digests, and Operational Traceability

---

## 1. LABEL — Overview and Mental Model

### 1.1 Descriptive Image Metadata vs. Runtime Configuration and Filesystem Layers

The `LABEL` instruction attaches structured **key-value string metadata** to a container image's configuration object (`config.Labels` in OCI / `.Config.Labels` in `docker image inspect`). Labels answer operational questions about an image—what software it packages, which Git commit built it, which team owns it, and how its license applies—without modifying the container's runtime filesystem or process environment.

```dockerfile
# syntax=docker/dockerfile:1.20
FROM alpine:3.20

ARG APP_VERSION=1.4.0
ARG GIT_SHA=abc1234

LABEL org.opencontainers.image.title="metrics-collector" \
      org.opencontainers.image.version="${APP_VERSION}" \
      org.opencontainers.image.revision="${GIT_SHA}" \
      com.example.team="platform-observability"
```

Crucially, `LABEL` is **not** a runtime configuration mechanism (`ENV`), a build-time parameter (`ARG`), or a mutable pointer (`tag`). Adding `LABEL version="1.4.0"` does not expose `$version` to application processes, nor does it tag the image as `:1.4.0`.

### 1.2 Comparing `LABEL`, `ENV`, `ARG`, OCI Annotations, and Runtime Container Labels

| Mechanism | Storage Location | Available to App Process Env? | Mutates Image Filesystem (`diff_ids`)? | Inherits Across `FROM <stage>`? | Primary Engineering Purpose |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`LABEL`** | Image config (`config.Labels`) | **No** | **No** (`empty_layer: true`) | **Yes** (and copied to containers at create) | Descriptive image provenance, inventory, ownership |
| **`ENV`** ([Ch 08](08-env-instruction.md)) | Image config (`config.Env`) | **Yes** | **No** (`empty_layer: true`) | **Yes** | Runtime defaults, paths, and app configuration |
| **`ARG`** ([Ch 09](09-arg-instruction.md)) | Build-time frontend/env only | **No** (unless promoted) | **No** | Derived `FROM` stages only | Inject build versions, Git SHAs, platform parameters |
| **OCI `annotations`** | OCI manifest / index JSON | **No** | **No** | Not via Dockerfile `LABEL` | Registry/platform descriptor metadata (`--annotation`) |
| **`docker run --label`** | Container config only | **No** | **No** | **No** (container-only) | Creation-time runtime tagging without altering source image |

---

## 2. Visual Metadata and Image Lifecycle

Keep **Dockerfile/CLI build inputs**, **image configuration vs. filesystem digests**, **stage and container inheritance**, and **OCI annotation placement** cleanly separated:

![Dockerfile LABEL Metadata Lifecycle, Image Identity, Inheritance, Runtime Overrides, and Operational Inspection](assets/label/label-metadata-and-image-lifecycle.svg)

```mermaid
flowchart TD
    INP["Dockerfile LABEL, ARG/ENV Substitution,<br/>and docker build --label"] --> CFG["OCI Image Configuration config.Labels<br/>empty_layer: true and unchanged diff_ids"]
    CFG --> ID["Config Digest and Manifest Digest Change<br/>while Compressed Layer Blobs Stay Identical"]

    CFG --> STG{"Multi-Stage Boundary"}
    STG -->|"Derived stage: FROM builder"| INH["Inherits builder Labels;<br/>same key replaces value"]
    STG -->|"Independent stage: FROM base"| RST["Starts with base image Labels;<br/>drops earlier builder Labels"]

    INH --> CTN["Container Create Copies Image Labels<br/>plus docker run --label / --label-file"]
    RST --> CTN

    CTN --> IMM["Source Image ID and Config.Labels<br/>Remain Completely Immutable"]
    CFG --> OPS["Operational Inspection and Filtering<br/>docker inspect, docker ps/images --filter"]
```

---

## 3. Syntax, Variable Expansion, and Metadata Semantics

### 3.1 Single-Key, Multi-Key, Quoting, Line Continuation, and String Storage

Per the [Dockerfile `LABEL` reference](https://docs.docker.com/reference/dockerfile/#label), `LABEL` accepts one or more `<key>=<value>` pairs on a single instruction (`LABEL k1=v1 k2=v2`) or across multiple lines via `\` continuation:

```dockerfile
LABEL org.opencontainers.image.title="api-gateway" \
      com.example.description="Quoted value with spaces and \"escaped\" quotes" \
      com.example.count=42 \
      com.example.enabled=true \
      com.example.empty_quoted="" \
      com.example.empty_bare=
```

Empirically verified parser rules on `docker/dockerfile:1.20` (`BuildKit v0.26.2`):

- **Values Are Always Strings:** Unquoted numbers (`42`) and booleans (`true`) are serialized as JSON strings (`"42"`, `"true"`), never JSON numbers or booleans.
- **Empty Values vs. Missing Keys:** Both `k=""` and `k=` create key `k` with empty string value `""` in `.Config.Labels`. Only omitting the key leaves it absent from the map.
- **Line Continuation vs. Raw Newlines:** A trailing `\` inside double quotes (`"lineA \
lineB"`) acts as a Dockerfile line continuation and collapses into `"lineA lineB"`. By contrast, writing an **unescaped physical newline** inside quotes triggers a `dockerfile parse error` (`unknown instruction`), whereas `\n` inside `"first\nsecond"` is preserved literally (`first\nsecond`).
- **Duplicate Keys Overwrite Prior Values:** Repeating a key within the same `LABEL` line (`dup="a" dup="b"`) or across subsequent `LABEL` instructions keeps only the **last** value (`"b"`). Earlier values do not remain in `.Config.Labels` (though prior `LABEL` lines remain visible in `docker history`).

### 3.2 `ARG` and `ENV` Substitution, Escaping, and `UndefinedVar`

`LABEL` participates in [Dockerfile Environment Replacement](https://docs.docker.com/reference/dockerfile/#environment-replacement) ([Chapter 08](08-env-instruction.md), [Chapter 09](09-arg-instruction.md)):

- **Double-Quoted or Unquoted Expansion (`"$VAR"`):** Expands in-scope `ARG` and `ENV` variables (`expanded="$BUILD_VER:$APP_MODE"` -> `"1.2.3:prod"`).
- **Single-Quoted and Backslash Escaping (`'$VAR'` and `\$VAR`):** On `dockerfile:1.20`, both single quotes (`squote='$APP_MODE'`) and escaped dollar signs (`literal="\$BUILD_VER"`) suppress frontend substitution and store literal `"$APP_MODE"` / `"$BUILD_VER"`.
- **Undefined Variables (`UndefinedVar`):** Referencing an unset or out-of-scope variable (such as `undef="$UNDEF_X"`) emits build warning **`UndefinedVar: Usage of undefined variable '$UNDEF_X'`** and stores `""`.

### 3.3 The Deprecated `MAINTAINER` Instruction

Older Dockerfiles used `MAINTAINER <name>` to record an author string. Modern Dockerfiles deprecate `MAINTAINER` in favor of `LABEL org.opencontainers.image.authors="..."`:

- **Verified Local Behavior (`dockerfile:1.20`):** `MAINTAINER Alice Maintainer <alice@example.com>` emits build warning **`MaintainerDeprecated: Maintainer instruction is deprecated in favor of using label`**, populates the image's top-level `.Author` field (`author` in OCI config JSON), and adds **no** entry to `.Config.Labels`. Notice also that `MAINTAINER` takes the rest of the line verbatim without stripping quotes if quoted.

---

## 4. Image Configuration, Inheritance, and Overrides

### 4.1 Image Identity, Config Digests, Diff IDs, and Manifest Digests

Understanding `LABEL` requires distinguishing six separate identifiers defined by Docker and the [OCI Image Specification](https://github.com/opencontainers/image-spec/blob/main/config.md):

| Identifier | Where It Lives | Changes When Only `LABEL` Changes? | Engineering Meaning |
| :--- | :--- | :--- | :--- |
| **Image Config Digest** | SHA-256 of serialized `config` JSON | **Yes** | Unique content-addressed identity of image metadata + layer list (also reported as `.Id` on stores without an outer OCI index) |
| **OCI Manifest Digest** | SHA-256 of manifest JSON (`application/vnd.oci.image.manifest.v1+json`) | **Yes** (references new `config.digest`) | Immutable pull-by-digest single-platform manifest reference |
| **OCI Index Digest & Docker `.Id`** | SHA-256 of `application/vnd.oci.image.index.v1+json` (reported as `.Id` / `.Descriptor.digest` on Docker `29.1.3`) | **Yes** | Multi-platform / index entry point referencing the platform manifest and any attached manifests (e.g., attestations) |
| **Compressed Layer Blob Digests** | `manifest.layers[].digest` (`tar+gzip` / `zstd`) | **No** (under tested conditions) | Registry transfer blobs for filesystem changes (equality observed on `BuildKit v0.26.2` with `gzip`; not a universal guarantee across all compression/re-packing modes) |
| **Uncompressed `rootfs.diff_ids`** | `config.rootfs.diff_ids` (`.RootFS.Layers`) | **No** | Content hashes of unpacked filesystem layers |
| **Image Tag (`repo:tag`)** | Mutable human-readable pointer | **Reassigned** if rebuilt with same `-t` | Mutable label pointer, not content identity |

Because `LABEL` writes only to `config.Labels` and emits a history record with `"empty_layer": true`, **changing a single label changes the serialized image configuration digest, the platform OCI manifest digest, and the outer OCI index `.Id`**, while `rootfs.diff_ids`—and, under the tested `BuildKit v0.26.2` `gzip` conditions, compressed layer blob digests—remain identical.

> [!NOTE]
> **Same-Image Identity Evidence (`Docker 29.1.3` / OCI Image Store):** Inspecting a loaded image built with `docker build` on Docker `29.1.3` showed `.Id` equal to `.Descriptor.digest` (`Descriptor.mediaType: "application/vnd.oci.image.index.v1+json"`), **not** the inner `config.digest`. Unpacking `docker save` from the exact same loaded image resolved that index (`sha256:93dfae02...`) into two child manifests: the `linux/amd64` platform manifest (`sha256:f936b24e...`, referencing serialized image config `sha256:35e3976e...`) and a BuildKit attestation manifest (`vnd.docker.reference.type: "attestation-manifest"`, `sha256:0eefa675...`). Across a second identical build 2 seconds later (`ch11-ident:2`), the loaded image's platform manifest (`sha256:f936b24e...`), serialized image config (`sha256:35e3976e...`), and layer digests remained identical, while the attached attestation manifest changed (`sha256:2108870b...`), producing a different outer `.Id` / `.Descriptor.digest` (`sha256:c313dc9d...`). *(Separately, direct `docker buildx build --output type=oci` exports also recorded a build-time `org.opencontainers.image.created` annotation on the outer `index.json` descriptor.)* Always inspect the inner platform manifest and serialized `config` JSON inside exported archives when comparing content identity!

> [!NOTE]
> **Inspecting Exported Archives Accurately:** Never treat `0B` in `docker history` as standalone proof that filesystem layers are unchanged, and do **not** confuse `docker save`'s `manifest.json` index array with an OCI image manifest (`application/vnd.oci.image.manifest.v1+json`). When inspecting `docker save` or `docker buildx build --output type=oci`, resolve the config and manifest paths dynamically from `manifest.json` or `index.json` rather than hardcoding archive filenames.

### 4.2 `LABEL` Placement and BuildKit Cache Behavior

How `LABEL` interacts with build caching depends on the builder architecture:

- **Observed Local Behavior (`BuildKit v0.26.2`, `docker/dockerfile:1.20`):** Under BuildKit's DAG solver, changing a literal `LABEL` **before** or **after** stable `COPY` and `RUN` instructions leaves both the `COPY` and `RUN` vertices **`CACHED`**. BuildKit attaches `LABEL` metadata to the image configuration without dirtying the filesystem snapshot passed into `COPY`/`RUN`.
- **Two Important Qualifications:**
  1. Legacy sequential builders (pre-BuildKit) invalidated every subsequent step after a changed `LABEL` line, so placing volatile labels near the bottom of a Dockerfile remains good cross-builder hygiene.
  2. If a `LABEL` consumes a changing `ARG` declared *above* `RUN` steps, changing that `--build-arg` still invalidates downstream `RUN` caches because active `ARG`s enter `RUN` environments ([Chapter 09 §5.1](09-arg-instruction.md)).

### 4.3 Base-Image Inheritance, Multi-Stage Rules, and Build CLI Overrides

- **Base-Image Inheritance & Key Replacement:** A child image inherits all labels defined in its `FROM` base image. Declaring `LABEL` in the child replaces only matching keys while preserving unrelated base keys.
- **Derived vs. Independent Multi-Stage Builds ([Chapter 01](01-from-instruction.md), [Chapter 34](34-multi-stage-patterns.md)):**
  - **Derived stage (`FROM builder AS runtime`):** Inherits `builder`'s entire `.Config.Labels` map.
  - **Independent stage (`FROM alpine:3.20 AS runtime`):** Discards labels set in earlier unrelated stages, starting instead with whatever labels the selected base image (`alpine:3.20` or another base) defines—not necessarily an empty map if that base carries labels.
- **Build-Time CLI Overrides (`docker build --label`):** Passing `--label key=cli_val` overrides matching Dockerfile `LABEL` keys and adds new keys to the final built image's `.Config.Labels`. Repeating `--label key=v1 --label key=v2` applies the last CLI value (`v2`).

### 4.4 Container Creation Overrides and Source Image Immutability

When a container is created (`docker create` or `docker run`), Docker initializes the container's `.Config.Labels` from the source image and applies any runtime flags:

- **`docker run --label k=v`** and **`--label-file <path>`:** Add or replace labels on that **container** at creation time (later `--label` flags override `--label-file` and earlier `--label` entries on duplicate keys).
- **Creation-Time Only:** Ordinary Docker container metadata is set when the container is created; you cannot freely mutate existing container labels in place after creation without recreating the container.
- **Source Image Immutability:** Runtime `--label` and `--label-file` flags **never modify the source image's `.Id` or `.Config.Labels`**.
- **Filtering:** Query labeled resources with `docker images --filter "label=key=val"` and `docker ps -a --filter "label=key=val"` (or `--filter "label=key"` for presence).

---

## 5. OCI Standards, Build Cache, and Production Traceability

### 5.1 Standardized `org.opencontainers.image.*` Keys and Formats

The [OCI Pre-Defined Annotation Keys specification](https://github.com/opencontainers/image-spec/blob/main/annotations.md) defines 13 standard `org.opencontainers.image.*` keys commonly adopted in Dockerfile `LABEL` instructions:

| Key (`org.opencontainers.image.*`) | Expected Format / Semantics |
| :--- | :--- |
| **`created`** | Date and time image was built in **RFC 3339** format (e.g., `2026-12-05T09:00:00Z`) |
| **`authors`** | Contact details of people or organization responsible for the image (replaces `MAINTAINER`) |
| **`url`** | URL to find more information on the image |
| **`documentation`** | URL to get documentation on using the image |
| **`source`** | URL to get source code for building the image (e.g., Git repository URL) |
| **`version`** | Version of the packaged software (commonly SemVer or matching VCS tag) |
| **`revision`** | Source control revision identifier for the packaged software (e.g., full Git commit SHA) |
| **`vendor`** | Name of the distributing entity, organization, or individual |
| **`licenses`** | License(s) under which contained software is distributed as an **SPDX License Expression** (e.g., `Apache-2.0`, `MIT`) |
| **`title`** | Human-readable title of the image (e.g., `edge-proxy`) |
| **`description`** | Human-readable description of the software packaged in the image |
| **`base.name`** | Image reference (name and tag/digest) of the **immediate** base image in `FROM` (not intermediate builder stages) |
| **`base.digest`** | **Manifest or index digest** (`sha256:...`) of the immediate base image (such as a registry `RepoDigests` value—never fabricate from an inner config digest or local-only non-registry `.Id`) |

*(Note: The older `org.label-schema.*` namespace is deprecated in favor of `org.opencontainers.image.*`.)*

### 5.2 Image Configuration Labels vs. OCI Manifest / Index Annotations

Identical `org.opencontainers.image.*` key names appear in two distinct OCI places that are **not interchangeable**:

1. **Image Configuration Labels (`config.Labels`):** Written by Dockerfile `LABEL` and `docker build --label`; visible via `docker image inspect`.
2. **OCI Manifest / Index `annotations`:** Stored on the outer OCI manifest or multi-platform index descriptors (for example, `docker buildx build --output type=oci` automatically attaches `org.opencontainers.image.created` on the `index.json` manifest descriptor, and Buildx supports `--annotation "index,manifest:key=val"` during registry pushes or OCI exports—documentation-only for registry push workflows). Registries, scanners, and signature tools often query **manifest/index annotations** directly without downloading the image config blob, while `docker image inspect` reads **`config.Labels`**.

### 5.3 Production Traceability, Reproducibility, and Security Boundaries

- **Reverse-DNS Custom Namespaces:** Prefix organization-specific keys with a reverse-DNS domain (`com.example.service`, `io.platform.tier`) to avoid collisions with third-party base images or OCI keys.
- **Volatile Timestamps vs. Reproducible Builds:** Injecting per-build `created` timestamps or CI run IDs via `--build-arg` changes `config.Labels`—and therefore changes the serialized image configuration digest, platform manifest digest, and outer `.Id`—on every build, even when source code and filesystem layers are identical. When byte-for-byte reproducible digests are required, pin `created` to the Git commit timestamp (`SOURCE_DATE_EPOCH`) or place volatile timestamps only in CI attestation records rather than `config.Labels`.
- **Never Store Secrets in `LABEL`:** Labels are plain unencrypted strings embedded in image config JSON, `docker history --no-trunc`, and container inspection output. Never place API tokens, passwords, or private keys in `LABEL` (even synthetic placeholder tokens are immediately readable via `docker image inspect` and `docker history`).
- **Descriptive Metadata != Cryptographic Provenance:** Anyone can write `LABEL org.opencontainers.image.revision="verified"`. Labels are self-asserted claims, **not** cryptographic signatures, SLSA attestations, or runtime security policies. Use image signing (e.g., Cosign/Notary) and BuildKit provenance attestations for verifiable supply-chain trust.
- **Orchestrator Metadata Is Separate (Documentation-Only):** Docker Compose service/container `labels` (`compose.yaml`) and Kubernetes `metadata.labels` / `metadata.annotations` (Pod/Deployment objects) govern orchestrator scheduling, routing, and grouping; they are separate metadata systems from the OCI `config.Labels` embedded inside container images.

---

## 6. Hands-on Engineering Laboratories

All four laboratories run under `bash -euo pipefail`, pin `alpine:3.20@sha256:d9e853e87e55526f6b2917df91a2115c36dd7c696a35be12163d44e6e2a4b6bc` and `# syntax=docker/dockerfile:1.20@sha256:26147acbda4f14c5add9946e2fd2ed543fc402884fd75146bd342a7f6271dc1d`, enforce a `>= 2.5 GiB` disk floor, compare exact JSON values via Python, propagate cleanup failures without masking test failures, and emit `CH11_LAB*_PASS` only after explicit cleanup succeeds.

### Lab 1: `LABEL` Syntax and Variable Expansion

**Goal:** Verify single-key and multi-key `LABEL` syntax, quoted spaces, escaped quotes, `\` line continuation vs. raw-newline parse failure, string serialization of numbers/booleans, empty values vs. omitted keys, duplicate-key replacement, `ARG`/`ENV` expansion vs. `'...'`/`\$VAR` escaping, `UndefinedVar`, and `MaintainerDeprecated` behavior.

```bash
set -euo pipefail
RUN_ID="lab1-$(date +%s)-$$"
LAB_DIR=$(mktemp -d "/tmp/ch11-run-${RUN_ID}-XXXXXX")
LOG_DIR="$LAB_DIR/logs"
CTX_DIR="$LAB_DIR/ctx"
mkdir -p "$LOG_DIR" "$CTX_DIR"

BASE_IMG="alpine:3.20@sha256:d9e853e87e55526f6b2917df91a2115c36dd7c696a35be12163d44e6e2a4b6bc"
SYNTAX_LINE="# syntax=docker/dockerfile:1.20@sha256:26147acbda4f14c5add9946e2fd2ed543fc402884fd75146bd342a7f6271dc1d"

IMG_SYN="ch11-lab1-${RUN_ID}:syntax"
IMG_BAD="ch11-lab1-${RUN_ID}:badnl"

cleanup() {
  local rc=$? cleanup_err=0
  cd /tmp || true
  for img in "$IMG_SYN" "$IMG_BAD"; do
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

sed -e "s|__SYNTAX__|${SYNTAX_LINE}|g" \
    -e "s|__BASE__|${BASE_IMG}|g" \
    -e "s|__RID__|${RUN_ID}|g" <<'DOCKERFILE' > "$CTX_DIR/Dockerfile"
__SYNTAX__
FROM __BASE__
MAINTAINER "Example Maintainer <maint@example.com>"
ARG BUILD_VER=2.1.0
ENV APP_MODE=staging
LABEL single=val___RID__
LABEL spaced="hello world" escaped="say \"ok\"" \
      num=42 flag=true empty_q="" empty_b= \
      cont="part1 \
part2" \
      litnl="first\nsecond" \
      dup="first_in_line" dup="second_in_line" \
      expanded="${BUILD_VER}:${APP_MODE}" \
      escaped_var="\${BUILD_VER}" \
      squote='${APP_MODE}' \
      undef="${MISSING_VAR_UNDEF}"
LABEL dup="later_instruction"
DOCKERFILE

docker build --no-cache --progress=plain -f "$CTX_DIR/Dockerfile" -t "$IMG_SYN" "$CTX_DIR" > "$LOG_DIR/build.log" 2>&1

grep -q "MaintainerDeprecated" "$LOG_DIR/build.log"
grep -qF "UndefinedVar: Usage of undefined variable" "$LOG_DIR/build.log"
grep -qF "MISSING_VAR_UNDEF" "$LOG_DIR/build.log"

AUTHOR_VAL=$(docker image inspect -f '{{.Author}}' "$IMG_SYN")
[ "$AUTHOR_VAL" = '"Example Maintainer <maint@example.com>"' ]

LABELS_JSON=$(docker image inspect -f '{{json .Config.Labels}}' "$IMG_SYN")
python3 - "$LABELS_JSON" "$RUN_ID" <<'PY'
import json, sys
labels = json.loads(sys.argv[1])
rid = sys.argv[2]
expected = {
    "single": f"val_{rid}",
    "spaced": "hello world",
    "escaped": 'say "ok"',
    "num": "42",
    "flag": "true",
    "empty_q": "",
    "empty_b": "",
    "cont": "part1 part2",
    "litnl": r"first\nsecond",
    "dup": "later_instruction",
    "expanded": "2.1.0:staging",
    "escaped_var": "${BUILD_VER}",
    "squote": "${APP_MODE}",
    "undef": "",
}
for k, v in expected.items():
    assert k in labels and labels[k] == v, f"{k}: got {labels.get(k)!r}, expected {v!r}"
    assert isinstance(labels[k], str), f"{k} not str"
assert "maintainer" not in labels and "org.opencontainers.image.authors" not in labels, labels
assert "nonexistent_key" not in labels
PY

# Verify unescaped raw newline inside double-quoted LABEL triggers a Dockerfile parse error
cat > "$CTX_DIR/Dockerfile.badnl" <<DOCKERFILE
${SYNTAX_LINE}
FROM ${BASE_IMG}
LABEL broken="line1
line2"
DOCKERFILE
set +e
docker build -f "$CTX_DIR/Dockerfile.badnl" -t "$IMG_BAD" "$CTX_DIR" > "$LOG_DIR/badnl.log" 2>&1
BAD_RC=$?
set -e
[ "$BAD_RC" -ne 0 ]
grep -q "dockerfile parse error" "$LOG_DIR/badnl.log"

cleanup
trap - EXIT
echo "CH11_LAB1_PASS"
```

**Expected Output:** `CH11_LAB1_PASS`, proving string-only storage, duplicate-key replacement, `\` continuation vs. raw-newline parse failure, `$ARG`/`$ENV` expansion vs. `'...'`/`\$VAR` escaping, `UndefinedVar`, and `MaintainerDeprecated` populating `.Author` without adding `.Config.Labels` entries.

---

### Lab 2: Image Configuration, Inheritance, and Overrides

**Goal:** Verify base-image label inheritance, key-specific replacement preserving unrelated keys, derived-stage (`FROM base`) inheritance vs. independent-stage (`FROM alpine:...`) isolation, and `docker build --label` precedence including repeated CLI `--label` flags.

```bash
set -euo pipefail
RUN_ID="lab2-$(date +%s)-$$"
LAB_DIR=$(mktemp -d "/tmp/ch11-run-${RUN_ID}-XXXXXX")
LOG_DIR="$LAB_DIR/logs"
CTX_DIR="$LAB_DIR/ctx"
mkdir -p "$LOG_DIR" "$CTX_DIR"

BASE_IMG="alpine:3.20@sha256:d9e853e87e55526f6b2917df91a2115c36dd7c696a35be12163d44e6e2a4b6bc"
SYNTAX_LINE="# syntax=docker/dockerfile:1.20@sha256:26147acbda4f14c5add9946e2fd2ed543fc402884fd75146bd342a7f6271dc1d"

IMG_BASE="ch11-lab2-${RUN_ID}:base"
IMG_DERIVED="ch11-lab2-${RUN_ID}:derived"
IMG_IND="ch11-lab2-${RUN_ID}:independent"
IMG_CLI="ch11-lab2-${RUN_ID}:cli"

cleanup() {
  local rc=$? cleanup_err=0
  cd /tmp || true
  for img in "$IMG_BASE" "$IMG_DERIVED" "$IMG_IND" "$IMG_CLI"; do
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

# 1. Build a labeled base image
cat > "$CTX_DIR/Dockerfile.base" <<DOCKERFILE
${SYNTAX_LINE}
FROM ${BASE_IMG}
LABEL com.example.keep="from_base_${RUN_ID}" \
      com.example.replace="base_v1"
DOCKERFILE
docker build --no-cache -f "$CTX_DIR/Dockerfile.base" -t "$IMG_BASE" "$CTX_DIR" > "$LOG_DIR/base.log" 2>&1

# 2. Multi-stage: derived inherits and replaces selectively; independent resets to alpine:3.20 base
cat > "$CTX_DIR/Dockerfile.stages" <<DOCKERFILE
${SYNTAX_LINE}
FROM ${IMG_BASE} AS builder
LABEL com.example.replace="builder_v2" \
      com.example.builder_only="present"

FROM builder AS derived
LABEL com.example.stage="derived"

FROM ${BASE_IMG} AS independent
LABEL com.example.stage="independent"
DOCKERFILE

docker build --no-cache --target derived -f "$CTX_DIR/Dockerfile.stages" -t "$IMG_DERIVED" "$CTX_DIR" > "$LOG_DIR/derived.log" 2>&1
docker build --no-cache --target independent -f "$CTX_DIR/Dockerfile.stages" -t "$IMG_IND" "$CTX_DIR" > "$LOG_DIR/ind.log" 2>&1

# 3. CLI --label overrides Dockerfile key and repeated --label applies last value
docker build --no-cache --target derived \
  --label com.example.stage=cli_first \
  --label com.example.stage=cli_final \
  --label com.example.cli_added="added_${RUN_ID}" \
  -f "$CTX_DIR/Dockerfile.stages" -t "$IMG_CLI" "$CTX_DIR" > "$LOG_DIR/cli.log" 2>&1

DER_JSON=$(docker image inspect -f '{{json .Config.Labels}}' "$IMG_DERIVED")
IND_JSON=$(docker image inspect -f '{{json .Config.Labels}}' "$IMG_IND")
CLI_JSON=$(docker image inspect -f '{{json .Config.Labels}}' "$IMG_CLI")

python3 - "$DER_JSON" "$IND_JSON" "$CLI_JSON" "$RUN_ID" <<'PY'
import json, sys
der, ind, cli, rid = json.loads(sys.argv[1]), json.loads(sys.argv[2]), json.loads(sys.argv[3]), sys.argv[4]

assert der == {
    "com.example.keep": f"from_base_{rid}",
    "com.example.replace": "builder_v2",
    "com.example.builder_only": "present",
    "com.example.stage": "derived",
}, der

assert ind == {"com.example.stage": "independent"}, ind

assert cli == {
    "com.example.keep": f"from_base_{rid}",
    "com.example.replace": "builder_v2",
    "com.example.builder_only": "present",
    "com.example.stage": "cli_final",
    "com.example.cli_added": f"added_{rid}",
}, cli
PY

cleanup
trap - EXIT
echo "CH11_LAB2_PASS"
```

**Expected Output:** `CH11_LAB2_PASS`, verifying inherited keys stay intact during key-specific replacement, derived stages inherit prior labels while independent stages reset to their `FROM` base image's labels, and `docker build --label` overrides Dockerfile values with last-CLI-wins precedence.

---

### Lab 3: Metadata, Image Identity, and Build Cache

**Goal:** Compare controlled builds with identical filesystem inputs and unique per-run seeds across (1) initial build, (2) repeated identical build, (3) changed literal `LABEL` *before* `COPY`/`RUN`, and (4) changed literal `LABEL` *after* `COPY`/`RUN`. Verify `CACHED` vertices in plain progress logs, distinct image `.Id` (config digests), identical `rootfs.diff_ids`, `empty_layer: true` in dynamically resolved `docker save` config JSON, and OCI manifest/config/layer digests via `docker buildx build --output type=oci`.

```bash
set -euo pipefail
RUN_ID="lab3-$(date +%s)-$$"
LAB_DIR=$(mktemp -d "/tmp/ch11-run-${RUN_ID}-XXXXXX")
LOG_DIR="$LAB_DIR/logs"
CTX_DIR="$LAB_DIR/ctx"
EXP_DIR="$LAB_DIR/save_exp"
OCI1_DIR="$LAB_DIR/oci1"
OCI1R_DIR="$LAB_DIR/oci1r"
OCI2_DIR="$LAB_DIR/oci2"
mkdir -p "$LOG_DIR" "$CTX_DIR" "$EXP_DIR" "$OCI1_DIR" "$OCI1R_DIR" "$OCI2_DIR"

BASE_IMG="alpine:3.20@sha256:d9e853e87e55526f6b2917df91a2115c36dd7c696a35be12163d44e6e2a4b6bc"
SYNTAX_LINE="# syntax=docker/dockerfile:1.20@sha256:26147acbda4f14c5add9946e2fd2ed543fc402884fd75146bd342a7f6271dc1d"

IMG_1="ch11-lab3-${RUN_ID}:c1"
IMG_1R="ch11-lab3-${RUN_ID}:c1r"
IMG_2="ch11-lab3-${RUN_ID}:c2"
IMG_3="ch11-lab3-${RUN_ID}:c3"

cleanup() {
  local rc=$? cleanup_err=0
  cd /tmp || true
  for img in "$IMG_1" "$IMG_1R" "$IMG_2" "$IMG_3"; do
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

printf 'payload_%s\n' "$RUN_ID" > "$CTX_DIR/payload.txt"
chmod 0644 "$CTX_DIR/payload.txt"

cat > "$CTX_DIR/Df.base" <<DOCKERFILE
${SYNTAX_LINE}
FROM ${BASE_IMG}
LABEL com.example.pos="before_v1_${RUN_ID}"
COPY payload.txt /payload.txt
RUN sh -c 'cat /payload.txt > /processed_${RUN_ID}.txt'
LABEL com.example.after="after_v1_${RUN_ID}"
DOCKERFILE

cat > "$CTX_DIR/Df.before" <<DOCKERFILE
${SYNTAX_LINE}
FROM ${BASE_IMG}
LABEL com.example.pos="before_v2_${RUN_ID}"
COPY payload.txt /payload.txt
RUN sh -c 'cat /payload.txt > /processed_${RUN_ID}.txt'
LABEL com.example.after="after_v1_${RUN_ID}"
DOCKERFILE

cat > "$CTX_DIR/Df.after" <<DOCKERFILE
${SYNTAX_LINE}
FROM ${BASE_IMG}
LABEL com.example.pos="before_v1_${RUN_ID}"
COPY payload.txt /payload.txt
RUN sh -c 'cat /payload.txt > /processed_${RUN_ID}.txt'
LABEL com.example.after="after_v2_${RUN_ID}"
DOCKERFILE

# 1. Initial build, repeated identical build, changed LABEL before RUN, changed LABEL after RUN
docker build --progress=plain -f "$CTX_DIR/Df.base" -t "$IMG_1" "$CTX_DIR" > "$LOG_DIR/b1.log" 2>&1
docker build --progress=plain -f "$CTX_DIR/Df.base" -t "$IMG_1R" "$CTX_DIR" > "$LOG_DIR/b1r.log" 2>&1
docker build --progress=plain -f "$CTX_DIR/Df.before" -t "$IMG_2" "$CTX_DIR" > "$LOG_DIR/b2.log" 2>&1
docker build --progress=plain -f "$CTX_DIR/Df.after" -t "$IMG_3" "$CTX_DIR" > "$LOG_DIR/b3.log" 2>&1

# Assert COPY and RUN vertices are CACHED on repeat, before-change, and after-change on BuildKit v0.26.2
for lf in "$LOG_DIR/b1r.log" "$LOG_DIR/b2.log" "$LOG_DIR/b3.log"; do
  python3 - "$lf" "$RUN_ID" <<'PY'
import re, sys
txt = open(sys.argv[1]).read()
rid = sys.argv[2]
m_copy = re.search(r"^(#\d+) .*COPY payload\.txt /payload\.txt", txt, re.M)
m_run = re.search(rf"^(#\d+) .*RUN .*processed_{re.escape(rid)}\.txt", txt, re.M)
assert m_copy and m_run, txt
v_copy, v_run = m_copy.group(1), m_run.group(1)
assert re.search(rf"^{re.escape(v_copy)} CACHED$", txt, re.M), f"{v_copy} not CACHED in {sys.argv[1]}"
assert re.search(rf"^{re.escape(v_run)} CACHED$", txt, re.M), f"{v_run} not CACHED in {sys.argv[1]}"
PY
done

# 2. Verify identical rootfs.diff_ids across all builds and distinct .Id across label changes
ID1=$(docker image inspect -f '{{.Id}}' "$IMG_1")
ID2=$(docker image inspect -f '{{.Id}}' "$IMG_2")
ID3=$(docker image inspect -f '{{.Id}}' "$IMG_3")
[ "$ID1" != "$ID2" ]
[ "$ID1" != "$ID3" ]
[ "$ID2" != "$ID3" ]

DIFF1=$(docker image inspect -f '{{json .RootFS.Layers}}' "$IMG_1")
DIFF1R=$(docker image inspect -f '{{json .RootFS.Layers}}' "$IMG_1R")
DIFF2=$(docker image inspect -f '{{json .RootFS.Layers}}' "$IMG_2")
DIFF3=$(docker image inspect -f '{{json .RootFS.Layers}}' "$IMG_3")
[ "$DIFF1" = "$DIFF1R" ]
[ "$DIFF1" = "$DIFF2" ]
[ "$DIFF1" = "$DIFF3" ]

# 3. Inspect dynamically resolved config JSON & empty_layer in docker save
docker save "$IMG_2" -o "$LAB_DIR/img2.tar"
tar -xf "$LAB_DIR/img2.tar" -C "$EXP_DIR"
python3 - "$EXP_DIR" "$DIFF2" "$RUN_ID" <<'PY'
import json, os, sys
exp_dir, expected_diffs_json, rid = sys.argv[1], sys.argv[2], sys.argv[3]
expected_diffs = json.loads(expected_diffs_json)
m_path = os.path.join(exp_dir, "manifest.json")
i_path = os.path.join(exp_dir, "index.json")

if os.path.exists(m_path):
    cfg_rel = json.load(open(m_path))[0]["Config"]
    cfg = json.load(open(os.path.join(exp_dir, cfg_rel)))
elif os.path.exists(i_path):
    m_dig = json.load(open(i_path))["manifests"][0]["digest"].split(":")[1]
    m_blob = json.load(open(os.path.join(exp_dir, "blobs/sha256", m_dig)))
    c_dig = m_blob["config"]["digest"].split(":")[1]
    cfg = json.load(open(os.path.join(exp_dir, "blobs/sha256", c_dig)))
else:
    raise SystemExit("Unsupported saved tar layout")

assert cfg["config"]["Labels"]["com.example.pos"] == f"before_v2_{rid}", cfg["config"]["Labels"]
assert cfg["rootfs"]["diff_ids"] == expected_diffs, cfg["rootfs"]["diff_ids"]
label_hist = [h for h in cfg["history"] if "LABEL com.example." in h.get("created_by", "")]
assert len(label_hist) >= 2 and all(h.get("empty_layer") is True for h in label_hist), label_hist
PY

# 4. Compare actual OCI export manifest/config/layer descriptors via buildx type=oci
docker buildx build --output "type=oci,dest=$LAB_DIR/oci1.tar" -f "$CTX_DIR/Df.base" "$CTX_DIR" > "$LOG_DIR/oci1.log" 2>&1
docker buildx build --output "type=oci,dest=$LAB_DIR/oci1r.tar" -f "$CTX_DIR/Df.base" "$CTX_DIR" > "$LOG_DIR/oci1r.log" 2>&1
docker buildx build --output "type=oci,dest=$LAB_DIR/oci2.tar" -f "$CTX_DIR/Df.before" "$CTX_DIR" > "$LOG_DIR/oci2.log" 2>&1
tar -xf "$LAB_DIR/oci1.tar" -C "$OCI1_DIR"
tar -xf "$LAB_DIR/oci1r.tar" -C "$OCI1R_DIR"
tar -xf "$LAB_DIR/oci2.tar" -C "$OCI2_DIR"

python3 - "$OCI1_DIR" "$OCI1R_DIR" "$OCI2_DIR" <<'PY'
import json, os, sys
def read_oci(d):
    idx = json.load(open(os.path.join(d, "index.json")))
    m_desc = idx["manifests"][0]
    m_dig = m_desc["digest"]
    m_blob = json.load(open(os.path.join(d, "blobs/sha256", m_dig.split(":")[1])))
    c_dig = m_blob["config"]["digest"]
    layer_digs = [l["digest"] for l in m_blob["layers"]]
    return m_dig, c_dig, layer_digs, m_desc.get("annotations", {})

m1, c1, l1, a1 = read_oci(sys.argv[1])
m1r, c1r, l1r, a1r = read_oci(sys.argv[2])
m2, c2, l2, _ = read_oci(sys.argv[3])
assert c1 == c1r and m1 == m1r and l1 == l1r, "Repeated identical build should reuse config, manifest, and layer digests"
assert "org.opencontainers.image.created" in a1 and "org.opencontainers.image.created" in a1r
assert c1 != c2, "Config digests should differ when LABEL changes"
assert m1 != m2, "OCI manifest digests should differ when config digest changes"
assert l1 == l2, f"Compressed layer blob digests should remain identical: {l1} vs {l2}"
PY

cleanup
trap - EXIT
echo "CH11_LAB3_PASS"
```

**Expected Output:** `CH11_LAB3_PASS`, confirming `BuildKit v0.26.2` reuses `CACHED` `COPY`/`RUN` vertices regardless of literal `LABEL` position, while changing `LABEL` changes the serialized image config digest, OCI manifest digest, and `.Id` with identical `rootfs.diff_ids` and observed compressed layer blob digests.

---

### Lab 4: Runtime Labels and Production Traceability

**Goal:** Build an image with synthetic `org.opencontainers.image.*` metadata (`title`, `version`, `revision`, `created`, `source`, `licenses`, `base.name`, `base.digest`), verify runtime `--label` and `--label-file` precedence at container creation, filter images and containers via `--filter label=...`, demonstrate synthetic secret visibility in `docker history`/`inspect`, and prove runtime container overrides leave the source image `.Id` and `.Config.Labels` completely unchanged.

```bash
set -euo pipefail
RUN_ID="lab4-$(date +%s)-$$"
LAB_DIR=$(mktemp -d "/tmp/ch11-run-${RUN_ID}-XXXXXX")
LOG_DIR="$LAB_DIR/logs"
CTX_DIR="$LAB_DIR/ctx"
mkdir -p "$LOG_DIR" "$CTX_DIR"

BASE_DIGEST="sha256:d9e853e87e55526f6b2917df91a2115c36dd7c696a35be12163d44e6e2a4b6bc"
BASE_IMG="alpine:3.20@${BASE_DIGEST}"
SYNTAX_LINE="# syntax=docker/dockerfile:1.20@sha256:26147acbda4f14c5add9946e2fd2ed543fc402884fd75146bd342a7f6271dc1d"

IMG_PROD="ch11-lab4-${RUN_ID}:prod"
CTN_1="ch11-lab4-${RUN_ID}-c1"
CTN_2="ch11-lab4-${RUN_ID}-c2"

cleanup() {
  local rc=$? cleanup_err=0
  cd /tmp || true
  for c in "$CTN_1" "$CTN_2"; do
    if docker inspect "$c" >/dev/null 2>&1; then
      docker rm -f "$c" >/dev/null || { echo "CLEANUP_WARN: failed rm $c" >&2; cleanup_err=1; }
    fi
  done
  if docker image inspect "$IMG_PROD" >/dev/null 2>&1; then
    docker rmi "$IMG_PROD" >/dev/null || { echo "CLEANUP_WARN: failed rmi $IMG_PROD" >&2; cleanup_err=1; }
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
ARG APP_VER=1.0.0
ARG GIT_REV=deadbeef1234
ARG BUILD_TS=2026-12-05T00:00:00Z
LABEL org.opencontainers.image.title="telemetry-worker" \
      org.opencontainers.image.description="Synthetic service metadata demonstration" \
      org.opencontainers.image.version="\${APP_VER}" \
      org.opencontainers.image.revision="\${GIT_REV}" \
      org.opencontainers.image.created="\${BUILD_TS}" \
      org.opencontainers.image.source="https://example.invalid/org/telemetry-worker" \
      org.opencontainers.image.licenses="Apache-2.0" \
      org.opencontainers.image.base.name="alpine:3.20" \
      org.opencontainers.image.base.digest="${BASE_DIGEST}" \
      com.example.env="image_default" \
      com.example.synth_exposure="SYNTHETIC_NONSECRET_${RUN_ID}"
CMD ["sleep", "30"]
DOCKERFILE

docker build --no-cache \
  --build-arg APP_VER=2.4.1 \
  --build-arg GIT_REV="rev_${RUN_ID}" \
  --build-arg BUILD_TS="2026-12-05T09:00:00Z" \
  -f "$CTX_DIR/Dockerfile" -t "$IMG_PROD" "$CTX_DIR" > "$LOG_DIR/build.log" 2>&1

ORIG_ID=$(docker image inspect -f '{{.Id}}' "$IMG_PROD")
ORIG_LABELS=$(docker image inspect -f '{{json .Config.Labels}}' "$IMG_PROD")

# 1. Verify synthetic exposure in docker history and image filter discovery
docker history --no-trunc "$IMG_PROD" > "$LOG_DIR/history.txt"
grep -q "SYNTHETIC_NONSECRET_${RUN_ID}" "$LOG_DIR/history.txt"
IMG_FILT=$(docker images --filter "label=org.opencontainers.image.revision=rev_${RUN_ID}" --format '{{.Repository}}:{{.Tag}}')
[ "$IMG_FILT" = "$IMG_PROD" ]

# 2. Container runtime --label-file and --label duplicate-key precedence
cat > "$LAB_DIR/rt.labels" <<EOF
com.example.from_file=file_val_${RUN_ID}
com.example.env=from_file
EOF
chmod 0644 "$LAB_DIR/rt.labels"

docker create --name "$CTN_1" \
  --label-file "$LAB_DIR/rt.labels" \
  --label com.example.env=rt_first \
  --label com.example.env=rt_final \
  "$IMG_PROD" > /dev/null

docker create --name "$CTN_2" "$IMG_PROD" > /dev/null

CTN1_LABELS=$(docker inspect -f '{{json .Config.Labels}}' "$CTN_1")
CTN2_LABELS=$(docker inspect -f '{{json .Config.Labels}}' "$CTN_2")

python3 - "$CTN1_LABELS" "$CTN2_LABELS" "$RUN_ID" <<'PY'
import json, sys
c1, c2, rid = json.loads(sys.argv[1]), json.loads(sys.argv[2]), sys.argv[3]
assert c1["org.opencontainers.image.title"] == "telemetry-worker", c1
assert c1["org.opencontainers.image.revision"] == f"rev_{rid}", c1
assert c1["com.example.from_file"] == f"file_val_{rid}", c1
assert c1["com.example.env"] == "rt_final", c1
assert c2["com.example.env"] == "image_default", c2
assert "com.example.from_file" not in c2, c2
PY

# 3. Container label filtering
CTN_FILT=$(docker ps -a --filter "label=com.example.env=rt_final" --filter "label=org.opencontainers.image.revision=rev_${RUN_ID}" --format '{{.Names}}')
[ "$CTN_FILT" = "$CTN_1" ]

# 4. Verify source image .Id and .Config.Labels are completely unchanged after container overrides
AFTER_ID=$(docker image inspect -f '{{.Id}}' "$IMG_PROD")
AFTER_LABELS=$(docker image inspect -f '{{json .Config.Labels}}' "$IMG_PROD")
[ "$ORIG_ID" = "$AFTER_ID" ]
[ "$ORIG_LABELS" = "$AFTER_LABELS" ]

cleanup
trap - EXIT
echo "CH11_LAB4_PASS"
```

**Expected Output:** `CH11_LAB4_PASS`, verifying OCI traceability labels, `--label-file` + `--label` creation-time precedence, image and container `--filter` discovery, metadata inspectability, and strict source image immutability.

---

## 7. Troubleshooting and Diagnostic Workflow

### 7.1 Label Inspection and Troubleshooting Workflow

```mermaid
flowchart TD
    PRB["Unexpected Image or Container Label"] --> WHR{"Where is the label missing or wrong?"}
    WHR -->|"Missing or blank value after build"| BLD{"Check ARG/ENV scope and quoting"}
    BLD -->|"UndefinedVar warning in build log"| UDV["ARG out of scope across FROM or misspelled<br/>Redeclare ARG in stage before LABEL"]
    BLD -->|"Literal $VAR stored instead of value"| QUO["Single quotes or backslash escaped expansion<br/>Use double-quoted or unquoted $VAR"]

    WHR -->|"Expected label vanished in final image"| STG{"Check multi-stage FROM and overrides"}
    STG -->|"Label set in earlier builder stage"| IND["Independent FROM base dropped builder labels<br/>Re-apply LABEL in final production stage"]
    STG -->|"Value differs from Dockerfile"| OVR["Duplicate LABEL or docker build --label won<br/>Inspect CLI flags and later LABEL lines"]

    WHR -->|"Runtime container or registry tool mismatch"| RT{"Check container vs OCI layer"}
    RT -->|"Container label absent on source image"| CTN["docker run --label applies only to container<br/>Move persistent metadata into Dockerfile LABEL"]
    RT -->|"Registry scanner ignores Dockerfile LABEL"| ANN["Tool expects OCI manifest or index annotations<br/>Use Buildx --annotation rather than config.Labels"]
    RT -->|"Volatile build timestamp broke digest pin"| REP["Timestamp changed config.Labels and digests<br/>Pin SOURCE_DATE_EPOCH or move to attestations"]
```

### 7.2 `LABEL` Diagnostic Reference Table

| Symptom | Root Cause | Verification Command | Remediation |
| :--- | :--- | :--- | :--- |
| **`UndefinedVar` warning; label value is `""`** | `ARG` declared pre-`FROM` or in earlier stage was not redeclared | `docker build --progress=plain ...` | Redeclare `ARG <NAME>` inside the consuming stage before `LABEL` |
| **Label literally equals `"$GIT_SHA"`** | Value wrapped in single quotes `'...'` or `\$GIT_SHA` | `docker image inspect -f '{{json .Config.Labels}}' <img>` | Use double quotes `"${GIT_SHA}"` instead of `'${GIT_SHA}'` |
| **`dockerfile parse error` on multiline `LABEL`** | Unescaped physical newline inside double-quoted value | Check line number reported by BuildKit parser | End continued lines with `\` or emit multiple `LABEL` keys |
| **`MAINTAINER` value missing from `.Config.Labels`** | Deprecated `MAINTAINER` writes `.Author`, not `.Config.Labels` | `docker image inspect -f '{{.Author}} \| {{json .Config.Labels}}' <img>` | Replace `MAINTAINER` with `LABEL org.opencontainers.image.authors="..."` |
| **Labels present in `builder` missing in final image** | Final stage uses independent `FROM <base>` rather than `FROM builder` | Inspect final stage `FROM` and `.Config.Labels` | Declare final `LABEL`s inside the final production stage |
| **Image `.Id` changes on every CI rebuild** | Volatile timestamp (`created`) injected into `LABEL` | Compare `rootfs.diff_ids` vs `.Id` across two builds | Use deterministic commit timestamps or move run-specific metadata to CI attestations |

---

## 8. Architectural Knowledge Checks

### Check 1: Volatile Timestamp `LABEL` Changing Image Identity Without Layer Changes
**Scenario:** A CI pipeline builds the exact same Git commit twice without code edits using:
```dockerfile
FROM alpine:3.20
COPY app /usr/local/bin/app
ARG BUILD_TS
LABEL org.opencontainers.image.created="${BUILD_TS}"
```
Both builds show `CACHED` for `COPY`, yet downstream deployment tooling flags a changed image configuration digest (and updated manifest digest / `.Id`) and triggers a rollout.

**Question:** Why did the image configuration digest, manifest digest, and `.Id` change while `COPY` stayed `CACHED` and `rootfs.diff_ids` remained identical, and how can the pipeline prevent spurious digest churn?

<details>
<summary>Expected Reasoning, Correct Answer, and Common Misconception</summary>

- **Expected Reasoning:** Separate image config metadata (`config.Labels` -> config digest -> manifest digest -> `.Id`) from filesystem `rootfs.diff_ids` and BuildKit `CACHED` vertices.
- **Correct Answer:** `LABEL` updates `config.Labels` (`empty_layer: true`), leaving filesystem `diff_ids` and `COPY` cache hits intact. However, changing `BUILD_TS` alters the serialized image configuration JSON, producing a new config digest, a new OCI manifest digest, and a new outer `.Id` every run. Fix this by setting `created` to the deterministic Git commit timestamp (`SOURCE_DATE_EPOCH`) or recording per-run build timestamps in external CI/BuildKit provenance attestations rather than `config.Labels`.
- **Common Misconception:** Assuming `0B` metadata instructions cannot change an image's content-addressed digests, or assuming `CACHED` filesystem layers guarantee an identical config/manifest digest.

</details>

---

### Check 2: Multi-Stage Reset and `docker build --label` Precedence
**Scenario:** A multi-stage Dockerfile defines `LABEL com.example.tier="build" com.example.team="core"` inside `FROM alpine:3.20 AS builder`, then defines `FROM alpine:3.20 AS runtime` with `LABEL com.example.tier="prod"`. An engineer runs `docker build --target runtime --label com.example.tier=canary .`.

**Question:** What labels exist on the resulting `runtime` image, and why did `com.example.team="core"` disappear?

<details>
<summary>Expected Reasoning, Correct Answer, and Common Misconception</summary>

- **Expected Reasoning:** Combine independent multi-stage isolation (`FROM alpine:3.20`) with CLI `--label` override precedence.
- **Correct Answer:** Only `{"com.example.tier": "canary"}` exists on `runtime`. Because `runtime` starts an **independent** stage (`FROM alpine:3.20`), it discards `builder`'s labels and starts with `alpine:3.20`'s metadata (`{}`). Then `docker build --label com.example.tier=canary` overrides the Dockerfile's `com.example.tier="prod"`.
- **Common Misconception:** Assuming `FROM alpine:3.20` inherits metadata from earlier stages in the same Dockerfile, or assuming Dockerfile `LABEL` takes precedence over `docker build --label`.

</details>

---

### Check 3: Image `config.Labels` vs. OCI Manifest/Index Annotations
**Scenario:** A platform team adds `LABEL org.opencontainers.image.source="https://example.invalid/org/svc"` to their Dockerfile and pushes the image to an OCI registry. A registry-side policy check inspecting the image's **OCI manifest `annotations`** reports `org.opencontainers.image.source` is missing, even though `docker image inspect` displays it cleanly.

**Question:** Why does `docker image inspect` see `org.opencontainers.image.source` while the manifest annotation check does not?

<details>
<summary>Expected Reasoning, Correct Answer, and Common Misconception</summary>

- **Expected Reasoning:** Distinguish OCI image configuration (`config.Labels`) from OCI manifest/index `annotations`.
- **Correct Answer:** Dockerfile `LABEL` writes strictly to the image configuration JSON (`config.Labels`), which `docker image inspect` reads. OCI manifest and index `annotations` reside on the outer manifest or multi-platform index JSON descriptors, not inside `config.Labels`. When tooling requires manifest or index annotations, supply them via Buildx (`--annotation "index,manifest:org.opencontainers.image.source=..."` during push/OCI export).
- **Common Misconception:** Assuming `org.opencontainers.image.*` keys written via Dockerfile `LABEL` automatically populate OCI manifest/index `annotations`.

</details>

---

### Check 4: Runtime `--label` Scope and Metadata Security Misconceptions
**Scenario:** An operator starts a container with `docker run -d --name api-1 --label env=prod --label api_token=demo_token myimage:1.0`, then checks `docker image inspect myimage:1.0` expecting `env=prod` to be saved on the image and assuming `api_token` is hidden from container users.

**Question:** What is wrong with both assumptions?

<details>
<summary>Expected Reasoning, Correct Answer, and Common Misconception</summary>

- **Expected Reasoning:** Separate container creation-time metadata from immutable source image configuration, and recognize inspectability of labels.
- **Correct Answer:** First, `docker run --label` attaches metadata only to the created container `api-1` (`docker inspect api-1`); the source image `myimage:1.0` (`.Id` and `.Config.Labels`) stays completely unchanged. Second, labels are unencrypted, inspectable strings visible via `docker inspect`—never place credentials in `LABEL` or `--label`. (Also, if `api-1` needed `$ENV` configuration rather than metadata, `ENV` / `-e` or secret mounts should be used instead.)
- **Common Misconception:** Thinking `docker run --label` updates the underlying image tag, or thinking `--label` is invisible or equivalent to `-e` / runtime secrets.

</details>

---

## 9. Engineering Takeaways and Transition to EXPOSE

### Production `LABEL` Engineering Checklist

1. **Adopt `org.opencontainers.image.*` and Reverse-DNS Namespaces:** Record `title`, `version`, `revision`, `source`, `licenses` (SPDX), `base.name`, and immediate `base.digest` cleanly in the final production stage; replace deprecated `MAINTAINER` with `org.opencontainers.image.authors`.
2. **Protect Reproducibility and Cache Clarity:** Understand that `LABEL` changes the serialized config digest, manifest digest, and `.Id` without altering `rootfs.diff_ids`; avoid injecting per-run volatile timestamps into `config.Labels` when reproducible image digests matter.
3. **Separate Metadata Systems:** Keep `config.Labels` (Dockerfile `LABEL`), OCI manifest/index `annotations` (Buildx `--annotation`), runtime container labels (`docker run --label`), runtime app configuration (`ENV`), and orchestrator labels (Compose/Kubernetes) distinct.
4. **Keep Secrets Out and Verify Supply Chain Separately:** Treat labels as public descriptive text—never store secrets in `LABEL`, and rely on cryptographic signing and provenance attestations rather than self-declared labels for trust enforcement.

### Cross-References & Next Chapter

- **Next Instruction:** Proceed to [Chapter 12: The EXPOSE Instruction](12-expose-instruction.md) to examine how Dockerfiles declare intended container listening ports and protocols without publishing host ports automatically.
- **Related Deep-Dive Chapters:**
  - [Chapter 01 (`FROM`)](01-from-instruction.md), [Chapter 08 (`ENV`)](08-env-instruction.md), [Chapter 09 (`ARG`)](09-arg-instruction.md), [Chapter 10 (`USER`)](10-user-instruction.md) & [Chapter 34 (`Multi-Stage Patterns`)](34-multi-stage-patterns.md)
  - [Chapter 19 (`Image Inspection`)](19-image-inspection.md), [Chapter 21 (`Layer Caching`)](21-layer-caching-internals.md) & [Chapter 27 (`OCI Image Specification`)](27-oci-image-specification.md)
