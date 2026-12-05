# EXPOSE Explained: Port Metadata, Socket Binding, Runtime Publishing, and Container Networking

---

## 1. EXPOSE — Overview and Mental Model

### 1.1 Three Independent Mechanisms: Metadata, Application Sockets, and Publishing

The `EXPOSE` instruction records **metadata** in an image configuration (`Config.ExposedPorts`) stating which ports and transport protocols an application is intended to listen on inside a container. Understanding container networking requires separating three independent mechanisms that are frequently conflated:

1. **`EXPOSE` (Dockerfile Metadata):** Declares expected container ports and protocols (`8000/tcp`, `8125/udp`). It never starts a process, never opens a listening socket, never publishes ports to the host, never creates firewall rules, and never restricts which ports peer containers can reach.
2. **Application Socket (In-Container Process):** An actual process must open a TCP or UDP socket inside the container's network namespace on a chosen IP address (`0.0.0.0` vs. `127.0.0.1`) and port.
3. **Port Publishing (`-p` / `-P` at Runtime):** Configures host-to-container network forwarding (`docker run -p 127.0.0.1:8080:8000`). Neither `EXPOSE` nor `-p` is required for containers on the same user-defined bridge network to communicate directly.

```dockerfile
# syntax=docker/dockerfile:1.20
FROM alpine:3.20

# Metadata only: documents intended container ports in Config.ExposedPorts
EXPOSE 8000/tcp 8125/udp

# An actual application process must still bind a socket at runtime
CMD ["sh", "-c", "exec nc -lk -p 8000 -s 0.0.0.0 -e /srv/respond.sh"]
```

### 1.2 Comparing `EXPOSE`, Application Sockets, `-p`, `-P`, and `--expose`

| Mechanism | Scope | Mutates Image `Config.ExposedPorts`? | Opens Socket Inside Container? | Publishes Port on Host? | Required for Same-Bridge Peer Access? |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Dockerfile `EXPOSE`** | Build-time image config | **Yes** (`empty_layer: true`) | **No** | **No** | **No** |
| **App `bind()` (`0.0.0.0:P`)** | Container network namespace | **No** | **Yes** | **No** | **Yes** (server must listen) |
| **`docker run -p`** | Runtime host-to-container | **No** | **No** | **Yes** (explicit/ephemeral) | **No** |
| **`docker run -P`** | Runtime auto-publish all | **No** | **No** | **Yes** (all `ExposedPorts`) | **No** |
| **`docker run --expose`** | Runtime container metadata | **No** (container-only) | **No** | **No** (unless paired with `-p`/`-P`) | **No** |

---

## 2. Visual Metadata and Port Publishing Lifecycle

Notice in the architecture below that `EXPOSE` feeds image metadata and `-P` auto-publishing—it is **not** an inline hop on container-to-container or published packet paths:

![Dockerfile EXPOSE Metadata, Application Sockets, Port Publishing, and Network Boundaries](assets/expose/expose-metadata-and-port-publishing-lifecycle.svg)

```mermaid
flowchart TD
    EXP["Dockerfile EXPOSE 8000/tcp<br/>Records image Config.ExposedPorts only"] -.->|"Metadata hint for -P and operators"| PUB["docker run -P or -p HostIP:HostPort:8000"]
    APP["App Process Inside Container Netns<br/>Opens TCP/UDP socket on port 8000"] --> BIND{"Which IP did the app bind?"}

    BIND -->|"127.0.0.1 (container loopback)"| LO["Reachable only inside own container netns;<br/>unreachable from bridge peers or host -p"]
    BIND -->|"0.0.0.0 (wildcard IPv4)"| ETH["Listening on container eth0 and loopback"]

    ETH --> BRG["Same User-Defined Bridge Peers<br/>Reach containername:8000 via DNS without EXPOSE or -p"]
    PUB --> NAT["Host Traffic via NAT / Firewall / Optional Proxy<br/>Routes HostIP:HostPort to eth0:8000"]
    NAT --> ETH
```

---

## 3. Syntax, Protocols, and Image Configuration

### 3.1 Syntax Forms, Defaults, Variable Substitution, and Validation

Per the [Dockerfile `EXPOSE` reference](https://docs.docker.com/reference/dockerfile/#expose):

```dockerfile
EXPOSE <port> [<port>/<protocol>...]
```

- **Default Protocol & Explicit UDP:** Omitting `/<protocol>` defaults to TCP (`EXPOSE 8000` records `"8000/tcp": {}`). Specify UDP explicitly with `EXPOSE 8125/udp`. Declaring the same numeric port for both protocols (`EXPOSE 8000/tcp 8000/udp`) creates two distinct map keys (`"8000/tcp": {}` and `"8000/udp": {}`), while repeating an identical port/protocol entry deduplicates to a single map key.
- **`ARG` and `ENV` Substitution:** `EXPOSE` supports [Environment Replacement](https://docs.docker.com/reference/dockerfile/#environment-replacement) ([Chapter 08](08-env-instruction.md), [Chapter 09](09-arg-instruction.md)), expanding `EXPOSE ${APP_PORT} ${UDP_PORT}/udp` at build time.
- **Documented Rules vs. Observed Frontend Behavior (`dockerfile:1.20`, `BuildKit v0.26.2`):** Docker documentation specifies `tcp` and `udp` protocols on valid ports (`1–65535`). Locally, invalid port numbers (`EXPOSE 70000`, `EXPOSE abc`) failed `docker build` immediately with `invalid containerPort: ...`. However, `EXPOSE 8000/sctp` **built cleanly** and wrote `"8000/sctp": {}` into `Config.ExposedPorts`—an observed frontend permissiveness rather than a portable guarantee across every builder or runtime.

### 3.2 `Config.ExposedPorts`, Stage Inheritance, Image Identity, and BuildKit Cache

- **Docker & OCI Config Schema:** Docker `docker image inspect` `.Config.ExposedPorts` and OCI `config.ExposedPorts` ([OCI Image Config Spec](https://github.com/opencontainers/image-spec/blob/main/config.md)) store a JSON object mapping `"<port>/<proto>"` strings to empty objects `{}` (or `null` when no ports are exposed).
- **Multi-Stage Inheritance:** A derived stage (`FROM builder AS runtime`) inherits `builder`'s `.Config.ExposedPorts`. An independent stage (`FROM alpine:3.20 AS runtime`) resets `.Config.ExposedPorts` to whatever the selected base image defines ([Chapter 01](01-from-instruction.md), [Chapter 34](34-multi-stage-patterns.md)).
- **Metadata-Only History & Identity Distinctions ([Chapter 11](11-label-instruction.md)):**
  - `EXPOSE` records `"empty_layer": true` in exported `history[]` and leaves uncompressed `rootfs.diff_ids` unchanged.
  - Changing only `EXPOSE` produces a new serialized `config` JSON (and new config digest), a new platform manifest digest, and a new outer OCI index digest. Under the tested `BuildKit v0.26.2` `gzip` conditions, compressed layer blob digests also remained identical across `EXPOSE`-only changes (an observed result under controlled conditions rather than a universal guarantee across all compression/exporter modes).
  - As established in Chapter 11 on Docker `29.1.3`, `docker image inspect` `.Id` matches `.Descriptor.digest` (`application/vnd.oci.image.index.v1+json`), which also reflects attached BuildKit provenance `attestation-manifest` entries—so do not universally equate `.Id` with the inner `config.digest` or attribute every `.Id` change solely to `EXPOSE`.
- **BuildKit Cache Behavior (`BuildKit v0.26.2`, `dockerfile:1.20`):** Changing a literal `EXPOSE` port above or below `COPY`/`RUN` instructions kept both `COPY` and `RUN` vertices **`CACHED`** in `--progress=plain` build logs because `EXPOSE` mutates image configuration rather than filesystem layer inputs.

---

## 4. Runtime Port Publishing and Container Networking

### 4.1 Publishing Flags (`-p`, `-P`, `--expose`) and Inspection

- **`-p` / `--publish`:** Maps a host socket to a container port:
  - `-p 127.0.0.1:8080:8000/tcp`: Binds host IPv4 loopback port `8080` to container port `8000` TCP.
  - `-p 127.0.0.1::8000/tcp`: Dynamically allocates an ephemeral host port on `127.0.0.1` only.
  - `-p 8080:8000`: Omitting the host IP defaults to the bridge's `host_binding_ipv4` (`0.0.0.0` on default `bridge`, exposing the port on **all** host IPv4 interfaces).
  - `-p 127.0.0.1::8125/udp`: Publishes a UDP port explicitly.
- **`-P` / `--publish-all`:** Automatically publishes **every** port declared via Dockerfile `EXPOSE` or runtime `--expose` to ephemeral host ports. Which host IP `-P` binds to depends on the network's `com.docker.network.bridge.host_binding_ipv4` setting (`0.0.0.0` by default on `bridge`, or `127.0.0.1` when configured on an isolated bridge).
- **`docker run --expose <port>[/<proto>]`:** Appends container-level metadata to the container's `.Config.ExposedPorts` without modifying the source image and without publishing ports unless paired with `-P` or `-p`.
- **Requested vs. Effective Runtime Mappings:**
  - `HostConfig.PortBindings` records what the operator **requested** at `docker run` (for example, `{"8000/tcp":[{"HostIp":"127.0.0.1","HostPort":""}]}` for ephemeral `-p`, or `{}` when `-P` is used with `PublishAllPorts: true`).
  - `NetworkSettings.Ports` and `docker port <container>` report the **effective** runtime bindings (for example, `{"8000/tcp":[{"HostIp":"127.0.0.1","HostPort":"32768"}]}` when published, `null` when exposed-only, or `{}` when unpublished).

### 4.2 Network Namespaces, Socket Binding, and Container-to-Container Bridges

Each container runs in its own Linux **network namespace** ([Chapter 29](29-linux-namespaces.md)) with its own `lo` (`127.0.0.1`) and virtual Ethernet (`eth0`) interfaces:

- **Container `127.0.0.1` vs. Host `127.0.0.1`:** `127.0.0.1` inside a container refers strictly to **that container's** loopback interface, never the host's loopback.
- **`0.0.0.0` Wildcard Bind:** Binding `0.0.0.0:8000` instructs the kernel to accept IPv4 connections arriving on any IPv4 interface inside that container (`lo` and `eth0`). `0.0.0.0` is a bind address—not a valid client destination address and not a guarantee that the socket listens on IPv6 (`[::]`).
- **Why Published Ports Cannot Reach Container-Loopback Listeners:** If an application binds exclusively to `127.0.0.1:8000` inside its namespace, packets forwarded from the host (`-p 127.0.0.1::8000`) or peer containers arrive on the container's `eth0` interface and are rejected (`Connection refused` / reset) under standard Linux bridge configurations.
- **User-Defined Bridge DNS & Aliases:** Containers attached to the same user-defined bridge network resolve each other by container name (`http://api:8000`) or `--network-alias` (`http://svc-api:8000`) via Docker's embedded DNS server and communicate directly over the bridge—requiring **neither `EXPOSE` nor `-p`**.
- **Packet-Path Overview (Backend-Dependent):** On standard Linux Docker bridges, container traffic traverses a `veth` pair into a host bridge (`docker0` or `br-<id>`), with port publishing handled via kernel NAT/conntrack/firewall rules (`iptables`/`nftables`) and, when enabled (`--userland-proxy=true`), an optional `docker-proxy` userspace forwarder. Do not assume every Docker driver, rootless stack, or OS uses an identical packet-processing path.

---

## 5. Production Networking, Security, and Orchestrator Integration

### 5.1 Production Security & Firewall Realities

- **`EXPOSE` Is Not a Security Control:** Removing `EXPOSE 8000` does not block peer containers or `-p 127.0.0.1:8000:8000` from reaching a listening socket, and adding `EXPOSE` grants no access control.
- **Avoid Unintended `0.0.0.0` Exposure & Firewall Pitfalls:** Omitting a host IP (`-p 8000:8000` or bare `-P` on default `bridge`) binds `0.0.0.0`. Because Docker inserts `NAT`/`FORWARD` rules in netfilter, published ports can be reachable externally even when basic host `INPUT`-chain firewall assumptions (`ufw`) appear restrictive ([Docker Packet Filtering Docs](https://docs.docker.com/engine/network/packet-filtering-firewalls/)).
- **Loopback Publishing (`-p 127.0.0.1:...`) & Engine Caveats:** Binding dev/admin ports to `127.0.0.1` reduces network exposure, though it is **not** an authentication control. Note Docker's documented localhost-publishing caveats: releases **older than Docker Engine `28.0.0`** could allow adjacent LAN traffic with local routing to reach loopback-published bridge ports under certain configurations, and **CVE-2025-54388** (`28.2.0–28.3.2`, fixed in `28.3.3`) could drop loopback restrictions after a `firewalld` reload.
- **Reverse Proxy Pattern:** In multi-container stacks, publish only the edge reverse proxy (`80`/`443` or edge listener) while leaving backend APIs and databases **unpublished** on an internal user-defined bridge.
- **IPv4/IPv6 & Rootless Networking (Documentation-Only):** Dual-stack IPv6 behavior depends on daemon/network IPv6 configuration and socket dual-stack flags (`IPV6_V6ONLY`), while rootless Docker routes published ports through `slirp4netns` or `pasta` rather than host-root bridge `iptables` ([Rootless Docs](https://docs.docker.com/engine/security/rootless/)).

### 5.2 Docker Compose and Kubernetes Integration (Documentation-Only)

- **Docker Compose (`expose` vs. `ports` — [Compose Services Reference](https://docs.docker.com/reference/compose-file/services/#expose)):**
  - `ports` publishes ports to the host (similar to `docker run -p`).
  - `expose` documents ports for other services on the same Compose network without publishing to the host—and is **not** an access-control list blocking other ports on the same network.
- **Kubernetes (`containerPort`, `Service`, `NetworkPolicy` — [Kubernetes Docs](https://kubernetes.io/docs/concepts/services-networking/service/)):**
  - `spec.containers[].ports[].containerPort` is informational Pod metadata; Kubernetes does **not** automatically start a listener, create a `Service`, or enforce a firewall from Dockerfile `EXPOSE` or Pod `containerPort`.
  - `Service` objects route `spec.ports[].port` -> Pod `targetPort` (numeric or matching named `containerPort`).
  - `NetworkPolicy` provides L3/L4 ingress/egress filtering **only** when enforced by a supporting CNI plugin (e.g., Calico, Cilium).

---

## 6. Hands-on Engineering Laboratories

All four labs run under `bash -euo pipefail`, pin `alpine:3.20@sha256:d9e853e87e55526f6b2917df91a2115c36dd7c696a35be12163d44e6e2a4b6bc` and `# syntax=docker/dockerfile:1.20@sha256:26147acbda4f14c5add9946e2fd2ed543fc402884fd75146bd342a7f6271dc1d`, enforce a `>= 2.5 GiB` disk floor, bind all host ports strictly to `127.0.0.1` via ephemeral allocation, preserve `127.0.0.1:8080`, and emit `CH12_LAB*_PASS` only after explicit cleanup succeeds.

### Lab 1: `EXPOSE` Metadata, Inheritance, and Image Identity

**Goal:** Verify default TCP, explicit UDP, duplicate/multiple declarations, `ARG`/`ENV` substitution, documented invalid port failures (`70000`, `abc`) vs. observed `8000/sctp` frontend behavior, derived vs. independent stage inheritance, `empty_layer: true` history and unchanged `rootfs.diff_ids` in `docker save`, exact `COPY`/`RUN` `CACHED` vertices on `EXPOSE` edits, and Chapter 11 config/platform-manifest/index identity distinctions.

```bash
set -euo pipefail
RUN_ID="lab1-$(date +%s)-$$"
LAB_DIR=$(mktemp -d "/tmp/ch12-run-${RUN_ID}-XXXXXX")
LOG_DIR="$LAB_DIR/logs"
CTX_DIR="$LAB_DIR/ctx"
EXP1="$LAB_DIR/exp1"
EXP2="$LAB_DIR/exp2"
mkdir -p "$LOG_DIR" "$CTX_DIR" "$EXP1" "$EXP2"

BASE_IMG="alpine:3.20@sha256:d9e853e87e55526f6b2917df91a2115c36dd7c696a35be12163d44e6e2a4b6bc"
SYNTAX_LINE="# syntax=docker/dockerfile:1.20@sha256:26147acbda4f14c5add9946e2fd2ed543fc402884fd75146bd342a7f6271dc1d"

IMG_SYN="ch12-lab1-${RUN_ID}:syn"
IMG_SCTP="ch12-lab1-${RUN_ID}:sctp"
IMG_BAD="ch12-lab1-${RUN_ID}:bad"
IMG_DER="ch12-lab1-${RUN_ID}:derived"
IMG_IND="ch12-lab1-${RUN_ID}:independent"
IMG_C1="ch12-lab1-${RUN_ID}:c1"
IMG_C2="ch12-lab1-${RUN_ID}:c2"

cleanup() {
  local rc=$? cleanup_err=0
  cd /tmp || true
  for img in "$IMG_SYN" "$IMG_SCTP" "$IMG_BAD" "$IMG_DER" "$IMG_IND" "$IMG_C1" "$IMG_C2"; do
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

# 1. Default TCP, explicit UDP, duplicate dedup, ARG/ENV substitution, and stage inheritance
cat > "$CTX_DIR/Df.syn" <<DOCKERFILE
${SYNTAX_LINE}
FROM ${BASE_IMG} AS builder
ARG P_ARG=8081
ENV P_ENV=8082
EXPOSE 8000 8000/tcp 8000/udp 9000/udp
EXPOSE \${P_ARG} \${P_ENV}/udp

FROM builder AS derived
EXPOSE 9090

FROM ${BASE_IMG} AS independent
EXPOSE 7070
DOCKERFILE

docker build --no-cache --target builder -f "$CTX_DIR/Df.syn" -t "$IMG_SYN" "$CTX_DIR" > "$LOG_DIR/b_syn.log" 2>&1
docker build --no-cache --target derived -f "$CTX_DIR/Df.syn" -t "$IMG_DER" "$CTX_DIR" > "$LOG_DIR/b_der.log" 2>&1
docker build --no-cache --target independent -f "$CTX_DIR/Df.syn" -t "$IMG_IND" "$CTX_DIR" > "$LOG_DIR/b_ind.log" 2>&1

SYN_EXP=$(docker image inspect -f '{{json .Config.ExposedPorts}}' "$IMG_SYN")
DER_EXP=$(docker image inspect -f '{{json .Config.ExposedPorts}}' "$IMG_DER")
IND_EXP=$(docker image inspect -f '{{json .Config.ExposedPorts}}' "$IMG_IND")

python3 - "$SYN_EXP" "$DER_EXP" "$IND_EXP" <<'PY'
import json, sys
s, d, i = json.loads(sys.argv[1]), json.loads(sys.argv[2]), json.loads(sys.argv[3])
assert s == {"8000/tcp": {}, "8000/udp": {}, "8081/tcp": {}, "8082/udp": {}, "9000/udp": {}}, s
assert d == {"8000/tcp": {}, "8000/udp": {}, "8081/tcp": {}, "8082/udp": {}, "9000/udp": {}, "9090/tcp": {}}, d
assert i == {"7070/tcp": {}}, i
PY

# 2. Invalid syntax vs observed frontend acceptance (/sctp)
for bad_line in "EXPOSE 70000" "EXPOSE abc"; do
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
  grep -q "invalid containerPort" "$LOG_DIR/bad.log"
done

cat > "$CTX_DIR/Df.sctp" <<DOCKERFILE
${SYNTAX_LINE}
FROM ${BASE_IMG}
EXPOSE 8000/sctp
DOCKERFILE
docker build -f "$CTX_DIR/Df.sctp" -t "$IMG_SCTP" "$CTX_DIR" > "$LOG_DIR/sctp.log" 2>&1
[ "$(docker image inspect -f '{{json .Config.ExposedPorts}}' "$IMG_SCTP")" = '{"8000/sctp":{}}' ]

# 3. Controlled cache comparison & loaded-image identity inspection via docker save
printf 'seed_%s\n' "$RUN_ID" > "$CTX_DIR/seed.txt"
chmod 0644 "$CTX_DIR/seed.txt"

cat > "$CTX_DIR/Df.c1" <<DOCKERFILE
${SYNTAX_LINE}
FROM ${BASE_IMG}
EXPOSE 8001
COPY seed.txt /seed.txt
RUN sh -c 'cat /seed.txt > /out_${RUN_ID}.txt'
EXPOSE 8003/udp
DOCKERFILE

cat > "$CTX_DIR/Df.c2" <<DOCKERFILE
${SYNTAX_LINE}
FROM ${BASE_IMG}
EXPOSE 8002
COPY seed.txt /seed.txt
RUN sh -c 'cat /seed.txt > /out_${RUN_ID}.txt'
EXPOSE 8004/udp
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

def inspect_saved(d):
    if os.path.exists(os.path.join(d, "index.json")):
        idx = json.load(open(os.path.join(d, "index.json")))
        outer = idx["manifests"][0]["digest"]
        top = json.load(open(os.path.join(d, "blobs/sha256", outer.split(":")[1])))
        if "manifests" in top:
            plat = [m for m in top["manifests"] if m.get("platform", {}).get("os") == "linux"][0]
            m_dig = plat["digest"]
            m_blob = json.load(open(os.path.join(d, "blobs/sha256", m_dig.split(":")[1])))
        else:
            m_dig = outer
            m_blob = top
        c_dig = m_blob["config"]["digest"]
        cfg = json.load(open(os.path.join(d, "blobs/sha256", c_dig.split(":")[1])))
        layers = [l["digest"] for l in m_blob["layers"]]
        return outer, m_dig, c_dig, layers, cfg
    m_arr = json.load(open(os.path.join(d, "manifest.json")))
    cfg_rel = m_arr[0]["Config"]
    cfg = json.load(open(os.path.join(d, cfg_rel)))
    return None, None, cfg_rel, None, cfg

o1, m1, c1, l1, cfg1 = inspect_saved(sys.argv[1])
o2, m2, c2, l2, cfg2 = inspect_saved(sys.argv[2])
id1, id2 = sys.argv[3], sys.argv[4]

assert id1 != id2
if o1 and o2:
    assert o1 == id1 and o2 == id2
    assert m1 != m2
    assert l1 == l2
assert c1 != c2
assert cfg1["rootfs"]["diff_ids"] == cfg2["rootfs"]["diff_ids"]
assert cfg1["config"]["ExposedPorts"] == {"8001/tcp": {}, "8003/udp": {}}
assert cfg2["config"]["ExposedPorts"] == {"8002/tcp": {}, "8004/udp": {}}
exp_hist = [h for h in cfg2["history"] if "EXPOSE " in h.get("created_by", "")]
assert len(exp_hist) >= 2 and all(h.get("empty_layer") is True for h in exp_hist), exp_hist
PY

cleanup
trap - EXIT
echo "CH12_LAB1_PASS"
```

**Expected Output:** `CH12_LAB1_PASS`, verifying `Config.ExposedPorts` syntax and inheritance, invalid port build errors vs. `8000/sctp` frontend behavior, `COPY`/`RUN` `CACHED` vertices on `EXPOSE` changes, `empty_layer: true` history records, unchanged `rootfs.diff_ids`, and distinct config/manifest/index digests.

---

### Lab 2: `EXPOSE` vs. Application Listener vs. Published Ports

**Goal:** Prove `EXPOSE` without a listener cannot serve traffic (even when published, while confirming the container stays running), prove an unexposed listener succeeds when explicitly published on `127.0.0.1`, verify runtime `--expose` adds container metadata without publishing or mutating the source image, compare requested `HostConfig.PortBindings` vs. effective `NetworkSettings.Ports`, and safely verify `-P` (`--publish-all`) on an isolated chapter bridge with `host_binding_ipv4=127.0.0.1`.

```bash
set -euo pipefail
RUN_ID="lab2-$(date +%s)-$$"
LAB_DIR=$(mktemp -d "/tmp/ch12-run-${RUN_ID}-XXXXXX")
LOG_DIR="$LAB_DIR/logs"
CTX_DIR="$LAB_DIR/ctx"
mkdir -p "$LOG_DIR" "$CTX_DIR"

BASE_IMG="alpine:3.20@sha256:d9e853e87e55526f6b2917df91a2115c36dd7c696a35be12163d44e6e2a4b6bc"
SYNTAX_LINE="# syntax=docker/dockerfile:1.20@sha256:26147acbda4f14c5add9946e2fd2ed543fc402884fd75146bd342a7f6271dc1d"

NET_NAME="ch12-lab2-net-${RUN_ID}"
IMG_EXP="ch12-lab2-${RUN_ID}:exp"
IMG_NOEXP="ch12-lab2-${RUN_ID}:noexp"
CTN_NOLIST="ch12-lab2-${RUN_ID}-nolist"
CTN_PUB="ch12-lab2-${RUN_ID}-pub"
CTN_RTEXP="ch12-lab2-${RUN_ID}-rtexp"
CTN_PALL="ch12-lab2-${RUN_ID}-pall"

cleanup() {
  local rc=$? cleanup_err=0
  cd /tmp || true
  for c in "$CTN_NOLIST" "$CTN_PUB" "$CTN_RTEXP" "$CTN_PALL"; do
    if docker inspect "$c" >/dev/null 2>&1; then
      docker rm -f "$c" >/dev/null || { echo "CLEANUP_WARN: failed rm $c" >&2; cleanup_err=1; }
    fi
  done
  if docker network inspect "$NET_NAME" >/dev/null 2>&1; then
    docker network rm "$NET_NAME" >/dev/null || { echo "CLEANUP_WARN: failed net rm $NET_NAME" >&2; cleanup_err=1; }
  fi
  for img in "$IMG_EXP" "$IMG_NOEXP"; do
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

# Isolated bridge network enforcing 127.0.0.1 host binding for safe -P verification
docker network create --driver bridge -o com.docker.network.bridge.host_binding_ipv4=127.0.0.1 "$NET_NAME" >/dev/null

MARKER="CH12_L2_${RUN_ID}"
cat > "$CTX_DIR/respond.sh" <<EOF
#!/bin/sh
BODY="${MARKER}"
LEN=\$(printf '%s\n' "\$BODY" | wc -c | tr -d ' ')
printf 'HTTP/1.1 200 OK\r\nContent-Length: %s\r\nConnection: close\r\n\r\n%s\n' "\$LEN" "\$BODY"
EOF
chmod 0755 "$CTX_DIR/respond.sh"

cat > "$CTX_DIR/Df.exp" <<DOCKERFILE
${SYNTAX_LINE}
FROM ${BASE_IMG}
COPY --chmod=0755 respond.sh /usr/local/bin/respond.sh
EXPOSE 8000/tcp
DOCKERFILE

cat > "$CTX_DIR/Df.noexp" <<DOCKERFILE
${SYNTAX_LINE}
FROM ${BASE_IMG}
COPY --chmod=0755 respond.sh /usr/local/bin/respond.sh
DOCKERFILE

docker build --no-cache -f "$CTX_DIR/Df.exp" -t "$IMG_EXP" "$CTX_DIR" > "$LOG_DIR/b1.log" 2>&1
docker build --no-cache -f "$CTX_DIR/Df.noexp" -t "$IMG_NOEXP" "$CTX_DIR" > "$LOG_DIR/b2.log" 2>&1

# 1. EXPOSE 8000 with no listener: published loopback port fails curl while container stays running
docker run -d --name "$CTN_NOLIST" --network "$NET_NAME" -p 127.0.0.1::8000/tcp "$IMG_EXP" sleep 30 >/dev/null
P_NOLIST=$(docker port "$CTN_NOLIST" 8000/tcp | head -n 1 | awk -F: '{print $NF}')
[ -n "$P_NOLIST" ]
[ "$(docker inspect -f '{{.State.Running}}' "$CTN_NOLIST")" = "true" ]
set +e
curl -sS --max-time 3 "http://127.0.0.1:${P_NOLIST}/" > "$LOG_DIR/nolist.out" 2> "$LOG_DIR/nolist.err"
NL_RC=$?
set -e
[ "$NL_RC" -ne 0 ]
[ "$(docker inspect -f '{{.State.Running}}' "$CTN_NOLIST")" = "true" ]

# 2. Listening app WITHOUT EXPOSE: explicit -p 127.0.0.1::9000/tcp succeeds and returns marker
[ "$(docker image inspect -f '{{json .Config.ExposedPorts}}' "$IMG_NOEXP")" = "null" ]
docker run -d --name "$CTN_PUB" --network "$NET_NAME" -p 127.0.0.1::9000/tcp "$IMG_NOEXP" \
  nc -lk -p 9000 -s 0.0.0.0 -e /usr/local/bin/respond.sh >/dev/null

P_PUB=$(docker port "$CTN_PUB" 9000/tcp | head -n 1 | awk -F: '{print $NF}')
REQ_JSON=$(docker inspect -f '{{json .HostConfig.PortBindings}}' "$CTN_PUB")
EFF_JSON=$(docker inspect -f '{{json .NetworkSettings.Ports}}' "$CTN_PUB")
python3 - "$REQ_JSON" "$EFF_JSON" "$P_PUB" <<'PY'
import json, sys
req, eff, port = json.loads(sys.argv[1]), json.loads(sys.argv[2]), sys.argv[3]
assert req == {"9000/tcp": [{"HostIp": "127.0.0.1", "HostPort": ""}]}, req
assert eff == {"9000/tcp": [{"HostIp": "127.0.0.1", "HostPort": port}]}, eff
PY

GOT_PUB=""
for _ in 1 2 3 4 5 6 7 8 9 10; do
  if GOT_PUB=$(curl -fsS --max-time 2 "http://127.0.0.1:${P_PUB}/" 2>/dev/null); then
    break
  fi
  sleep 0.2
done
[ "$GOT_PUB" = "$MARKER" ]

# 3. Runtime --expose without publishing: adds container metadata, leaves source image unchanged
docker run -d --name "$CTN_RTEXP" --network "$NET_NAME" --expose 9100/tcp "$IMG_NOEXP" sleep 30 >/dev/null
[ "$(docker image inspect -f '{{json .Config.ExposedPorts}}' "$IMG_NOEXP")" = "null" ]
[ "$(docker inspect -f '{{json .Config.ExposedPorts}}' "$CTN_RTEXP")" = '{"9100/tcp":{}}' ]
[ "$(docker inspect -f '{{json .NetworkSettings.Ports}}' "$CTN_RTEXP")" = '{"9100/tcp":null}' ]

# 4. Safe -P on isolated bridge configured with host_binding_ipv4=127.0.0.1
docker run -d --name "$CTN_PALL" --network "$NET_NAME" -P "$IMG_EXP" \
  nc -lk -p 8000 -s 0.0.0.0 -e /usr/local/bin/respond.sh >/dev/null

PALL_REQ=$(docker inspect -f '{{.HostConfig.PublishAllPorts}}|{{json .HostConfig.PortBindings}}' "$CTN_PALL")
[ "$PALL_REQ" = "true|{}" ]
PALL_EFF=$(docker inspect -f '{{json .NetworkSettings.Ports}}' "$CTN_PALL")
P_PALL=$(python3 - "$PALL_EFF" <<'PY'
import json, sys
ports = json.loads(sys.argv[1])
assert "8000/tcp" in ports and ports["8000/tcp"], ports
for k, bindings in ports.items():
    assert bindings, f"Empty binding for {k}"
    for b in bindings:
        assert b["HostIp"] == "127.0.0.1", f"Non-loopback binding detected: {k} -> {b}"
print(ports["8000/tcp"][0]["HostPort"])
PY
)
GOT_PALL=""
for _ in 1 2 3 4 5 6 7 8 9 10; do
  if GOT_PALL=$(curl -fsS --max-time 2 "http://127.0.0.1:${P_PALL}/" 2>/dev/null); then
    break
  fi
  sleep 0.2
done
[ "$GOT_PALL" = "$MARKER" ]

cleanup
trap - EXIT
echo "CH12_LAB2_PASS"
```

**Expected Output:** `CH12_LAB2_PASS`, demonstrating `EXPOSE` without a listener fails while running, unexposed listeners work with `-p`, `--expose` only updates container metadata, requested vs. effective port mappings differ for ephemeral `-p`/`-P`, and `-P` on an isolated `host_binding_ipv4=127.0.0.1` bridge binds strictly to loopback and serves the HTTP marker.

---

### Lab 3: Network Namespaces and Application Binding

**Goal:** Use an isolated user-defined bridge to prove (1) an app bound to container `127.0.0.1` is reachable from its own namespace, unreachable from a peer container (with DNS succeeding while TCP connect fails), and unreachable via `-p 127.0.0.1::<port>` under the bridge driver; (2) an app bound to `0.0.0.0` is reachable from a peer container via container name and `--network-alias` without `EXPOSE` or `-p`; (3) invalid DNS fails resolution separately from connection refusal; and (4) explicit loopback publishing works when bound to `0.0.0.0`.

```bash
set -euo pipefail
RUN_ID="lab3-$(date +%s)-$$"
LAB_DIR=$(mktemp -d "/tmp/ch12-run-${RUN_ID}-XXXXXX")
LOG_DIR="$LAB_DIR/logs"
CTX_DIR="$LAB_DIR/ctx"
mkdir -p "$LOG_DIR" "$CTX_DIR"

BASE_IMG="alpine:3.20@sha256:d9e853e87e55526f6b2917df91a2115c36dd7c696a35be12163d44e6e2a4b6bc"
SYNTAX_LINE="# syntax=docker/dockerfile:1.20@sha256:26147acbda4f14c5add9946e2fd2ed543fc402884fd75146bd342a7f6271dc1d"

NET_NAME="ch12-lab3-net-${RUN_ID}"
IMG_SRV="ch12-lab3-${RUN_ID}:srv"
CTN_LO="ch12-lab3-${RUN_ID}-lo"
CTN_ANY="ch12-lab3-${RUN_ID}-any"
CTN_PUB="ch12-lab3-${RUN_ID}-pub"
CTN_CLI="ch12-lab3-${RUN_ID}-cli"

cleanup() {
  local rc=$? cleanup_err=0
  cd /tmp || true
  for c in "$CTN_LO" "$CTN_ANY" "$CTN_PUB" "$CTN_CLI"; do
    if docker inspect "$c" >/dev/null 2>&1; then
      docker rm -f "$c" >/dev/null || { echo "CLEANUP_WARN: failed rm $c" >&2; cleanup_err=1; }
    fi
  done
  if docker network inspect "$NET_NAME" >/dev/null 2>&1; then
    docker network rm "$NET_NAME" >/dev/null || { echo "CLEANUP_WARN: failed net rm $NET_NAME" >&2; cleanup_err=1; }
  fi
  if docker image inspect "$IMG_SRV" >/dev/null 2>&1; then
    docker rmi "$IMG_SRV" >/dev/null || { echo "CLEANUP_WARN: failed rmi $IMG_SRV" >&2; cleanup_err=1; }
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

docker network create --driver bridge -o com.docker.network.bridge.host_binding_ipv4=127.0.0.1 "$NET_NAME" >/dev/null

M_LO="LO_ONLY_${RUN_ID}"
M_ANY="ANY_IF_${RUN_ID}"
M_PUB="PUB_OK_${RUN_ID}"

cat > "$CTX_DIR/resp.sh" <<'EOF'
#!/bin/sh
BODY="${RESP_BODY:-OK}"
LEN=$(printf '%s\n' "$BODY" | wc -c | tr -d ' ')
printf 'HTTP/1.1 200 OK\r\nContent-Length: %s\r\nConnection: close\r\n\r\n%s\n' "$LEN" "$BODY"
EOF
chmod 0755 "$CTX_DIR/resp.sh"

cat > "$CTX_DIR/Dockerfile" <<DOCKERFILE
${SYNTAX_LINE}
FROM ${BASE_IMG}
COPY --chmod=0755 resp.sh /usr/local/bin/resp.sh
DOCKERFILE
docker build --no-cache -f "$CTX_DIR/Dockerfile" -t "$IMG_SRV" "$CTX_DIR" > "$LOG_DIR/build.log" 2>&1

# 1. Container bound strictly to container 127.0.0.1 + published on host 127.0.0.1
docker run -d --name "$CTN_LO" --network "$NET_NAME" -e "RESP_BODY=${M_LO}" -p 127.0.0.1::8000/tcp "$IMG_SRV" \
  nc -lk -p 8000 -s 127.0.0.1 -e /usr/local/bin/resp.sh >/dev/null

# 2. Container bound to 0.0.0.0 with network-alias, NO EXPOSE and NO -p
docker run -d --name "$CTN_ANY" --network "$NET_NAME" --network-alias svc-api -e "RESP_BODY=${M_ANY}" "$IMG_SRV" \
  nc -lk -p 8000 -s 0.0.0.0 -e /usr/local/bin/resp.sh >/dev/null

# 3. Container bound to 0.0.0.0 AND published to host 127.0.0.1
docker run -d --name "$CTN_PUB" --network "$NET_NAME" -e "RESP_BODY=${M_PUB}" -p 127.0.0.1::8000/tcp "$IMG_SRV" \
  nc -lk -p 8000 -s 0.0.0.0 -e /usr/local/bin/resp.sh >/dev/null

# Peer client container on the same isolated bridge
docker run -d --name "$CTN_CLI" --network "$NET_NAME" "$BASE_IMG" sleep 45 >/dev/null

# Readiness: own loopback in CTN_LO & host access to CTN_PUB
LO_SELF=""
for _ in 1 2 3 4 5 6 7 8 9 10; do
  if LO_SELF=$(docker exec "$CTN_LO" wget -qO- -T 2 http://127.0.0.1:8000/ 2>/dev/null); then
    break
  fi
  sleep 0.2
done
[ "$LO_SELF" = "$M_LO" ]

P_PUB=$(docker port "$CTN_PUB" 8000/tcp | head -n 1 | awk -F: '{print $NF}')
HOST_PUB=""
for _ in 1 2 3 4 5 6 7 8 9 10; do
  if HOST_PUB=$(curl -fsS --max-time 2 "http://127.0.0.1:${P_PUB}/" 2>/dev/null); then
    break
  fi
  sleep 0.2
done
[ "$HOST_PUB" = "$M_PUB" ]

# Peer DNS & connectivity to CTN_ANY (container name + alias) without EXPOSE or -p
docker exec "$CTN_CLI" nslookup "$CTN_ANY" > "$LOG_DIR/dns_any.out" 2>&1
docker exec "$CTN_CLI" nslookup svc-api > "$LOG_DIR/dns_alias.out" 2>&1
[ "$(docker exec "$CTN_CLI" wget -qO- -T 2 "http://${CTN_ANY}:8000/")" = "$M_ANY" ]
[ "$(docker exec "$CTN_CLI" wget -qO- -T 2 "http://svc-api:8000/")" = "$M_ANY" ]

# Peer reaches DNS for CTN_LO yet TCP connection fails (loopback-only bind)
docker exec "$CTN_CLI" nslookup "$CTN_LO" > "$LOG_DIR/dns_lo.out" 2>&1
set +e
docker exec "$CTN_CLI" wget -qO- -T 2 "http://${CTN_LO}:8000/" > "$LOG_DIR/peer_lo.out" 2> "$LOG_DIR/peer_lo.err"
PEER_LO_RC=$?
set -e
[ "$PEER_LO_RC" -ne 0 ]
grep -qiE "refused|can't connect" "$LOG_DIR/peer_lo.err"

# Host published port to CTN_LO also fails while CTN_LO keeps running
P_LO=$(docker port "$CTN_LO" 8000/tcp | head -n 1 | awk -F: '{print $NF}')
set +e
curl -fsS --max-time 2 "http://127.0.0.1:${P_LO}/" > "$LOG_DIR/host_lo.out" 2> "$LOG_DIR/host_lo.err"
HOST_LO_RC=$?
set -e
[ "$HOST_LO_RC" -ne 0 ]
[ "$(docker inspect -f '{{.State.Running}}' "$CTN_LO")" = "true" ]

# Unknown hostname fails DNS resolution distinctly from connection refusal
set +e
docker exec "$CTN_CLI" wget -qO- -T 2 "http://nonexistent-${RUN_ID}:8000/" > "$LOG_DIR/dns_bad.out" 2> "$LOG_DIR/dns_bad.err"
DNS_BAD_RC=$?
set -e
[ "$DNS_BAD_RC" -ne 0 ]
grep -qi "bad address" "$LOG_DIR/dns_bad.err"

cleanup
trap - EXIT
echo "CH12_LAB3_PASS"
```

**Expected Output:** `CH12_LAB3_PASS`, verifying container-loopback isolation (`127.0.0.1` reachable locally, refused by peers and `-p`), `0.0.0.0` peer reachability by name and `--network-alias` without `EXPOSE` or `-p`, DNS resolution failure vs. connection refusal, and host loopback `-p` access.

---

### Lab 4: Runtime Networking Diagnostics and Safe Publishing

**Goal:** Publish TCP (`8000/tcp`) and UDP (`8125/udp`) ports on `127.0.0.1`, inspect `docker port` and `NetworkSettings.Ports`, trigger a deterministic port collision against the chapter's own occupied loopback port while verifying the first service stays healthy, contrast a published-but-unlistened port with an active listener, and verify live UDP datagram delivery with a unique marker.

```bash
set -euo pipefail
RUN_ID="lab4-$(date +%s)-$$"
LAB_DIR=$(mktemp -d "/tmp/ch12-run-${RUN_ID}-XXXXXX")
LOG_DIR="$LAB_DIR/logs"
CTX_DIR="$LAB_DIR/ctx"
mkdir -p "$LOG_DIR" "$CTX_DIR"

BASE_IMG="alpine:3.20@sha256:d9e853e87e55526f6b2917df91a2115c36dd7c696a35be12163d44e6e2a4b6bc"
SYNTAX_LINE="# syntax=docker/dockerfile:1.20@sha256:26147acbda4f14c5add9946e2fd2ed543fc402884fd75146bd342a7f6271dc1d"

NET_NAME="ch12-lab4-net-${RUN_ID}"
IMG_DIAG="ch12-lab4-${RUN_ID}:diag"
CTN_SVC="ch12-lab4-${RUN_ID}-svc"
CTN_COLL="ch12-lab4-${RUN_ID}-coll"
CTN_EMPTY="ch12-lab4-${RUN_ID}-empty"

cleanup() {
  local rc=$? cleanup_err=0
  cd /tmp || true
  for c in "$CTN_SVC" "$CTN_COLL" "$CTN_EMPTY"; do
    if docker inspect "$c" >/dev/null 2>&1; then
      docker rm -f "$c" >/dev/null || { echo "CLEANUP_WARN: failed rm $c" >&2; cleanup_err=1; }
    fi
  done
  if docker network inspect "$NET_NAME" >/dev/null 2>&1; then
    docker network rm "$NET_NAME" >/dev/null || { echo "CLEANUP_WARN: failed net rm $NET_NAME" >&2; cleanup_err=1; }
  fi
  if docker image inspect "$IMG_DIAG" >/dev/null 2>&1; then
    docker rmi "$IMG_DIAG" >/dev/null || { echo "CLEANUP_WARN: failed rmi $IMG_DIAG" >&2; cleanup_err=1; }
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

docker network create --driver bridge -o com.docker.network.bridge.host_binding_ipv4=127.0.0.1 "$NET_NAME" >/dev/null

HTTP_MARKER="CH12_L4_HTTP_${RUN_ID}"
UDP_MARKER="CH12_L4_UDP_${RUN_ID}"

cat > "$CTX_DIR/resp.sh" <<EOF
#!/bin/sh
BODY="${HTTP_MARKER}"
LEN=\$(printf '%s\n' "\$BODY" | wc -c | tr -d ' ')
printf 'HTTP/1.1 200 OK\r\nContent-Length: %s\r\nConnection: close\r\n\r\n%s\n' "\$LEN" "\$BODY"
EOF
cat > "$CTX_DIR/start.sh" <<'EOF'
#!/bin/sh
nc -u -l -p 8125 -s 0.0.0.0 > /tmp/udp_recv.log 2>&1 &
exec nc -lk -p 8000 -s 0.0.0.0 -e /usr/local/bin/resp.sh
EOF
chmod 0755 "$CTX_DIR/resp.sh" "$CTX_DIR/start.sh"

cat > "$CTX_DIR/Dockerfile" <<DOCKERFILE
${SYNTAX_LINE}
FROM ${BASE_IMG}
COPY --chmod=0755 resp.sh /usr/local/bin/resp.sh
COPY --chmod=0755 start.sh /usr/local/bin/start.sh
EXPOSE 8000/tcp 8125/udp
DOCKERFILE
docker build --no-cache -f "$CTX_DIR/Dockerfile" -t "$IMG_DIAG" "$CTX_DIR" > "$LOG_DIR/build.log" 2>&1

# 1. Start primary service publishing both TCP and UDP on ephemeral 127.0.0.1 ports
docker run -d --name "$CTN_SVC" --network "$NET_NAME" \
  -p 127.0.0.1::8000/tcp -p 127.0.0.1::8125/udp \
  "$IMG_DIAG" /usr/local/bin/start.sh >/dev/null

PORT_OUT=$(docker port "$CTN_SVC")
echo "$PORT_OUT" | grep -q '^8000/tcp -> 127\.0\.0\.1:[0-9]\+$'
echo "$PORT_OUT" | grep -q '^8125/udp -> 127\.0\.0\.1:[0-9]\+$'

TCP_HOST_PORT=$(docker port "$CTN_SVC" 8000/tcp | head -n 1 | awk -F: '{print $NF}')
UDP_HOST_PORT=$(docker port "$CTN_SVC" 8125/udp | head -n 1 | awk -F: '{print $NF}')

EFF_JSON=$(docker inspect -f '{{json .NetworkSettings.Ports}}' "$CTN_SVC")
python3 - "$EFF_JSON" "$TCP_HOST_PORT" "$UDP_HOST_PORT" <<'PY'
import json, sys
eff, tp, up = json.loads(sys.argv[1]), sys.argv[2], sys.argv[3]
assert eff["8000/tcp"] == [{"HostIp": "127.0.0.1", "HostPort": tp}], eff
assert eff["8125/udp"] == [{"HostIp": "127.0.0.1", "HostPort": up}], eff
PY

# Wait for HTTP readiness
HTTP_RES=""
for _ in 1 2 3 4 5 6 7 8 9 10; do
  if HTTP_RES=$(curl -fsS --max-time 2 "http://127.0.0.1:${TCP_HOST_PORT}/" 2>/dev/null); then
    break
  fi
  sleep 0.2
done
[ "$HTTP_RES" = "$HTTP_MARKER" ]

# 2. Controlled port collision on chapter's own occupied 127.0.0.1:$TCP_HOST_PORT
set +e
docker run -d --name "$CTN_COLL" --network "$NET_NAME" \
  -p "127.0.0.1:${TCP_HOST_PORT}:8000/tcp" "$IMG_DIAG" sleep 10 > "$LOG_DIR/coll.out" 2> "$LOG_DIR/coll.err"
COLL_RC=$?
set -e
[ "$COLL_RC" -ne 0 ]
grep -qiE "port is already allocated|address already in use" "$LOG_DIR/coll.err"

# First service remains completely healthy after collision attempt
[ "$(curl -fsS --max-time 2 "http://127.0.0.1:${TCP_HOST_PORT}/")" = "$HTTP_MARKER" ]

# 3. Published-but-unlistened container vs functioning service
docker run -d --name "$CTN_EMPTY" --network "$NET_NAME" -p 127.0.0.1::8000/tcp "$IMG_DIAG" sleep 20 >/dev/null
EMPTY_PORT=$(docker port "$CTN_EMPTY" 8000/tcp | head -n 1 | awk -F: '{print $NF}')
[ "$(docker inspect -f '{{.State.Running}}' "$CTN_EMPTY")" = "true" ]
set +e
curl -fsS --max-time 2 "http://127.0.0.1:${EMPTY_PORT}/" > "$LOG_DIR/empty.out" 2> "$LOG_DIR/empty.err"
EMPTY_RC=$?
set -e
[ "$EMPTY_RC" -ne 0 ]

# 4. Live UDP datagram delivery verified by exact marker receipt inside container
sleep 0.2
printf '%s\n' "$UDP_MARKER" | nc -u -w 1 127.0.0.1 "$UDP_HOST_PORT" || true
UDP_GOT=""
for _ in 1 2 3 4 5 6 7 8 9 10; do
  UDP_GOT=$(docker exec "$CTN_SVC" cat /tmp/udp_recv.log 2>/dev/null || true)
  if [ "$UDP_GOT" = "$UDP_MARKER" ]; then
    break
  fi
  sleep 0.2
done
[ "$UDP_GOT" = "$UDP_MARKER" ]

cleanup
trap - EXIT
echo "CH12_LAB4_PASS"
```

**Expected Output:** `CH12_LAB4_PASS`, verifying TCP+UDP `docker port` and `NetworkSettings.Ports`, controlled port collision diagnostics (`port is already allocated`) leaving the first service healthy, published-but-unlistened failure vs. active HTTP service, and actual UDP datagram receipt by exact marker match.

---

## 7. Troubleshooting and Diagnostic Workflow

### 7.1 Port Reachability and Publishing Troubleshooting Tree

```mermaid
flowchart TD
    UNR["Container Service Unreachable on Expected Port"] --> RUN{"Is container running and app listening?"}
    RUN -->|"Container exited or no socket in ss/netstat"| APP["App crashed or never started on expected port<br/>Check docker logs and CMD/ENTRYPOINT"]
    RUN -->|"App listening in container"| IF{"Which address is the socket bound to?"}

    IF -->|"127.0.0.1 (container loopback)"| LOB["Bound only to container loopback<br/>Reconfigure app to bind 0.0.0.0"]
    IF -->|"0.0.0.0 (wildcard IPv4)"| PATH{"From where is the client connecting?"}

    PATH -->|"Peer container on user-defined bridge"| BR["Verify same network and DNS name/alias<br/>EXPOSE and -p are not needed on same bridge"]
    PATH -->|"Host client"| MAP{"Check docker port and NetworkSettings.Ports"}
    MAP -->|"Empty or null (only EXPOSE set)"| NOP["EXPOSE is metadata only, not published<br/>Start container with -p 127.0.0.1:H:C"]
    MAP -->|"Wrong protocol or container port"| MIS["Verify TCP vs UDP and target container port<br/>Inspect HostConfig.PortBindings vs app port"]
    MAP -->|"Startup failed: port allocated or in use"| COL["Host IP:port occupied by another process<br/>Choose free host port or ephemeral 127.0.0.1::C"]
```

### 7.2 `EXPOSE` and Port Publishing Diagnostic Reference Table

| Symptom | Root Cause | Verification Command | Remediation |
| :--- | :--- | :--- | :--- |
| **`Connection refused` on `127.0.0.1:<port>` from host** | Only `EXPOSE` was declared (unpublished), or app is not listening | `docker port <ctn>` and `docker exec <ctn> ss -tuln` | Publish port with `-p 127.0.0.1:<host>:<ctn>` and start app listener |
| **Host `curl` resets/fails while `docker exec ... 127.0.0.1` works** | Application bound to container `127.0.0.1` instead of `0.0.0.0` | `docker exec <ctn> netstat -ltn` (or `ss -ltn`) | Configure server to bind `0.0.0.0:<port>` |
| **Peer container fails `bad address` vs `Connection refused`** | Different bridge networks / wrong alias (`bad address`) vs. down/loopback app | `docker network inspect <net>` + `nslookup` | Attach both containers to same user-defined bridge and bind `0.0.0.0` |
| **Startup fails: `port is already allocated` / `address already in use`** | Host IP:port already bound by host service or another container | `ss -ltnp` / `docker ps` | Pick an unused host port or ephemeral `127.0.0.1::<port>` |
| **`docker run -P` exposes unexpected port or skips app port** | `-P` publishes `Config.ExposedPorts` only, using bridge `host_binding_ipv4` | `docker image inspect -f '{{json .Config.ExposedPorts}}' <img>` | Update `EXPOSE`, or use explicit `-p 127.0.0.1:H:C` |
| **Build fails: `invalid containerPort`** | Out-of-range (`>65535`) or non-numeric port token in `EXPOSE` | `docker build --progress=plain ...` | Fix port specification (`1–65535`, `/tcp` or `/udp`) |

---

## 8. Architectural Knowledge Checks

### Check 1: `EXPOSE` Present, Yet Host `localhost:8000` Returns Connection Refused
**Scenario:** A developer adds `EXPOSE 8000` to a Dockerfile whose server listens on `0.0.0.0:8000`, builds the image, and starts it with `docker run -d --name api myimg`. On the host, `curl http://127.0.0.1:8000/` fails with `Connection refused`.

**Question:** Why did `EXPOSE 8000` not make port `8000` reachable from the host, and why can a peer container on the same user-defined bridge still reach `http://api:8000/`?

<details>
<summary>Expected Reasoning, Correct Answer, and Common Misconception</summary>

- **Expected Reasoning:** Separate `EXPOSE` (image metadata) from runtime host publishing (`-p`) and user-defined bridge DNS connectivity.
- **Correct Answer:** `EXPOSE 8000` only records `"8000/tcp": {}` inside `Config.ExposedPorts`; it creates no host-port mapping. Host access requires `-p 127.0.0.1:8000:8000` (or `-P`). Meanwhile, peer containers on the same user-defined bridge resolve `api` via embedded DNS and reach `eth0:8000` directly over the bridge without needing `-p` or `EXPOSE`.
- **Common Misconception:** Assuming `EXPOSE` automatically publishes ports to host `127.0.0.1`, or assuming peer bridge containers require `-p` to talk to each other.

</details>

---

### Check 2: Application Bound to Container `127.0.0.1` Behind Published `-p`
**Scenario:** A container runs with `EXPOSE 8000` and `docker run -d -p 127.0.0.1::8000/tcp ...`, while the application inside starts listening on `127.0.0.1:8000`. Inside the container (`docker exec`), `wget http://127.0.0.1:8000/` succeeds, yet both host `curl` to the published loopback port and peer bridge requests fail.

**Question:** Why does publishing `-p 127.0.0.1::8000/tcp` not fix reachability when the application binds `127.0.0.1:8000` inside the container?

<details>
<summary>Expected Reasoning, Correct Answer, and Common Misconception</summary>

- **Expected Reasoning:** Distinguish container `127.0.0.1` (isolated loopback inside container netns) from host `127.0.0.1` and `eth0` packet delivery.
- **Correct Answer:** Traffic forwarded by `-p` or sent by bridge peers enters the container on its `eth0` interface—not its private `lo` interface. Because the socket bound only to container `127.0.0.1`, the kernel inside the container netns refuses packets arriving on `eth0`. Reconfigure the application to bind `0.0.0.0:8000` (IPv4 wildcard).
- **Common Misconception:** Thinking `127.0.0.1` inside a container is the same loopback interface as `127.0.0.1` on the Docker host, or thinking `-p` rewrites the app's socket bind address.

</details>

---

### Check 3: Host Security Exposure From Bare `-p 8000:8000` and `-P`
**Scenario:** A team sets `EXPOSE 8000` and runs a staging service with `docker run -d -p 8000:8000 myimg` (or `docker run -d -P myimg` on default `bridge`), assuming the host's inbound firewall (`ufw` denying port `8000`) blocks LAN clients.

**Question:** Why can LAN peers still reach port `8000` in this setup, and how should local dev and production edge services be published instead?

<details>
<summary>Expected Reasoning, Correct Answer, and Common Misconception</summary>

- **Expected Reasoning:** Combine default `host_binding_ipv4` (`0.0.0.0`) behavior with Docker netfilter NAT/forwarding rules and reverse-proxy isolation.
- **Correct Answer:** Omitting the host IP in `-p 8000:8000` (or using `-P` on default `bridge`) binds `0.0.0.0:8000`, and Docker's netfilter `NAT`/`FORWARD` chains forward packets before ordinary host `INPUT`-chain firewall rules evaluate them. Bind local dev services explicitly to `-p 127.0.0.1:8000:8000` (on patched Docker `>= 28.3.3` when using `firewalld`), and in production publish only the edge reverse proxy while keeping backend containers unpublished on an internal user-defined bridge.
- **Common Misconception:** Assuming `EXPOSE` controls firewall rules, or assuming `ufw` host `INPUT` rules automatically block `0.0.0.0`-published Docker container ports.

</details>

---

### Check 4: Moving From Dockerfile `EXPOSE` to Kubernetes
**Scenario:** An image declares `EXPOSE 8080`. An engineer deploys it as a Kubernetes `Deployment` without a `Service` or `containerPort` (or adds `containerPort: 8080` alone), expecting Kubernetes to route cluster HTTP traffic to port `8080` and block an unlisted metrics port `9090`.

**Question:** Why does neither Dockerfile `EXPOSE` nor Pod `containerPort` create routing or port blocking in Kubernetes?

<details>
<summary>Expected Reasoning, Correct Answer, and Common Misconception</summary>

- **Expected Reasoning:** Separate container image metadata (`EXPOSE`), Pod informational metadata (`containerPort`), Service routing (`port`/`targetPort`), and CNI `NetworkPolicy` enforcement.
- **Correct Answer:** Both Dockerfile `EXPOSE` and Pod `spec.containers[].ports[].containerPort` are informational metadata—neither starts a listener, exposes a cluster endpoint, nor blocks other ports (`9090`). Cluster routing requires a **`Service`** mapping `port` -> `targetPort` (e.g., `80` -> `8080`), and restricting traffic to port `9090` requires a **`NetworkPolicy`** enforced by a supporting CNI plugin.
- **Common Misconception:** Assuming Kubernetes automatically generates `Service` definitions from `EXPOSE`, or assuming omitting `containerPort` blocks traffic to an open Pod socket.

</details>

---

## 9. Engineering Takeaways and Transition to VOLUME

### Production `EXPOSE` Engineering Checklist

1. **Treat `EXPOSE` Strictly as Documentation Metadata:** Declare `EXPOSE <port>/<proto>` in the final stage to match the actual listening socket (`0.0.0.0`), knowing it never starts processes, publishes ports, or secures traffic.
2. **Bind Applications Explicitly (`0.0.0.0` vs. `127.0.0.1`):** Ensure containerized services meant for bridge peers or `-p` bind `0.0.0.0` (or `[::]` where IPv6 is configured) rather than container `127.0.0.1`.
3. **Publish Minimally and Bind Dev Ports to `127.0.0.1`:** Use `-p 127.0.0.1:...` for local tooling, leave backend services unpublished on user-defined bridges, and expose only edge proxies externally.
4. **Separate Docker Metadata From Orchestrator Resources:** Configure Compose `ports`/`expose` and Kubernetes `Service`/`NetworkPolicy` explicitly rather than relying on Dockerfile `EXPOSE`.

### Cross-References & Next Chapter

- **Next Instruction:** Proceed to [Chapter 13: The VOLUME Instruction](13-volume-instruction.md) to examine how Dockerfiles declare persistent mount points and how `VOLUME` metadata differs from runtime `-v` and `--mount` bindings.
- **Related Deep-Dive Chapters:**
  - [Chapter 01 (`FROM`)](01-from-instruction.md), [Chapter 08 (`ENV`)](08-env-instruction.md), [Chapter 09 (`ARG`)](09-arg-instruction.md), [Chapter 11 (`LABEL`)](11-label-instruction.md) & [Chapter 34 (`Multi-Stage Patterns`)](34-multi-stage-patterns.md)
  - [Chapter 19 (`Image Inspection`)](19-image-inspection.md), [Chapter 27 (`OCI Image Specification`)](27-oci-image-specification.md), [Chapter 29 (`Linux Namespaces`)](29-linux-namespaces.md) & [Chapter 32 (`EXPOSE vs Publish`)](32-expose-vs-publish.md)
