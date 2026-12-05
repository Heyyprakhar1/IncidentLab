# Docker Image Inspection Explained: OCI Objects, Identity, Configuration, Forensics, and Storage Accounting

---

## 1. Image Inspection — Overview and Engineering Mental Model

### 1.1 Dockerfile Intent vs. Built Artifact Reality

A `Dockerfile` states how an image *should* be constructed, whereas **image inspection** examines the built artifact and its surrounding store or registry metadata to verify what actually landed inside it. Build-time variable expansion (`ARG`/`ENV`), base-image inheritance (`FROM`), multi-stage resets, `.dockerignore` filtering, runtime flags (`docker run`), and builder metadata (such as BuildKit attestation manifests) routinely cause a built artifact to differ from a quick reading of the `Dockerfile`.

```text
Dockerfile (Build Recipe)
        │
        ▼
BuildKit / Image Store / Registry
        │
        ├── Metadata & Config JSON  ──► docker image inspect / docker history --no-trunc
        ├── Registry Manifests      ──► docker manifest inspect / docker buildx imagetools inspect
        ├── Exported OCI / Tar      ──► docker image save (layers + config) vs. docker container export (flat rootfs)
        └── Space Accounting        ──► docker image ls / docker system df -v
```

**Five Critical Engineering Boundaries to Separate Immediately:**

1. **Image Metadata vs. Filesystem Contents:** `docker image inspect` returns JSON describing image identity, configuration defaults (`Config.*`), architecture/OS, `RootFS.Layers` uncompressed `DiffID`s, and local store tags/descriptors. It **never** lists directory trees or file contents stored inside layer tarballs—discovering files, deleted-file whiteouts, or embedded synthetic payloads inside layers requires inspecting exported layer archives (`docker image save`) or creating/running a container.
2. **Image Inspection vs. Container Inspection:** `docker image inspect` (or `docker inspect --type=image`) inspects an **immutable image artifact** and its default template settings (`Config.User`, `Config.Cmd`, `Config.Entrypoint`, `Config.Env`, `Config.ExposedPorts`, `Config.Volumes`, `Config.Healthcheck`). `docker inspect` (against a container name or ID) inspects a **mutable container instance**, surfacing creation-time overrides (`.Path`, `.Args`, `.HostConfig`, `.NetworkSettings`, `.Mounts`, `.State`, and on containerd-backed stores `.ImageManifestDescriptor`). Runtime container flags never mutate the source image.
3. **Local Store Inspection vs. Registry Manifest Inspection:** Commands such as `docker image ls`, `docker image inspect`, `docker image history`, `docker image save`, and `docker system df -v` read **only your local engine/snapshotter store** (even if a remote tag was updated upstream after your last pull). Conversely, `docker manifest inspect` and `docker buildx imagetools inspect` query **remote registry manifests and multi-platform indexes** directly without downloading image layers or mutating local store state.
4. **Human-Readable Output vs. Machine-Readable JSON:** Commands like `docker image ls` and `docker image history` prioritize terminal legibility (truncated IDs, rounded decimal units such as `12.2MB` or `73.7kB`)—on Docker `29.1.3`, plain `docker image ls` explicitly warns: `WARNING: This output is designed for human readability. For machine-readable output, please use --format.` Automation and CI gates should always use `--format '{{json ...}}'`, `--no-trunc`, `--raw`, and structured parsers (`jq` or Python `json`).
5. **Inspection vs. Security Verification:** Inspecting metadata and layer tarballs reveals configuration mistakes and obvious plaintext leaks in inspected fields or members, but **never** replaces CVE/vulnerability scanning, SBOM generation, cryptographic signature verification, or SLSA provenance verification.

### 1.2 Inspection Command Matrix and Data-Source Scope

| Command | Scope / Data Source | Primary Output | Mutates Store / Pulls Blobs? | Key Caveat / Engineering Use |
| :--- | :--- | :--- | :--- | :--- |
| **`docker image ls [--digests]`** | Local image store | Table (`DISK USAGE`, `CONTENT SIZE` in default view; `SIZE` with `--digests`) or `--format` JSON | No | `--format '{{json .}}'` reports `SharedSize`/`UniqueSize` as `N/A` and omits `ContentSize`; use `docker system df -v` for sharing metrics |
| **`docker image inspect`** | Local image store | Full JSON array (`Id`, `RepoTags`, `RepoDigests`, `Config`, `RootFS`, `Descriptor`, `Size`) | No | `Config` omits unset fields in JSON; `Size` reflects content bytes, not unpacked disk usage |
| **`docker inspect --type=image`** | Local image store (explicit type filter) | Identical JSON structure to `docker image inspect` | No | Prevents accidental name collision when a container and image share the same name |
| **`docker image inspect --format`** | Local image store | Go-template extracted scalar or `{{json ...}}` snippet | No | Preferred for shell assertions and CI metadata gates |
| **`docker image history --no-trunc`** | Local image store | Newest-first table (or `--format '{{json .}}'`) of `CREATED BY` and step `SIZE` | No | No 1:1 mapping to `RootFS.Layers`; `0B` does not guarantee zero filesystem effects |
| **`docker image save`** | Local image store -> `.tar` archive | Multi-file OCI/Docker archive (`oci-layout`, `index.json`, `manifest.json`, `blobs/sha256/*`) | No (writes archive) | Preserves manifests, config JSON, history, and individual compressed layer blobs |
| **`docker container export`** | Local container -> `.tar` archive | Single flattened container rootfs tarball | No (writes archive) | Drops image config, layer history, whiteouts, and mounted volume contents; adds container stubs like `.dockerenv` |
| **`docker manifest inspect`** | Remote OCI/Docker registry API | Pretty-printed JSON of registry manifest or multi-platform index | No (read-only metadata query) | Queries registry state directly; fails on local-only untagged/unpushed images |
| **`docker buildx imagetools inspect`** | Remote registry API (`--raw` for raw JSON) | Human-readable multi-arch index + annotations + attestation descriptors | No (read-only metadata query) | Displays `org.opencontainers.image.*` annotations and `attestation-manifest` targets cleanly |
| **`docker system df -v`** | Local engine / snapshotter / cache store | Per-image `SIZE`, `SHARED SIZE`, `UNIQUE SIZE`; containers RW size; volumes; BuildKit cache | No | Shows sharing and cache inventory; reported numbers do not equate directly to raw host filesystem blocks |

---

## 2. Visual Image Architecture and Inspection Lifecycle

### 2.1 Object Hierarchy, Store Identity, and Inspection Boundaries

![Docker and OCI Image Architecture: Object Identity, Storage and Inspection Boundaries](assets/image-inspection/image-object-and-inspection-lifecycle.svg)

*Figure 1: End-to-end architecture separating (1) registry references and conditional OCI indexes/attestations, (2) platform manifests, image configuration JSON, history, and store-dependent `.Id` semantics, (3) compressed layer blobs, uncompressed `DiffID`s, `ChainID`s, OCI whiteouts, and `docker save` vs. `docker export`, and (4) local inspection tools, storage accounting, and security boundaries.*

### 2.2 Object Relationships and Command Source Map

Not every image carries an OCI Image Index or an attestation manifest: multi-architecture releases and default BuildKit builds with provenance emit an outer OCI Index, whereas single-platform builds with provenance disabled can resolve directly to a single image manifest.

```mermaid
flowchart TD
    REF["Image Reference<br/>repo:tag or repo@sha256"] --> REG["Registry API Queries<br/>docker manifest inspect<br/>docker buildx imagetools inspect"]
    REF --> LOC["Local Image Store<br/>docker image ls / inspect / history / df -v"]

    REG --> COND{"Outer OCI Index?<br/>(Multi-arch or attested)"}
    COND -- "Yes (Index)" --> IDX["OCI Image Index<br/>(application/vnd.oci.image.index.v1+json)"]
    IDX --> PDESC["Platform Descriptor<br/>(os/arch -> Platform Manifest)"]
    IDX -. "Optional" .-> ADESC["Attestation Manifest<br/>(unknown/unknown + in-toto)"]
    COND -- "No (Direct Manifest)" --> PMAN["Platform Image Manifest<br/>(OCI manifest.v1 or Docker v2s2)"]
    PDESC --> PMAN

    PMAN --> CFG["Image Config JSON<br/>(config.*, rootfs.diff_ids[], history[])"]
    PMAN --> LBLOBS["Ordered Layer Blobs<br/>(compressed digest + size)"]

    LOC --> SAVE["docker image save<br/>(index.json + manifest.json + blobs)"]
    SAVE --> IDX
    SAVE --> PMAN
    SAVE --> CFG
    SAVE --> LBLOBS

    LOC --> CTN["docker create / run<br/>(Applies overrides + RW layer)"]
    CTN --> CEXP["docker container export<br/>(Flattened rootfs tar; no config/history)"]
```

*Figure 2: Relationship between image references, conditional OCI indexes and attestations, platform manifests, configuration JSON, ordered layer blobs, local store inspection, and `docker save` vs. `docker container export`.*

---

## 3. OCI Image Objects, Digests, and Identity

### 3.1 Separating Ten Distinct Identity and Content Objects

Effective image diagnostics require keeping ten distinct names and cryptographic digests straight ([OCI Image Specification](https://github.com/opencontainers/image-spec/blob/main/spec.md)):

1. **Repository Name & Tag (`repo:tag`):** A mutable human-readable pointer stored locally in `.RepoTags`. Multiple tags can point to the exact same underlying image target (`docker tag src:v1 dst:alias`), and rebuilding with `-t repo:v1` silently reassigns the tag to a new digest.
2. **Repository Digest (`RepoDigests`):** An immutable registry-scoped content pointer (`repo@sha256:...`). Locally built images on a containerd-backed store also record a local digest entry (e.g., `ch19-probe@sha256:...` matching `.Descriptor.digest`), while pulled images carry the upstream registry manifest/index digest.
3. **Loaded Docker Image ID (`.Id`):** The local store's primary content identifier for the loaded image. **Crucially, `.Id` is store-dependent—do not universally equate `.Id` with the image configuration digest.**
4. **OCI Image Index (`application/vnd.oci.image.index.v1+json`):** A conditional manifest list containing platform descriptors (multi-architecture images) and/or optional BuildKit attestation manifests. Single-platform images exported without an index omit this wrapper entirely.
5. **Platform Descriptor:** An entry inside an OCI Index carrying `mediaType`, `digest`, `size`, optional `annotations`, and `platform` (`os`, `architecture`, optional `variant`) that selects a platform-specific manifest.
6. **Attestation Manifest (Optional):** A manifest entry carrying `"annotations": {"vnd.docker.reference.type": "attestation-manifest", "vnd.docker.reference.digest": "<platform-manifest-digest>"}` with `"platform": {"architecture": "unknown", "os": "unknown"}`, referencing `application/vnd.in-toto+json` layers (such as SPDX SBOM and SLSA provenance documents).
7. **Platform-Specific Manifest (`application/vnd.oci.image.manifest.v1+json` or `application/vnd.docker.distribution.manifest.v2+json`):** Links one `config` descriptor to an ordered array of `layers[]` descriptors for a single OS/architecture.
8. **Image Configuration Object (`config` blob):** JSON containing runtime defaults (`config.*`), architecture/OS, build `history[]`, and `rootfs.diff_ids[]`. Its SHA-256 hash is the **config digest**.
9. **Compressed Layer Blob Digest (`manifest.layers[].digest`):** SHA-256 hash of the compressed transfer blob (`tar+gzip`, `tar+zstd`, or uncompressed `tar`). Changing compression settings changes this digest even when filesystem contents are identical.
10. **Uncompressed `DiffID` (`rootfs.diff_ids[]` / `.RootFS.Layers`) and `ChainID`:** Each `DiffID` is the SHA-256 hash of a layer's **decompressed tar stream**. Because layer $n$ depends on all layers beneath it, container runtimes identify an unpacked layer stack state via its recursive **ChainID** ([OCI Image Config Spec](https://github.com/opencontainers/image-spec/blob/main/config.md#layer-chainid)):

```text
ChainID(L0) = DiffID(L0)
ChainID(Ln) = "sha256:" + sha256_hex( ChainID(Ln-1) + " " + DiffID(Ln) )
```

### 3.2 Reconciling Image `.Id` Across Image Stores (Containerd vs. Classic)

In [Chapter 11](11-label-instruction.md#L118-L120), empirical builds on Docker `29.1.3` demonstrated that `.Id` equaled `.Descriptor.digest` (`application/vnd.oci.image.index.v1+json`), changing when an attached `attestation-manifest` changed even while the platform manifest, serialized config JSON, and layer digests stayed identical. Empirical inspection on this host (`Docker 29.1.3`, `BuildKit v0.26.2`, `overlayfs` with `driver-type: io.containerd.snapshotter.v1`) formalizes two important facts:

| Build / Store Scenario | `.Descriptor.mediaType` | Loaded `.Id` Equals | `.Id` == `config.digest`? | Verification Source |
| :--- | :--- | :--- | :--- | :--- |
| **Containerd store, default `docker build`** *(Active Host)* | `application/vnd.oci.image.index.v1+json` | Outer OCI Index digest (referencing platform manifest + `attestation-manifest`) | **No** | Empirically observed (`Docker 29.1.3` / `BuildKit v0.26.2`) |
| **Containerd store, `docker build --provenance=false`** *(Active Host)* | `application/vnd.docker.distribution.manifest.v2+json` | Single platform manifest digest (with `annotations["config.digest"]` pointing to config) | **No** | Empirically observed (`Docker 29.1.3` / `BuildKit v0.26.2`) |
| **Classic Docker image store (`overlay2`, no containerd snapshotter)** *(Contrast)* | *(No `.Descriptor` field)* | Inner image configuration JSON digest | **Yes** | Documented architecture contrast *(not locally executed)* |

Notice the key safeguard revealed by `--provenance=false`: **even when provenance attestations are disabled and no outer OCI index is emitted, `.Id` on a containerd-backed store equals the manifest digest, still distinct from the inner `config.digest`!** Furthermore, disabling provenance does not guarantee reproducible digests by itself—uncached rebuilds still update `created` timestamps inside `config` JSON and directory/file `mtime` values inside new layers unless deterministic inputs (`SOURCE_DATE_EPOCH`, cache reuse, and consistent exporter flags) are controlled ([Chapter 16](16-copy-vs-add.md)).

### 3.3 Saved Archive Identity vs. Loaded Store Identity

When inspecting an exported `docker image save` tarball on `Docker 29.1.3` (`io.containerd.snapshotter.v1`), **never assume the top-level `index.json` file inside the archive is the image index referenced by `.Id`**:

- `index.json` is an **OCI Image Layout archive root index** whose own SHA-256 hash differs from `.Id`; instead, `index.json`'s `manifests[0].digest` points to `blobs/sha256/<digest>`, which matches `.Descriptor.digest` / `.Id` of the exported image.
- `manifest.json` inside the same `docker save` archive is a Docker compatibility array whose `[0].Config` and `[0].Layers` point directly to the selected platform's config blob and compressed layer blobs (omitting multi-arch sibling pointers and attestation blobs).
- When verifying content-addressed digests in Python or shell scripts, always hash the **original raw blob bytes** from `blobs/sha256/<hex>`—parsing and re-serializing JSON with `json.dumps()` alters whitespace, key ordering, and escaping (for instance, `\u0026` in BuildKit `HEALTHCHECK` history strings), yielding an invalid SHA-256. Similarly, inspect each layer descriptor's `mediaType` (and/or magic bytes such as `\x1f\x8b` for gzip) before decompressing to verify its `DiffID`.

### 3.4 How Mutations Affect Each Identity Object

| Operation | `RepoTags` | `.Id` (Containerd Store) | Platform Manifest Digest | Config Digest | `rootfs.diff_ids[]` & `ChainID` | Compressed Layer Blobs |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **`docker tag img:1 img:2`** | Adds `img:2` | Unchanged | Unchanged | Unchanged | Unchanged | Unchanged |
| **Cached identical rebuild (`docker build`)** | Reassigned | May change if attestation blob changes *(or match if `--provenance=false` / cached)* | Unchanged (when config & layers cached) | Unchanged | Unchanged | Unchanged |
| **Metadata-only change (`LABEL`, `ENV`, `CMD`, `EXPOSE`)** | Reassigned | Changes | Changes (new `config.digest`) | Changes | Unchanged | Unchanged *(observed under controlled `BuildKit v0.26.2` `gzip`; not guaranteed across re-compression)* |
| **Filesystem change (`COPY`, `ADD`, `RUN` creating/deleting files)** | Reassigned | Changes | Changes | Changes | Appends / alters `DiffID` & top `ChainID` | Adds / alters top compressed blob |
| **Uncached rebuild (`--no-cache`) with identical sources** | Reassigned | Changes | Changes | Changes (`created` timestamp updates) | New layer `DiffID` may change if `mtime` unpinned | Top blob may change |

---

## 4. Image Configuration, Metadata, and History

### 4.1 OCI-Standard Fields vs. Docker Extensions and Store Metadata

`docker image inspect` merges **OCI Image Configuration** fields, **Docker-specific config extensions**, and **local image-store metadata** into one JSON object. Distinguish these sources carefully—especially when migrating images to non-Docker runtimes (`containerd`, `CRI-O`, Kubernetes):

| Inspect Path | Standard / Origin | Meaning & Typical Values |
| :--- | :--- | :--- |
| **`.Config.Env`** | OCI (`config.Env`) | Array of `KEY=VALUE` defaults (e.g., `["PATH=/usr/local/sbin:..."]`) |
| **`.Config.Entrypoint`** | OCI (`config.Entrypoint`) | Primary executable `string[]` (combined ahead of `Cmd` at runtime; [Chapter 07](07-entrypoint-instruction.md)) |
| **`.Config.Cmd`** | OCI (`config.Cmd`) | Default command or arguments `string[]` ([Chapter 06](06-cmd-instruction.md)) |
| **`.Config.WorkingDir`** | OCI (`config.WorkingDir`) | Default container process working directory string (e.g., `"/"`, `"/srv/app"`) |
| **`.Config.User`** | OCI (`config.User`) | Runtime user/group string (`""` if default root; `"10001:10001"` or `"appuser"`; [Chapter 10](10-user-instruction.md)) |
| **`.Config.Labels`** | OCI (`config.Labels`) | Key-value string map of descriptive metadata ([Chapter 11](11-label-instruction.md)) |
| **`.Config.ExposedPorts`** | OCI (`config.ExposedPorts`) | Map of `"port/proto": {}` metadata declarations ([Chapter 12](12-expose-instruction.md)) |
| **`.Config.Volumes`** | OCI (`config.Volumes`) | Map of `"/mount/path": {}` volume declarations ([Chapter 13](13-volume-instruction.md)) |
| **`.Config.StopSignal`** | OCI (`config.StopSignal`) | Signal sent to PID 1 on `docker stop` (e.g., `"SIGTERM"`; omitted if unset) |
| **`.Config.Healthcheck`** | **Docker Extension** | Object `{Test, Interval, Timeout, StartPeriod, StartInterval, Retries}` with durations in **nanoseconds**; non-Docker OCI runtimes ignore this field ([Chapter 14](14-healthcheck-instruction.md)) |
| **`.Config.Shell`** | **Docker Extension** | Build-time shell wrapper `string[]` for shell-form instructions ([Chapter 15](15-shell-vs-exec-form.md)); not part of standard OCI config |
| **`.Config.ArgsEscaped`** | **Docker Extension** (deprecated) | Boolean emitted for legacy/Docker config compatibility; ignored by standard OCI runtimes |
| **`.Architecture` / `.Os`** | OCI (`architecture` / `os`) | Target CPU architecture and OS (e.g., `"amd64"`, `"linux"`) |
| **`.RootFS.Layers`** | OCI (`rootfs.diff_ids`) | Ordered array (base -> top) of uncompressed layer tar SHA-256 `DiffID`s |
| **`.RepoTags` / `.RepoDigests`** | Local Store Metadata | Local tag names and repository-qualified immutable digests |
| **`.Descriptor`** | Local Store Metadata *(containerd)* | `{mediaType, digest, size, annotations?}` of the loaded top-level OCI descriptor |

### 4.2 Normalized Inspection Output vs. Raw OCI Config, `null`, Empty, and Omitted Values

Empirically comparing `docker image inspect` output with raw OCI `config` JSON inside `docker save` on `Docker 29.1.3` reveals subtle serialization differences:

- **Omitted Keys in Raw & Inspect JSON vs. Go Template Defaults:** On the baseline `alpine:3.20` image, neither `docker image inspect` nor the raw OCI `config` blob prints `"User"`, `"Labels"`, `"Entrypoint"`, `"ExposedPorts"`, `"Volumes"`, `"Healthcheck"`, `"StopSignal"`, or `"Shell"`. Yet querying those absent fields with `docker image inspect --format '{{json ...}}'` evaluates Go's normalized struct defaults:
  - String fields (`User`, `StopSignal`) evaluate to **`""`**.
  - Slice and map fields (`Entrypoint`, `Cmd`, `Labels`, `ExposedPorts`, `Volumes`, `Shell`, `Healthcheck`) evaluate to **`null`**.
- **Explicit Resets:**
  - `ENTRYPOINT []` and `CMD []` omit `Entrypoint`/`Cmd` from raw JSON and evaluate to **`null`** in `{{json ...}}`.
  - `USER ""` emits `""` in `{{json .Config.User}}` (overriding an inherited non-root `USER`).
  - `HEALTHCHECK NONE` does **not** become `null`—it explicitly writes **`{"Test":["NONE"]}`** to override any inherited base healthcheck ([Chapter 14](14-healthcheck-instruction.md)).
- **Top-Level Structural Separation:** Raw OCI `config` JSON stores `architecture`, `os`, `created`, `config`, `history`, and `rootfs` inside one JSON blob. `docker image inspect` flattens/renames these into PascalCase Go fields (`.Architecture`, `.Os`, `.Config`, `.RootFS.Layers`), strips `history` (served instead by `docker image history`), and adds store metadata (`.Id`, `.RepoTags`, `.RepoDigests`, `.Size`, `.Metadata`, `.Descriptor`).

### 4.3 Practical Go-Template and `jq` Inspection Recipes

```bash
# 1. Explicit type guard avoids colliding with a same-named container
docker inspect --type=image --format '{{.Id}} | {{.Os}}/{{.Architecture}} | layers={{len .RootFS.Layers}}' myimg:1.0

# 2. Compact one-line summary of runtime identity & startup defaults
docker image inspect --format \
  'user={{json .Config.User}} wd={{json .Config.WorkingDir}} ep={{json .Config.Entrypoint}} cmd={{json .Config.Cmd}} stop={{json .Config.StopSignal}}' \
  myimg:1.0

# 3. Extract specific label values safely even when dots appear in keys
docker image inspect --format '{{index .Config.Labels "org.opencontainers.image.revision"}}' myimg:1.0

# 4. Structured CI policy check with jq: fail if User is root/empty or platform != linux/amd64
docker image inspect myimg:1.0 | jq -e '
  .[0] as $img
  | ($img.Os == "linux" and $img.Architecture == "amd64")
  and (($img.Config.User // "") | length > 0 and . != "0" and . != "root")
  and (($img.Config.Labels["org.opencontainers.image.source"] // "") | length > 0)
'
```

### 4.4 Image History Ordering, `empty_layer`, and Reconstruction Limits

Inspecting `docker image history --no-trunc` alongside the raw OCI `config.history[]` array exposes four critical rules verified on `Docker 29.1.3` / `BuildKit v0.26.2`:

1. **Reverse Ordering:** `docker image history --no-trunc` prints **newest instruction first** (top row carries the image's `IMAGE` digest; earlier rows show `<missing>`), whereas OCI `config.history[]` inside the config blob stores entries **oldest-first** (base layer at index `0`).
2. **Non-1:1 Correspondence With `RootFS.Layers`:** A build containing 12 Dockerfile history entries (`ADD`, `CMD`, `WORKDIR`, `VOLUME`, `COPY`, `COPY`, `LABEL`, `ENV`, `RUN`, `RUN`, `RUN`, `CMD`) produced **12 history rows** in `docker history` but only **7 entries in `RootFS.Layers`**, because metadata-only instructions (`CMD`, `VOLUME`, `LABEL`, `ENV`, `EXPOSE`, `STOPSIGNAL`, `SHELL`, `HEALTHCHECK`, and `WORKDIR /` when `/` already exists) record `"empty_layer": true` in OCI `history[]` and emit zero filesystem blobs.
3. **`0B` Size Does Not Prove Zero Filesystem Impact (and Vice Versa):**
   - `docker history`'s `SIZE` column displays human-readable heuristic storage estimates (`0B`, `4.1kB`, `8.19kB`), which are **distinct** from OCI's authoritative `"empty_layer": true` boolean.
   - Locally on `BuildKit v0.26.2` (`overlayfs` snapshotter), `RUN true` created an empty 0-member tar layer (`empty_layer: false`, `32` B gzipped / `1024` B uncompressed tar stream) yet displayed **`4.1kB`** in `docker history`. Conversely, `WORKDIR /` emitted `0B` (`empty_layer: true`), whereas `WORKDIR /app` (creating a new directory) created a real layer (`8.19kB`, `empty_layer: false`). Across builders, snapshotters, and classic drivers, zero-byte files, permission/timestamp metadata updates, or empty-directory operations can also display `0B` despite altering the filesystem or layer table—never treat `0B` in `docker history` as proof of no filesystem side effects.
4. **Neither a Complete Dockerfile Reconstruction Nor a Trusted Audit Trail:**
   - `docker history` drops discarded multi-stage builder instructions ([Chapter 34](34-multi-stage-patterns.md)), expands `ARG`/`ENV` defaults into `CreatedBy` strings while appending `# buildkit`, omits ephemeral `--mount=type=secret`/`cache` declarations from execution semantics (though secret leaks into `RUN` flags or `ENV`/`LABEL` remain visible!), and collapses imported or squashed tarballs (`ADD rootfs.tar.gz /` or `docker import`).
   - Anyone creating an image can squash history, falsify timestamps (`SOURCE_DATE_EPOCH`), or omit `history[]` entries altogether—never treat `docker history` as a tamper-evident build audit trail.

---

## 5. Filesystem Forensics, Storage Accounting, and Security

### 5.1 `docker image save` vs. `docker container export`

| Dimension | `docker image save -o img.tar <img_ref>` | `docker container export -o rootfs.tar <ctn_ref>` |
| :--- | :--- | :--- |
| **Source Object** | Local image store (manifests, config, layer blobs) | Existing container's merged rootfs (excluding mounted volumes) |
| **Archive Layout** | `oci-layout`, `index.json`, `manifest.json`, `blobs/sha256/*` | Flat POSIX root filesystem directory tree (`bin/`, `etc/`, `app/`, `.dockerenv`) |
| **Preserves Image Config & `history[]`?** | **Yes** (`Config.*`, `Env`, `Cmd`, `User`, `Labels`, `history`) | **No** (no config JSON, no `Env`, no `Cmd`, no `Entrypoint`, no `history`) |
| **Preserves Individual Layers & Whiteouts?** | **Yes** (each layer tarball intact in `blobs/sha256/*`) | **No** (merged final view only; deleted files and `.wh.*` markers absent) |
| **Includes Container Runtime Artifacts?** | **No** | **Yes** (adds `.dockerenv`, container `/etc/hosts` stubs, and RW-layer edits; excludes external volume data) |

### 5.2 Layer Reconstruction, OCI Whiteouts, and Safe Archive Inspection

Container image layers stack **bottom-up** (`RootFS.Layers[0]` at the bottom through `RootFS.Layers[N-1]` at the top). Because every layer tar blob is **immutable** once written, deleting a file in a later `RUN` instruction never removes bytes from earlier layers:

- **Observed Ordinary Whiteout (`.wh.<name>`):** Deleting `/app/synth_cred.txt` after `COPY synth_cred.txt /app/synth_cred.txt` leaves `app/synth_cred.txt` and its full payload bytes inside Layer $k$, while Layer $k+1$ records a zero-byte regular file `app/.wh.synth_cred.txt` instructing the snapshotter to mask that path from the merged rootfs.
- **Opaque Directory Whiteout (`.wh..wh..opq`) vs. Observed Exporter Output:** The [OCI Image Layer Specification](https://github.com/opencontainers/image-spec/blob/main/layer.md) defines `.wh..wh..opq` inside a directory to mask *all* lower-layer children of that directory at once. However, exporters are free to emit ordinary per-file whiteouts instead: when `RUN rm -rf /app/dir && mkdir -p /app/dir && ...` ran on `BuildKit v0.26.2` (`overlayfs` snapshotter), the exported layer tarball emitted `app/dir/.wh.old.txt` alongside `app/dir/replaced.txt` rather than `.wh..wh..opq`. Diagnostic parsers must inspect for `.wh.*` entries generally without assuming `.wh..wh..opq` is always emitted.
- **Safe Archive Inspection (Never Blindly Untar):** Untrusted archives can contain symlinks escaping extraction directories (`../../etc/...`), device nodes, or massive sparse files. Inspect archives selectively in memory or list headers first using `tar -tvf archive.tar` or Python's `tarfile` module (reading specific JSON manifests or layer members via `tf.extractfile(member)` without writing untrusted paths to disk).

### 5.3 Image Size and Storage Accounting (Resolving the Alpine Discrepancy)

Observing our baseline `alpine:3.20` (`sha256:d9e853e8...`) and controlled 64 KiB synthetic payload images (`65,536` B incompressible bytes vs. `65,536` B zero bytes) clarifies why Docker's size commands return seemingly contradictory numbers on `Docker 29.1.3` (`io.containerd.snapshotter.v1`):

| Measurement / Command | `alpine:3.20` (Baseline Alone) | `alpine:3.20` (With Child Images Present) | 64 KiB `incomp` Image | 64 KiB `zeros` Image | What It Actually Measures |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`docker image inspect .Size`** | `3,641,182` B (`3.64 MB`) | `3,641,182` B | `3,698,425` B | `3,632,881` B | Exact byte sum of outer descriptor + active platform manifest + config + compressed layer blobs (`9,226 + 1,023 + 612 + 3,630,321 = 3,641,182` B for `alpine`)—excludes attestation payload blobs |
| **`docker image ls` `CONTENT SIZE`** | `3.71 MB` | `3.71 MB` | `3.7 MB` | `3.63 MB` | Content-store blobs fetched/stored for the image including local `amd64` attestation blobs (`+79,827` B on `alpine`) |
| **`docker image ls` `DISK USAGE` (`SIZE`)** | `12.2 MB` | `12.2 MB` | `12.2 MB` | `12.2 MB` | Combined unpacked snapshot usage (`~8.471 MB` for `alpine`) + content-store bytes |
| **`docker system df -v` `SHARED / UNIQUE`** | `0B` / `12.18MB` | `8.471MB` / `3.712MB` | `8.471MB` / `3.774MB` | `8.471MB` / `3.708MB` | Unpacked base snapshot moves into `SHARED SIZE` once multiple images share it; content blobs remain accounted per image in `UNIQUE SIZE` |
| **`docker history` Top Layer `SIZE`** | `8.47 MB` | `8.47 MB` | `73.7 kB` | `73.7 kB` | Unpacked filesystem/snapshot estimate (`73.7 kB` for **both** incompressible and zero-filled 64 KiB files, masking compression ratios!) |
| **Compressed Layer Blob (`blobs/sha256/*`)** | `3,630,321` B | `3,630,321` B | `65,749` B *(gzip)* | `206` B *(gzip)* | Actual compressed registry transfer payload (diverges sharply by compressibility!) |

**Three Essential Storage Accounting Rules:**

1. **Do Not Sum `UNIQUE SIZE` Across Images to Estimate Free Space:** Under `io.containerd.snapshotter.v1`, shared unpacked snapshots (`8.471 MB`) move to `SHARED SIZE`, yet shared compressed base content blobs (`~3.63 MB`) still appeared in each child image's `UNIQUE SIZE`. Furthermore, `docker rmi` removes image tags/references without freeing BuildKit's separate build cache (`1.178 GB` in `docker system df -v`), and sparse files or CoW overlay blocks behave differently on the host filesystem (`df`).
2. **Container Writable Layers Are Separate (`docker ps -s` / `docker diff`):** Writing `65,536` bytes inside a running container added `73.7 kB` to that container's writable layer (`docker system df -v` Containers `SIZE`, and `docker ps -s` `73.7kB (virtual 8.71MB)`), without altering any source image layer.
3. **Never Infer Physical Disk Consumption from Logical Numbers:** Always verify actual free host space with `df` rather than adding `docker history` or `docker image ls` columns.

### 5.4 Registry-Side Inspection (`docker manifest inspect` & `docker buildx imagetools inspect`)

Before pulling an image locally—or when auditing multi-platform indexes without downloading gigabytes of layer blobs—query the registry directly:

```bash
# Inspect raw multi-architecture OCI Index JSON from the registry (no local pull)
docker manifest inspect alpine:3.20@sha256:d9e853e87e55526f6b2917df91a2115c36dd7c696a35be12163d44e6e2a4b6bc

# Human-readable view listing every platform manifest, annotation, and attestation manifest
docker buildx imagetools inspect alpine:3.20@sha256:d9e853e87e55526f6b2917df91a2115c36dd7c696a35be12163d44e6e2a4b6bc

# Exact raw index JSON bytes matching blobs/sha256/d9e853... (9,226 bytes)
docker buildx imagetools inspect --raw alpine:3.20@sha256:d9e853e87e55526f6b2917df91a2115c36dd7c696a35be12163d44e6e2a4b6bc
```

Empirical verification against the pinned `alpine:3.20` digest confirmed both commands query the registry read-only without pulling layers, returning all architecture entries (`linux/amd64`, `linux/arm/v6`, `linux/arm64`, `linux/ppc64le`, `linux/riscv64`, `linux/s390x`, etc.) along with each platform's paired `attestation-manifest`. Note that both commands require registry connectivity and read access (unpushed local-only tags cannot be queried via `docker manifest inspect`).

### 5.5 Security Boundaries: What Image Inspection Never Proves

Image inspection is a **structural and configuration verification step**, not a complete security assurance control:

| Security Control | Answered by `inspect` / `history` / `save`? | Why Not / Required Dedicated Tooling |
| :--- | :--- | :--- |
| **Vulnerability (CVE) Absence** | **No** | Config JSON and layer tar paths do not map installed OS/language packages to CVE advisories; use a vulnerability scanner (Trivy, Grype, Docker Scout) |
| **Universal Secret Absence** | **No** *(scoped only)* | Checking `.Config.Env`, `.Config.Labels`, `docker history`, and specific inspected layer paths only proves absence *in those inspected fields/members*; secrets can hide in binaries, compiled artifacts, or uninspected files—use dedicated secret scanners + `RUN --mount=type=secret` ([Chapter 05](05-run-instruction.md)) |
| **SBOM Completeness** | **No** | Layer paths lack normalized package coordinates (PURLs/CPEs); inspect attached `spdx.dev/Document` attestations or generate an SBOM (Syft) |
| **Image Authenticity & Signatures** | **No** | Self-declared `LABEL` strings or local `.Id` digests do not prove who built an image; verify cryptographic signatures (Cosign / Docker Content Trust / Notation) |
| **Supply-Chain & Provenance Integrity** | **No** | Inspecting an `attestation-manifest` shows its JSON structure, not cryptographic verification against trusted builder keys; verify SLSA provenance with Buildx/Cosign policies ([Chapter 23](23-container-security.md)) |
| **Runtime Security Posture** | **No** | Image defaults (`User`, `ExposedPorts`) can be overridden by `docker run --privileged`, `--user 0`, host mounts, or orchestrator `SecurityContext` ([Chapter 23](23-container-security.md)) |

---

## 6. Hands-on Engineering Laboratories

All four laboratories run independently under `bash -euo pipefail`, pin cached `alpine:3.20@sha256:d9e853e87e55526f6b2917df91a2115c36dd7c696a35be12163d44e6e2a4b6bc` and `# syntax=docker/dockerfile:1.20@sha256:26147acbda4f14c5add9946e2fd2ed543fc402884fd75146bd342a7f6271dc1d`, enforce the `>= 2.5 GiB` root filesystem floor and `/tmp` tmpfs headroom before archive operations, isolate small synthetic fixtures under `/tmp`, explicitly clean up every chapter-owned container, anonymous volume, image, and temp directory before printing `CH19_LAB*_PASS`, preserve original failure exit codes, and propagate cleanup failures.

### Lab 1 — Image Configuration and Metadata Inspection

**Goal:** Build a synthetic image exercising `ENV`, `WORKDIR`, `USER`, `LABEL`, `EXPOSE`, `VOLUME`, `STOPSIGNAL`, `SHELL`, `ENTRYPOINT`, `CMD`, and `HEALTHCHECK`, plus a derived reset image (`ENTRYPOINT []`, `CMD []`, `HEALTHCHECK NONE`, `USER ""`); verify normalized `docker image inspect` and `docker inspect --type=image` outputs alongside Go templates and `jq`, compare against raw OCI `config` JSON, create a container with runtime overrides (capturing and removing its anonymous `VOLUME`), and prove runtime overrides leave the source image immutable.

```bash
#!/usr/bin/env bash
set -euo pipefail
RUN_ID="lab1-$(date +%s)-$$"
LAB_DIR=$(mktemp -d "/tmp/ch19-run-${RUN_ID}-XXXXXX")
CTX_DIR="$LAB_DIR/ctx"
LOG_DIR="$LAB_DIR/logs"
mkdir -p "$CTX_DIR" "$LOG_DIR"

BASE_IMG="alpine:3.20@sha256:d9e853e87e55526f6b2917df91a2115c36dd7c696a35be12163d44e6e2a4b6bc"
SYNTAX_LINE="# syntax=docker/dockerfile:1.20@sha256:26147acbda4f14c5add9946e2fd2ed543fc402884fd75146bd342a7f6271dc1d"
IMG_CFG="ch19-lab1-${RUN_ID}:cfg"
IMG_RST="ch19-lab1-${RUN_ID}:rst"
CTN_OVR="ch19-lab1-${RUN_ID}-ctn"
CLEANUP_DONE=0

cleanup() {
  local cleanup_err=0
  cd /tmp || true
  if docker inspect "$CTN_OVR" >/dev/null 2>&1; then
    local ctn_vols=""
    ctn_vols=$(docker inspect -f '{{range .Mounts}}{{if eq .Type "volume"}}{{.Name}} {{end}}{{end}}' "$CTN_OVR" 2>/dev/null || true)
    if ! docker rm -f -v "$CTN_OVR" >/dev/null 2>&1; then
      echo "CLEANUP_WARN: failed rm $CTN_OVR" >&2
      cleanup_err=1
    fi
    for v in $ctn_vols; do
      if docker volume inspect "$v" >/dev/null 2>&1; then
        docker volume rm "$v" >/dev/null || { echo "CLEANUP_WARN: failed volume rm $v" >&2; cleanup_err=1; }
      fi
    done
  fi
  for img in "$IMG_RST" "$IMG_CFG"; do
    if docker image inspect "$img" >/dev/null 2>&1; then
      docker rmi "$img" >/dev/null || { echo "CLEANUP_WARN: failed rmi $img" >&2; cleanup_err=1; }
    fi
  done
  if [ -n "${LAB_DIR:-}" ] && [ -e "$LAB_DIR" ]; then
    rm -rf "$LAB_DIR" || { echo "CLEANUP_WARN: failed rm -rf $LAB_DIR" >&2; cleanup_err=1; }
  fi
  CLEANUP_DONE=1
  return "$cleanup_err"
}

on_exit() {
  local rc=$? cleanup_rc=0
  if [ "$CLEANUP_DONE" -eq 0 ]; then
    cleanup || cleanup_rc=$?
  fi
  if [ "$rc" -ne 0 ]; then
    exit "$rc"
  fi
  if [ "$cleanup_rc" -ne 0 ]; then
    exit "$cleanup_rc"
  fi
}
trap on_exit EXIT

AVAIL_ROOT=$(df -B1 --output=avail / | tail -n 1 | tr -d ' ')
[ "$AVAIL_ROOT" -ge 2684354560 ] || { echo "ABORT: / below 2.5 GiB ($AVAIL_ROOT)" >&2; exit 1; }
AVAIL_TMP=$(df -B1 --output=avail /tmp | tail -n 1 | tr -d ' ')
[ "$AVAIL_TMP" -ge 104857600 ] || { echo "ABORT: /tmp below 100 MiB ($AVAIL_TMP)" >&2; exit 1; }

cat > "$CTX_DIR/Dockerfile.cfg" <<EOF
${SYNTAX_LINE}
FROM ${BASE_IMG}
ENV APP_MODE=prod APP_PORT=8080
WORKDIR /srv/app
USER 10001:10001
LABEL org.opencontainers.image.title="lab1-svc" com.example.run="${RUN_ID}"
EXPOSE 8080/tcp 9090/udp
VOLUME ["/var/lib/lab1"]
STOPSIGNAL SIGTERM
SHELL ["/bin/sh", "-eu", "-c"]
HEALTHCHECK --interval=10s --timeout=2s --start-period=5s --retries=2 CMD ["true"]
ENTRYPOINT ["/bin/sh", "-c"]
CMD ["echo ok"]
EOF

cat > "$CTX_DIR/Dockerfile.rst" <<EOF
${SYNTAX_LINE}
FROM ${IMG_CFG}
ENTRYPOINT []
CMD []
HEALTHCHECK NONE
USER ""
EOF

docker build --no-cache -f "$CTX_DIR/Dockerfile.cfg" -t "$IMG_CFG" "$CTX_DIR" > "$LOG_DIR/cfg.log" 2>&1
docker build --no-cache -f "$CTX_DIR/Dockerfile.rst" -t "$IMG_RST" "$CTX_DIR" > "$LOG_DIR/rst.log" 2>&1

# 1. Verify docker image inspect vs docker inspect --type=image equality
INS_A=$(docker image inspect "$IMG_CFG")
INS_B=$(docker inspect --type=image "$IMG_CFG")
[ "$INS_A" = "$INS_B" ]

# 2. Check normalized Go-template outputs for omitted/null/empty vs explicit values
[ "$(docker image inspect -f '{{json .Config.User}}|{{json .Config.Labels}}|{{json .Config.Healthcheck}}|{{json .Config.Shell}}' "$BASE_IMG")" = '""|null|null|null' ]
[ "$(docker image inspect -f '{{json .Config.User}}|{{json .Config.Entrypoint}}|{{json .Config.Cmd}}|{{json .Config.Healthcheck}}' "$IMG_RST")" = '""|null|null|{"Test":["NONE"]}' ]
[ "$(docker image inspect -f '{{index .Config.Labels "com.example.run"}}' "$IMG_CFG")" = "$RUN_ID" ]

# 3. Validate OCI vs Docker extension fields with jq
printf '%s\n' "$INS_A" | jq -e --arg rid "$RUN_ID" '
  .[0] as $i
  | $i.Os == "linux"
  and $i.Architecture == "amd64"
  and $i.Config.User == "10001:10001"
  and $i.Config.WorkingDir == "/srv/app"
  and ($i.Config.Env | index("APP_MODE=prod")) != null
  and ($i.Config.ExposedPorts | keys | sort) == ["8080/tcp", "9090/udp"]
  and ($i.Config.Volumes | keys) == ["/var/lib/lab1"]
  and $i.Config.StopSignal == "SIGTERM"
  and $i.Config.Shell == ["/bin/sh", "-eu", "-c"]
  and $i.Config.Entrypoint == ["/bin/sh", "-c"]
  and $i.Config.Cmd == ["echo ok"]
  and $i.Config.Healthcheck.Interval == 10000000000
  and $i.Config.Healthcheck.Retries == 2
  and $i.Config.Labels["com.example.run"] == $rid
  and ($i.RootFS.Layers | length) >= 2
  and ($i.RepoTags | length) >= 1
  and ($i.RepoDigests | length) >= 1
  and ($i.Descriptor.digest | startswith("sha256:"))
' > /dev/null

# 4. Save IMG_CFG briefly to compare raw OCI config JSON vs normalized inspect JSON
docker save "$IMG_CFG" -o "$LAB_DIR/cfg.tar"
python3 - "$LAB_DIR/cfg.tar" "$INS_A" <<'PY'
import json, sys, tarfile
tf = tarfile.open(sys.argv[1], "r")
m_arr = json.loads(tf.extractfile("manifest.json").read())
raw_cfg = json.loads(tf.extractfile(m_arr[0]["Config"]).read())
ins = json.loads(sys.argv[2])[0]
assert raw_cfg["config"]["Healthcheck"]["Timeout"] == 2000000000
assert raw_cfg["config"]["Shell"] == ["/bin/sh", "-eu", "-c"]
assert raw_cfg["rootfs"]["diff_ids"] == ins["RootFS"]["Layers"]
assert "history" in raw_cfg and "History" not in ins
PY
rm -f "$LAB_DIR/cfg.tar"

# 5. Create container with runtime overrides (allocating anonymous volume for /var/lib/lab1)
ORIG_IMG_ID=$(docker image inspect -f '{{.Id}}' "$IMG_CFG")
ORIG_IMG_CFG=$(docker image inspect -f '{{json .Config}}' "$IMG_CFG")

docker create --name "$CTN_OVR" \
  --user 20002:20002 \
  -e APP_MODE=staging \
  --workdir /tmp \
  --entrypoint /bin/echo \
  --expose 9999/tcp \
  --stop-signal SIGINT \
  --no-healthcheck \
  "$IMG_CFG" "runtime_arg_${RUN_ID}" > /dev/null

CTN_JSON=$(docker inspect "$CTN_OVR")
printf '%s\n' "$CTN_JSON" | jq -e --arg rid "$RUN_ID" '
  .[0] as $c
  | $c.Path == "/bin/echo"
  and $c.Args == [("runtime_arg_" + $rid)]
  and $c.Config.User == "20002:20002"
  and $c.Config.WorkingDir == "/tmp"
  and $c.Config.StopSignal == "SIGINT"
  and $c.Config.Healthcheck.Test == ["NONE"]
  and ($c.Config.ExposedPorts | has("9999/tcp"))
  and ($c.Config.ExposedPorts | has("8080/tcp"))
  and ($c.Config.Env | index("APP_MODE=staging")) != null
  and (($c.Mounts | map(select(.Type == "volume" and .Destination == "/var/lib/lab1")) | length) == 1)
' > /dev/null

# Source image must remain completely unchanged
[ "$(docker image inspect -f '{{.Id}}' "$IMG_CFG")" = "$ORIG_IMG_ID" ]
[ "$(docker image inspect -f '{{json .Config}}' "$IMG_CFG")" = "$ORIG_IMG_CFG" ]

if ! cleanup; then
  echo "ERROR: Lab 1 cleanup failed" >&2
  exit 1
fi

echo "CH19_LAB1_PASS"
```

**Expected Output:** `CH19_LAB1_PASS`, proving `docker image inspect` equals `docker inspect --type=image`, verifying `null`/`""`/omitted/inherited/reset fields, contrasting raw OCI config vs. normalized API inspect output, and confirming container runtime overrides and anonymous volume allocation never mutate the source image.

---

### Lab 2 — Image Identity, OCI Objects, and Digests

**Goal:** Build controlled variants across identical cached rebuilds, `--provenance=false`, multiple tags (`docker tag`), metadata-only changes (`LABEL`), and filesystem changes (`COPY`); inspect `.Id`, `.Descriptor`, `.RepoTags`, `.RepoDigests`, and `.RootFS.Layers`; inspect `docker save` archives dynamically; compute exact SHA-256 digests directly from raw blob bytes for outer indexes, manifests, configs, compressed layers, decompressed `DiffID`s (detecting layer media type before decompression), and recursive `ChainID`s.

```bash
#!/usr/bin/env bash
set -euo pipefail
RUN_ID="lab2-$(date +%s)-$$"
LAB_DIR=$(mktemp -d "/tmp/ch19-run-${RUN_ID}-XXXXXX")
CTX_DIR="$LAB_DIR/ctx"
LOG_DIR="$LAB_DIR/logs"
mkdir -p "$CTX_DIR" "$LOG_DIR"

BASE_IMG="alpine:3.20@sha256:d9e853e87e55526f6b2917df91a2115c36dd7c696a35be12163d44e6e2a4b6bc"
SYNTAX_LINE="# syntax=docker/dockerfile:1.20@sha256:26147acbda4f14c5add9946e2fd2ed543fc402884fd75146bd342a7f6271dc1d"

IMG_V1="ch19-lab2-${RUN_ID}:v1"
IMG_V1_ALIAS="ch19-lab2-${RUN_ID}:alias"
IMG_V1R="ch19-lab2-${RUN_ID}:v1r"
IMG_NP="ch19-lab2-${RUN_ID}:noprov"
IMG_META="ch19-lab2-${RUN_ID}:meta"
IMG_FS="ch19-lab2-${RUN_ID}:fs"
CLEANUP_DONE=0

cleanup() {
  local cleanup_err=0
  cd /tmp || true
  for img in "$IMG_V1_ALIAS" "$IMG_V1" "$IMG_V1R" "$IMG_NP" "$IMG_META" "$IMG_FS"; do
    if docker image inspect "$img" >/dev/null 2>&1; then
      docker rmi "$img" >/dev/null || { echo "CLEANUP_WARN: failed rmi $img" >&2; cleanup_err=1; }
    fi
  done
  if [ -n "${LAB_DIR:-}" ] && [ -e "$LAB_DIR" ]; then
    rm -rf "$LAB_DIR" || { echo "CLEANUP_WARN: failed rm -rf $LAB_DIR" >&2; cleanup_err=1; }
  fi
  CLEANUP_DONE=1
  return "$cleanup_err"
}

on_exit() {
  local rc=$? cleanup_rc=0
  if [ "$CLEANUP_DONE" -eq 0 ]; then
    cleanup || cleanup_rc=$?
  fi
  if [ "$rc" -ne 0 ]; then
    exit "$rc"
  fi
  if [ "$cleanup_rc" -ne 0 ]; then
    exit "$cleanup_rc"
  fi
}
trap on_exit EXIT

AVAIL_ROOT=$(df -B1 --output=avail / | tail -n 1 | tr -d ' ')
[ "$AVAIL_ROOT" -ge 2684354560 ] || { echo "ABORT: / below 2.5 GiB ($AVAIL_ROOT)" >&2; exit 1; }
AVAIL_TMP=$(df -B1 --output=avail /tmp | tail -n 1 | tr -d ' ')
[ "$AVAIL_TMP" -ge 104857600 ] || { echo "ABORT: /tmp below 100 MiB ($AVAIL_TMP)" >&2; exit 1; }

printf 'seed_%s\n' "$RUN_ID" > "$CTX_DIR/a.txt"
printf 'extra_%s\n' "$RUN_ID" > "$CTX_DIR/b.txt"

cat > "$CTX_DIR/Df.v1" <<EOF
${SYNTAX_LINE}
FROM ${BASE_IMG}
COPY a.txt /opt/a.txt
LABEL com.example.ver="1"
EOF

cat > "$CTX_DIR/Df.meta" <<EOF
${SYNTAX_LINE}
FROM ${BASE_IMG}
COPY a.txt /opt/a.txt
LABEL com.example.ver="2"
EOF

cat > "$CTX_DIR/Df.fs" <<EOF
${SYNTAX_LINE}
FROM ${BASE_IMG}
COPY a.txt /opt/a.txt
COPY b.txt /opt/b.txt
LABEL com.example.ver="1"
EOF

docker build -f "$CTX_DIR/Df.v1" -t "$IMG_V1" "$CTX_DIR" > "$LOG_DIR/v1.log" 2>&1
docker tag "$IMG_V1" "$IMG_V1_ALIAS"
sleep 1
docker build -f "$CTX_DIR/Df.v1" -t "$IMG_V1R" "$CTX_DIR" > "$LOG_DIR/v1r.log" 2>&1
docker build --provenance=false -f "$CTX_DIR/Df.v1" -t "$IMG_NP" "$CTX_DIR" > "$LOG_DIR/np.log" 2>&1
docker build -f "$CTX_DIR/Df.meta" -t "$IMG_META" "$CTX_DIR" > "$LOG_DIR/meta.log" 2>&1
docker build -f "$CTX_DIR/Df.fs" -t "$IMG_FS" "$CTX_DIR" > "$LOG_DIR/fs.log" 2>&1

# Multi-tag shares exact same .Id and includes both RepoTags
[ "$(docker image inspect -f '{{.Id}}' "$IMG_V1")" = "$(docker image inspect -f '{{.Id}}' "$IMG_V1_ALIAS")" ]
docker image inspect -f '{{json .RepoTags}}' "$IMG_V1" | jq -e --arg a "$IMG_V1" --arg b "$IMG_V1_ALIAS" 'index($a) != null and index($b) != null' > /dev/null

docker save "$IMG_V1" -o "$LAB_DIR/v1.tar"
docker save "$IMG_V1R" -o "$LAB_DIR/v1r.tar"
docker save "$IMG_NP" -o "$LAB_DIR/np.tar"
docker save "$IMG_META" -o "$LAB_DIR/meta.tar"
docker save "$IMG_FS" -o "$LAB_DIR/fs.tar"

python3 - "$LAB_DIR" "$IMG_V1" "$IMG_V1R" "$IMG_NP" "$IMG_META" "$IMG_FS" <<'PY'
import gzip, hashlib, json, os, subprocess, sys, tarfile

lab_dir = sys.argv[1]
refs = {
    "v1": (os.path.join(lab_dir, "v1.tar"), sys.argv[2]),
    "v1r": (os.path.join(lab_dir, "v1r.tar"), sys.argv[3]),
    "np": (os.path.join(lab_dir, "np.tar"), sys.argv[4]),
    "meta": (os.path.join(lab_dir, "meta.tar"), sys.argv[5]),
    "fs": (os.path.join(lab_dir, "fs.tar"), sys.argv[6]),
}

def sha256_pref(raw):
    return "sha256:" + hashlib.sha256(raw).hexdigest()

def inspect_img(ref):
    out = subprocess.check_output(["docker", "image", "inspect", ref], text=True)
    return json.loads(out)[0]

def analyze_save(tar_path, ref):
    ins = inspect_img(ref)
    tf = tarfile.open(tar_path, "r")
    names = {m.name for m in tf.getmembers()}
    assert "index.json" in names, f"Expected index.json in {tar_path}"
    idx_raw = tf.extractfile("index.json").read()
    idx = json.loads(idx_raw)
    top_desc = idx["manifests"][0]
    top_dig = top_desc["digest"]
    # Verify index.json wrapper is NOT the loaded image ID
    assert sha256_pref(idx_raw) != ins["Id"], "Archive index.json hash unexpectedly matched loaded .Id"
    assert top_dig == ins["Id"], f"Top descriptor {top_dig} != .Id {ins['Id']}"
    assert top_dig == ins["Descriptor"]["digest"], "Descriptor.digest != .Id"

    top_raw = tf.extractfile("blobs/sha256/" + top_dig.split(":")[1]).read()
    assert sha256_pref(top_raw) == top_dig
    top_obj = json.loads(top_raw)

    att_dig = None
    if "manifests" in top_obj:
        # OCI Index containing platform manifest + optional attestation manifest
        plat_descs = [m for m in top_obj["manifests"] if m.get("platform", {}).get("os") == "linux" and m.get("platform", {}).get("architecture") == "amd64"]
        assert len(plat_descs) == 1, top_obj
        plat_dig = plat_descs[0]["digest"]
        att_descs = [m for m in top_obj["manifests"] if m.get("annotations", {}).get("vnd.docker.reference.type") == "attestation-manifest"]
        if att_descs:
            att_dig = att_descs[0]["digest"]
            att_raw = tf.extractfile("blobs/sha256/" + att_dig.split(":")[1]).read()
            assert sha256_pref(att_raw) == att_dig
        plat_raw = tf.extractfile("blobs/sha256/" + plat_dig.split(":")[1]).read()
        assert sha256_pref(plat_raw) == plat_dig
        plat_obj = json.loads(plat_raw)
    else:
        # Direct single-platform manifest (e.g., --provenance=false)
        plat_dig = top_dig
        plat_obj = top_obj

    cfg_dig = plat_obj["config"]["digest"]
    assert cfg_dig != ins["Id"], f"On containerd store expected .Id ({ins['Id']}) != config.digest ({cfg_dig})"
    cfg_raw = tf.extractfile("blobs/sha256/" + cfg_dig.split(":")[1]).read()
    assert sha256_pref(cfg_raw) == cfg_dig
    cfg_obj = json.loads(cfg_raw)

    # Verify each layer compressed digest, media-type decompression, DiffID, and ChainID
    comp_digests = []
    calc_diffs = []
    for ldesc in plat_obj["layers"]:
        ldig = ldesc["digest"]
        mt = ldesc.get("mediaType", "")
        lraw = tf.extractfile("blobs/sha256/" + ldig.split(":")[1]).read()
        assert sha256_pref(lraw) == ldig
        assert len(lraw) == ldesc["size"]
        if "gzip" in mt:
            uncomp = gzip.decompress(lraw)
        elif mt.endswith(".tar"):
            uncomp = lraw
        else:
            raise AssertionError(f"Unsupported layer mediaType in lab: {mt}")
        comp_digests.append(ldig)
        calc_diffs.append(sha256_pref(uncomp))

    assert calc_diffs == cfg_obj["rootfs"]["diff_ids"] == ins["RootFS"]["Layers"]

    chains = []
    for i, d in enumerate(calc_diffs):
        if i == 0:
            chains.append(d)
        else:
            chains.append(sha256_pref((chains[-1] + " " + d).encode("utf-8")))

    return {
        "id": ins["Id"],
        "outer_mt": ins["Descriptor"]["mediaType"],
        "plat_dig": plat_dig,
        "att_dig": att_dig,
        "cfg_dig": cfg_dig,
        "comp": comp_digests,
        "diffs": calc_diffs,
        "chains": chains,
    }

res = {k: analyze_save(*v) for k, v in refs.items()}

# 1. Default builds emitted OCI Index + attestation; --provenance=false emitted single manifest
assert res["v1"]["outer_mt"] == "application/vnd.oci.image.index.v1+json" and res["v1"]["att_dig"] is not None
assert res["np"]["outer_mt"] == "application/vnd.docker.distribution.manifest.v2+json" and res["np"]["att_dig"] is None
assert res["np"]["id"] == res["np"]["plat_dig"] != res["np"]["cfg_dig"]

# 2. Cached repeat build shares config, platform manifest, DiffIDs, and ChainIDs regardless of outer attestation/ID
assert res["v1"]["cfg_dig"] == res["v1r"]["cfg_dig"]
assert res["v1"]["plat_dig"] == res["v1r"]["plat_dig"]
assert res["v1"]["diffs"] == res["v1r"]["diffs"]
assert res["v1"]["chains"] == res["v1r"]["chains"]

# 3. Metadata-only change alters config & platform manifest while keeping DiffIDs, ChainIDs, and observed gzip layer blobs equal
assert res["meta"]["cfg_dig"] != res["v1"]["cfg_dig"]
assert res["meta"]["plat_dig"] != res["v1"]["plat_dig"]
assert res["meta"]["diffs"] == res["v1"]["diffs"]
assert res["meta"]["chains"] == res["v1"]["chains"]
assert res["meta"]["comp"] == res["v1"]["comp"]

# 4. Filesystem change adds a DiffID, new ChainID, new config & manifest while preserving shared lower ChainIDs
assert len(res["fs"]["diffs"]) == len(res["v1"]["diffs"]) + 1
assert res["fs"]["chains"][:-1] == res["v1"]["chains"]
assert res["fs"]["chains"][-1] != res["v1"]["chains"][-1]
assert res["fs"]["cfg_dig"] != res["v1"]["cfg_dig"]
PY

rm -f "$LAB_DIR"/*.tar

if ! cleanup; then
  echo "ERROR: Lab 2 cleanup failed" >&2
  exit 1
fi

echo "CH19_LAB2_PASS"
```

**Expected Output:** `CH19_LAB2_PASS`, validating byte-accurate SHA-256 hashes across outer index, platform manifest, config JSON, compressed layer blobs, decompressed `DiffID`s, and recursive `ChainID`s, confirming `.Id != config.digest` even under `--provenance=false`, and verifying metadata-only vs. filesystem mutations.

---

### Lab 3 — Image History, Layer Forensics, and Whiteouts

**Goal:** Copy a synthetic credential file and directory into an image, interleave metadata-only instructions and `RUN true`, delete the synthetic credential in a later `RUN rm` layer, inspect `docker image history --no-trunc` vs. `RootFS.Layers`, inspect `docker save` tar members selectively with Python `tarfile` without extracting untrusted members to disk, and contrast `docker save` with `docker container export`.

```bash
#!/usr/bin/env bash
set -euo pipefail
RUN_ID="lab3-$(date +%s)-$$"
LAB_DIR=$(mktemp -d "/tmp/ch19-run-${RUN_ID}-XXXXXX")
CTX_DIR="$LAB_DIR/ctx"
LOG_DIR="$LAB_DIR/logs"
mkdir -p "$CTX_DIR" "$LOG_DIR"

BASE_IMG="alpine:3.20@sha256:d9e853e87e55526f6b2917df91a2115c36dd7c696a35be12163d44e6e2a4b6bc"
SYNTAX_LINE="# syntax=docker/dockerfile:1.20@sha256:26147acbda4f14c5add9946e2fd2ed543fc402884fd75146bd342a7f6271dc1d"
IMG_FOR="ch19-lab3-${RUN_ID}:forensics"
CTN_EXP="ch19-lab3-${RUN_ID}-exp"
CLEANUP_DONE=0

cleanup() {
  local cleanup_err=0
  cd /tmp || true
  if docker inspect "$CTN_EXP" >/dev/null 2>&1; then
    local ctn_vols=""
    ctn_vols=$(docker inspect -f '{{range .Mounts}}{{if eq .Type "volume"}}{{.Name}} {{end}}{{end}}' "$CTN_EXP" 2>/dev/null || true)
    if ! docker rm -f -v "$CTN_EXP" >/dev/null 2>&1; then
      echo "CLEANUP_WARN: failed rm $CTN_EXP" >&2
      cleanup_err=1
    fi
    for v in $ctn_vols; do
      if docker volume inspect "$v" >/dev/null 2>&1; then
        docker volume rm "$v" >/dev/null || { echo "CLEANUP_WARN: failed volume rm $v" >&2; cleanup_err=1; }
      fi
    done
  fi
  if docker image inspect "$IMG_FOR" >/dev/null 2>&1; then
    docker rmi "$IMG_FOR" >/dev/null || { echo "CLEANUP_WARN: failed rmi $IMG_FOR" >&2; cleanup_err=1; }
  fi
  if [ -n "${LAB_DIR:-}" ] && [ -e "$LAB_DIR" ]; then
    rm -rf "$LAB_DIR" || { echo "CLEANUP_WARN: failed rm -rf $LAB_DIR" >&2; cleanup_err=1; }
  fi
  CLEANUP_DONE=1
  return "$cleanup_err"
}

on_exit() {
  local rc=$? cleanup_rc=0
  if [ "$CLEANUP_DONE" -eq 0 ]; then
    cleanup || cleanup_rc=$?
  fi
  if [ "$rc" -ne 0 ]; then
    exit "$rc"
  fi
  if [ "$cleanup_rc" -ne 0 ]; then
    exit "$cleanup_rc"
  fi
}
trap on_exit EXIT

AVAIL_ROOT=$(df -B1 --output=avail / | tail -n 1 | tr -d ' ')
[ "$AVAIL_ROOT" -ge 2684354560 ] || { echo "ABORT: / below 2.5 GiB ($AVAIL_ROOT)" >&2; exit 1; }
AVAIL_TMP=$(df -B1 --output=avail /tmp | tail -n 1 | tr -d ' ')
[ "$AVAIL_TMP" -ge 104857600 ] || { echo "ABORT: /tmp below 100 MiB ($AVAIL_TMP)" >&2; exit 1; }

printf 'SYNTH_CREDENTIAL_NONREAL=%s\n' "$RUN_ID" > "$CTX_DIR/synth_cred.txt"
printf 'PUBLIC_DATA_%s\n' "$RUN_ID" > "$CTX_DIR/public.txt"

cat > "$CTX_DIR/Dockerfile" <<EOF
${SYNTAX_LINE}
FROM ${BASE_IMG}
WORKDIR /app
VOLUME ["/data_vol"]
COPY synth_cred.txt /app/synth_cred.txt
COPY public.txt /app/public.txt
LABEL com.example.phase="forensics"
ENV APP_TAG="demo_${RUN_ID}"
RUN true
RUN rm -f /app/synth_cred.txt
CMD ["/bin/sh", "-c", "sleep 2"]
EOF

docker build --no-cache -f "$CTX_DIR/Dockerfile" -t "$IMG_FOR" "$CTX_DIR" > "$LOG_DIR/build.log" 2>&1

# 1. Final container view: deleted file is absent
docker run --rm "$IMG_FOR" sh -eu -c '
  test ! -e /app/synth_cred.txt
  test -f /app/public.txt
'

# 2. Compare docker history --no-trunc count vs RootFS.Layers count
docker image history --no-trunc "$IMG_FOR" > "$LOG_DIR/history.txt"
HIST_COUNT=$(docker image history --no-trunc --format '{{.CreatedBy}}' "$IMG_FOR" | wc -l)
LAYER_COUNT=$(docker image inspect -f '{{len .RootFS.Layers}}' "$IMG_FOR")
[ "$HIST_COUNT" -gt "$LAYER_COUNT" ]
grep -qF "LABEL com.example.phase=forensics" "$LOG_DIR/history.txt"

# 3. Export image save and container export; inspect both safely via tarfile without extracting
docker save "$IMG_FOR" -o "$LAB_DIR/image_save.tar"
docker create --name "$CTN_EXP" "$IMG_FOR" > /dev/null
docker export "$CTN_EXP" -o "$LAB_DIR/container_export.tar"

python3 - "$LAB_DIR/image_save.tar" "$LAB_DIR/container_export.tar" "$RUN_ID" "$HIST_COUNT" "$LAYER_COUNT" <<'PY'
import gzip, io, json, sys, tarfile

save_tar, exp_tar, rid, hist_cnt, layer_cnt = sys.argv[1], sys.argv[2], sys.argv[3], int(sys.argv[4]), int(sys.argv[5])

# Inspect docker save selectively in memory
stf = tarfile.open(save_tar, "r")
m_arr = json.loads(stf.extractfile("manifest.json").read())
manifest = m_arr[0]
cfg = json.loads(stf.extractfile(manifest["Config"]).read())

assert len(cfg["history"]) == hist_cnt
assert len(cfg["rootfs"]["diff_ids"]) == len(manifest["Layers"]) == layer_cnt
empty_entries = [h for h in cfg["history"] if h.get("empty_layer") is True]
assert len(empty_entries) == hist_cnt - layer_cnt

found_cred_bytes = False
found_whiteout = False
for lpath in manifest["Layers"]:
    raw = stf.extractfile(lpath).read()
    uncomp = gzip.decompress(raw) if raw[:2] == b"\x1f\x8b" else raw
    ltf = tarfile.open(fileobj=io.BytesIO(uncomp), mode="r")
    for mem in ltf.getmembers():
        if mem.name.removeprefix("./") == "app/synth_cred.txt":
            payload = ltf.extractfile(mem).read().decode("utf-8")
            assert f"SYNTH_CREDENTIAL_NONREAL={rid}" in payload
            found_cred_bytes = True
        if mem.name.removeprefix("./") == "app/.wh.synth_cred.txt":
            found_whiteout = True

assert found_cred_bytes, "Expected synthetic credential retained in historical layer"
assert found_whiteout, "Expected OCI whiteout marker app/.wh.synth_cred.txt in deleting layer"

# Inspect docker container export selectively
etf = tarfile.open(exp_tar, "r")
exp_names = {m.name.removeprefix("./") for m in etf.getmembers()}
assert "manifest.json" not in exp_names and "index.json" not in exp_names
assert not any(n.startswith("blobs/sha256/") for n in exp_names)
assert ".dockerenv" in exp_names
assert "app/public.txt" in exp_names
assert "app/synth_cred.txt" not in exp_names
assert not any(".wh." in n for n in exp_names)
PY

rm -f "$LAB_DIR/image_save.tar" "$LAB_DIR/container_export.tar"

if ! cleanup; then
  echo "ERROR: Lab 3 cleanup failed" >&2
  exit 1
fi

echo "CH19_LAB3_PASS"
```

**Expected Output:** `CH19_LAB3_PASS`, confirming deleted files disappear from the runtime container and `docker export` while remaining readable inside retained `docker save` layer blobs alongside `.wh.*` whiteouts, and demonstrating non-1:1 correspondence between `docker history` and `RootFS.Layers`.

---

### Lab 4 — Storage Accounting and Diagnostic Inspection

**Goal:** Build two image variants sharing a base plus common intermediate layer and diverging on synthetic `64 KiB` incompressible vs. zero-filled payloads, plus a container adding `64 KiB` to its writable layer; compare `docker history`, `docker image inspect .Size`, `docker image ls`, `docker system df -v`, `docker ps -s`, and compressed vs. uncompressed archive layer sizes; and implement automated diagnostic checks verifying non-root `User`, expected `Architecture`/`Os`, `Entrypoint`/`Cmd`, and detecting synthetic credentials in metadata or retained historical layers.

```bash
#!/usr/bin/env bash
set -euo pipefail
RUN_ID="lab4-$(date +%s)-$$"
LAB_DIR=$(mktemp -d "/tmp/ch19-run-${RUN_ID}-XXXXXX")
CTX_DIR="$LAB_DIR/ctx"
LOG_DIR="$LAB_DIR/logs"
mkdir -p "$CTX_DIR" "$LOG_DIR"

BASE_IMG="alpine:3.20@sha256:d9e853e87e55526f6b2917df91a2115c36dd7c696a35be12163d44e6e2a4b6bc"
SYNTAX_LINE="# syntax=docker/dockerfile:1.20@sha256:26147acbda4f14c5add9946e2fd2ed543fc402884fd75146bd342a7f6271dc1d"

IMG_SHARED="ch19-lab4-${RUN_ID}:shared"
IMG_INCOMP="ch19-lab4-${RUN_ID}:incomp"
IMG_ZEROS="ch19-lab4-${RUN_ID}:zeros"
IMG_LEAK="ch19-lab4-${RUN_ID}:leak"
CTN_RW="ch19-lab4-${RUN_ID}-rw"
CLEANUP_DONE=0

cleanup() {
  local cleanup_err=0
  cd /tmp || true
  if docker inspect "$CTN_RW" >/dev/null 2>&1; then
    docker rm -f "$CTN_RW" >/dev/null || { echo "CLEANUP_WARN: failed rm $CTN_RW" >&2; cleanup_err=1; }
  fi
  for img in "$IMG_INCOMP" "$IMG_ZEROS" "$IMG_LEAK" "$IMG_SHARED"; do
    if docker image inspect "$img" >/dev/null 2>&1; then
      docker rmi "$img" >/dev/null || { echo "CLEANUP_WARN: failed rmi $img" >&2; cleanup_err=1; }
    fi
  done
  if [ -n "${LAB_DIR:-}" ] && [ -e "$LAB_DIR" ]; then
    rm -rf "$LAB_DIR" || { echo "CLEANUP_WARN: failed rm -rf $LAB_DIR" >&2; cleanup_err=1; }
  fi
  CLEANUP_DONE=1
  return "$cleanup_err"
}

on_exit() {
  local rc=$? cleanup_rc=0
  if [ "$CLEANUP_DONE" -eq 0 ]; then
    cleanup || cleanup_rc=$?
  fi
  if [ "$rc" -ne 0 ]; then
    exit "$rc"
  fi
  if [ "$cleanup_rc" -ne 0 ]; then
    exit "$cleanup_rc"
  fi
}
trap on_exit EXIT

AVAIL_ROOT=$(df -B1 --output=avail / | tail -n 1 | tr -d ' ')
[ "$AVAIL_ROOT" -ge 2684354560 ] || { echo "ABORT: / below 2.5 GiB ($AVAIL_ROOT)" >&2; exit 1; }
AVAIL_TMP=$(df -B1 --output=avail /tmp | tail -n 1 | tr -d ' ')
[ "$AVAIL_TMP" -ge 104857600 ] || { echo "ABORT: /tmp below 100 MiB ($AVAIL_TMP)" >&2; exit 1; }

# Generate 64 KiB deterministic high-entropy synthetic payload vs 64 KiB zeros
python3 - "$CTX_DIR/incomp.bin" <<'PY'
import hashlib, sys
buf = bytearray()
blk = b"ch19_seed"
while len(buf) < 65536:
    blk = hashlib.sha256(blk).digest()
    buf.extend(blk)
open(sys.argv[1], "wb").write(buf[:65536])
PY
dd if=/dev/zero of="$CTX_DIR/zeros.bin" bs=1024 count=64 status=none
printf 'shared_%s\n' "$RUN_ID" > "$CTX_DIR/shared.txt"
printf 'SYNTH_LEAK_TOKEN=%s\n' "$RUN_ID" > "$CTX_DIR/leak.env"

cat > "$CTX_DIR/Df.shared" <<EOF
${SYNTAX_LINE}
FROM ${BASE_IMG}
COPY shared.txt /opt/shared.txt
USER 10001:10001
ENTRYPOINT ["/bin/sh", "-c"]
CMD ["echo healthy"]
EOF

cat > "$CTX_DIR/Df.incomp" <<EOF
${SYNTAX_LINE}
FROM ${IMG_SHARED}
COPY incomp.bin /opt/incomp.bin
EOF

cat > "$CTX_DIR/Df.zeros" <<EOF
${SYNTAX_LINE}
FROM ${IMG_SHARED}
COPY zeros.bin /opt/zeros.bin
EOF

cat > "$CTX_DIR/Df.leak" <<EOF
${SYNTAX_LINE}
FROM ${BASE_IMG}
ENV SYNTH_ENV_TOKEN="ENV_DEMO_${RUN_ID}"
COPY leak.env /opt/leak.env
RUN rm -f /opt/leak.env
EOF

docker build --no-cache -f "$CTX_DIR/Df.shared" -t "$IMG_SHARED" "$CTX_DIR" > "$LOG_DIR/shared.log" 2>&1
docker build --no-cache -f "$CTX_DIR/Df.incomp" -t "$IMG_INCOMP" "$CTX_DIR" > "$LOG_DIR/incomp.log" 2>&1
docker build --no-cache -f "$CTX_DIR/Df.zeros" -t "$IMG_ZEROS" "$CTX_DIR" > "$LOG_DIR/zeros.log" 2>&1
docker build --no-cache -f "$CTX_DIR/Df.leak" -t "$IMG_LEAK" "$CTX_DIR" > "$LOG_DIR/leak.log" 2>&1

# Create stopped container writing 64 KiB to its writable layer
docker run --user 0:0 --entrypoint /bin/sh --name "$CTN_RW" "$IMG_ZEROS" -c 'dd if=/dev/zero of=/tmp/rw.bin bs=1024 count=64 status=none'

# 1. Inspect size and history across incompressible vs zero-filled payloads
docker history --no-trunc --format '{{.CreatedBy}}|{{.Size}}' "$IMG_INCOMP" > "$LOG_DIR/hist_incomp.txt"
docker history --no-trunc --format '{{.CreatedBy}}|{{.Size}}' "$IMG_ZEROS" > "$LOG_DIR/hist_zeros.txt"
docker system df -v > "$LOG_DIR/dfv.txt"
docker ps -a -s --filter "name=$CTN_RW" --format '{{.Names}}|{{.Size}}' > "$LOG_DIR/pss.txt"
docker diff "$CTN_RW" > "$LOG_DIR/diff.txt"
grep -q '^A /tmp/rw\.bin$' "$LOG_DIR/diff.txt"

docker save "$IMG_INCOMP" -o "$LAB_DIR/incomp.tar"
docker save "$IMG_ZEROS" -o "$LAB_DIR/zeros.tar"
docker save "$IMG_LEAK" -o "$LAB_DIR/leak.tar"

python3 - "$LAB_DIR/incomp.tar" "$LAB_DIR/zeros.tar" "$IMG_INCOMP" "$IMG_ZEROS" "$CTN_RW" <<'PY'
import gzip, json, subprocess, sys, tarfile

def top_layer_sizes(tar_path):
    tf = tarfile.open(tar_path, "r")
    m = json.loads(tf.extractfile("manifest.json").read())[0]
    raw = tf.extractfile(m["Layers"][-1]).read()
    uncomp = gzip.decompress(raw) if raw[:2] == b"\x1f\x8b" else raw
    return len(raw), len(uncomp)

inc_comp, inc_uncomp = top_layer_sizes(sys.argv[1])
zer_comp, zer_uncomp = top_layer_sizes(sys.argv[2])

# Both carry identical 64 KiB tar streams, yet compressed blobs diverge dramatically
assert inc_uncomp == zer_uncomp >= 65536
assert inc_comp > 60000 and zer_comp < 2000

sz_inc = int(subprocess.check_output(["docker", "image", "inspect", "-f", "{{.Size}}", sys.argv[3]], text=True).strip())
sz_zer = int(subprocess.check_output(["docker", "image", "inspect", "-f", "{{.Size}}", sys.argv[4]], text=True).strip())
assert sz_inc > sz_zer

# Verify shared size is non-zero in docker system df -v JSON for images sharing IMG_SHARED
dfv = subprocess.check_output(["docker", "system", "df", "-v", "--format", "{{json .}}"], text=True).strip()
data = json.loads(dfv)
img_rows = {f"{r['Repository']}:{r['Tag']}": r for r in data.get("Images", [])}
assert img_rows[sys.argv[3]]["SharedSize"] not in ("0B", "0", "")
assert img_rows[sys.argv[4]]["SharedSize"] not in ("0B", "0", "")
ctn_rows = {r["Names"]: r for r in data.get("Containers", [])}
assert ctn_rows[sys.argv[5]]["Size"] not in ("0B", "0", "")
PY

# 2. Diagnostic audit function: IMG_INCOMP passes; IMG_LEAK fails on root user + metadata + retained layer token
audit_image() {
  local img="$1" tar_path="$2" rid="$3"
  docker image inspect "$img" | jq -e '
    .[0] as $i
    | $i.Os == "linux" and $i.Architecture == "amd64"
    and (($i.Config.User // "") | length > 0 and . != "0" and . != "root")
    and (($i.Config.Env // []) | all(test("SYNTH_ENV_TOKEN") | not))
  ' > /dev/null
  python3 - "$tar_path" "$rid" <<'PY'
import gzip, io, json, sys, tarfile
tf = tarfile.open(sys.argv[1], "r")
rid = sys.argv[2]
m = json.loads(tf.extractfile("manifest.json").read())[0]
for lp in m["Layers"]:
    raw = tf.extractfile(lp).read()
    uncomp = gzip.decompress(raw) if raw[:2] == b"\x1f\x8b" else raw
    ltf = tarfile.open(fileobj=io.BytesIO(uncomp), mode="r")
    for mem in ltf.getmembers():
        if mem.isfile() and mem.size <= 65536:
            data = ltf.extractfile(mem).read()
            if f"SYNTH_LEAK_TOKEN={rid}".encode() in data:
                raise SystemExit(f"Found synthetic token in {lp}:{mem.name}")
PY
}

audit_image "$IMG_INCOMP" "$LAB_DIR/incomp.tar" "$RUN_ID"

LEAK_RC=0
if audit_image "$IMG_LEAK" "$LAB_DIR/leak.tar" "$RUN_ID" 2>/dev/null; then
  LEAK_RC=0
else
  LEAK_RC=$?
fi
[ "$LEAK_RC" -ne 0 ]

rm -f "$LAB_DIR/incomp.tar" "$LAB_DIR/zeros.tar" "$LAB_DIR/leak.tar"

if ! cleanup; then
  echo "ERROR: Lab 4 cleanup failed" >&2
  exit 1
fi

echo "CH19_LAB4_PASS"
```

**Expected Output:** `CH19_LAB4_PASS`, proving incompressible vs. zero-filled payloads diverge sharply in compressed layer size while presenting similar logical sizes, confirming `docker system df -v` shared/unique and container writable-layer accounting, and validating automated diagnostic checks against both compliant and leaking synthetic images.

---

## 7. Troubleshooting and Diagnostic Workflow

### 7.1 Systematic Image Inspection Decision Tree

```mermaid
flowchart TD
    SYM["Unexpected Image or Container Behavior"] --> PICK{"Which failure symptom?"}

    PICK -- "Wrong startup cmd, user,<br/>env, port, or volume" --> CFG["Compare docker image inspect vs.<br/>docker inspect container"]
    CFG --> CFGF{"Differs at image or<br/>container level?"}
    CFGF -- "Image Config wrong" --> FIXDF["Check base image inheritance,<br/>Dockerfile order, or runtime overrides"]
    CFGF -- "Container differs" --> FIXRT["Audit docker run flags or Compose/K8s spec<br/>(source image remains immutable)"]

    PICK -- "Wrong architecture,<br/>tag, or digest drift" --> IDCHK["Check docker image inspect .Os/.Architecture,<br/>RepoDigests, and manifest/imagetools"]
    IDCHK --> IDRES["Pin immutable digest; distinguish<br/>outer index/attestation vs. config digest"]

    PICK -- "Unexpected image growth<br/>or size mismatch" --> SZCHK["Run docker history --no-trunc,<br/>docker system df -v, and df"]
    SZCHK --> SZRES["Check whiteouts retaining old layers,<br/>BuildKit cache, and container RW layer"]

    PICK -- "Suspected deleted file<br/>or synthetic secret leak" --> SECCHK["Check .Config.Env/Labels, history --no-trunc,<br/>and selective tarfile layer scan"]
    SECCHK --> SECRES["Rebuild without leak, use secret mounts,<br/>rotate any real credential"]

    PICK -- "Need CVE, SBOM, signature,<br/>or SLSA trust proof" --> BOUND["Inspect alone is insufficient<br/>Run scanner, SBOM tool, and cosign/verifier"]
```

*Figure 3: Decision tree mapping operational symptoms across configuration mismatches, platform/digest drift, storage growth, synthetic leaks, and security verification boundaries.*

### 7.2 Quick Diagnostic Reference

| Symptom | Likely Root Cause | Primary Inspection Command | Verification & Fix |
| :--- | :--- | :--- | :--- |
| **Container starts wrong process or drops arguments** | Inherited `ENTRYPOINT`/`CMD`, shell vs. exec form, or `--entrypoint` override | `docker image inspect --format '{{json .Config.Entrypoint}} \| {{json .Config.Cmd}}' <img>` | Compare against `docker inspect --format '{{.Path}} {{.Args}}' <ctn>` ([Ch 06](06-cmd-instruction.md), [Ch 07](07-entrypoint-instruction.md)) |
| **Unexpected runtime `uid=0` (`root`) or permission denied** | Base `USER` inherited as `""` or reset by independent stage `FROM` | `docker image inspect --format '{{json .Config.User}}' <img>` | Set non-root numeric `USER` in final production stage ([Ch 10](10-user-instruction.md)) |
| **Missing or stale environment variable** | Overwritten in derived stage, omitted in independent `FROM`, or masked by `docker run -e` | `docker image inspect --format '{{json .Config.Env}}' <img>` | Compare image `.Config.Env` with container `.Config.Env` ([Ch 08](08-env-instruction.md)) |
| **Unexpected exposed port or anonymous volume created** | Inherited `EXPOSE` / `VOLUME` metadata from base image | `docker image inspect --format '{{json .Config.ExposedPorts}} \| {{json .Config.Volumes}}' <img>` | Verify `HostConfig.PortBindings` & `.Mounts`; avoid unintended `docker run -P` ([Ch 12](12-expose-instruction.md), [Ch 13](13-volume-instruction.md)) |
| **`exec format error` or wrong CPU architecture** | Pulled or built wrong-platform manifest from multi-arch OCI Index | `docker image inspect --format '{{.Os}}/{{.Architecture}}' <img>` | Query `docker buildx imagetools inspect <ref>` and rebuild/pull with `--platform` |
| **Two rebuilds yield different `.Id` or tag mismatch** | Mutable tag moved, config timestamp changed, or `attestation-manifest` changed | `docker image ls --digests` & inspect `.Descriptor` / `docker save` blobs | Compare `config.digest` and `RootFS.Layers`; pin immutable `@sha256:...` digest |
| **Deleted file still bloats image or leaks bytes** | Later `RUN rm` emitted `.wh.*` whiteout while retaining earlier layer blob | Selective `tarfile` check on `docker image save` layers | Combine creation + cleanup in one `RUN` step or use multi-stage `COPY --from` ([Ch 05](05-run-instruction.md)) |
| **Disk `df` tight even after `docker rmi`** | BuildKit build cache, shared snapshots, or container RW layers remain | `docker system df -v` and `docker ps -a -s` | Inspect Build Cache & stopped containers; avoid summing `UNIQUE SIZE` naively |
| **Synthetic credential visible in metadata/layers** | Secret baked via `ENV`, `ARG`, `LABEL`, or `COPY` + `RUN rm` | `docker image inspect`, `docker history --no-trunc`, selective layer scan | Rebuild without secret, use `RUN --mount=type=secret`, and rotate exposed credentials |

---

## 8. Architectural Knowledge Checks

### Check 1: Outer `.Id`, `--provenance=false`, and Config Digests
**Scenario:** On Docker `29.1.3` with the containerd snapshotter (`io.containerd.snapshotter.v1`), an engineer runs `docker build -t svc:a .` and sees `.Id == sha256:aaa...` (`Descriptor.mediaType: application/vnd.oci.image.index.v1+json`). Suspecting BuildKit's attestation manifest is the *only* reason `.Id` did not equal the inner `config.digest`, they rebuild with `docker build --provenance=false -t svc:b .`, obtain `.Id == sha256:bbb...` (`Descriptor.mediaType: application/vnd.docker.distribution.manifest.v2+json`), and pass `sha256:bbb...` to an external tool expecting the inner `config.digest`.

**Question:** Why is `sha256:bbb...` still **not** `config.digest`, and where can the inner config digest be found?

<details>
<summary>Expected Reasoning, Correct Answer, and Common Misconception</summary>

- **Expected Reasoning:** Distinguish containerd-backed image store `.Id` semantics (`.Id == .Descriptor.digest`) across both OCI Index and direct manifest modes from classic Docker graphdriver stores.
- **Correct Answer:** Under `io.containerd.snapshotter.v1`, disabling provenance removed the outer OCI Index and `attestation-manifest`, leaving a direct Docker v2 schema 2 manifest—so `.Id` (`sha256:bbb...`) equals that **platform manifest digest**, not the inner `config.digest`! On Docker `29.1.3`, `config.digest` appears in `.Descriptor.annotations["config.digest"]` (for direct schema 2 manifests) and universally inside the manifest's `config.digest` field within `docker image save` (or registry manifest inspection). (Only classic non-containerd Docker stores equate `.Id` directly to `config.digest`.)
- **Common Misconception:** Assuming `.Id == config.digest` whenever `--provenance=false` removes the outer OCI Index, or assuming all Docker stores compute `.Id` identically.

</details>

### Check 2: Normalized `docker image inspect`, Runtime Overrides, and `HEALTHCHECK NONE`
**Scenario:** Base image `base:1.0` configures `USER 10001`, `HEALTHCHECK CMD true`, and `EXPOSE 8080/tcp`. A developer writes a derived stage `FROM base:1.0` adding `USER ""` and `HEALTHCHECK NONE`, builds `app:1.0`, and then launches a debug container `docker run --name dbg -d --user 0 --expose 9090 app:1.0 sleep 60`.

**Question:** What do `docker image inspect --format '{{json .Config.User}}|{{json .Config.Healthcheck}}|{{json .Config.ExposedPorts}}' app:1.0` and `docker inspect dbg` report, and does launching `dbg` alter `app:1.0`?

<details>
<summary>Expected Reasoning, Correct Answer, and Common Misconception</summary>

- **Expected Reasoning:** Trace derived inheritance, explicit metadata resets (`USER ""`, `HEALTHCHECK NONE`), and container-only override isolation.
- **Correct Answer:** `app:1.0` outputs `""|{"Test":["NONE"]}|{"8080/tcp":{}}`—`HEALTHCHECK NONE` explicitly persists `{"Test":["NONE"]}` rather than `null`, and `ExposedPorts` remains inherited from `base:1.0`. Meanwhile `docker inspect dbg` shows `Config.User: "0"` and `Config.ExposedPorts` containing **both** `8080/tcp` and `9090/tcp`, while `app:1.0`'s `.Id` and `.Config` remain completely unchanged.
- **Common Misconception:** Expecting `HEALTHCHECK NONE` to erase `.Config.Healthcheck` to `null`, or expecting runtime `--user` / `--expose` flags to alter the source image.

</details>

### Check 3: `docker history` `0B` Entries, `RUN true`, and `docker save` vs. `docker export`
**Scenario:** A Dockerfile copies `keys.json` in `COPY keys.json /app/keys.json`, sets `LABEL owner=sec`, runs `RUN true`, and then executes `RUN rm -f /app/keys.json`. After building `demo:1.0`, an auditor runs `docker container export` on a container created from `demo:1.0` and sees no `keys.json` and no `.wh.keys.json` in the exported tar, and sees `0B` on `LABEL` in `docker history`—concluding `keys.json` is absent from the distributed image.

**Question:** Why are both `docker container export` and `docker history` misleading here, and how do you prove whether `keys.json` remains in the image?

<details>
<summary>Expected Reasoning, Correct Answer, and Common Misconception</summary>

- **Expected Reasoning:** Contrast flattened container rootfs export (`docker export`) against multi-layer OCI archive export (`docker save`), and separate `docker history` rows (`empty_layer` vs. `0B`) from actual layer tarball members.
- **Correct Answer:** `docker container export` exports only the **merged final container filesystem**, flattening layers and stripping `.wh.*` whiteouts, image config, and history—so it hides files masked by later layers. Meanwhile `docker history` has no 1:1 link to `RootFS.Layers` (`LABEL` sets `empty_layer: true` / `0B`, while `RUN true` created an empty filesystem layer reported as `4.1kB` locally) and never shows file members inside layers. Exporting the image with `docker image save` and selectively inspecting each layer tarball via Python `tarfile` proves `app/keys.json` bytes persist intact inside the `COPY` layer while `app/.wh.keys.json` masks it in the `RUN rm` layer.
- **Common Misconception:** Assuming `docker container export` exposes image layers or that `RUN rm` erases bytes from earlier image layers.

</details>

### Check 4: Storage Accounting Discrepancies and Security Inspection Limits
**Scenario:** Building on `alpine:3.20` (`3,641,182` B in `docker image inspect .Size`, `12.2 MB` `DISK USAGE` in `docker image ls`), an image adds a `64 KiB` zero-filled file (`zeros:1`). `docker history` reports `73.7kB` for that layer, `docker system df -v` reports `SHARED SIZE: 8.471MB` and `UNIQUE SIZE: 3.708MB` for `zeros:1`, and a script verifying `Config.User != root` and `Config.Env` passes. A teammate asserts the registry transfer for the new layer will be ~`73.7 kB` and the image is now certified secure and secret-free.

**Question:** Identify all three flaws in that conclusion.

<details>
<summary>Expected Reasoning, Correct Answer, and Common Misconception</summary>

- **Expected Reasoning:** Separate unpacked snapshot estimates (`docker history`), content-store vs. snapshot accounting (`docker system df -v`), compressed registry blob sizes, and the scope boundaries of metadata inspection.
- **Correct Answer:**
  1. `docker history`'s `73.7kB` measures unpacked filesystem/snapshot size, not compressed transfer size—the zero-filled `64 KiB` tar layer compressed to just `206` bytes in `blobs/sha256/*`.
  2. `docker system df -v` `UNIQUE SIZE` (`3.708MB`) under `io.containerd.snapshotter.v1` still includes image-referenced compressed content blobs (`~3.63 MB` from `alpine` + `~73.7 kB` unique snapshot/metadata) and omits BuildKit cache (`build cache`), so you cannot equate `UNIQUE SIZE` or `DISK USAGE` directly to incremental host disk blocks or registry push deltas.
  3. Inspecting `Config.User` and `Config.Env` does not scan installed packages for CVEs, generate an SBOM, check filesystem binaries/layers for uninspected files, or cryptographically verify signatures or SLSA provenance.
- **Common Misconception:** Treating `docker history` or `docker system df -v` sizes as compressed transfer sizes or exact host block accounting, or equating metadata inspection with security scanning and supply-chain verification.

</details>

---

## 9. Engineering Takeaways and Transition to Chapter 20

### Production Image Inspection Checklist

1. **Always Pin and Verify References First:** Check `docker image ls --digests` and `RepoDigests` before drawing conclusions; use `docker inspect --type=image` to avoid container name collisions.
2. **Never Equate `.Id` With `config.digest`:** On containerd-backed stores (`Docker 29.1.3`), `.Id` tracks the outer OCI Index (or direct manifest when `--provenance=false`), not `config.digest`. Hash raw blob bytes rather than reserialized JSON when validating OCI digests and `ChainID`s.
3. **Separate Static Config From Runtime State and Flattened Exports:** Validate defaults with `docker image inspect --format '{{json ...}}'` + `jq`, inspect running containers separately via `docker inspect`, and use `docker image save` (inspected selectively without blind untarring) rather than `docker container export` or `docker history` when auditing layers and `.wh.*` whiteouts.
4. **Account for Storage Accurately and Respect Security Boundaries:** Keep compressed transfer size, unpacked `DiffID` tar size, `docker history` estimates, `docker system df -v` shared/unique snapshot accounting, container RW layers, and BuildKit cache distinct, and pair inspection with vulnerability scanners, SBOMs, cryptographic signatures, and provenance verification.

### Authoritative References & Cross-References

- **Official Documentation & Specifications:**
  - [Docker CLI Reference: `docker image inspect`](https://docs.docker.com/reference/cli/docker/image/inspect/) & [`docker image history`](https://docs.docker.com/reference/cli/docker/image/history/)
  - [Docker CLI Reference: `docker image save`](https://docs.docker.com/reference/cli/docker/image/save/), [`docker container export`](https://docs.docker.com/reference/cli/docker/container/export/), & [`docker system df`](https://docs.docker.com/reference/cli/docker/system/df/)
  - [Docker CLI Reference: `docker manifest inspect`](https://docs.docker.com/reference/cli/docker/manifest/inspect/) & [`docker buildx imagetools inspect`](https://docs.docker.com/reference/cli/docker/buildx/imagetools/inspect/)
  - [OCI Image Specification](https://github.com/opencontainers/image-spec/blob/main/spec.md), [Image Configuration (`config.md`)](https://github.com/opencontainers/image-spec/blob/main/config.md), & [Filesystem Layers (`layer.md`)](https://github.com/opencontainers/image-spec/blob/main/layer.md)
- **Next Chapter:** Proceed to [Chapter 20: BuildKit](20-buildkit.md) to examine how BuildKit constructs LLB build graphs, executes stages concurrently, manages cache and snapshotter exports, and generates the manifests and provenance attestations inspected here.
- **Related Deep-Dive Chapters:**
  - [Chapter 01 (`FROM`)](01-from-instruction.md), [Chapter 03 (`COPY`)](03-copy-instruction.md), [Chapter 05 (`RUN`)](05-run-instruction.md), [Chapter 06 (`CMD`)](06-cmd-instruction.md), [Chapter 07 (`ENTRYPOINT`)](07-entrypoint-instruction.md), [Chapter 08 (`ENV`)](08-env-instruction.md), [Chapter 09 (`ARG`)](09-arg-instruction.md)
  - [Chapter 10 (`USER`)](10-user-instruction.md), [Chapter 11 (`LABEL`)](11-label-instruction.md), [Chapter 12 (`EXPOSE`)](12-expose-instruction.md), [Chapter 13 (`VOLUME`)](13-volume-instruction.md), [Chapter 14 (`HEALTHCHECK`)](14-healthcheck-instruction.md), [Chapter 15 (`Shell vs. Exec Form`)](15-shell-vs-exec-form.md), [Chapter 16 (`COPY vs. ADD`)](16-copy-vs-add.md), [Chapter 18 (`.dockerignore`)](18-dockerignore.md)
  - [Chapter 21 (`Layer Caching Internals`)](21-layer-caching-internals.md), [Chapter 23 (`Container Security`)](23-container-security.md), [Chapter 24 (`Image Optimization`)](24-image-optimization.md), [Chapter 25 (`Debugging Containers`)](25-debugging-containers.md), [Chapter 27 (`OCI Image Specification`)](27-oci-image-specification.md), [Chapter 28 (`containerd and runc`)](28-containerd-and-runc.md), & [Chapter 34 (`Multi-Stage Patterns`)](34-multi-stage-patterns.md)
