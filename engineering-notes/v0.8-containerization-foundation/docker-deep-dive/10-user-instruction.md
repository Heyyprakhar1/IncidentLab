# USER Explained: Linux Identity, Permission Boundaries, Build Metadata, and Least-Privilege Execution

---

## 1. USER — Overview and Mental Model

### 1.1 Execution Identity vs. Filesystem Ownership and Image Metadata

The `USER` instruction sets the **default execution identity** (user and optional group) for two distinct phases:

1. **Build time:** Every subsequent `RUN` instruction in the current build stage executes under the active `USER`.
2. **Runtime:** The final `USER` value is persisted in the image configuration (`config.User` in OCI / `.Config.User` in `docker image inspect`), establishing the default identity for `CMD` and `ENTRYPOINT` when containers start.

What `USER` does **not** do is equally important: `USER` never creates user or group entries in `/etc/passwd` or `/etc/group`, never creates home directories, and never changes the default `0:0` (`root:root`) ownership of files added by `COPY` or `ADD` ([Chapter 03](03-copy-instruction.md)).

```dockerfile
# syntax=docker/dockerfile:1.20
FROM alpine:3.20

# 1. Build as UID 0: create non-root account and scoped writable directory
RUN addgroup -g 10001 appgroup \
 && adduser -D -u 10001 -G appgroup appuser \
 && mkdir -p /app/data \
 && chown 10001:10001 /app/data

WORKDIR /app
# 2. Application code stays root-owned (read-only to appuser)
COPY --chown=0:0 --chmod=0444 app.conf /app/app.conf
COPY --chown=0:0 --chmod=0755 start.sh /app/start.sh

# 3. Switch execution identity for runtime
USER 10001:10001
ENTRYPOINT ["/app/start.sh"]
```

### 1.2 Comparing `USER`, `COPY --chown`, `ARG`, `ENV`, and Runtime Flags

| Mechanism | Primary Target | Affects `RUN` Identity? | Persists in Image Config? | Alters File Inode Ownership? | Typical Engineering Use |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`USER`** | Build `RUN` + default runtime process | **Yes** (downstream in stage) | **Yes** (`.Config.User`) | **No** (metadata only) | Drop privileges for build steps and default runtime |
| **`COPY --chown`** | Copied filesystem artifacts ([Ch 03](03-copy-instruction.md)) | **No** | **No** (tar headers in layer) | **Yes** (atomic in `COPY` layer) | Assign ownership during copy without `overlayfs` copy-up |
| **`ENV`** | Process environment ([Ch 08](08-env-instruction.md)) | **Yes** (`ENV` vars in `RUN`) | **Yes** (`.Config.Env`) | **No** | Set `HOME`, config paths; parameterize `USER $UID` |
| **`ARG`** | Build-time frontend/env ([Ch 09](09-arg-instruction.md)) | **Yes** (env in stage `RUN`) | **No** (build metadata only) | **No** | Parameterize `UID`/`GID` during `docker build` |
| **`docker run --user`** | Container runtime override | **No** | **No** (container-only) | **No** | Override image default `USER` per deployment or bind mount |

---

## 2. Visual Identity and Execution Lifecycle

Keep **userspace account resolution**, **build-time metadata**, **runtime overrides**, and **Linux kernel credential enforcement** cleanly separated:

![Dockerfile USER Identity Resolution, Build Metadata, Runtime Overrides, and Security Boundaries](assets/user/user-identity-and-execution-lifecycle.svg)

```mermaid
flowchart TD
    DECL["Dockerfile USER Instruction<br/>name, name:group, UID, or UID:GID"] --> FORM{"Form and Account DB"}
    FORM -->|"Named user or group"| DB["Query /etc/passwd and /etc/group<br/>Missing name fails RUN or container start"]
    FORM -->|"Numeric UID without passwd"| NUM["Bypass /etc/passwd lookup<br/>No :GID defaults primary GID to 0 and HOME=/"]

    DB --> RUN["Subsequent RUN Steps Execute Under Active USER"]
    NUM --> RUN
    DECL -->|"Final stage value"| CFG["OCI Image config.User<br/>empty_layer: true, 0 diff_ids added"]

    CFG --> STG{"Multi-Stage Boundary"}
    STG -->|"Derived stage: FROM builder"| INH["Inherits builder config.User"]
    STG -->|"Independent stage: FROM base"| RST["Resets to base image default"]

    INH --> OVR{"Runtime Override?"}
    RST --> OVR
    OVR -->|"None"| DEF["Start CMD / ENTRYPOINT as config.User"]
    OVR -->|"docker run --user / Compose / K8s"| RT["Override process UID, GID, and groups"]

    DEF --> KRN["Linux Kernel Enforces Numeric euid, egid, Groups,<br/>File Modes, Dir +x Traversal, Caps, and NoNewPrivs"]
    RT --> KRN
```

---

## 3. Linux Identity, USER Syntax, and Resolution

### 3.1 Numeric Kernel Credentials vs. Userspace Account Databases

The Linux kernel does **not** enforce usernames or group names. Every running process carries numeric credentials in its kernel `cred` structure (visible in `/proc/self/status`):

- **Real, Effective, and Saved UIDs/GIDs (`Uid:` / `Gid:`):**
  - **Real UID/GID (`ruid`/`rgid`):** Who launched or owns the process.
  - **Effective UID/GID (`euid`/`egid`):** The primary credentials the kernel checks for filesystem permissions (`open`, `stat`, `mkdir`, `unlink`) and privilege decisions. In normal unprivileged containers, real, effective, and saved IDs are identical (e.g., `10001`).
- **Supplementary Group IDs (`Groups:`):** A list of additional numeric GIDs attached to the process. File access succeeds if the process's `euid` matches the inode UID (and owner bits allow), or if **either** `egid` **or** any supplementary GID matches the inode GID (and group bits allow), or if "other" mode bits allow.
- **Userspace Name Databases (`/etc/passwd` and `/etc/group`):** Tools like `id`, `ls -l`, `whoami`, and `getent` translate between numeric IDs and human-readable names by reading `/etc/passwd` and `/etc/group` (or NSS backends).
- **Database Entries vs. `HOME`:** `USER` does **not** synthesize `HOME` dynamically from nothing. When a named user exists in `/etc/passwd`, container runtimes normally populate `HOME` from that entry's home directory field (unless `ENV HOME=...` already overrides it). When a numeric UID has **no** `/etc/passwd` entry and no `ENV HOME` is set, `HOME` falls back to `/`—which breaks tools that attempt to write caches or dotfiles into `$HOME` (or call `getpwuid(3)` / `whoami` and fail).

### 3.2 `USER` Syntax Forms and Resolution Behavior

Per the [Dockerfile `USER` reference](https://docs.docker.com/reference/dockerfile/#user), `USER` supports four canonical forms (and accepts frontend `$VAR` substitution from `ARG` or `ENV`, as covered in [Chapter 08](08-env-instruction.md)):

| `USER` Form | Lookup Behavior | Primary GID Selected | Supplementary Groups | Local Observation (`Alpine 3.20`, `runc 1.4.0`) |
| :--- | :--- | :--- | :--- | :--- |
| **`USER appuser`** | Resolves `appuser` in `/etc/passwd` | Primary GID from `/etc/passwd` (`10001`) | Loaded from `/etc/group` (`10001`, `10002`) | `uid=10001(appuser) gid=10001(appgrp) groups=10001(appgrp),...,10002(auxgrp)`, `HOME=/home/appuser` |
| **`USER appuser:appgrp`** | Resolves both user and group in DBs | Explicit `appgrp` GID (`10001`) | **Omitted** when `:group` is explicit | `groups=10001(appgrp)` (`auxgrp` dropped) |
| **`USER 10001`** (in `/etc/passwd`) | Matches UID `10001` in `/etc/passwd` | Primary GID from matching `/etc/passwd` entry | Loaded from `/etc/group` for `appuser` | Identical to `USER appuser` when `10001` exists |
| **`USER 20050`** (missing from `/etc/passwd`) | Bypasses DB requirement | **Defaults to `0` (`root`)** when `:GID` omitted | `0` only | `uid=20050 gid=0(root) groups=0(root)`, `HOME=/`, `whoami` fails (`unknown uid 20050`) |
| **`USER 20050:20050`** | Purely numeric | Explicit `20050` | `20050` only | Runs cleanly without `/etc/passwd` entry; `id -u`/`-g` = `20050` |

> [!IMPORTANT]
> **Explicit Group Drops Supplementary Groups:** When `USER` (or `docker run --user`) specifies only a user (`USER appuser` or `USER 10001`), the runtime initializes supplementary groups recorded for that account in `/etc/group`. Supplying an explicit group (`USER appuser:appgrp` or `USER 10001:10001`) sets the primary GID explicitly and **omits** other supplementary groups unless added at runtime with `--group-add`.
>
> **Numeric UID Without `:GID` Defaults GID to `0`:** On Linux/`runc`, if you write `USER 20050` without `:20050` and UID `20050` has no `/etc/passwd` entry, primary GID falls back to `0` (`root`). Always pass **`USER <uid>:<gid>`** explicitly for numeric-only identities.

### 3.3 Missing Named Users and Groups: Build vs. Runtime Failure

Do **not** assume every invalid named `USER` instruction fails immediately at the `USER` line during `docker build`:

- **Metadata-Only `USER missinguser` (no subsequent `RUN`):** In our verification on `Docker 29.1.3` / `BuildKit v0.26.2` / `dockerfile:1.20`, `docker build` **exited `0`**, wrote `"missinguser"` into `.Config.User`, and exported a valid OCI archive. Failure occurred later at `docker run`, which exited `125` with `unable to find user missinguser_xyz: no matching entries in passwd file`. The same occurred for `USER root:missinggrp_xyz` (`unable to find group missinggrp_xyz: no matching entries in group file`).
- **`USER missinguser` Followed by `RUN`:** `docker build` failed immediately at the `RUN` step with the same `unable to find user ...: no matching entries in passwd file` error.

### 3.4 Why Container UID `0` Is Not Unrestricted Host Root

Running as UID `0` inside a container is **not** automatically identical to unrestricted `root` on the host, even without user namespace remapping:

1. **Namespaces:** Mount, PID, IPC, UTS, network, and cgroup namespaces isolate what resources the process can see ([Chapter 29](29-linux-namespaces.md)).
2. **Dropped Capabilities:** Docker starts container UID `0` with a restricted capability bounding set (`CapEff` / `CapBnd` observed locally as `00000000a80425fb` on `alpine:3.20`), omitting dangerous host capabilities such as `CAP_SYS_ADMIN` and `CAP_SYS_MODULE`.
3. **Seccomp & Mandatory Access Control:** Docker's default seccomp profile blocks dozens of kernel syscalls, while AppArmor (`docker-default` locally) or SELinux restricts sensitive `/proc` and mount paths.

Even with those controls, container UID `0` holds far broader privileges inside the container (and against any shared host filesystem mounts or kernel attack surfaces) than an unprivileged UID with `CapEff: 0000000000000000`.

---

## 4. Build-Time Identity, Image Configuration, and Inheritance

### 4.1 Build-Time `RUN` Identity, Multiple `USER` Switches, and `USER root`

Every `USER` instruction changes the execution identity for **subsequent `RUN` instructions** in the same stage:

```dockerfile
FROM alpine:3.20
# Stage inherits base image default (.Config.User = "", runs as UID 0)
RUN addgroup -g 10001 appgrp && adduser -D -u 10001 -G appgrp appuser

USER 10001:10001
RUN id -u > /tmp/step_nonroot.uid   # executes as 10001

# Explicit build-time identity selection (NOT runtime privilege escalation)
USER root
RUN id -u > /etc/step_root.uid      # executes as 0 to install system files

USER 10001:10001
CMD ["id"]
```

Writing `USER root` mid-Dockerfile is an **explicit build-time identity selection** between build steps—it is not a runtime privilege-escalation vulnerability, provided a final non-root `USER` restores unprivileged identity before `CMD`/`ENTRYPOINT` and no setuid binaries are left behind.

### 4.2 OCI Image Configuration vs. Layer Filesystem Diffs

Per the [OCI Image Configuration specification](https://github.com/opencontainers/image-spec/blob/main/config.md), `USER` modifies **configuration metadata**, not filesystem diff tarballs:

- **Docker vs. OCI Field Naming:** `docker image inspect` surfaces `.Config.User` (Go struct field), which maps directly to `config.User` inside the serialized OCI image config JSON (`application/vnd.oci.image.config.v1+json`).
- **Metadata-Only Verification (`BuildKit v0.26.2`):** Adding `USER 10001:10001` on top of `alpine:3.20` recorded `SIZE 0B` in `docker history --no-trunc`, set `config.User` to `"10001:10001"` in the exported config JSON, appended a history entry with `"empty_layer": true`, and kept `rootfs.diff_ids` at count `1` (identical to the base image). By contrast, `RUN adduser ...` creates an actual filesystem layer and increments `rootfs.diff_ids`.
- *(Note: `docker save` archive paths vary by Engine/OCI-layout version; always locate the config blob dynamically via `manifest.json` or `index.json` rather than assuming a fixed filename.)*

### 4.3 `USER` Interaction With `COPY`, `ADD`, and `WORKDIR`

1. **`COPY` and `ADD` Ignore `USER`:** As established in [Chapter 03 §4.1](03-copy-instruction.md), `COPY` creates files owned by `0:0` (`root:root`) even when preceded by `USER 10001:10001`, unless `--chown` is explicitly specified.
2. **`WORKDIR` Ownership Varies Across Builders:** On `BuildKit v0.26.2` (`docker/dockerfile:1.20`), `WORKDIR /opt/w_before` declared before `USER 10001:10001` created `/opt/w_before` owned by `0:0` (`0755`), whereas `WORKDIR /opt/w_after` declared *after* `USER 10001:10001` created `/opt/w_after` owned by `10001:10001` (`0755`). However, because pre-existing directories retain prior ownership and different builders handle implicit directory creation differently, **preserve [Chapter 02 §3.3](02-workdir-instruction.md)'s portable rule**: explicitly `mkdir -p` and `chown` required writable directories before switching `USER`.

### 4.4 Base Image Defaults and Multi-Stage Inheritance

- **Base Image Inheritance:** If a Dockerfile never declares `USER`, it inherits `config.User` from the `FROM` image (`""` on `alpine:3.20`, meaning UID `0`, whereas non-root base images such as distroless `:nonroot` already set `65532:65532`).
- **Derived vs. Independent Stages ([Chapter 01](01-from-instruction.md), [Chapter 34](34-multi-stage-patterns.md)):**
  - **Derived stage (`FROM builder AS runtime`):** Inherits `builder`'s filesystem **and** image metadata, including its final `config.User` (`10001:10001`).
  - **Independent stage (`FROM alpine:3.20 AS runtime`):** Starts with a fresh stage configuration and resets `config.User` to the base image default (`""` / `root`), even if an earlier `builder` stage set `USER 10001:10001`. Always declare `USER` explicitly in the final production stage.

---

## 5. Filesystem Permissions, Runtime Overrides, and Production Security

### 5.1 Production Ownership Patterns, Directory Traversal, and `chmod 777`

Treat **ownership**, **file permissions**, **directory traversal (`+x`)**, and **directory modification (`+w`)** as four separate kernel checks:

- **Directory `+x` (Execute/Search):** Required to traverse a directory and access any child inode (`stat`, `open`, `cd`). Even if `/app/box/secret.txt` has mode `0644`, a non-owner in group/other cannot read `secret.txt` if parent directory `/app/box` lacks `+x` (e.g., mode `0644`).
- **Directory `+w`:** Controls creating, renaming, or unlinking entries *inside* the directory—even if a file inside is read-only.
- **Immutable Code vs. Scoped Writable Paths:** Keep application binaries, entrypoints, and static configs owned by **`0:0`** (`0755` for directories/executables, `0644` or `0444` for read-only configs) so a compromised app process cannot rewrite its own code. Pre-create only the specific runtime state/cache/tmp directories owned by **`10001:10001`** (`0750` or `0700`).
- **Prefer `COPY --chown` / `--chmod` Over `RUN chown -R`:** Blanket `RUN chown -R` duplicates every touched file into a new `overlayfs` layer ([Chapter 03 §4.2](03-copy-instruction.md)). Use `COPY --chown=0:0 --chmod=0755` (or `u=rwX,go=rX` to preserve directory `+x` while keeping regular files non-executable).
- **Why `chmod 777` Is an Anti-Pattern:** Setting `0777` grants read, write, and execute access to every UID on the system, eroding Linux Discretionary Access Control (DAC) between local accounts and letting an unprivileged process tamper with code or binaries. Note accurately: `chmod 777` weakens DAC inside the container/mount, though it does **not** by itself disable Linux namespaces, seccomp, or capabilities.

### 5.2 Bind-Mount Ownership and Host/Container Numeric Identity

In a **rootful, non-remapped Docker Engine** (the environment verified locally), container numeric UIDs/GIDs map `1:1` to host numeric UIDs/GIDs on bind mounts:

- If a host directory `/tmp/host-data` is owned by host UID `1000` (`0700`), a container running as `USER 10001:10001` gets **`Permission denied`** when reading or writing inside it—even if both host and container happen to name a user `appuser` with different numeric IDs.
- Running the container with matching numeric credentials (`docker run --user "$(id -u):$(id -g)"`) grants access without `sudo` or broad host `chmod`/`chown`.
- **Environment Qualification:** User namespace remapping (`userns-remap`), rootless Docker, NFS root-squashing, or ID-mapped mounts shift how container UIDs map onto host inode UIDs, so always inspect actual host vs. container numeric IDs rather than assuming `1:1` mapping everywhere.

### 5.3 Runtime Overrides: Docker CLI, Compose, and Kubernetes

Container orchestrators routinely override Dockerfile `USER` defaults:

- **Docker CLI (Verified Locally):**
  - `docker run --user <uid>[:<gid>]` overrides `.Config.User` for that container.
  - `docker run --group-add <gid|name>` appends supplementary GIDs without changing primary UID/GID—useful for granting access to a single shared group-owned directory or socket.
- **Docker Compose (Documentation-Only — [Compose `user` / `group_add` Docs](https://docs.docker.com/reference/compose-file/services/#user)):**
  - `user: "10001:10001"` sets the container primary identity; `group_add: ["10002"]` appends supplementary GIDs.
- **Kubernetes `securityContext` (Documentation-Only — [Kubernetes Pod Security Context Docs](https://kubernetes.io/docs/tasks/configure-pod-container/security-context/)):**
  - `runAsUser` and `runAsGroup` override container UID/GID (omitting `runAsGroup` can leave primary GID at `0` on standard runtimes).
  - `runAsNonRoot: true` is a **validation gate, not a UID selector**: it rejects container startup (`CreateContainerConfigError`) if the runtime resolves UID `0` **or** if the image specifies a **non-numeric username** (e.g., `USER appuser`) that the kubelet cannot verify as non-zero without inspecting `/etc/passwd`. Always pair `runAsNonRoot: true` with numeric `USER 10001:10001` or `runAsUser`.
  - `supplementalGroups` appends extra GIDs (merging with `/etc/group` depends on Kubernetes version and `supplementalGroupsPolicy`, e.g., `Merge` vs. `Strict` in newer releases).
  - `fsGroup` applies group ownership (`chgrp`/permissions) to supported Pod volumes and adds that GID to the process; **behavior depends on volume type, mount options, and storage driver/CSI support** (e.g., supported on `emptyDir` and many block PVs, often unsupported on `hostPath` or certain NFS/shared filesystems).
  - **Arbitrary Runtime UIDs:** Some platforms (such as OpenShift restricted SCCs) assign an arbitrary high UID per namespace paired with GID `0`. Making directories group-`0` writable is a platform-specific pattern for that model, **not** a universal recommendation for standard Docker or fixed-UID Kubernetes deployments.

### 5.4 Defense in Depth: Separating `USER` From Other Security Controls

Non-root `USER` is one essential layer of **defense in depth**, not a complete isolation boundary:

| Control | Layer / Mechanism | What It Restricts | Relationship to `USER` |
| :--- | :--- | :--- | :--- |
| **Non-root `USER 10001:10001`** | Process credentials (`euid`/`egid`) | Limits DAC file access; drops effective caps (`CapEff=0`) | Baseline least-privilege inside container |
| **Rootless Docker** | Unprivileged host daemon + userns | Runs `dockerd`/`containerd` without host `root` | Protects host daemon; orthogonal to container `USER` |
| **User Namespace Remap** | Kernel `user` namespace | Maps container UID `0` to unprivileged host UID (`100000+`) | Mitigates UID `0` impact across shared host resources |
| **Capabilities (`--cap-drop`)** | Kernel capability bounding sets | Removes granular root powers (`CAP_NET_RAW`, `CAP_SYS_ADMIN`) | Complements non-root `USER` (root defaults `a80425fb` locally) |
| **`no-new-privileges`** | Kernel `prctl(PR_SET_NO_NEW_PRIVS)` | Blocks gaining privileges via `setuid`/`setgid`/file caps (`NoNewPrivs: 1`) | Prevents privilege escalation even if a setuid binary exists |
| **Read-Only Rootfs (`--read-only`)** | Mount flags (`ro` + scoped `--tmpfs`) | Blocks modifying image filesystem binaries/configs at runtime | Stops attacker persistence inside container rootfs |
| **Seccomp & AppArmor/SELinux** | Syscall filter & MAC profiles | Blocks dangerous syscalls and restricts kernel/path access | Enforced independently of UID |
| **`--privileged`** | Disables major isolation safeguards | Grants all caps, host devices, relaxed seccomp/AppArmor | **Anti-pattern**; negates container isolation |
| **Cgroups** ([Ch 30](30-linux-cgroups.md)) | CPU, memory, PIDs, I/O controllers | Bounds resource exhaustion / noisy neighbors | **Not** a UID or access-control isolation boundary |

**Additional Production Rules:**
- **Avoid `sudo` and setuid binaries** in runtime images; run privileged setup during `docker build` as `USER root`, then drop to `USER 10001:10001`.
- **Port Binding Nuance:** Do **not** assume non-root containers can never bind ports below `1024`. Binding port `80` depends on `CAP_NET_BIND_SERVICE` **and** the network namespace's `net.ipv4.ip_unprivileged_port_start` sysctl. On this Docker `29.1.3` host, the host sysctl is `1024`, whereas inside a container's network namespace `ip_unprivileged_port_start` defaults to **`0`**—allowing an unprivileged `10001:10001` process with `CapEff=0` to bind port `80` locally. In orchestrators or kernels where `ip_unprivileged_port_start=1024`, listen on an unprivileged port such as `8080` and map external traffic (`80 -> 8080`).

---

## 6. Hands-on Engineering Laboratories

All four laboratories run under `bash -euo pipefail`, pin `alpine:3.20@sha256:d9e853e87e55526f6b2917df91a2115c36dd7c696a35be12163d44e6e2a4b6bc` and `# syntax=docker/dockerfile:1.20@sha256:26147acbda4f14c5add9946e2fd2ed543fc402884fd75146bd342a7f6271dc1d`, enforce a `>= 2.5 GiB` root filesystem free-space check, preserve failure exit codes across scoped cleanup, and emit `CH10_LAB*_PASS` only after explicit cleanup succeeds.

### Lab 1: Linux Identity and `USER` Resolution

**Goal:** Verify base image default UID `0`, named user/group creation, supplementary group inclusion (`USER appuser`) vs. omission (`USER appuser:appgrp`), numeric `USER` without `/etc/passwd` (primary GID `0` fallback when `:GID` omitted vs. explicit `UID:GID`), and missing-user/group failures across metadata-only export, `RUN`, and container startup.

```bash
set -euo pipefail
RUN_ID="lab1-$(date +%s)-$$"
LAB_DIR=$(mktemp -d "/tmp/ch10-run-${RUN_ID}-XXXXXX")
LOG_DIR="$LAB_DIR/logs"
CTX_DIR="$LAB_DIR/ctx"
mkdir -p "$LOG_DIR" "$CTX_DIR"

BASE_IMG="alpine:3.20@sha256:d9e853e87e55526f6b2917df91a2115c36dd7c696a35be12163d44e6e2a4b6bc"
SYNTAX_LINE="# syntax=docker/dockerfile:1.20@sha256:26147acbda4f14c5add9946e2fd2ed543fc402884fd75146bd342a7f6271dc1d"

IMG_MAIN="ch10-lab1-${RUN_ID}:main"
IMG_NUM_ONLY="ch10-lab1-${RUN_ID}:numonly"
IMG_NUM_PAIR="ch10-lab1-${RUN_ID}:numpair"
IMG_MISS_META="ch10-lab1-${RUN_ID}:missmeta"
IMG_MISS_GRP="ch10-lab1-${RUN_ID}:missgrp"
IMG_MISS_RUN="ch10-lab1-${RUN_ID}:missrun"

cleanup() {
  local rc=$? cleanup_err=0
  cd /tmp || true
  for img in "$IMG_MAIN" "$IMG_NUM_ONLY" "$IMG_NUM_PAIR" "$IMG_MISS_META" "$IMG_MISS_GRP" "$IMG_MISS_RUN"; do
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

# 1. Verify base image default UID 0
BASE_ID=$(docker run --rm "$BASE_IMG" id)
echo "$BASE_ID" | grep -q '^uid=0(root) gid=0(root)'

# 2. Named user with primary + supplementary groups vs explicit :group
cat > "$CTX_DIR/Dockerfile.main" <<DOCKERFILE
${SYNTAX_LINE}
FROM ${BASE_IMG}
RUN addgroup -g 10001 appgrp \
 && addgroup -g 10002 auxgrp \
 && adduser -D -u 10001 -G appgrp appuser \
 && addgroup appuser auxgrp
USER appuser
DOCKERFILE
docker build --no-cache -f "$CTX_DIR/Dockerfile.main" -t "$IMG_MAIN" "$CTX_DIR" > "$LOG_DIR/build_main.log" 2>&1

OUT_NAMED=$(docker run --rm "$IMG_MAIN" sh -c 'printf "%s|HOME=%s\n" "$(id)" "$HOME"')
echo "$OUT_NAMED" | grep -q '^uid=10001(appuser) gid=10001(appgrp) groups=10001(appgrp).*10002(auxgrp)|HOME=/home/appuser$'

# Explicit :group drops supplementary auxgrp
OUT_EXPL=$(docker run --rm --user appuser:appgrp "$IMG_MAIN" id)
echo "$OUT_EXPL" | grep -q '^uid=10001(appuser) gid=10001(appgrp) groups=10001(appgrp)$'

# Numeric UID matching /etc/passwd resolves user and supplementary groups
OUT_NUM_KNOWN=$(docker run --rm --user 10001 "$IMG_MAIN" id)
echo "$OUT_NUM_KNOWN" | grep -q '10002(auxgrp)'

# 3. Numeric UID without /etc/passwd entry (20050) vs explicit 20050:20050
cat > "$CTX_DIR/Dockerfile.numonly" <<DOCKERFILE
${SYNTAX_LINE}
FROM ${BASE_IMG}
USER 20050
DOCKERFILE
docker build -f "$CTX_DIR/Dockerfile.numonly" -t "$IMG_NUM_ONLY" "$CTX_DIR" > "$LOG_DIR/build_numonly.log" 2>&1
OUT_NUM_ONLY=$(docker run --rm "$IMG_NUM_ONLY" sh -c '
  set +e
  ID_STR=$(id)
  getent passwd 20050 >/dev/null 2>&1; GP_RC=$?
  WHO_ERR=$(whoami 2>&1); WHO_RC=$?
  printf "%s|HOME=%s|GP=%d|WHO=%d:%s\n" "$ID_STR" "$HOME" "$GP_RC" "$WHO_RC" "$WHO_ERR"
')
echo "$OUT_NUM_ONLY" | grep -q '^uid=20050 gid=0(root) groups=0(root)|HOME=/|GP=2|WHO=1:whoami: unknown uid 20050$'

cat > "$CTX_DIR/Dockerfile.numpair" <<DOCKERFILE
${SYNTAX_LINE}
FROM ${BASE_IMG}
USER 20050:20050
DOCKERFILE
docker build -f "$CTX_DIR/Dockerfile.numpair" -t "$IMG_NUM_PAIR" "$CTX_DIR" > "$LOG_DIR/build_numpair.log" 2>&1
OUT_NUM_PAIR=$(docker run --rm "$IMG_NUM_PAIR" id)
echo "$OUT_NUM_PAIR" | grep -q '^uid=20050 gid=20050 groups=20050$'

# 4. Missing named user & missing group: metadata-only build succeeds, RUN & container start fail
cat > "$CTX_DIR/Dockerfile.missmeta" <<DOCKERFILE
${SYNTAX_LINE}
FROM ${BASE_IMG}
USER missinguser_${RUN_ID}
DOCKERFILE
docker build -f "$CTX_DIR/Dockerfile.missmeta" -t "$IMG_MISS_META" "$CTX_DIR" > "$LOG_DIR/build_missmeta.log" 2>&1
[ "$(docker image inspect -f '{{.Config.User}}' "$IMG_MISS_META")" = "missinguser_${RUN_ID}" ]
docker save "$IMG_MISS_META" -o "$LAB_DIR/missmeta.tar"
[ -s "$LAB_DIR/missmeta.tar" ]

set +e
docker run --rm "$IMG_MISS_META" id > "$LOG_DIR/run_missmeta.out" 2> "$LOG_DIR/run_missmeta.err"
RUN_MISS_RC=$?
set -e
[ "$RUN_MISS_RC" -ne 0 ]
grep -q "no matching entries in passwd file" "$LOG_DIR/run_missmeta.err"

cat > "$CTX_DIR/Dockerfile.missgrp" <<DOCKERFILE
${SYNTAX_LINE}
FROM ${BASE_IMG}
USER root:missinggrp_${RUN_ID}
DOCKERFILE
docker build -f "$CTX_DIR/Dockerfile.missgrp" -t "$IMG_MISS_GRP" "$CTX_DIR" > "$LOG_DIR/build_missgrp.log" 2>&1
set +e
docker run --rm "$IMG_MISS_GRP" id > "$LOG_DIR/run_missgrp.out" 2> "$LOG_DIR/run_missgrp.err"
RUN_GRP_RC=$?
set -e
[ "$RUN_GRP_RC" -ne 0 ]
grep -q "no matching entries in group file" "$LOG_DIR/run_missgrp.err"

cat > "$CTX_DIR/Dockerfile.missrun" <<DOCKERFILE
${SYNTAX_LINE}
FROM ${BASE_IMG}
USER missinguser_${RUN_ID}
RUN id
DOCKERFILE
set +e
docker build -f "$CTX_DIR/Dockerfile.missrun" -t "$IMG_MISS_RUN" "$CTX_DIR" > "$LOG_DIR/build_missrun.log" 2>&1
BUILD_MISS_RC=$?
set -e
[ "$BUILD_MISS_RC" -ne 0 ]
grep -q "no matching entries in passwd file" "$LOG_DIR/build_missrun.log"

cleanup
trap - EXIT
echo "CH10_LAB1_PASS"
```

**Expected Output:** `CH10_LAB1_PASS`, confirming `appuser` loads `auxgrp` (`10002`) unless `:appgrp` is given explicitly, numeric `20050` without `/etc/passwd` defaults primary GID to `0` and `HOME=/` while `whoami` fails, and missing named users/groups succeed as metadata-only images yet fail on `RUN` and container startup.

---

### Lab 2: Build-Time Identity, Configuration, and Stage Inheritance

**Goal:** Verify `RUN` identity across multiple `USER` switches (`10001` -> `root` -> `10001`), inspect `.Config.User` alongside exported OCI config JSON (`config.User`, `empty_layer: true`, unchanged `rootfs.diff_ids`), verify derived vs. independent stage inheritance, and observe `WORKDIR` directory ownership before vs. after `USER`.

```bash
set -euo pipefail
RUN_ID="lab2-$(date +%s)-$$"
LAB_DIR=$(mktemp -d "/tmp/ch10-run-${RUN_ID}-XXXXXX")
LOG_DIR="$LAB_DIR/logs"
CTX_DIR="$LAB_DIR/ctx"
EXP_DIR="$LAB_DIR/exported"
mkdir -p "$LOG_DIR" "$CTX_DIR" "$EXP_DIR"

BASE_IMG="alpine:3.20@sha256:d9e853e87e55526f6b2917df91a2115c36dd7c696a35be12163d44e6e2a4b6bc"
SYNTAX_LINE="# syntax=docker/dockerfile:1.20@sha256:26147acbda4f14c5add9946e2fd2ed543fc402884fd75146bd342a7f6271dc1d"

IMG_META="ch10-lab2-${RUN_ID}:meta"
IMG_MULTI="ch10-lab2-${RUN_ID}:derived"
IMG_IND="ch10-lab2-${RUN_ID}:independent"

cleanup() {
  local rc=$? cleanup_err=0
  cd /tmp || true
  for img in "$IMG_META" "$IMG_MULTI" "$IMG_IND"; do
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

# 1. Metadata-only USER image: inspect .Config.User, history, and exported OCI config JSON
BASE_DIFF_COUNT=$(docker image inspect -f '{{len .RootFS.Layers}}' "$BASE_IMG")
cat > "$CTX_DIR/Dockerfile.meta" <<DOCKERFILE
${SYNTAX_LINE}
FROM ${BASE_IMG}
USER 10001:10001
DOCKERFILE
docker build --no-cache -f "$CTX_DIR/Dockerfile.meta" -t "$IMG_META" "$CTX_DIR" > "$LOG_DIR/build_meta.log" 2>&1

[ "$(docker image inspect -f '{{.Config.User}}' "$IMG_META")" = "10001:10001" ]
docker history --no-trunc "$IMG_META" > "$LOG_DIR/history_meta.txt"
grep -q 'USER 10001:10001.*0B' "$LOG_DIR/history_meta.txt"

docker save "$IMG_META" -o "$LAB_DIR/meta.tar"
tar -xf "$LAB_DIR/meta.tar" -C "$EXP_DIR"

python3 - "$EXP_DIR" "$BASE_DIFF_COUNT" <<'PY'
import json, os, sys
exp_dir, base_diffs = sys.argv[1], int(sys.argv[2])
manifest_path = os.path.join(exp_dir, "manifest.json")
index_path = os.path.join(exp_dir, "index.json")

cfg_obj = None
if os.path.exists(manifest_path):
    manifest = json.load(open(manifest_path))
    cfg_rel = manifest[0]["Config"]
    cfg_obj = json.load(open(os.path.join(exp_dir, cfg_rel)))
elif os.path.exists(index_path):
    idx = json.load(open(index_path))
    desc = idx["manifests"][0]["digest"].split(":")[1]
    m_blob = json.load(open(os.path.join(exp_dir, "blobs/sha256", desc)))
    c_dig = m_blob["config"]["digest"].split(":")[1]
    cfg_obj = json.load(open(os.path.join(exp_dir, "blobs/sha256", c_dig)))
else:
    raise SystemExit("Unsupported saved image layout")

assert cfg_obj["config"]["User"] == "10001:10001", cfg_obj["config"].get("User")
assert len(cfg_obj["rootfs"]["diff_ids"]) == base_diffs, cfg_obj["rootfs"]["diff_ids"]
last_hist = cfg_obj["history"][-1]
assert "USER 10001:10001" in last_hist.get("created_by", ""), last_hist
assert last_hist.get("empty_layer") is True, last_hist
PY

# 2. Multi-stage, multiple USER switches, WORKDIR ownership, and runtime CMD identity
cat > "$CTX_DIR/Dockerfile.stages" <<DOCKERFILE
${SYNTAX_LINE}
FROM ${BASE_IMG} AS builder
RUN id -u > /uid_initial && addgroup -g 10001 appgrp && adduser -D -u 10001 -G appgrp appuser
WORKDIR /opt/w_before
USER 10001:10001
WORKDIR /opt/w_after
RUN id -u > /tmp/uid_nonroot
USER root
RUN id -u > /uid_back_to_root
USER 10001:10001

FROM builder AS derived
CMD ["sh", "-c", "printf 'RT=%s|INIT=%s|NONROOT=%s|ROOT=%s|WB=%s|WA=%s\n' \"\$(id -u):\$(id -g)\" \"\$(cat /uid_initial)\" \"\$(cat /tmp/uid_nonroot)\" \"\$(cat /uid_back_to_root)\" \"\$(stat -c '%u:%g' /opt/w_before)\" \"\$(stat -c '%u:%g' /opt/w_after)\""]

FROM ${BASE_IMG} AS independent
CMD ["sh", "-c", "id -u"]
DOCKERFILE

docker build --no-cache --target derived -f "$CTX_DIR/Dockerfile.stages" -t "$IMG_MULTI" "$CTX_DIR" > "$LOG_DIR/build_derived.log" 2>&1
docker build --no-cache --target independent -f "$CTX_DIR/Dockerfile.stages" -t "$IMG_IND" "$CTX_DIR" > "$LOG_DIR/build_ind.log" 2>&1

[ "$(docker image inspect -f '{{.Config.User}}' "$IMG_MULTI")" = "10001:10001" ]
[ "$(docker image inspect -f '{{.Config.User}}' "$IMG_IND")" = "" ]

DERIVED_OUT=$(docker run --rm "$IMG_MULTI")
[ "$DERIVED_OUT" = "RT=10001:10001|INIT=0|NONROOT=10001|ROOT=0|WB=0:0|WA=10001:10001" ]
[ "$(docker run --rm "$IMG_IND")" = "0" ]

cleanup
trap - EXIT
echo "CH10_LAB2_PASS"
```

**Expected Output:** `CH10_LAB2_PASS`, verifying `USER` writes `config.User` with `empty_layer: true` and zero new `diff_ids`, `RUN` steps follow active `USER` across switches, `derived` inherits `"10001:10001"`, `independent` resets to `""` (`uid=0`), and `WORKDIR` on `BuildKit v0.26.2` sets `/opt/w_before` to `0:0` and `/opt/w_after` to `10001:10001`.

---

### Lab 3: Filesystem Ownership and Permission Engineering

**Goal:** Prove `COPY` ignores preceding `USER` by defaulting to `0:0`, apply `COPY --chown` and `--chmod` to separate root-owned read-only code from non-root writable storage, verify directory traversal (`+x`) enforcement, and demonstrate safe bind-mount access using matching vs. non-matching numeric UID/GID against an isolated temporary host directory.

```bash
set -euo pipefail
RUN_ID="lab3-$(date +%s)-$$"
LAB_DIR=$(mktemp -d "/tmp/ch10-run-${RUN_ID}-XXXXXX")
LOG_DIR="$LAB_DIR/logs"
CTX_DIR="$LAB_DIR/ctx"
HOST_MNT="$LAB_DIR/host_mnt"
mkdir -p "$LOG_DIR" "$CTX_DIR/src" "$HOST_MNT"

BASE_IMG="alpine:3.20@sha256:d9e853e87e55526f6b2917df91a2115c36dd7c696a35be12163d44e6e2a4b6bc"
SYNTAX_LINE="# syntax=docker/dockerfile:1.20@sha256:26147acbda4f14c5add9946e2fd2ed543fc402884fd75146bd342a7f6271dc1d"
IMG_FS="ch10-lab3-${RUN_ID}:fs"

cleanup() {
  local rc=$? cleanup_err=0
  cd /tmp || true
  if docker image inspect "$IMG_FS" >/dev/null 2>&1; then
    docker rmi "$IMG_FS" >/dev/null || { echo "CLEANUP_WARN: failed rmi $IMG_FS" >&2; cleanup_err=1; }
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

printf 'APP_MODE=prod\n' > "$CTX_DIR/src/app.conf"
printf '#!/bin/sh\necho "START_OK"\n' > "$CTX_DIR/src/start.sh"
chmod 0644 "$CTX_DIR/src/app.conf" "$CTX_DIR/src/start.sh"

cat > "$CTX_DIR/Dockerfile" <<DOCKERFILE
${SYNTAX_LINE}
FROM ${BASE_IMG}
RUN addgroup -g 10001 appgrp \
 && adduser -D -u 10001 -G appgrp appuser \
 && mkdir -p /app/code /app/data /app/nox /app/withx \
 && printf 'secret_in_nox\n' > /app/nox/item.txt \
 && printf 'visible_in_withx\n' > /app/withx/item.txt \
 && chmod 0644 /app/nox/item.txt /app/withx/item.txt \
 && chmod 0644 /app/nox \
 && chmod 0755 /app/withx \
 && chown 0:0 /app/code /app/nox /app/withx \
 && chown 10001:10001 /app/data

USER 10001:10001
# Default COPY still creates 0:0 despite preceding USER
COPY src/app.conf /app/code/default.conf
# Production pattern: root-owned read-only code & executable entrypoint
COPY --chown=0:0 --chmod=0444 src/app.conf /app/code/app.conf
COPY --chown=0:0 --chmod=0755 src/start.sh /app/code/start.sh
WORKDIR /app
DOCKERFILE

docker build --no-cache -f "$CTX_DIR/Dockerfile" -t "$IMG_FS" "$CTX_DIR" > "$LOG_DIR/build.log" 2>&1

# 1. Verify default COPY ownership (0:0), chmod bits, read-only code vs writable data, and dir +x traversal
FS_OUT=$(docker run --rm "$IMG_FS" sh -c '
  set -e
  [ "$(stat -c "%u:%g %a" /app/code/default.conf)" = "0:0 644" ]
  [ "$(stat -c "%u:%g %a" /app/code/app.conf)" = "0:0 444" ]
  [ "$(stat -c "%u:%g %a" /app/code/start.sh)" = "0:0 755" ]
  [ "$(/app/code/start.sh)" = "START_OK" ]

  # Expected write failure into root-owned /app/code
  if touch /app/code/tamper.txt 2>/tmp/code_err; then
    echo "UNEXPECTED_CODE_WRITE"; exit 1
  fi
  grep -qi "permission denied" /tmp/code_err

  # Expected write success in app-owned /app/data
  printf "state_ok\n" > /app/data/state.txt
  [ "$(cat /app/data/state.txt)" = "state_ok" ]

  # Directory traversal: 0644 parent dir blocks file access even when child is 0644
  if cat /app/nox/item.txt >/dev/null 2>/tmp/nox_err; then
    echo "UNEXPECTED_NOX_READ"; exit 1
  fi
  grep -qi "permission denied" /tmp/nox_err
  [ "$(cat /app/withx/item.txt)" = "visible_in_withx" ]
  echo "INIMAGE_OK"
')
[ "$FS_OUT" = "INIMAGE_OK" ]

# 2. Safe bind-mount ownership check using current host user temporary directory
HOST_UID=$(id -u)
HOST_GID=$(id -g)
[ "$HOST_UID" -ne 0 ] || { echo "ABORT: host UID is 0; expected unprivileged host user"; exit 1; }
[ "$(stat -c '%u:%g' "$HOST_MNT")" = "${HOST_UID}:${HOST_GID}" ]
chmod 0700 "$HOST_MNT"
printf 'host_seed\n' > "$HOST_MNT/seed.txt"
chmod 0600 "$HOST_MNT/seed.txt"

# Non-matching container UID (10001 vs host UID) must be denied on 0700 host bind mount
if [ "$HOST_UID" -eq 10001 ]; then
  NON_MATCH="10002:10002"
else
  NON_MATCH="10001:10001"
fi

set +e
docker run --rm --user "$NON_MATCH" -v "$HOST_MNT:/mnt/data" "$IMG_FS" \
  sh -c 'cat /mnt/data/seed.txt' > "$LOG_DIR/mnt_deny.out" 2> "$LOG_DIR/mnt_deny.err"
MNT_DENY_RC=$?
set -e
[ "$MNT_DENY_RC" -ne 0 ]
grep -qi "permission denied" "$LOG_DIR/mnt_deny.err"

# Matching numeric host UID:GID succeeds without sudo or repo changes
MNT_OK=$(docker run --rm --user "${HOST_UID}:${HOST_GID}" -v "$HOST_MNT:/mnt/data" "$IMG_FS" \
  sh -c 'printf "container_write\n" > /mnt/data/out.txt && cat /mnt/data/seed.txt')
[ "$MNT_OK" = "host_seed" ]
[ "$(cat "$HOST_MNT/out.txt")" = "container_write" ]

cleanup
trap - EXIT
echo "CH10_LAB3_PASS"
```

**Expected Output:** `CH10_LAB3_PASS`, demonstrating `COPY` defaulting to `0:0` despite preceding `USER`, `COPY --chown`/`--chmod` isolation between `/app/code` and `/app/data`, directory `+x` traversal enforcement, and bind-mount numeric credential matching on a rootful, non-remapped Engine.

---

### Lab 4: Runtime Identity Overrides and Security Controls

**Goal:** Verify runtime `--user` and `--group-add` overrides, `--read-only` rootfs with scoped `--tmpfs`, `/proc/self/status` `CapEff` and `NoNewPrivs` under default vs. `--security-opt=no-new-privileges:true`, and container network-namespace `ip_unprivileged_port_start` inspection with a bounded BusyBox `nc` probe.

```bash
set -euo pipefail
RUN_ID="lab4-$(date +%s)-$$"
LAB_DIR=$(mktemp -d "/tmp/ch10-run-${RUN_ID}-XXXXXX")
LOG_DIR="$LAB_DIR/logs"
CTX_DIR="$LAB_DIR/ctx"
mkdir -p "$LOG_DIR" "$CTX_DIR"

BASE_IMG="alpine:3.20@sha256:d9e853e87e55526f6b2917df91a2115c36dd7c696a35be12163d44e6e2a4b6bc"
SYNTAX_LINE="# syntax=docker/dockerfile:1.20@sha256:26147acbda4f14c5add9946e2fd2ed543fc402884fd75146bd342a7f6271dc1d"
IMG_SEC="ch10-lab4-${RUN_ID}:sec"

cleanup() {
  local rc=$? cleanup_err=0
  cd /tmp || true
  if docker image inspect "$IMG_SEC" >/dev/null 2>&1; then
    docker rmi "$IMG_SEC" >/dev/null || { echo "CLEANUP_WARN: failed rmi $IMG_SEC" >&2; cleanup_err=1; }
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
 && mkdir -p /app/data /run/app \
 && chown 10001:10001 /app/data /run/app
USER 10001:10001
DOCKERFILE

docker build --no-cache -f "$CTX_DIR/Dockerfile" -t "$IMG_SEC" "$CTX_DIR" > "$LOG_DIR/build.log" 2>&1

# 1. Default runtime user vs --user and --group-add overrides
[ "$(docker run --rm "$IMG_SEC" id -u)" = "10001" ]
OVR_OUT=$(docker run --rm --user 20001:20001 --group-add 30001 "$IMG_SEC" sh -c 'printf "%s:%s:%s\n" "$(id -u)" "$(id -g)" "$(id -G)"')
[ "$OVR_OUT" = "20001:20001:20001 30001" ]

# 2. Read-only rootfs blocks /app/data write while scoped tmpfs succeeds
RO_OUT=$(docker run --rm --read-only \
  --tmpfs /run/app:rw,noexec,nosuid,uid=10001,gid=10001,mode=0700 \
  "$IMG_SEC" sh -c '
    set -e
    if touch /app/data/ro_test 2>/run/app/ro.err; then
      echo "UNEXPECTED_RO_WRITE"; exit 1
    fi
    grep -qi "read-only file system" /run/app/ro.err
    printf "ephemeral_ok\n" > /run/app/work.tmp
    cat /run/app/work.tmp
  ')
[ "$RO_OUT" = "ephemeral_ok" ]

# 3. Inspect CapEff and NoNewPrivs across UID 0, non-root USER, and no-new-privileges:true
ROOT_STAT=$(docker run --rm --user 0:0 "$IMG_SEC" grep -E '^(Uid|CapEff|NoNewPrivs):' /proc/self/status)
echo "$ROOT_STAT" | grep -q '^Uid:[[:space:]]*0[[:space:]]'
echo "$ROOT_STAT" | grep -qv '^CapEff:[[:space:]]*0000000000000000$'

NONROOT_STAT=$(docker run --rm "$IMG_SEC" grep -E '^(Uid|CapEff|NoNewPrivs):' /proc/self/status)
echo "$NONROOT_STAT" | grep -q '^Uid:[[:space:]]*10001[[:space:]]'
echo "$NONROOT_STAT" | grep -q '^CapEff:[[:space:]]*0000000000000000$'

NNP_STAT=$(docker run --rm --security-opt=no-new-privileges:true "$IMG_SEC" grep -E '^(CapEff|NoNewPrivs):' /proc/self/status)
echo "$NNP_STAT" | grep -q '^CapEff:[[:space:]]*0000000000000000$'
echo "$NNP_STAT" | grep -q '^NoNewPrivs:[[:space:]]*1$'

# 4. Inspect container netns ip_unprivileged_port_start and run bounded socket probe (no host ports published)
PORT_PROBE=$(docker run --rm "$IMG_SEC" sh -c '
  START=$(sysctl -n net.ipv4.ip_unprivileged_port_start)
  nc -l -p 80 -w 1 >/dev/null 2>&1 &
  P=$!
  sleep 0.2
  if kill -0 "$P" 2>/dev/null; then
    RES="LISTEN_OK"
    kill "$P" 2>/dev/null || true
    wait "$P" 2>/dev/null || true
  else
    wait "$P" 2>/dev/null || true
    RES="BIND_DENIED"
  fi
  printf "START=%s|P80=%s\n" "$START" "$RES"
')
echo "$PORT_PROBE" | grep -q '^START=[0-9]\+|P80=\(LISTEN_OK\|BIND_DENIED\)$'
if echo "$PORT_PROBE" | grep -q '^START=0|'; then
  echo "$PORT_PROBE" | grep -q 'P80=LISTEN_OK'
fi

cleanup
trap - EXIT
echo "CH10_LAB4_PASS"
```

**Expected Output:** `CH10_LAB4_PASS`, verifying `--user`/`--group-add` overrides, `--read-only` + scoped `--tmpfs`, `CapEff: 0000000000000000` on non-root vs. non-zero bounded capabilities on UID `0`, `NoNewPrivs: 1` under `--security-opt=no-new-privileges:true`, and actual container-namespace `ip_unprivileged_port_start` behavior (`0` locally allowing `nc -l -p 80`).

---

## 7. Troubleshooting and Diagnostic Workflow

### 7.1 Permission and Identity Troubleshooting Decision Tree

```mermaid
flowchart TD
    ERR["Container Identity or Permission Failure"] --> KIND{"What failed?"}
    KIND -->|"Startup fails: no matching entries in passwd/group"| DB["Named USER or --user missing in /etc/passwd or /etc/group<br/>Create account in Dockerfile or use numeric UID:GID"]
    KIND -->|"K8s CreateContainerConfigError with runAsNonRoot"| K8S["Image USER is root or non-numeric username<br/>Set numeric USER 10001:10001 or securityContext.runAsUser"]
    KIND -->|"Runtime EACCES or Read-only file system"| FS{"Where is the failing path?"}

    FS -->|"In-image path or COPYed artifact"| OWN["Check stat -c '%u:%g %a' path and parent dirs<br/>Fix with COPY --chown/--chmod or pre-created writable dir"]
    FS -->|"Path inside subdir fails despite 0644 file"| TRV["Parent directory lacks +x traversal bit<br/>Set directory mode 0755 or 0750"]
    FS -->|"Bind mount or Pod volume"| MNT["Check numeric UID/GID mismatch vs host/fsGroup<br/>Align --user UID:GID, --group-add, or storage fsGroup"]
    FS -->|"Rootfs write with --read-only enabled"| RO["Root filesystem mounted read-only<br/>Mount writable --tmpfs or volume at runtime path"]

    KIND -->|"Supplementary group missing or low port denied"| RT{"Check id, /proc/self/status, and sysctl"}
    RT -->|"Missing auxiliary group"| GRP["Explicit USER u:g drops supplementary groups<br/>Pass --group-add GID or omit :group if DB defines it"]
    RT -->|"Socket bind < 1024 returns EACCES"| PRT["Check container ip_unprivileged_port_start and CapEff<br/>Bind port 8080+ or grant CAP_NET_BIND_SERVICE"]
```

### 7.2 `USER` Diagnostic Reference Table

| Symptom | Root Cause | Verification Command | Remediation |
| :--- | :--- | :--- | :--- |
| **`unable to find user ...: no matching entries in passwd file`** | Named `USER` or `--user` absent from `/etc/passwd` | `docker run --rm --user 0 <img> cat /etc/passwd` | Create user with `adduser`/`useradd` before `USER`, or use numeric `UID:GID` |
| **`EACCES` writing to `/app/...` after `USER` switch** | `COPY` defaulted to `0:0` or `WORKDIR` created as `root` | `docker run --rm <img> stat -c '%u:%g %a' /app /app/data` | Keep code `0:0` read-only; pre-create and `chown` writable directories or use `COPY --chown` |
| **User has UID `20050` yet `gid=0(root)` and `HOME=/`** | Numeric `USER 20050` omitted `:GID` with no `/etc/passwd` row | `docker run --rm <img> sh -c 'id; echo $HOME'` | Specify explicit `USER 20050:20050` and `ENV HOME=/tmp` or create `/etc/passwd` row |
| **Process loses expected supplementary group** | `USER appuser:appgrp` or `--user u:g` overrides group list | `docker run --rm <img> id` | Use `USER appuser` (without `:group`) or add runtime `--group-add <gid>` |
| **Bind mount returns `Permission denied` on host files** | Host directory numeric UID/GID differs from container `USER` | `stat -c '%u:%g %a' /host/dir` vs `docker run ... id` | Run with `--user "$(id -u):$(id -g)"` or align container UID/GID or `--group-add` |
| **K8s `CreateContainerConfigError` under `runAsNonRoot: true`** | Image `USER` is empty/`0` or a non-numeric name | `docker image inspect -f '{{.Config.User}}' <img>` | Set numeric `USER 10001:10001` in `Dockerfile` and `runAsUser` in Pod spec |

---

## 8. Architectural Knowledge Checks

### Check 1: `USER` Before `COPY` Causing Runtime `EACCES`
**Scenario:** An engineer writes:
```dockerfile
FROM alpine:3.20
RUN adduser -D -u 10001 appuser
WORKDIR /app
USER 10001:10001
COPY config.json /app/config.json
```
At runtime, a startup script running as `10001:10001` tries to append state to `/app/state.db` and rewrite `/app/config.json`, failing immediately with `Permission denied`.

**Question:** Why did placing `USER 10001:10001` above `COPY` not make `/app/config.json` owned by `10001`, and what is the production-grade fix?

<details>
<summary>Expected Reasoning, Correct Answer, and Common Misconception</summary>

- **Expected Reasoning:** Separate execution identity (`USER`) from `COPY` inode ownership (`0:0` default), then separate immutable configuration/code from writable runtime state.
- **Correct Answer:** `USER` controls `RUN`, `CMD`, and `ENTRYPOINT` process identity—it never alters `COPY` ownership, so `/app/config.json` is still owned by `0:0`. Keep `/app/config.json` root-owned and read-only (`COPY --chown=0:0 --chmod=0444`), and explicitly create a dedicated writable directory (`RUN mkdir -p /app/data && chown 10001:10001 /app/data`) for `state.db` before switching `USER 10001:10001`.
- **Common Misconception:** Assuming `COPY` inherits ownership from a preceding `USER` instruction, or fixing the error with `chmod 777 /app`.

</details>

---

### Check 2: Multi-Stage Reset and Explicit Group Suppression
**Scenario:** A multi-stage Dockerfile creates `appuser` (`10001`), adds it to `auxgrp` (`10002`), and switches to `USER appuser` in Stage 1 (`builder`). Stage 2 starts with `FROM alpine:3.20 AS prod`, copies the compiled binary, creates `appuser`/`auxgrp`, and sets `USER appuser:appgrp`.

**Question:** What happens if Stage 2 omits `USER` entirely, and why does `USER appuser:appgrp` in Stage 2 still fail to read a file with mode `0640` owned by `root:auxgrp`?

<details>
<summary>Expected Reasoning, Correct Answer, and Common Misconception</summary>

- **Expected Reasoning:** Apply independent-stage metadata reset rules alongside explicit `:group` supplementary-group behavior.
- **Correct Answer:** If Stage 2 omits `USER`, it resets to `alpine:3.20`'s default (`""` -> UID `0`) because `FROM alpine:3.20` starts an independent stage rather than deriving `FROM builder`. When Stage 2 specifies `USER appuser:appgrp`, the explicit `:appgrp` sets primary GID `10001` and **omits** supplementary groups (`10002`), denying access to `root:auxgrp` (`0640`). Use `USER appuser` (omitting `:appgrp` so `/etc/group` supplementary groups load) or pass `--group-add 10002` at runtime.
- **Common Misconception:** Assuming `USER` from `builder` carries into an independent `FROM` stage, or assuming `USER user:group` preserves all `/etc/group` supplementary memberships.

</details>

---

### Check 3: Numeric UID Without `/etc/passwd` and Kubernetes `runAsNonRoot`
**Scenario:** A security audit flags two images:
- Image A sets `USER appuser` (where `appuser` is UID `10001` in `/etc/passwd`).
- Image B uses `FROM scratch` with `USER 20050` (omitting `:GID`, with no `/etc/passwd`).

**Question:** Why can Image A still be rejected by Kubernetes `runAsNonRoot: true` when `runAsUser` is omitted, and what subtle privilege/environment anomaly occurs when Image B runs directly under Docker?

<details>
<summary>Expected Reasoning, Correct Answer, and Common Misconception</summary>

- **Expected Reasoning:** Connect Kubernetes kubelet image-config validation (`config.User`) with Linux numeric fallback rules when `/etc/passwd` is absent.
- **Correct Answer:** Under `runAsNonRoot: true` without an explicit `runAsUser`, the kubelet inspects the image's `config.User`; seeing a non-numeric string (`appuser`), it cannot prove the username is non-root without parsing the container rootfs and rejects startup (`CreateContainerConfigError`). Meanwhile, Image B's `USER 20050` runs without `/etc/passwd`, yet omitting `:20050` causes the runtime to default primary GID to **`0` (`root`)** and `HOME=/`. Always specify explicit numeric **`USER 10001:10001`**.
- **Common Misconception:** Thinking `runAsNonRoot: true` automatically picks a non-root UID, or thinking `USER 20050` implies GID `20050`.

</details>

---

### Check 4: Non-Root `USER`, `no-new-privileges`, and Low Port Binding
**Scenario:** An engineer configures `USER 10001:10001`, tests locally on Docker `29.1.3`, and observes the process has `CapEff: 0000000000000000` yet can bind port `80` inside the container. They conclude that non-root containers always work on port `80` everywhere and no longer need `--read-only` or `--security-opt=no-new-privileges:true`.

**Question:** Why did port `80` succeed locally despite `CapEff=0`, and what risks remain unaddressed if `--read-only` and `no-new-privileges` are omitted?

<details>
<summary>Expected Reasoning, Correct Answer, and Common Misconception</summary>

- **Expected Reasoning:** Separate `net.ipv4.ip_unprivileged_port_start` network-namespace behavior from capability checks, and combine `USER` with defense-in-depth runtime controls.
- **Correct Answer:** Modern Docker configures container network namespaces with `net.ipv4.ip_unprivileged_port_start=0` by default (even when the host sysctl is `1024`), permitting unprivileged sockets on port `80` without `CAP_NET_BIND_SERVICE`. In stricter clusters or kernels with `ip_unprivileged_port_start=1024`, port `80` fails with `EACCES`, so applications should bind unprivileged ports (`8080`) by default. Separately, non-root `USER` alone does not prevent runtime tampering with writable paths (`--read-only` + `--tmpfs`) or elevation through any remaining setuid/file-capability binaries (`--security-opt=no-new-privileges:true` sets `NoNewPrivs: 1`).
- **Common Misconception:** Treating `USER` as a complete security sandbox, or assuming port `< 1024` behavior is identical across every container runtime and sysctl configuration.

</details>

---

## 9. Engineering Takeaways and Transition to LABEL

### Production `USER` Engineering Checklist

1. **Prefer Explicit Numeric `UID:GID`:** Declare `USER 10001:10001` (with matching `/etc/passwd` and `/etc/group` entries when tools need username or `$HOME` resolution) to prevent GID `0` fallbacks and satisfy Kubernetes `runAsNonRoot: true`.
2. **Separate Read-Only Code From Writable State:** Keep application binaries and configs owned by `0:0` (`COPY --chown=0:0 --chmod=0444` / `0755`), and pre-create narrowly scoped writable directories (`10001:10001`) before switching `USER`.
3. **Avoid `chmod 777` and Unnecessary Root:** Never mask ownership bugs with `chmod 777` or reverting to `USER root` at runtime; diagnose numeric UID/GID, directory `+x` traversal, supplementary groups (`--group-add`), and bind-mount ownership directly.
4. **Enforce `USER` in the Final Stage and Layer Defenses:** Independent `FROM` stages reset `config.User` to the base default; always verify `.Config.User` in CI and pair non-root `USER` with `--read-only`, `--tmpfs`, `--security-opt=no-new-privileges:true`, and dropped capabilities.

### Cross-References & Next Chapter

- **Next Instruction:** Proceed to [Chapter 11: The LABEL Instruction](11-label-instruction.md) to attach structured OCI metadata labels for build provenance, ownership, and operational inspection without altering runtime filesystems.
- **Related Deep-Dive Chapters:**
  - [Chapter 01 (`FROM`)](01-from-instruction.md), [Chapter 02 (`WORKDIR`)](02-workdir-instruction.md), [Chapter 03 (`COPY`)](03-copy-instruction.md), [Chapter 07 (`ENTRYPOINT`)](07-entrypoint-instruction.md) & [Chapter 34 (`Multi-Stage Patterns`)](34-multi-stage-patterns.md)
  - [Chapter 19 (`Image Inspection`)](19-image-inspection.md), [Chapter 23 (`Container Security`)](23-container-security.md), [Chapter 29 (`Linux Namespaces`)](29-linux-namespaces.md) & [Chapter 35 (`Production Checklist`)](35-production-docker-checklist.md)
