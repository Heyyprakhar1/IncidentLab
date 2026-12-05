# VOLUME Explained: Mount Metadata, Volume Initialization, Persistence Lifecycle, and Storage Engineering

---

## 1. VOLUME — Overview and Mental Model

### 1.1 Disposable Writable Layers vs. `VOLUME` Mount Declarations

Every container starts with a thin, **ephemeral writable layer** stacked on top of read-only image filesystem layers ([Chapter 05](05-run-instruction.md)). When that container is removed (`docker rm`), everything written only to its writable layer disappears permanently.

The Dockerfile `VOLUME` instruction declares **image-level mount-point metadata** (`.Config.Volumes`) identifying one or more container directory paths intended to hold persistent or externally managed data outside the container's writable layer:

```dockerfile
# syntax=docker/dockerfile:1.20
FROM alpine:3.20

RUN addgroup -g 10001 appgrp \
 && adduser -D -u 10001 -G appgrp appuser \
 && mkdir -p /var/lib/app/data \
 && chown 10001:10001 /var/lib/app/data

# Declares mount-point metadata only; runtime decides the actual volume or mount
VOLUME ["/var/lib/app/data"]
```

Crucially, `VOLUME` is a **declaration of intent**, not a complete storage configuration. A Dockerfile `VOLUME` instruction **cannot** specify a host directory, assign a named volume identifier, choose a storage driver or cloud disk tier, or define a backup policy.

### 1.2 Comparing `VOLUME`, Anonymous Volumes, Named Volumes, Bind Mounts, and `tmpfs`

| Mechanism | Defined Where | Managed By | Initialized From Image Dir? | Survives `docker rm`? | Typical Engineering Use |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Dockerfile `VOLUME`** | Image config (`Config.Volumes`) | Image metadata only | Triggers anon vol at create if unmounted | N/A (metadata) | Mark stateful app paths in reusable images |
| **Anonymous Volume** | Auto from `VOLUME` or `-v /path` | Docker daemon | **Yes** (when empty) | **Yes** (unless `rm -v` / `--rm`) | Ephemeral-yet-decoupled state; harder to reuse |
| **Named Volume** | `docker volume create` / `-v name:/path` | Docker daemon | **Yes** (when empty, unless `volume-nocopy`) | **Yes** (retained on `rm -v` / `--rm`) | Production single-host persistent data & sharing |
| **Bind Mount** | `--mount type=bind,src=...,dst=...` | Host user/admin | **No** (obscures image dir) | **Yes** (host filesystem) | Local dev code, host configs, explicit host paths |
| **`tmpfs` Mount** | `--tmpfs` / `--mount type=tmpfs` | Host Linux kernel | **No** (starts empty) | **No** (cleared on stop/rm) | Nonpersistent memory-backed scratch/secrets (may use swap) |

---

## 2. Visual Storage and Volume Lifecycle

Separate **read-only image layers + `VOLUME` metadata**, **runtime mount initialization**, **disposable container writable layers**, and **volume retention after container removal**:

![Dockerfile VOLUME Metadata, Mount Initialization, Storage Types, and Persistence Lifecycle](assets/volume/volume-storage-and-persistence-lifecycle.svg)

```mermaid
flowchart TD
    IMG["Dockerfile VOLUME /data<br/>Records Config.Volumes metadata only"] --> CRE["docker create or docker run"]
    CRE --> OVR{"Explicit -v or --mount<br/>provided for /data?"}

    OVR -->|"No"| ANON["Allocates Anonymous Volume at create<br/>Unique hash name in .Mounts"]
    OVR -->|"Named volume"| NAM["Attaches Named Volume at /data"]
    OVR -->|"Bind mount or tmpfs"| BND["Mounts Host Path or Kernel tmpfs<br/>Obscures image /data without copying"]

    ANON --> INIT{"Target volume empty<br/>and nocopy false?"}
    NAM --> INIT
    INIT -->|"Yes"| CPY["Copies image /data files and UID/GID/mode"]
    INIT -->|"No (populated or volume-nocopy)"| KEPT["Preserves existing volume contents"]

    CPY --> APP["Container Writes to /data<br/>Bypassing disposable writable layer"]
    KEPT --> APP
    BND --> APP

    APP --> REM{"Container Removal"}
    REM -->|"docker rm"| STAY["Anonymous and named volumes persist"]
    REM -->|"docker rm -v or run --rm"| RMV["Removes unreferenced anonymous volumes;<br/>named volumes stay retained"]
```

---

## 3. Syntax, Image Configuration, and Build-Time Semantics

### 3.1 JSON-Array vs. Space-Separated Syntax, Variable Expansion, and Path Rules

Per the [Dockerfile `VOLUME` reference](https://docs.docker.com/reference/dockerfile/#volume), `VOLUME` supports two syntax forms and participates in [Environment Replacement](https://docs.docker.com/reference/dockerfile/#environment-replacement) ([Chapter 08](08-env-instruction.md), [Chapter 09](09-arg-instruction.md)):

- **JSON-Array Form (Preferred):** `VOLUME ["/data", "/var/log/app"]`. Always use double quotes inside JSON arrays (single quotes fail JSON parsing).
- **Space-Separated Form:** `VOLUME /data /var/log/app` or `VOLUME "${ARG_DIR}" "${ENV_DIR}"`.
- **Duplicate Declarations:** Repeating the same path (in one `VOLUME` or multiple lines) deduplicates into a single key in `.Config.Volumes`.
- **Invalid / Empty Declarations (`dockerfile:1.20`, `BuildKit v0.26.2`):**
  - `VOLUME []` and bare `VOLUME` fail build parsing with `VOLUME requires at least one argument`.
  - `VOLUME ""` fails with `VOLUME specified can not be an empty string`.
- **Relative Path Warning (Verified Locally on `BuildKit v0.26.2`):** Do **not** assume relative `VOLUME` paths resolve against `WORKDIR`. Declaring `WORKDIR /app` followed by `VOLUME rel_dir` stored `"rel_dir": {}` verbatim in `.Config.Volumes`, attached the anonymous volume at `"Destination": "rel_dir"`, and mounted `/rel_dir` at the container root rather than `/app/rel_dir`. Always pass **explicit absolute paths** (`VOLUME ["/app/data"]`).

### 3.2 `Config.Volumes`, History, Identity, Cache, and BuildKit vs. Legacy Builder

- **Docker & OCI Schema:** `docker image inspect` `.Config.Volumes` and OCI `config.Volumes` ([OCI Image Config Spec](https://github.com/opencontainers/image-spec/blob/main/config.md)) store a JSON map of mount-point strings to empty objects `{}` (or `null` when none are declared).
- **Metadata-Only History & Image Identity ([Chapter 11](11-label-instruction.md)):** `VOLUME` emits a history record with `"empty_layer": true` and leaves uncompressed `rootfs.diff_ids` unchanged. Changing a `VOLUME` path alters the serialized `config` JSON (and config digest), platform manifest digest, and outer `.Id` (`application/vnd.oci.image.index.v1+json` on Docker `29.1.3`), while `COPY`/`RUN` vertices remain **`CACHED`** in BuildKit `v0.26.2` `--progress=plain` logs when only literal `VOLUME` paths change. *(Remember from Chapter 11 not to equate `.Id`, platform manifest digest, and serialized config digest across all stores.)*
- **Stage Inheritance & Irreversibility:** Derived stages (`FROM builder AS runtime`) inherit `builder`'s `.Config.Volumes`—and Dockerfiles have **no `UNVOLUME` instruction** to remove an inherited declaration. Independent stages (`FROM alpine:3.20 AS runtime`) reset `.Config.Volumes` to whatever the selected base image defines ([Chapter 01](01-from-instruction.md), [Chapter 34](34-multi-stage-patterns.md)).
- **Writes Before and After `VOLUME` (BuildKit vs. Legacy Builder):**
  - **Observed Locally (`BuildKit v0.26.2`, `dockerfile:1.20`):** `RUN echo post_seed > /data_post/post.txt` executed **after** `VOLUME /data_post` **was retained** in the built image and copied into newly initialized anonymous volumes at runtime.
  - **Documented Legacy Builder Difference:** Under the legacy pre-BuildKit builder (documentation-only; do not switch builders to test), post-`VOLUME` `RUN` steps executed inside temporary containers with anonymous volumes mounted, discarding modifications under the `VOLUME` path from final image layers. For cross-builder portability, populate initial seed files **before** `VOLUME`.

---

## 4. Runtime Mount Initialization and Storage Behavior

### 4.1 `docker create` vs. `docker start` Timing and Seed Population

1. **Creation-Time Allocation:** When you run `docker create` (or `docker run`) on an image declaring `VOLUME ["/data"]` without an explicit `-v`/`--mount` for `/data`, Docker creates an **anonymous volume** and attaches it in `.Mounts` (`Type: "volume"`, `RW: true`, `Destination: "/data"`) **at `docker create` time**, before `docker start` executes.
2. **Empty-Volume Seed Copy:** On container initialization, if the attached Docker-managed volume (whether anonymous **or** a newly created/empty named volume) is empty and `volume-nocopy` is not set, Docker copies pre-existing files, subdirectories, UID/GID ownership, and permissions from the image's `/data` directory into the volume.
3. **Existing Populated Volumes Win:** If a named volume (or reused anonymous volume) already contains files, Docker mounts it directly **without** overwriting or merging new files from an updated image's `/data` directory.
4. **Disabling Seed Copy (`volume-nocopy`):** Passing `--mount type=volume,src=myvol,dst=/data,volume-nocopy=true` suppresses initial image-to-volume copying so the mounted volume stays empty even on first attach.

### 4.2 Mount Obscuring, Runtime Overrides, Read-Only Mounts, and `tmpfs`

- **Bind-Mount Obscuring:** Mounting a host directory (`--mount type=bind,src=/host/dir,dst=/data`) or populated volume over `/data` **hides (obscures)** the underlying image files inside `/data` for that container—it does **not** delete those files from the immutable image layers. Removing the bind mount reveals the image contents again.
- **Runtime Overrides:** Explicit `-v` / `--mount` flags at `docker create`/`run` override image `VOLUME` declarations at matching paths so operators control the backing storage.
- **Read-Only Mounts (`readonly`):** `--mount type=volume,src=...,dst=...,readonly` (or `:ro`) rejects writes (`Read-only file system`) inside the container while permitting reads.
- **`tmpfs` Mounts:** `--mount type=tmpfs,dst=/run/tmp` provides nonpersistent memory-backed storage that disappears on container stop/removal. Note accurately that Linux `tmpfs` is memory-backed and **may page to swap** unless configured or constrained—do not assume `tmpfs` is strictly RAM-only in every host configuration.

---

## 5. Persistence, Ownership, and Production Storage Engineering

### 5.1 Persistence, Removal Flags, Reference Counting, and Image Removal

- **Stop / Start / Restart:** All mounted volumes (anonymous and named) retain data across `docker stop`, `docker start`, and `docker restart`.
- **Container Recreation:** Anonymous volumes are **not** automatically discovered or reused by unrelated newly created containers; each new `docker create` generates a fresh random volume ID unless you pass an explicit **named volume** (`--mount src=app-data,...`) or explicitly attach the previous anonymous volume's generated hash ID.
- **`docker rm` vs. `docker rm -v` vs. `docker run --rm`:**
  - `docker rm <ctn>` removes only the container and its writable layer; **both anonymous and named volumes persist**.
  - `docker rm -v <ctn>` removes **anonymous volumes** attached to `<ctn>`—**unless another container still holds a reference** to that volume (e.g., via `--volumes-from` or `-v <hash>:/path`)—while retaining **named volumes**.
  - `docker run --rm` removes the container and its unreferenced **anonymous volumes** automatically on exit, while preserving named volumes.
- **Image Removal (`docker rmi`) & Unused Volumes:** Removing an image (`docker rmi`) never deletes volumes. Accumulated unreferenced anonymous volumes consume disk silently; inspect with `docker volume ls --filter dangling=true` and remove targeted volumes explicitly rather than relying on indiscriminate global pruning in shared environments.

### 5.2 Ownership, Backups, Multi-Host Constraints, and Orchestrators

- **Non-Root Volume Ownership ([Chapter 10](10-user-instruction.md)):** A freshly initialized volume inherits the UID/GID and mode bits of the image directory (`chown 10001:10001 /var/lib/app/data` before `VOLUME`). However, an **existing populated volume** keeps its existing on-disk inode ownership; if a container switches to a new UID, update volume permissions intentionally rather than expecting `USER` or a new Dockerfile `chown` to rewrite existing volume data.
- **Persistence Is Not Backup, Replication, or HA:** A local named volume protects against `docker rm`, **not** disk failure, accidental `DELETE`/`DROP` corruption, or host loss. Furthermore, copying files with `tar` while a database is actively writing can capture torn pages or unsynced WAL state—perform application-consistent backups (quiesce/flush or logical `pg_dump` / `mysqldump`) rather than treating a raw filesystem tar archive as an application-consistent database snapshot.
- **Local Driver & Capacity Monitoring:** Docker's default `local` volume driver stores data on a single host; multi-node scheduling requires shared/network storage or orchestrator-managed volumes, alongside host disk monitoring (`df`).
- **Docker Compose & Kubernetes (Documentation-Only):**
  - **Compose ([Compose Volumes Spec](https://docs.docker.com/reference/compose-file/volumes/)):** Top-level `volumes:` plus service `volumes:` map explicit named volumes cleanly across `docker compose down`/`up` cycles (`docker compose down -v` removes named Compose volumes!).
  - **Kubernetes ([Persistent Volumes Docs](https://kubernetes.io/docs/concepts/storage/persistent-volumes/)):** `emptyDir` provides Pod-lifetime scratch storage; persistent data uses **`PersistentVolume` (PV)**, **`PersistentVolumeClaim` (PVC)**, **`StorageClass`**, and **CSI** drivers. Dockerfile `VOLUME` **never** automatically provisions Kubernetes PVCs or PersistentVolumes.

---

## 6. Hands-on Engineering Laboratories

All four labs run under `bash -euo pipefail`, pin `alpine:3.20@sha256:d9e853e87e55526f6b2917df91a2115c36dd7c696a35be12163d44e6e2a4b6bc` and `# syntax=docker/dockerfile:1.20@sha256:26147acbda4f14c5add9946e2fd2ed543fc402884fd75146bd342a7f6271dc1d`, enforce a `>= 2.5 GiB` disk floor, record initial volume inventories, explicitly track every generated anonymous volume before removal, preserve `freellmapi_freellmapi-data` and `tws-labs-labs-1`, and emit `CH13_LAB*_PASS` only after scoped cleanup succeeds.

### Lab 1: `VOLUME` Metadata, Inheritance, and Build-Time Behavior

**Goal:** Verify JSON-array and space-separated syntax, `ARG`/`ENV` substitution, duplicate deduplication, relative-path behavior vs. `WORKDIR`, invalid `VOLUME` build errors (`[]`, bare `VOLUME`, `""`), derived vs. independent stage inheritance, pre- and post-`VOLUME` filesystem writes under `BuildKit v0.26.2`, `empty_layer: true` history and unchanged `diff_ids`, exact `COPY`/`RUN` `CACHED` vertices, and Chapter 11 image identity distinctions.

```bash
set -euo pipefail
RUN_ID="lab1-$(date +%s)-$$"
LAB_DIR=$(mktemp -d "/tmp/ch13-run-${RUN_ID}-XXXXXX")
LOG_DIR="$LAB_DIR/logs"
CTX_DIR="$LAB_DIR/ctx"
EXP1="$LAB_DIR/exp1"
EXP2="$LAB_DIR/exp2"
mkdir -p "$LOG_DIR" "$CTX_DIR" "$EXP1" "$EXP2"

BASE_IMG="alpine:3.20@sha256:d9e853e87e55526f6b2917df91a2115c36dd7c696a35be12163d44e6e2a4b6bc"
SYNTAX_LINE="# syntax=docker/dockerfile:1.20@sha256:26147acbda4f14c5add9946e2fd2ed543fc402884fd75146bd342a7f6271dc1d"

IMG_SYN="ch13-lab1-${RUN_ID}:syn"
IMG_DER="ch13-lab1-${RUN_ID}:der"
IMG_IND="ch13-lab1-${RUN_ID}:ind"
IMG_BAD="ch13-lab1-${RUN_ID}:bad"
IMG_C1="ch13-lab1-${RUN_ID}:c1"
IMG_C2="ch13-lab1-${RUN_ID}:c2"
CTN_REL="ch13-lab1-${RUN_ID}-rel"
ANON_VOLS=()

cleanup() {
  local rc=$? cleanup_err=0
  cd /tmp || true
  if docker inspect "$CTN_REL" >/dev/null 2>&1; then
    docker rm -f "$CTN_REL" >/dev/null || { echo "CLEANUP_WARN: failed rm $CTN_REL" >&2; cleanup_err=1; }
  fi
  for v in "${ANON_VOLS[@]:-}"; do
    if [ -n "$v" ] && docker volume inspect "$v" >/dev/null 2>&1; then
      docker volume rm "$v" >/dev/null || { echo "CLEANUP_WARN: failed vol rm $v" >&2; cleanup_err=1; }
    fi
  done
  for img in "$IMG_SYN" "$IMG_DER" "$IMG_IND" "$IMG_BAD" "$IMG_C1" "$IMG_C2"; do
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

# 1. Syntax, ARG/ENV, duplicates, relative path, pre/post VOLUME writes, and stage inheritance
cat > "$CTX_DIR/Df.syn" <<DOCKERFILE
${SYNTAX_LINE}
FROM ${BASE_IMG} AS builder
ARG V_ARG=/arg_data
ENV V_ENV=/env_data
WORKDIR /app
RUN mkdir -p /data_pre /data_post \
 && printf 'pre_%s\n' "${RUN_ID}" > /data_pre/pre.txt
VOLUME ["/data_pre", "/data_pre"]
VOLUME /data_post rel_dir
VOLUME "\${V_ARG}" "\${V_ENV}"
RUN printf 'post_%s\n' "${RUN_ID}" > /data_post/post.txt

FROM builder AS derived
VOLUME ["/derived_extra"]

FROM ${BASE_IMG} AS independent
VOLUME ["/ind_only"]
DOCKERFILE

docker build --no-cache --target builder -f "$CTX_DIR/Df.syn" -t "$IMG_SYN" "$CTX_DIR" > "$LOG_DIR/b_syn.log" 2>&1
docker build --no-cache --target derived -f "$CTX_DIR/Df.syn" -t "$IMG_DER" "$CTX_DIR" > "$LOG_DIR/b_der.log" 2>&1
docker build --no-cache --target independent -f "$CTX_DIR/Df.syn" -t "$IMG_IND" "$CTX_DIR" > "$LOG_DIR/b_ind.log" 2>&1

V_SYN=$(docker image inspect -f '{{json .Config.Volumes}}' "$IMG_SYN")
V_DER=$(docker image inspect -f '{{json .Config.Volumes}}' "$IMG_DER")
V_IND=$(docker image inspect -f '{{json .Config.Volumes}}' "$IMG_IND")

python3 - "$V_SYN" "$V_DER" "$V_IND" <<'PY'
import json, sys
s, d, i = json.loads(sys.argv[1]), json.loads(sys.argv[2]), json.loads(sys.argv[3])
assert s == {"/data_pre": {}, "/data_post": {}, "/arg_data": {}, "/env_data": {}, "rel_dir": {}}, s
assert d == {"/data_pre": {}, "/data_post": {}, "/arg_data": {}, "/env_data": {}, "rel_dir": {}, "/derived_extra": {}}, d
assert i == {"/ind_only": {}}, i
PY

# Verify runtime behavior of relative VOLUME rel_dir and post-VOLUME RUN write
docker create --name "$CTN_REL" "$IMG_SYN" sh -c '
  set -e
  [ "$(cat /data_pre/pre.txt)" = "pre_'"${RUN_ID}"'" ]
  [ "$(cat /data_post/post.txt)" = "post_'"${RUN_ID}"'" ]
  [ ! -e /app/rel_dir ]
  [ -d /rel_dir ]
  echo "REL_POST_OK"
' >/dev/null
MOUNTS_REL=$(docker inspect -f '{{json .Mounts}}' "$CTN_REL")
for v in $(python3 -c 'import json,sys; print(" ".join(m["Name"] for m in json.loads(sys.argv[1]) if m.get("Name")))' "$MOUNTS_REL"); do
  ANON_VOLS+=("$v")
done
[ "$(docker start -a "$CTN_REL")" = "REL_POST_OK" ]

# 2. Invalid VOLUME declarations
for bad_line in 'VOLUME []' 'VOLUME' 'VOLUME ""'; do
  cat > "$CTX_DIR/Df.bad" <<DOCKERFILE
${SYNTAX_LINE}
FROM ${BASE_IMG}
${bad_line}
DOCKERFILE
  set +e
  docker build -f "$CTX_DIR/Df.bad" -t "$IMG_BAD" "$CTX_DIR" > "$LOG_DIR/bad.log" 2>&1
  BAD_RC=$?
  set -e
  [ "$BAD_RC" -ne 0 ]
  grep -qiE "requires at least one argument|can not be an empty string" "$LOG_DIR/bad.log"
done

# 3. Cache vertices and docker save identity when only VOLUME changes
printf 'seed_%s\n' "$RUN_ID" > "$CTX_DIR/seed.txt"
chmod 0644 "$CTX_DIR/seed.txt"

cat > "$CTX_DIR/Df.c1" <<DOCKERFILE
${SYNTAX_LINE}
FROM ${BASE_IMG}
VOLUME ["/vol_a_${RUN_ID}"]
COPY seed.txt /seed.txt
RUN sh -c 'cat /seed.txt > /out_${RUN_ID}.txt'
DOCKERFILE

cat > "$CTX_DIR/Df.c2" <<DOCKERFILE
${SYNTAX_LINE}
FROM ${BASE_IMG}
VOLUME ["/vol_b_${RUN_ID}"]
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

python3 - "$EXP1" "$EXP2" "$(docker image inspect -f '{{.Id}}' "$IMG_C1")" "$(docker image inspect -f '{{.Id}}' "$IMG_C2")" "$RUN_ID" <<'PY'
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
id1, id2, rid = sys.argv[3], sys.argv[4], sys.argv[5]
assert id1 != id2
if o1 and o2:
    assert o1 == id1 and o2 == id2
    assert p1 != p2
assert c1 != c2
assert cfg1["rootfs"]["diff_ids"] == cfg2["rootfs"]["diff_ids"]
assert cfg1["config"]["Volumes"] == {f"/vol_a_{rid}": {}}
assert cfg2["config"]["Volumes"] == {f"/vol_b_{rid}": {}}
vh = [h for h in cfg2["history"] if "VOLUME " in h.get("created_by", "")]
assert len(vh) >= 1 and all(h.get("empty_layer") is True for h in vh), vh
PY

cleanup
trap - EXIT
for v in "${ANON_VOLS[@]:-}"; do
  ! docker volume inspect "$v" >/dev/null 2>&1
done
echo "CH13_LAB1_PASS"
```

**Expected Output:** `CH13_LAB1_PASS`, verifying `VOLUME` syntax, `ARG`/`ENV` substitution, relative `rel_dir` stored verbatim and mounted at `/rel_dir`, BuildKit retaining post-`VOLUME` writes, invalid `VOLUME` errors, `empty_layer: true` history with unchanged `diff_ids`, `CACHED` `COPY`/`RUN` vertices, and tracked anonymous volume cleanup.

---

### Lab 2: Runtime Mount Initialization and Data Population

**Goal:** Verify anonymous volume creation and metadata at `docker create` before `docker start`, initial seed population into an anonymous volume and an empty named volume, preservation of existing populated named volume contents without overwriting, bind-mount obscuring of underlying image files, `volume-nocopy=true`, and runtime mount override of `VOLUME`.

```bash
set -euo pipefail
RUN_ID="lab2-$(date +%s)-$$"
LAB_DIR=$(mktemp -d "/tmp/ch13-run-${RUN_ID}-XXXXXX")
LOG_DIR="$LAB_DIR/logs"
CTX_DIR="$LAB_DIR/ctx"
HOST_BIND="$LAB_DIR/host_bind"
mkdir -p "$LOG_DIR" "$CTX_DIR" "$HOST_BIND"

BASE_IMG="alpine:3.20@sha256:d9e853e87e55526f6b2917df91a2115c36dd7c696a35be12163d44e6e2a4b6bc"
SYNTAX_LINE="# syntax=docker/dockerfile:1.20@sha256:26147acbda4f14c5add9946e2fd2ed543fc402884fd75146bd342a7f6271dc1d"

IMG_SEED="ch13-lab2-${RUN_ID}:seed"
VOL_EMPTY="ch13-lab2-empty-${RUN_ID}"
VOL_POP="ch13-lab2-pop-${RUN_ID}"
VOL_NOCOPY="ch13-lab2-nocopy-${RUN_ID}"
VOL_OVR="ch13-lab2-ovr-${RUN_ID}"
CTN_ANON="ch13-lab2-${RUN_ID}-anon"
ANON_VOLS=()

cleanup() {
  local rc=$? cleanup_err=0
  cd /tmp || true
  if docker inspect "$CTN_ANON" >/dev/null 2>&1; then
    docker rm -f "$CTN_ANON" >/dev/null || { echo "CLEANUP_WARN: failed rm $CTN_ANON" >&2; cleanup_err=1; }
  fi
  for v in "${ANON_VOLS[@]:-}" "$VOL_EMPTY" "$VOL_POP" "$VOL_NOCOPY" "$VOL_OVR"; do
    if [ -n "$v" ] && docker volume inspect "$v" >/dev/null 2>&1; then
      docker volume rm "$v" >/dev/null || { echo "CLEANUP_WARN: failed vol rm $v" >&2; cleanup_err=1; }
    fi
  done
  if docker image inspect "$IMG_SEED" >/dev/null 2>&1; then
    docker rmi "$IMG_SEED" >/dev/null || { echo "CLEANUP_WARN: failed rmi $IMG_SEED" >&2; cleanup_err=1; }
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

printf 'SEED_FILE_%s\n' "$RUN_ID" > "$CTX_DIR/seed.txt"
chmod 0644 "$CTX_DIR/seed.txt"

cat > "$CTX_DIR/Dockerfile" <<DOCKERFILE
${SYNTAX_LINE}
FROM ${BASE_IMG}
RUN mkdir -p /data
COPY --chmod=0644 seed.txt /data/seed.txt
VOLUME ["/data"]
DOCKERFILE
docker build --no-cache -f "$CTX_DIR/Dockerfile" -t "$IMG_SEED" "$CTX_DIR" > "$LOG_DIR/build.log" 2>&1

# 1. Anonymous volume allocated at docker create before docker start + seed copied
docker create --name "$CTN_ANON" "$IMG_SEED" cat /data/seed.txt >/dev/null
ANON_MOUNTS=$(docker inspect -f '{{json .Mounts}}' "$CTN_ANON")
ANON_NAME=$(python3 - "$ANON_MOUNTS" <<'PY'
import json, sys
ms = json.loads(sys.argv[1])
assert len(ms) == 1, ms
m = ms[0]
assert m["Type"] == "volume" and m["Destination"] == "/data" and m["RW"] is True and m["Name"], m
print(m["Name"])
PY
)
ANON_VOLS+=("$ANON_NAME")
docker volume inspect "$ANON_NAME" >/dev/null 2>&1
[ "$(docker start -a "$CTN_ANON")" = "SEED_FILE_${RUN_ID}" ]

# 2. Pre-created empty named volume receives initial image seed
docker volume create "$VOL_EMPTY" >/dev/null
EMPTY_RES=$(docker run --rm --mount "type=volume,src=${VOL_EMPTY},dst=/data" "$IMG_SEED" cat /data/seed.txt)
[ "$EMPTY_RES" = "SEED_FILE_${RUN_ID}" ]

# 3. Pre-populated named volume preserves existing content without overwriting
docker volume create "$VOL_POP" >/dev/null
docker run --rm --mount "type=volume,src=${VOL_POP},dst=/init" "$BASE_IMG" \
  sh -c "printf 'EXISTING_%s\n' '${RUN_ID}' > /init/seed.txt"
POP_RES=$(docker run --rm --mount "type=volume,src=${VOL_POP},dst=/data" "$IMG_SEED" cat /data/seed.txt)
[ "$POP_RES" = "EXISTING_${RUN_ID}" ]

# 4. volume-nocopy=true skips initial seed copy on empty volume
docker volume create "$VOL_NOCOPY" >/dev/null
NOCOPY_LS=$(docker run --rm --mount "type=volume,src=${VOL_NOCOPY},dst=/data,volume-nocopy=true" "$IMG_SEED" ls -A /data)
[ -z "$NOCOPY_LS" ]

# 5. Bind mount obscures underlying image seed without deleting it from image
printf 'BIND_FILE_%s\n' "$RUN_ID" > "$HOST_BIND/bind.txt"
chmod 0644 "$HOST_BIND/bind.txt"
chmod 0755 "$HOST_BIND"
BIND_LS=$(docker run --rm --mount "type=bind,src=${HOST_BIND},dst=/data,readonly" "$IMG_SEED" sh -c 'ls -1 /data')
[ "$BIND_LS" = "bind.txt" ]

# 6. Runtime named volume overrides image-declared VOLUME without creating extra anonymous volume
docker volume create "$VOL_OVR" >/dev/null
OVR_OUT=$(docker run --rm --mount "type=volume,src=${VOL_OVR},dst=/data" "$IMG_SEED" sh -c 'printf "OVR_%s\n" "'"${RUN_ID}"'" >> /data/extra.txt && cat /data/seed.txt')
[ "$OVR_OUT" = "SEED_FILE_${RUN_ID}" ]

cleanup
trap - EXIT
for v in "${ANON_VOLS[@]:-}" "$VOL_EMPTY" "$VOL_POP" "$VOL_NOCOPY" "$VOL_OVR"; do
  ! docker volume inspect "$v" >/dev/null 2>&1
done
echo "CH13_LAB2_PASS"
```

**Expected Output:** `CH13_LAB2_PASS`, verifying `docker create` anonymous allocation, empty-volume seed population, populated-volume preservation, `volume-nocopy=true`, bind-mount obscuring, and runtime override behavior.

---

### Lab 3: Persistence and Volume Lifecycle

**Goal:** Verify persistence across `stop`/`start`/`restart`, named-volume reuse across container recreation and source image removal (`docker rmi`), distinct anonymous volume creation per container, explicit reuse of a generated anonymous volume ID, `docker rm` vs. `docker rm -v` (including reference holding by a second container), and `docker run --rm` capturing the live anonymous volume ID before exit and verifying its automatic removal afterward.

```bash
set -euo pipefail
RUN_ID="lab3-$(date +%s)-$$"
LAB_DIR=$(mktemp -d "/tmp/ch13-run-${RUN_ID}-XXXXXX")
LOG_DIR="$LAB_DIR/logs"
CTX_DIR="$LAB_DIR/ctx"
mkdir -p "$LOG_DIR" "$CTX_DIR"

BASE_IMG="alpine:3.20@sha256:d9e853e87e55526f6b2917df91a2115c36dd7c696a35be12163d44e6e2a4b6bc"
SYNTAX_LINE="# syntax=docker/dockerfile:1.20@sha256:26147acbda4f14c5add9946e2fd2ed543fc402884fd75146bd342a7f6271dc1d"

IMG_LIFE="ch13-lab3-${RUN_ID}:life"
VOL_NAMED="ch13-lab3-named-${RUN_ID}"
CTN_NAMED="ch13-lab3-${RUN_ID}-named"
CTN_A1="ch13-lab3-${RUN_ID}-a1"
CTN_A2="ch13-lab3-${RUN_ID}-a2"
CTN_HOLD="ch13-lab3-${RUN_ID}-hold"
CTN_RMV="ch13-lab3-${RUN_ID}-rmv"
CTN_AUTORM="ch13-lab3-${RUN_ID}-autorm"
ANON_VOLS=()

cleanup() {
  local rc=$? cleanup_err=0
  cd /tmp || true
  for c in "$CTN_NAMED" "$CTN_A1" "$CTN_A2" "$CTN_HOLD" "$CTN_RMV" "$CTN_AUTORM"; do
    if docker inspect "$c" >/dev/null 2>&1; then
      docker rm -f "$c" >/dev/null || { echo "CLEANUP_WARN: failed rm $c" >&2; cleanup_err=1; }
    fi
  done
  for v in "${ANON_VOLS[@]:-}" "$VOL_NAMED"; do
    if [ -n "$v" ] && docker volume inspect "$v" >/dev/null 2>&1; then
      docker volume rm "$v" >/dev/null || { echo "CLEANUP_WARN: failed vol rm $v" >&2; cleanup_err=1; }
    fi
  done
  if docker image inspect "$IMG_LIFE" >/dev/null 2>&1; then
    docker rmi "$IMG_LIFE" >/dev/null || { echo "CLEANUP_WARN: failed rmi $IMG_LIFE" >&2; cleanup_err=1; }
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
RUN mkdir -p /state
VOLUME ["/state"]
DOCKERFILE
docker build --no-cache -f "$CTX_DIR/Dockerfile" -t "$IMG_LIFE" "$CTX_DIR" > "$LOG_DIR/build.log" 2>&1

# 1. Stop/start/restart persistence + named volume reuse across container & image removal
docker volume create "$VOL_NAMED" >/dev/null
docker run -d --name "$CTN_NAMED" --mount "type=volume,src=${VOL_NAMED},dst=/state" "$IMG_LIFE" sleep 30 >/dev/null
docker exec "$CTN_NAMED" sh -c "printf 'NAMED_%s\n' '${RUN_ID}' > /state/item.txt"
docker stop -t 1 "$CTN_NAMED" >/dev/null
docker start "$CTN_NAMED" >/dev/null
[ "$(docker exec "$CTN_NAMED" cat /state/item.txt)" = "NAMED_${RUN_ID}" ]
docker restart -t 1 "$CTN_NAMED" >/dev/null
[ "$(docker exec "$CTN_NAMED" cat /state/item.txt)" = "NAMED_${RUN_ID}" ]
docker rm -f -v "$CTN_NAMED" >/dev/null
docker rmi "$IMG_LIFE" >/dev/null
docker volume inspect "$VOL_NAMED" >/dev/null 2>&1
[ "$(docker run --rm --mount "type=volume,src=${VOL_NAMED},dst=/state" "$BASE_IMG" cat /state/item.txt)" = "NAMED_${RUN_ID}" ]

# 2. Rebuild lab image & compare distinct anonymous volumes across two containers
docker build -f "$CTX_DIR/Dockerfile" -t "$IMG_LIFE" "$CTX_DIR" >/dev/null 2>&1
docker run -d --name "$CTN_A1" "$IMG_LIFE" sleep 30 >/dev/null
docker run -d --name "$CTN_A2" "$IMG_LIFE" sleep 30 >/dev/null
AV_1=$(docker inspect -f '{{range .Mounts}}{{if eq .Destination "/state"}}{{.Name}}{{end}}{{end}}' "$CTN_A1")
AV_2=$(docker inspect -f '{{range .Mounts}}{{if eq .Destination "/state"}}{{.Name}}{{end}}{{end}}' "$CTN_A2")
[ -n "$AV_1" ] && [ -n "$AV_2" ] && [ "$AV_1" != "$AV_2" ]
ANON_VOLS+=("$AV_1" "$AV_2")

docker exec "$CTN_A1" sh -c "printf 'ANON1_%s\n' '${RUN_ID}' > /state/a.txt"
docker exec "$CTN_A2" sh -c '[ ! -e /state/a.txt ]'

# 3. docker rm leaves anonymous volume intact; explicit reuse sees its data; holder blocks rm -v
docker rm -f "$CTN_A1" >/dev/null
docker rm -f -v "$CTN_A2" >/dev/null
docker volume inspect "$AV_1" >/dev/null 2>&1
! docker volume inspect "$AV_2" >/dev/null 2>&1
[ "$(docker run --rm --mount "type=volume,src=${AV_1},dst=/state" "$BASE_IMG" cat /state/a.txt)" = "ANON1_${RUN_ID}" ]

# Reference held by CTN_HOLD prevents rm -v from deleting AV_1 when CTN_RMV is removed
docker create --name "$CTN_RMV" -v "${AV_1}:/state" -v "${VOL_NAMED}:/named" "$BASE_IMG" true >/dev/null
docker create --name "$CTN_HOLD" --volumes-from "$CTN_RMV" "$BASE_IMG" true >/dev/null
docker rm -v "$CTN_RMV" >/dev/null
docker volume inspect "$AV_1" >/dev/null 2>&1
docker volume inspect "$VOL_NAMED" >/dev/null 2>&1
docker rm "$CTN_HOLD" >/dev/null

# Now unreferenced anonymous volume AV_1 is removed by docker rm -v while VOL_NAMED stays
docker create --name "$CTN_RMV" -v "${AV_1}:/state" -v "${VOL_NAMED}:/named" "$BASE_IMG" true >/dev/null
docker rm -v "$CTN_RMV" >/dev/null
! docker volume inspect "$AV_1" >/dev/null 2>&1
docker volume inspect "$VOL_NAMED" >/dev/null 2>&1

# 4. docker run --rm: capture generated anonymous volume while container runs, verify deleted after exit
CID=$(docker run -d --rm --name "$CTN_AUTORM" --mount "type=volume,src=${VOL_NAMED},dst=/named" "$IMG_LIFE" sleep 10)
AV_AUTO=$(docker inspect -f '{{range .Mounts}}{{if eq .Destination "/state"}}{{.Name}}{{end}}{{end}}' "$CID")
[ -n "$AV_AUTO" ]
ANON_VOLS+=("$AV_AUTO")
docker volume inspect "$AV_AUTO" >/dev/null 2>&1
docker stop -t 1 "$CID" >/dev/null || true
REMOVED=0
for _ in 1 2 3 4 5 6 7 8 9 10 11 12 13 14 15; do
  if ! docker volume inspect "$AV_AUTO" >/dev/null 2>&1; then
    REMOVED=1
    break
  fi
  sleep 0.2
done
[ "$REMOVED" -eq 1 ]
docker volume inspect "$VOL_NAMED" >/dev/null 2>&1

cleanup
trap - EXIT
for v in "${ANON_VOLS[@]:-}" "$VOL_NAMED"; do
  ! docker volume inspect "$v" >/dev/null 2>&1
done
echo "CH13_LAB3_PASS"
```

**Expected Output:** `CH13_LAB3_PASS`, demonstrating persistence across restarts and image deletion, unique anonymous volume identities, `docker rm` vs. `rm -v` with reference counting, and `--rm` automatic anonymous volume cleanup while named volumes remain intact.

---

### Lab 4: Ownership, Permissions, and Storage Diagnostics

**Goal:** Verify fresh-volume UID/GID initialization for a non-root `USER 10001:10001`, permission denial on a root-owned volume directory, read-only mount write rejection while reads succeed, mount-destination mismatch diagnosis (writes falling into the container writable layer rather than the volume), and a synthetic quiescent tar backup/restore round-trip with exact SHA-256 verification.

```bash
set -euo pipefail
RUN_ID="lab4-$(date +%s)-$$"
LAB_DIR=$(mktemp -d "/tmp/ch13-run-${RUN_ID}-XXXXXX")
LOG_DIR="$LAB_DIR/logs"
CTX_DIR="$LAB_DIR/ctx"
BK_DIR="$LAB_DIR/backup"
mkdir -p "$LOG_DIR" "$CTX_DIR" "$BK_DIR"

BASE_IMG="alpine:3.20@sha256:d9e853e87e55526f6b2917df91a2115c36dd7c696a35be12163d44e6e2a4b6bc"
SYNTAX_LINE="# syntax=docker/dockerfile:1.20@sha256:26147acbda4f14c5add9946e2fd2ed543fc402884fd75146bd342a7f6271dc1d"

IMG_OWN="ch13-lab4-${RUN_ID}:own"
VOL_APP="ch13-lab4-app-${RUN_ID}"
VOL_ROOT="ch13-lab4-root-${RUN_ID}"
VOL_MIS="ch13-lab4-mis-${RUN_ID}"
VOL_REST="ch13-lab4-rest-${RUN_ID}"
CTN_MIS="ch13-lab4-${RUN_ID}-mis"

cleanup() {
  local rc=$? cleanup_err=0
  cd /tmp || true
  if docker inspect "$CTN_MIS" >/dev/null 2>&1; then
    docker rm -f "$CTN_MIS" >/dev/null || { echo "CLEANUP_WARN: failed rm $CTN_MIS" >&2; cleanup_err=1; }
  fi
  for v in "$VOL_APP" "$VOL_ROOT" "$VOL_MIS" "$VOL_REST"; do
    if docker volume inspect "$v" >/dev/null 2>&1; then
      docker volume rm "$v" >/dev/null || { echo "CLEANUP_WARN: failed vol rm $v" >&2; cleanup_err=1; }
    fi
  done
  if docker image inspect "$IMG_OWN" >/dev/null 2>&1; then
    docker rmi "$IMG_OWN" >/dev/null || { echo "CLEANUP_WARN: failed rmi $IMG_OWN" >&2; cleanup_err=1; }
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
RUN addgroup -g 10001 appgrp \
 && adduser -D -u 10001 -G appgrp appuser \
 && mkdir -p /app/data /app/rootonly \
 && printf 'init_ro_%s\n' "${RUN_ID}" > /app/rootonly/info.txt \
 && chown 10001:10001 /app/data \
 && chmod 0750 /app/data \
 && chown 0:0 /app/rootonly \
 && chmod 0755 /app/rootonly \
 && chmod 0644 /app/rootonly/info.txt
USER 10001:10001
DOCKERFILE
docker build --no-cache -f "$CTX_DIR/Dockerfile" -t "$IMG_OWN" "$CTX_DIR" > "$LOG_DIR/build.log" 2>&1

docker volume create "$VOL_APP" >/dev/null
docker volume create "$VOL_ROOT" >/dev/null
docker volume create "$VOL_MIS" >/dev/null
docker volume create "$VOL_REST" >/dev/null

# 1. Non-root 10001:10001 writes cleanly to fresh volume initialized from 10001:10001 dir
APP_STAT=$(docker run --rm --mount "type=volume,src=${VOL_APP},dst=/app/data" "$IMG_OWN" \
  sh -c 'printf "payload_%s\n" "'"${RUN_ID}"'" > /app/data/db.dat && stat -c "%u:%g %a" /app/data')
[ "$APP_STAT" = "10001:10001 750" ]

# 2. Non-root denied on fresh volume initialized from root-owned 0755 dir
set +e
docker run --rm --mount "type=volume,src=${VOL_ROOT},dst=/app/rootonly" "$IMG_OWN" \
  sh -c 'touch /app/rootonly/fail.txt' > "$LOG_DIR/ro_perm.out" 2> "$LOG_DIR/ro_perm.err"
PERM_RC=$?
set -e
[ "$PERM_RC" -ne 0 ]
grep -qi "permission denied" "$LOG_DIR/ro_perm.err"

# 3. Read-only mount allows reading existing volume data while rejecting writes
RO_RES=$(docker run --rm --mount "type=volume,src=${VOL_APP},dst=/app/data,readonly" "$IMG_OWN" sh -c '
  set -e
  DATA=$(cat /app/data/db.dat)
  if touch /app/data/nope.txt 2>/tmp/ro_err; then
    echo "UNEXPECTED_RO_WRITE"; exit 1
  fi
  grep -qi "read-only file system" /tmp/ro_err
  printf "%s\n" "$DATA"
')
[ "$RO_RES" = "payload_${RUN_ID}" ]

# 4. Diagnose mismatched mount destination (/wrong_dst vs app write /app/data)
docker run --name "$CTN_MIS" --mount "type=volume,src=${VOL_MIS},dst=/wrong_dst" "$IMG_OWN" \
  sh -c "printf 'LOST_%s\n' '${RUN_ID}' > /app/data/lost.txt" >/dev/null
MIS_DST=$(docker inspect -f '{{(index .Mounts 0).Destination}}' "$CTN_MIS")
[ "$MIS_DST" = "/wrong_dst" ]
MIS_LS=$(docker run --rm --mount "type=volume,src=${VOL_MIS},dst=/check" "$BASE_IMG" ls -A /check)
[ -z "$MIS_LS" ]
docker rm -f "$CTN_MIS" >/dev/null

# 5. Quiescent synthetic filesystem backup & restore round-trip (distinct from live DB consistency)
ORIG_HASH=$(docker run --rm --mount "type=volume,src=${VOL_APP},dst=/src,readonly" "$BASE_IMG" sha256sum /src/db.dat | awk '{print $1}')
chmod 0755 "$BK_DIR"
docker run --rm --mount "type=volume,src=${VOL_APP},dst=/src,readonly" \
  --mount "type=bind,src=${BK_DIR},dst=/bk" "$BASE_IMG" \
  tar -C /src -cf /bk/backup.tar db.dat
docker run --rm --mount "type=volume,src=${VOL_REST},dst=/dst" \
  --mount "type=bind,src=${BK_DIR},dst=/bk,readonly" "$BASE_IMG" \
  tar -C /dst -xf /bk/backup.tar
REST_HASH=$(docker run --rm --mount "type=volume,src=${VOL_REST},dst=/dst,readonly" "$BASE_IMG" sha256sum /dst/db.dat | awk '{print $1}')
[ "$ORIG_HASH" = "$REST_HASH" ]

cleanup
trap - EXIT
for v in "$VOL_APP" "$VOL_ROOT" "$VOL_MIS" "$VOL_REST"; do
  ! docker volume inspect "$v" >/dev/null 2>&1
done
echo "CH13_LAB4_PASS"
```

**Expected Output:** `CH13_LAB4_PASS`, verifying non-root UID/GID fresh-volume initialization, root-owned permission denial, read-only volume write rejection + read success, mount-path mismatch diagnosis, and synthetic quiescent tar backup/restore integrity.

---

## 7. Troubleshooting and Diagnostic Workflow

### 7.1 Storage and Volume Troubleshooting Decision Tree

```mermaid
flowchart TD
    PRB["Container Storage or Persistence Issue"] --> KIND{"What symptom appeared?"}
    KIND -->|"Data lost after docker rm or recreate"| LOST{"Check docker inspect .Mounts"}
    LOST -->|"No mount at app write path"| WRG["Writes went to disposable writable layer<br/>Check mount Destination vs app path"]
    LOST -->|"Anonymous hash volume used"| ANON["Each new container gets a fresh anon volume<br/>Attach explicit named volume"]

    KIND -->|"Updated image seed files missing in container"| SEED{"Check volume state and mount type"}
    SEED -->|"Populated named volume attached"| POP["Existing populated volume overrides image seed<br/>Use fresh volume or app migration"]
    SEED -->|"Bind mount or volume-nocopy used"| OBS["Bind mount obscures image files or nocopy set<br/>Verify host dir or remove volume-nocopy"]

    KIND -->|"Permission denied or Read-only file system"| PERM{"Check mount RW and directory ownership"}
    PERM -->|"Read-only file system error"| RO["Mount has readonly option set<br/>Mount rw for writable paths"]
    PERM -->|"Permission denied as non-root USER"| UID["Image dir or existing volume owned by root<br/>Align UID/GID or chown before VOLUME"]
```

### 7.2 `VOLUME` Diagnostic Reference Table

| Symptom | Root Cause | Verification Command | Remediation |
| :--- | :--- | :--- | :--- |
| **Writes disappear after container recreation** | Path wrote to writable layer or an anonymous `VOLUME` | `docker inspect -f '{{json .Mounts}}' <ctn>` | Attach explicit named volume at the exact app destination path |
| **Relative `VOLUME` path mounted at `/rel` instead of `/app/rel`** | `VOLUME` does not join relative paths with `WORKDIR` | `docker image inspect -f '{{json .Config.Volumes}}' <img>` | Use explicit absolute path (`VOLUME ["/app/rel"]`) |
| **New image files ignored at mounted path** | Existing populated volume or bind mount obscures image dir | `docker inspect -f '{{json .Mounts}}' <ctn>` | Migrate data or initialize a fresh volume; avoid relying on seed copy for updates |
| **Non-root process gets `Permission denied` on volume** | Image dir or pre-existing volume is owned by `0:0` (`0755`) | `docker run --rm -v <vol>:/m alpine stat -c '%u:%g %a' /m` | `chown` directory before `VOLUME` or align existing volume ownership |
| **Build error: `VOLUME requires at least one argument`** | Empty `VOLUME` or `VOLUME []` declaration | `docker build --progress=plain ...` | Supply one or more non-empty absolute paths |
| **Unexpected leftover anonymous volumes fill disk** | `docker rm` run without `-v` or `--rm` on `VOLUME` images | `docker volume ls --filter dangling=true` | Use `docker rm -v` / `--rm` for disposable runs and named volumes for state |

---

## 8. Architectural Knowledge Checks

### Check 1: Anonymous `VOLUME` Data Loss Across Container Recreation
**Scenario:** A database image declares `VOLUME ["/var/lib/db"]`. An operator starts container `db-1` via `docker run -d --name db-1 my-db:1.0` without `-v` or `--mount`, inserts records, upgrades the image to `1.1`, runs `docker rm -f db-1`, and starts `db-2` with `docker run -d --name db-2 my-db:1.1`. All records appear missing in `db-2`.

**Question:** Where did `db-1`'s records go, and why didn't `db-2` mount them?

<details>
<summary>Expected Reasoning, Correct Answer, and Common Misconception</summary>

- **Expected Reasoning:** Distinguish anonymous volume persistence on `docker rm` from automatic reuse across newly created containers.
- **Correct Answer:** `docker rm -f db-1` (without `-v`) left `db-1`'s anonymous volume intact on disk, yet `docker run --name db-2` allocated a brand-new anonymous volume because anonymous volumes are never automatically reused by unrelated containers. Always attach an explicit **named volume** (`--mount type=volume,src=db-data,dst=/var/lib/db`) in production so recreated containers reattach to the same volume.
- **Common Misconception:** Assuming `VOLUME ["/var/lib/db"]` in a Dockerfile automatically reuses a shared persistent store across `docker run` invocations.

</details>

---

### Check 2: Updated Image Seed Files Ignored by an Existing Named Volume
**Scenario:** Version `1.0` of an image seeds `/app/config/defaults.json` before `VOLUME ["/app/config"]`, and is deployed with `--mount type=volume,src=cfg-vol,dst=/app/config`. Version `2.0` updates `/app/config/defaults.json` in the image and redeploys against `cfg-vol`. Containers running `2.0` still read the `1.0` `defaults.json`.

**Question:** Why did the updated file in image `2.0` not appear in `cfg-vol`, and how does `volume-nocopy=true` differ?

<details>
<summary>Expected Reasoning, Correct Answer, and Common Misconception</summary>

- **Expected Reasoning:** Apply Docker's empty-volume initialization rule vs. existing populated volume preservation and `volume-nocopy`.
- **Correct Answer:** Docker populates a volume from image directory contents **only when the target volume is empty** at mount initialization. Because `cfg-vol` was already populated by `1.0`, `2.0` preserves `cfg-vol`'s existing files instead of overwriting them. By contrast, `volume-nocopy=true` skips copying image files even when the target volume is brand new/empty. Keep immutable defaults out of `VOLUME` paths or handle schema/config updates inside application startup logic.
- **Common Misconception:** Assuming upgrading a container image overwrites files inside an existing persistent volume.

</details>

---

### Check 3: Non-Root `USER` Ownership Mismatch on a Volume Path
**Scenario:** A Dockerfile contains:
```dockerfile
FROM alpine:3.20
RUN adduser -D -u 10001 appuser && mkdir -p /data
VOLUME ["/data"]
USER 10001:10001
```
When containers start with a brand-new volume or empty named volume at `/data`, writes fail immediately with `Permission denied`.

**Question:** Why did the fresh volume deny writes to `10001:10001`, and why wouldn't simply adding `RUN chown 10001:10001 /data` after `VOLUME` fix already-populated volumes?

<details>
<summary>Expected Reasoning, Correct Answer, and Common Misconception</summary>

- **Expected Reasoning:** Connect fresh-volume UID/GID initialization from image directories with existing-volume inode persistence (and BuildKit vs. legacy builder differences).
- **Correct Answer:** `/data` was created by `root` (`0:0`, `0755`), so Docker initialized the fresh volume with `0:0` (`0755`), blocking UID `10001`. Always `chown 10001:10001 /data` **before** `VOLUME` (so fresh volumes inherit `10001:10001` portably across builders). However, already-populated existing volumes retain their on-disk inode ownership and require an explicit migration/chown against the volume itself.
- **Common Misconception:** Assuming `USER 10001:10001` automatically sets volume ownership, or assuming rebuilding an image mutates ownership inside an already-populated volume.

</details>

---

### Check 4: `docker rm -v`, `docker rmi`, and Kubernetes Storage Expectations
**Scenario:** An engineer runs `docker rm -v app-ctn` where `app-ctn` had both an anonymous volume `/cache` and a named volume `pg-data:/var/lib/postgresql/data`, and then runs `docker rmi my-db:1.0` expecting `pg-data` to be deleted. Later they deploy `my-db:1.0` to Kubernetes expecting `VOLUME ["/var/lib/postgresql/data"]` to provision a `PersistentVolumeClaim` automatically.

**Question:** What actually happened to `/cache` and `pg-data` in Docker, and what does Kubernetes actually require for persistent storage?

<details>
<summary>Expected Reasoning, Correct Answer, and Common Misconception</summary>

- **Expected Reasoning:** Separate `docker rm -v` anonymous cleanup from named-volume/`rmi` retention and Kubernetes PVC provisioning.
- **Correct Answer:** `docker rm -v` removes only unreferenced **anonymous** volumes (`/cache`), leaving named volume `pg-data` untouched; `docker rmi` removes image manifests/layers and never deletes volumes. In Kubernetes, Dockerfile `VOLUME` does **not** provision a `PersistentVolumeClaim` or `StorageClass`—if no volume is mounted in the Pod spec, writes land in the container's ephemeral layer; persistent storage requires explicitly declaring a `PVC` bound to a `PV` (via a `StorageClass` and CSI driver) and mounting it into the Pod.
- **Common Misconception:** Thinking `docker rm -v` or `docker rmi` deletes named volumes, or thinking Kubernetes translates Dockerfile `VOLUME` into a PVC automatically.

</details>

---

## 9. Engineering Takeaways and Transition to HEALTHCHECK

### Production `VOLUME` Engineering Checklist

1. **Declare `VOLUME` Deliberately With Absolute Paths:** Prepare directory ownership (`chown`) and permissions **before** `VOLUME`, never pass relative paths (which do not join with `WORKDIR`), and understand that derived stages cannot unset inherited `VOLUME` declarations.
2. **Always Attach Explicit Named Volumes in Production:** Never rely on auto-generated anonymous volumes for valuable state; use named volumes (`--mount` or Compose `volumes:`) and clean up disposable runs with `--rm` or `docker rm -v`.
3. **Separate Persistence From Backup and High Availability:** Local volumes survive `docker rm` and `docker rmi`, not disk loss or logical corruption; run application-consistent backups (not just live file `tar` copies) and use shared/CSI-backed storage for multi-host workloads.
4. **Match Orchestrator Primitives Explicitly:** In Kubernetes, configure `emptyDir` for scratch or `PersistentVolumeClaim` + `StorageClass` + CSI for durable Pod storage rather than expecting Dockerfile `VOLUME` to provision storage.

### Cross-References & Next Chapter

- **Next Instruction:** Proceed to [Chapter 14: The HEALTHCHECK Instruction](14-healthcheck-instruction.md) to configure application-level container liveness diagnostics beyond simple PID existence.
- **Related Deep-Dive Chapters:**
  - [Chapter 01 (`FROM`)](01-from-instruction.md), [Chapter 05 (`RUN`)](05-run-instruction.md), [Chapter 10 (`USER`)](10-user-instruction.md), [Chapter 11 (`LABEL`)](11-label-instruction.md), [Chapter 12 (`EXPOSE`)](12-expose-instruction.md) & [Chapter 34 (`Multi-Stage Patterns`)](34-multi-stage-patterns.md)
  - [Chapter 19 (`Image Inspection`)](19-image-inspection.md), [Chapter 27 (`OCI Image Specification`)](27-oci-image-specification.md), [Chapter 31 (`Bind Mount vs Volume`)](31-bind-mount-vs-volume.md) & [Chapter 35 (`Production Checklist`)](35-production-docker-checklist.md)
