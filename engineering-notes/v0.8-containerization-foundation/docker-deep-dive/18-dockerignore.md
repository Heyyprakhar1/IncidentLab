# `.dockerignore` Explained: Pattern Matching, Precedence, Context Boundaries, and Cache Design

---

## 1. `.dockerignore` — Overview and Engineering Mental Model

### 1.1 What `.dockerignore` Controls—and What It Never Touches

In [Chapter 17: Docker Build Context](17-build-context.md), you saw how the positional path passed to `docker build` defines the **build context root**. A `.dockerignore` file filters which local files and directories inside that context are exposed to the build before `COPY` or `ADD` instructions execute:

```text
Local Project Directory
        │
        ├── Filtered by .dockerignore (or <dockerfile>.dockerignore)
        ▼
Exposed Local Build Context  ──►  COPY / ADD  ──►  New Image Layer
        │
        └── Unreferenced files remain on host, excluded from the image
```

**Three Critical Boundaries to Separate Immediately:**
1. **Context Filtering vs. Image Filesystem Filtering:** `.dockerignore` controls what enters the **local build context** exposed to `COPY`, `ADD`, and `RUN --mount=type=bind,source=...`. It never inspects or modifies files already baked into base image layers (`FROM`) or generated inside earlier build stages (`COPY --from=builder`).
2. **`.dockerignore` vs. `.gitignore`:** Although both files use line-based glob patterns and `!` negation, they govern unrelated tools and evaluate patterns differently. `.gitignore` controls Git repository tracking and skips descending into excluded parent directories; `.dockerignore` governs Docker build context exposure, anchors patterns to the context root, and evaluates every rule top-to-bottom (last matching rule wins).
3. **Host Files and Prior Layers Remain Untouched:** Adding `.env` or `secret.key` to `.dockerignore` **never deletes** those files from your workstation, **never removes** them from Git history, and **never erases** them from previously built or pushed OCI image layers.

### 1.2 Architectural Placement Across CLI, Buildx, and BuildKit

When you run `docker build` (backed by Buildx and BuildKit), context filtering is **not** applied identically to every input type:

- **Local Directory Contexts & Local Named Contexts:** The Buildx client and BuildKit session (`fsutil` / Moby `patternmatcher`) discover the ignore file, parse and normalize patterns, and hide matching paths from `COPY`, `ADD`, and context sync—while still allowing the Dockerfile frontend to read the selected `Dockerfile` and the ignore file itself.
- **Pre-Built Tarball & Remote Git Contexts:** Because stdin tarballs (`tar -c . | docker build -`), remote HTTP tarballs, and remote Git repositories (`#ref:dir`) arrive as pre-packaged archives or builder-side checkouts, local `.dockerignore` filtering does **not** automatically behave identically across every context type (verified in Section 4.2 and Lab 3).

| Mechanism | Governs | When Applied | Removes Existing Layer Data? | Sufficient Alone for Secrets? |
| :--- | :--- | :--- | :--- | :--- |
| **`.dockerignore`** | Local context exposure (`COPY`/`ADD`/`bind`) | Client/session context walk | **No** | **No** *(defense-in-depth only)* |
| **`<df>.dockerignore`** | Local context for a specific `-f <df>` | Replaces root `.dockerignore` | **No** | **No** *(can widen exposure if misconfigured)* |
| **`COPY --exclude=...`** (`1.19` stable; `1.7-labs`) | Single `COPY`/`ADD` instruction's `<src>` | BuildKit frontend step | **No** | **No** *(per-instruction only)* |
| **`.gitignore`** | Git working-tree tracking | Git CLI operations | **No** | **No** |
| **`RUN --mount=type=secret`** | Ephemeral build-time credential mount | Single `RUN` execution | N/A *(ephemeral unless copied/logged)* | **Yes** *(for build credentials, if not copied or echoed)* |

---

## 2. Visual Architecture

### 2.1 Four-Stage Pattern Matching and Filtering Lifecycle

![.dockerignore Pattern Parsing, Precedence, Filtering Boundaries, and BuildKit Cache Lifecycle](assets/dockerignore/dockerignore-pattern-matching-and-filtering-lifecycle.svg)

*Figure 1: Complete `.dockerignore` lifecycle separating (1) context-type filter boundaries and replacement precedence, (2) line parsing and `filepath.Clean` normalization, (3) Moby pattern semantics (`*`, `**`, `?`, `[^a]` vs. `[!a]`) and last-matching-rule ordering, and (4) BuildKit cache isolation and security boundaries.*

### 2.2 Ignore-File Discovery and Ordered Rule Evaluation

```mermaid
flowchart TD
    INP["docker build / buildx build<br/>with positional context and optional -f Dockerfile"] --> CTYP{"What context source<br/>is being read?"}

    CTYP -- "Local directory or<br/>-f - local dir" --> DISC{"dockerfile.dockerignore<br/>next to -f exists?"}
    DISC -- "Yes" --> REPL["Load dockerfile.dockerignore<br/>(REPLACES root .dockerignore)"]
    DISC -- "No" --> ROOT["Load context-root .dockerignore<br/>(if present)"]

    CTYP -- "Named local dir<br/>--build-context name=dir" --> NAMED["Uses ONLY dir/.dockerignore<br/>(main .dockerignore ignored)"]
    CTYP -- "Remote Git, HTTP tar, stdin tar,<br/>or COPY --from=stage/image" --> UNFILT["Local .dockerignore not applied<br/>(observed unfiltered on BuildKit v0.26.2;<br/>use COPY --exclude or pre-filter tar)"]

    REPL --> PARSE["Parse lines: skip blank and col-0 '#'<br/>Trim outer spaces, clean paths, strip '/'"]
    ROOT --> PARSE
    NAMED --> PARSE

    PARSE --> EVAL["Evaluate rules top-to-bottom per path<br/>(Last matching rule wins; '!' re-includes)"]
    EVAL --> SPLIT{"Who requests the path?"}
    SPLIT -- "Dockerfile frontend<br/>(-f Dockerfile / ignore file)" --> FE["Readable for parsing even if<br/>listed in .dockerignore"]
    SPLIT -- "COPY / ADD / bind mount" --> VIS["Exposed only if NOT excluded<br/>by final matching rule"]
```

*Figure 2: Ignore-file discovery, replacement precedence, Moby line preprocessing, ordered evaluation, and context-type filter boundaries.*

---

## 3. Pattern Parsing, Normalization, and Matching Semantics

Docker's `.dockerignore` parser and matcher follow Moby's `ignorefile` / `patternmatcher` implementation (see [Dockerfile Reference: `.dockerignore`](https://docs.docker.com/reference/dockerfile/#dockerignore-file)). Separating **line parsing**, **path normalization**, **pattern matching**, and **filesystem traversal** prevents subtle rule surprises.

### 3.1 Line Preprocessing and Path Normalization

Before any path is tested against a rule, the parser preprocesses each line in order:

1. **Blank Lines and Comments (`#`):** Empty lines and lines whose **first character (column 0)** is `#` are skipped as comments.
   - *Observed Nuance (`Docker 29.1.3` / `Buildx 0.30.1`):* A line with leading spaces before `#` (such as `   #lead.txt`) did **not** act as a comment—after outer whitespace trimming, `#lead.txt` matched and excluded the literal file `#lead.txt`. Similarly, a mid-line `#` (`mid_hash#1.txt`) is treated as a literal character, not an inline comment. To match a file starting with `#` at column 0 without spaces, escape it (`\#hashfile.txt`).
2. **Whitespace Trimming:** Leading and trailing whitespace around a pattern (`  pad.txt  `) is trimmed, so `  pad.txt  ` excludes `pad.txt`. Use backslash escaping (`a\ b.txt`) to preserve intentional spaces inside filenames on Linux.
3. **Negation Prefix (`!`):** A leading `!` marks the rule as an exclusion exception (re-inclusion).
4. **Path Cleaning (`filepath.Clean`) and Slash Stripping:** Leading and trailing `/` characters are stripped (`/root_only.txt` → `root_only.txt`, `logs/` → `logs`), and Go's `filepath.Clean` collapses redundant `.` and `..` segments (`sub/./deep/../clean_target.txt` → `sub/clean_target.txt`).
5. **Historical Single-Dot Pattern (`.`):** A pattern consisting solely of `.` cleans to `.` and is ignored—it does **not** exclude the entire directory (verified in Lab 1: `hello.txt`, `Dockerfile`, and `.dockerignore` all remained present).
6. **Platform & Escaping Qualification:** On Linux, path matching is **case-sensitive** (`case_A.txt` excludes `case_A.txt` while keeping `case_a.txt`), and `\` escapes special characters (`\*`, `\ `, `\#`). On Windows (`filepath.Separator == '\\'`), `\` acts as the path separator and filesystem case-insensitivity applies (*Windows behavior is documented in Moby `patternmatcher` and was not tested on this Linux host*).

### 3.2 Wildcards, Character Classes, and Root-Anchored Matching

| Pattern Construct | Moby Matcher Semantics | Tested Example (`Docker 29.1.3`) | `.gitignore` Contrast |
| :--- | :--- | :--- | :--- |
| **`*`** | Matches zero or more characters **within a single path segment** (stops at `/`) | `sub/*.log` excludes `sub/a.log`, keeps `sub/deep/b.log` | Unanchored filenames in `.gitignore` match at any depth; in `.dockerignore`, patterns anchor to context root `/` |
| **`**`** | Matches **zero or more** directory segments | `a/**/hit.cfg` excludes both `a/hit.cfg` and `a/b/c/hit.cfg` | Both support `**` across directories |
| **`?`** | Matches exactly **one** non-separator character | `q?.txt` excludes `q1.txt`, keeps `q12.txt` | Same |
| **`[a-b]`** | Matches one character inside the range/set | `cls_[a-b].txt` excludes `cls_a.txt` & `cls_b.txt`, keeps `cls_c.txt` | Same |
| **`[^a]`** | Go `filepath.Match` **negated character class** (matches any char except `a`) | `caret_[^a].txt` excludes `caret_b.txt`, keeps `caret_a.txt` | Git/POSIX globs commonly use `[!a]` |
| **`[!a]`** | **NOT negation in Go `filepath.Match`:** matches literal `'!'` or `'a'` | `neg_[!a].txt` excluded **both `neg_!.txt` and `neg_a.txt`**, keeping `neg_b.txt` | **Major trap:** do not copy `[!a]` from `.gitignore` expecting negation! |

### 3.3 Last-Matching-Rule Semantics and Descendant Re-Inclusion

Suppose a synthetic context tree contains:

```text
context/
├── app.txt
├── logs/
│   ├── drop.log
│   └── keep.log
└── nest/
    ├── drop.txt
    └── sub/
        └── keep.txt
```

Docker evaluates `.dockerignore` **top-to-bottom**, and the **last matching rule wins**:

- **Parent Exclusion + Descendant Re-Inclusion Works in Docker:**
  ```dockerignore
  logs/
  !logs/keep.log
  nest/
  !nest/sub/keep.txt
  ```
  Both `logs/keep.log` and `nest/sub/keep.txt` **are included** by `COPY . /out/` (unlike `.gitignore`, which refuses to descend into `logs/` or `nest/` once the parent directory is excluded).
- **Reversed Ordering Fails to Re-Include:**
  ```dockerignore
  !logs/keep.log
  logs/
  ```
  Here `logs/` appears **after** `!logs/keep.log`, so `logs/` wins and `logs/keep.log` is **excluded**.

---

## 4. Ignore-File Discovery, Precedence, and Context Boundaries

### 4.1 Root `.dockerignore` vs. `<dockerfile>.dockerignore` Replacement

When building from a local directory context:

1. **Default Discovery:** Buildx/Docker looks for `.dockerignore` at the **positional context root**.
2. **Dockerfile-Specific Ignore File (`<dockerfile>.dockerignore`):** When you pass `-f docker/svc.Dockerfile`, Buildx checks for **`docker/svc.Dockerfile.dockerignore` beside the selected Dockerfile**.
   - **Replacement, Not Merging:** When `docker/svc.Dockerfile.dockerignore` exists, it **completely replaces** the context-root `.dockerignore`—rules in the root `.dockerignore` are **not** inherited or merged.
   - **Location Matters:** Placing `svc.Dockerfile.dockerignore` at the context root while `-f` points to `docker/svc.Dockerfile` does **not** override root `.dockerignore` (verified in Lab 2).
3. **Frontend vs. `COPY` Visibility Split:** Even if `.dockerignore` excludes both `docker/self.Dockerfile` and `.dockerignore`, the BuildKit frontend **still parses** `docker/self.Dockerfile` and applies `.dockerignore`, while `COPY docker/self.Dockerfile /out/` and `COPY .dockerignore /out/` **fail** (`not found`). Always exclude `Dockerfile*` and `.dockerignore` when using `COPY . .` so build recipes never leak into `/app`.

> [!WARNING]
> **Security Risk of Dockerfile-Specific Overrides:**
> If a repository's root `.dockerignore` excludes `.env` and `*.pem`, adding a service-specific `docker/svc.Dockerfile.dockerignore` that forgets to repeat `.env` and `*.pem` **silently re-exposes those files** to `COPY . .` in that service's build, because `<dockerfile>.dockerignore` replaces rather than extends the root ignore file.

### 4.2 Context-Type Filtering Boundaries Matrix

Empirical results verified on `Docker 29.1.3` / `Buildx 0.30.1` / `BuildKit v0.26.2` (`docker/dockerfile:1.20`) alongside documented BuildKit specifications:

| Context Type | Applied Ignore File | Observed / Documented Behavior | Mitigation When Unfiltered |
| :--- | :--- | :--- | :--- |
| **Local directory** (`docker build .`) | `<df>.dockerignore` (next to `-f`) or root `.dockerignore` | Filtered accurately per Moby rules | Keep context root narrow |
| **Stdin Dockerfile + local dir** (`docker build -f - .`) | Root `.dockerignore` | Filtered accurately identically to local dir | Same as local dir |
| **Named local dir** (`--build-context ext=../ext`) | **`ext/.dockerignore` only** | **4-way verified:** main `.dockerignore` never filters `ext`; `ext` honors only its own `.dockerignore` | Maintain `.dockerignore` inside shared dir or use `COPY --exclude` |
| **Stdin tarball** (`tar -c . \| docker build -`) | None applied (`BuildKit v0.26.2`) | `.dockerignore` inside pre-built tar was **not** applied in Lab 3 (`secret.txt` copied!) | Filter before `tar` or use `COPY --exclude` (`1.19+`) |
| **Remote HTTP tarball** (`docker build https://.../ctx.tar.gz`) | None applied (`BuildKit v0.26.2`) | `.dockerignore` inside fetched tarball was **not** applied in Lab 3 | Pre-filter published tarballs or use `COPY --exclude` / selective `COPY` |
| **Remote Git URL** (`docker build https://...git#sha:sub`) | None applied (`BuildKit v0.26.2`) | `.dockerignore` inside repo/subdir was **not** applied in Lab 3 | Use `COPY --exclude` (`1.19+`) or explicit `COPY <file>` |
| **Named OCI image** (`--build-context b=docker-image://...`) | Not applicable | No `.dockerignore` filtering on OCI image layers | Copy explicit paths with `COPY --from=b` |
| **Earlier build stage** (`COPY --from=builder`) | Not applicable | `.dockerignore` never filters artifacts generated inside `builder` | Selectively copy only runtime outputs |

*(Note: BuildKit documentation describes `.dockerignore` primarily for local build contexts; our Phase 2 tests confirm that on `Docker 29.1.3` / `Buildx 0.30.1` / `BuildKit v0.26.2`, pre-built tarballs and builder-fetched Git trees do not filter through `.dockerignore`, whereas local directory and local named `--build-context` directories do.)*

---

## 5. Caching, Performance, Security, and Production Design

### 5.1 BuildKit Cache Sensitivity to `.dockerignore` Edits

When analyzing how `.dockerignore` affects BuildKit cache hits (`#N CACHED` vs. `#N DONE` in `docker buildx build --progress=plain`), distinguish whether `.dockerignore` itself is excluded from `COPY`:

- **When `.dockerignore` and `Dockerfile` are excluded from `COPY . /app/`:**
  1. Editing an **excluded** file (`ignored.log`) keeps `COPY . /app/` and downstream `RUN` steps **`CACHED`**.
  2. Adding a **comment** (`# note`) or a **non-matching rule** (`nonexistent_*.tmp`) to `.dockerignore` leaves the effective matched source set unchanged, keeping `COPY . /app/` **`CACHED`**.
  3. Adding or removing a rule that **changes the effective matched source set** (for example, excluding `unrelated.txt`) causes `COPY . /app/` and downstream `RUN` steps to re-execute (**`DONE`**), while an independent **`COPY app.txt /app/app.txt`** remains **`CACHED`**.
- **When `.dockerignore` is NOT excluded from `COPY . /app/`:** Any edit to `.dockerignore` (even adding a comment) changes `/app/.dockerignore`'s file bytes, invalidating `COPY . /app/`.

Remember also that BuildKit session transfer metrics (`transferring context:`) measure incremental metadata/file sync, **not** final image size—a 10 MiB context folder with `COPY app.py /app/` produces only an app-sized layer, whereas excluding unused files keeps broad `COPY . .` fast and cache-stable.

### 5.2 Defense-in-Depth, Secret Management, and Allowlist vs. Denylist

1. **Why `.dockerignore` Is Not Secret Management:** Excluding `.env` or `*.pem` in `.dockerignore` prevents accidental copying from the local context, yet does nothing against credentials introduced via `ARG` ([Chapter 09](09-arg-instruction.md)), `COPY --from`, remote URLs, or `<dockerfile>.dockerignore` overrides. Even worse, copying a secret and deleting it with `RUN rm` only writes an OCI whiteout entry while leaving the secret bytes inside the earlier `COPY` layer tarball ([Chapter 03](03-copy-instruction.md), [Chapter 05](05-run-instruction.md)). Use **`RUN --mount=type=secret`** for build-time credentials (never copying or logging the mounted secret inside `RUN`, so it stays absent from the resulting image filesystem and `docker history`).
2. **`COPY --exclude` vs. `.dockerignore`:** `COPY --exclude=*.md . /app/` (`docker/dockerfile:1.19+` stable; introduced in `1.7-labs`) is an instruction-specific filter applying only to that single `COPY` step's `<src>`, whereas `.dockerignore` sets the context-wide baseline boundary for all local `COPY`/`ADD` steps (and keeps excluded files out of session transfers).
3. **Denylist vs. Allowlist Strategies:**
   - **Denylist (list what to exclude):** Concise and familiar (`node_modules/`, `.venv/`, `.git/`), but **fails open**—any newly added local log, credential dump, or scratch directory enters `COPY . .` until someone remembers to ignore it.
   - **Allowlist (`*` first, then explicit `!` exceptions):** **Fails closed**—everything is excluded unless explicitly permitted:
     ```dockerignore
     *
     !go.mod
     !go.sum
     !src/
     # Re-exclude sensitive or temporary patterns even inside allowed dirs
     **/*.env
     **/*.key
     ```

### 5.3 Production `.dockerignore` Templates (Customize per Project)

All templates below assume you do **not** want build metadata or local environments in `COPY . .`; adjust paths if your Dockerfile explicitly copies `VERSION`, `LICENSE`, `.git` metadata, or compiled `dist/` artifacts.

```dockerignore
# --- Shared Baseline (All Stacks) ---
.git
.gitignore
.gitattributes
.env
.env.*
*.pem
*.key
Dockerfile*
.dockerignore
docker/
*.log
logs/
tmp/
```

| Stack | Typical Extra Denylist Exclusions | Preferred Allowlist Core (When Applicable) | Customization Caveat |
| :--- | :--- | :--- | :--- |
| **Python** | `.venv/`, `venv/`, `__pycache__/`, `*.py[cod]`, `.pytest_cache/`, `.mypy_cache/`, `.ruff_cache/`, `dist/`, `build/` | `*`, `!pyproject.toml`, `!requirements*.txt`, `!src/` | Keep `poetry.lock`/`uv.lock` if installed in image; allow `wheels/` if offline vendored |
| **Node.js** | `node_modules/`, `npm-debug.log*`, `.next/`, `dist/`, `coverage/`, `.eslintcache` | `*`, `!package*.json`, `!tsconfig.json`, `!src/` | Allow `public/` or `prisma/` if copied during build |
| **Go** | `bin/`, `*.test`, `*.out`, `.coverprofile`, `vendor/` *(only if `go mod download` runs in image)* | `*`, `!go.mod`, `!go.sum`, `!cmd/`, `!internal/`, `!pkg/` | Re-include `!vendor/` if using `-mod=vendor` air-gapped builds |
| **Monorepo** | Exclude sibling `services/`, `docs/`, `infra/`, or prefer scoped context + `--build-context` ([Ch 17](17-build-context.md)) | Per-service `<df>.dockerignore`: `*`, `!services/api/`, `!shared/` | Audit every `<df>.dockerignore` because it **replaces** root `.dockerignore` |

---

## 6. Hands-on Engineering Laboratories

All four labs run sequentially under `bash -euo pipefail`, pin cached `alpine:3.20@sha256:d9e853e87e55526f6b2917df91a2115c36dd7c696a35be12163d44e6e2a4b6bc` and `# syntax=docker/dockerfile:1.20@sha256:26147acbda4f14c5add9946e2fd2ed543fc402884fd75146bd342a7f6271dc1d`, verify the `>= 2.5 GiB` disk floor, isolate synthetic fixtures in `/tmp`, bind remote fixtures strictly to `127.0.0.1` ephemeral ports, propagate cleanup failures explicitly, and print `CH18_LAB*_PASS` on the final line.

### Lab 1 — Pattern Matching and Normalization

**Goal:** Build a deterministic synthetic directory tree testing exact paths, `*`, `**`, `?`, `[a-b]`, `[^a]` vs. `[!a]`, leading/trailing `/`, `filepath.Clean`, column-0 `#` comments vs. indented `#`, outer whitespace trimming, backslash escaping, case sensitivity, and historical single-dot `.` behavior; compare sorted actual `/out` inventory against the exact expected inventory.

```bash
#!/usr/bin/env bash
set -euo pipefail
RUN_ID="lab1-$(date +%s)-$$"
LAB_DIR=$(mktemp -d "/tmp/ch18-run-${RUN_ID}-XXXXXX")
CTX_DIR="$LAB_DIR/ctx"
DOT_DIR="$LAB_DIR/dot"
LOG_DIR="$LAB_DIR/logs"
mkdir -p "$CTX_DIR/sub/deep" "$CTX_DIR/a/b/c" "$CTX_DIR/trim_dir" "$DOT_DIR" "$LOG_DIR"

BASE_IMG="alpine:3.20@sha256:d9e853e87e55526f6b2917df91a2115c36dd7c696a35be12163d44e6e2a4b6bc"
SYNTAX_LINE="# syntax=docker/dockerfile:1.20@sha256:26147acbda4f14c5add9946e2fd2ed543fc402884fd75146bd342a7f6271dc1d"
IMG_MAIN="ch18-lab1-${RUN_ID}:main"
IMG_DOT="ch18-lab1-${RUN_ID}:dot"
CLEANUP_DONE=0

cleanup() {
  local cleanup_err=0
  cd /tmp || true
  for img in "$IMG_MAIN" "$IMG_DOT"; do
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

AVAIL_BYTES=$(df -B1 --output=avail / | tail -n 1 | tr -d ' ')
if [ "$AVAIL_BYTES" -lt 2684354560 ]; then
  echo "ABORT: / below 2.5 GiB ($AVAIL_BYTES bytes)" >&2
  exit 1
fi

for f in \
  "keep.txt" \
  "root_only.txt" \
  "sub/root_only.txt" \
  "case_A.txt" \
  "case_a.txt" \
  "pad.txt" \
  "#lead.txt" \
  "#hashfile.txt" \
  "mid_hash#1.txt" \
  "a b.txt" \
  "lit_star_a*b.txt" \
  "lit_star_axb.txt" \
  "q1.txt" \
  "q12.txt" \
  "cls_a.txt" \
  "cls_b.txt" \
  "cls_c.txt" \
  "neg_!.txt" \
  "neg_a.txt" \
  "neg_b.txt" \
  "caret_a.txt" \
  "caret_b.txt" \
  "sub/a.log" \
  "sub/deep/b.log" \
  "sub/clean_target.txt" \
  "a/hit.cfg" \
  "a/b/c/hit.cfg" \
  "a/b/c/stay.txt" \
  "trim_dir/dropped.txt"
do
  printf 'DATA_%s\n' "$RUN_ID" > "$CTX_DIR/$f"
done

printf '  pad.txt  \n' > "$CTX_DIR/.dockerignore"
cat >> "$CTX_DIR/.dockerignore" <<'EOF'
# Column-0 comment line

   #lead.txt
\#hashfile.txt
mid_hash#1.txt
a\ b.txt
lit_star_a\*b.txt
/root_only.txt
case_A.txt
q?.txt
cls_[a-b].txt
neg_[!a].txt
caret_[^a].txt
sub/*.log
sub/./deep/../clean_target.txt
a/**/hit.cfg
trim_dir/
.dockerignore
Dockerfile
EOF

cat > "$CTX_DIR/Dockerfile" <<EOF
${SYNTAX_LINE}
FROM ${BASE_IMG}
COPY . /out/
EOF

docker build --no-cache --progress=plain -f "$CTX_DIR/Dockerfile" -t "$IMG_MAIN" "$CTX_DIR" > "$LOG_DIR/main.log" 2>&1
ACTUAL=$(docker run --rm "$IMG_MAIN" sh -eu -c 'cd /out && find . -type f | sed "s|^\./||" | sort')

EXPECTED=$(cat <<'EOF'
a/b/c/stay.txt
caret_a.txt
case_a.txt
cls_c.txt
keep.txt
lit_star_axb.txt
neg_b.txt
q12.txt
sub/deep/b.log
sub/root_only.txt
EOF
)

if [ "$ACTUAL" != "$EXPECTED" ]; then
  echo "Inventory mismatch!" >&2
  printf 'ACTUAL:\n%s\nEXPECTED:\n%s\n' "$ACTUAL" "$EXPECTED" >&2
  exit 1
fi

# Historical single-dot '.' pattern check: cleans to '.' and has no effect
printf 'DOT_KEEP_%s\n' "$RUN_ID" > "$DOT_DIR/hello.txt"
printf '.\n' > "$DOT_DIR/.dockerignore"
cat > "$DOT_DIR/Dockerfile" <<EOF
${SYNTAX_LINE}
FROM ${BASE_IMG}
COPY . /dot_out/
EOF
docker build --no-cache --progress=plain -f "$DOT_DIR/Dockerfile" -t "$IMG_DOT" "$DOT_DIR" > "$LOG_DIR/dot.log" 2>&1
DOT_VAL=$(docker run --rm "$IMG_DOT" cat /dot_out/hello.txt)
if [ "$DOT_VAL" != "DOT_KEEP_${RUN_ID}" ]; then
  echo "Unexpected single-dot behavior: $DOT_VAL" >&2
  exit 1
fi

if ! cleanup; then
  echo "ERROR: Lab 1 cleanup failed" >&2
  exit 1
fi

echo "CH18_LAB1_PASS"
```

**Expected Output:** `CH18_LAB1_PASS`, proving exact inventory equality across wildcards, Go `[^a]` vs. literal `[!a]`, `filepath.Clean`, escaping, whitespace/comment rules, and `.` non-exclusion.

---

### Lab 2 — Negation, Rule Ordering, and Ignore Precedence

**Goal:** Verify last-matching-rule evaluation, parent-directory exclusion with deep descendant re-inclusion, reversed negation failure, `<dockerfile>.dockerignore` beside `-f` replacing (rather than merging with) root `.dockerignore`, and frontend execution of excluded `Dockerfile`/`.dockerignore` while `COPY` blocks them.

```bash
#!/usr/bin/env bash
set -euo pipefail
RUN_ID="lab2-$(date +%s)-$$"
LAB_DIR=$(mktemp -d "/tmp/ch18-run-${RUN_ID}-XXXXXX")
CTX_DIR="$LAB_DIR/ctx"
LOG_DIR="$LAB_DIR/logs"
mkdir -p "$CTX_DIR/docker" "$CTX_DIR/logs" "$CTX_DIR/nest/sub" "$LOG_DIR"

BASE_IMG="alpine:3.20@sha256:d9e853e87e55526f6b2917df91a2115c36dd7c696a35be12163d44e6e2a4b6bc"
SYNTAX_LINE="# syntax=docker/dockerfile:1.20@sha256:26147acbda4f14c5add9946e2fd2ed543fc402884fd75146bd342a7f6271dc1d"
IMG_OK="ch18-lab2-${RUN_ID}:ok"
IMG_FAIL="ch18-lab2-${RUN_ID}:fail"
CLEANUP_DONE=0

cleanup() {
  local cleanup_err=0
  cd /tmp || true
  for img in "$IMG_OK" "$IMG_FAIL"; do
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

AVAIL_BYTES=$(df -B1 --output=avail / | tail -n 1 | tr -d ' ')
if [ "$AVAIL_BYTES" -lt 2684354560 ]; then
  echo "ABORT: / below 2.5 GiB ($AVAIL_BYTES bytes)" >&2
  exit 1
fi

expect_build_fail() {
  local df_path="$1" log_path="$2" expected_re="$3"
  local rc=0
  if docker build --no-cache --progress=plain -f "$df_path" -t "$IMG_FAIL" "$CTX_DIR" > "$log_path" 2>&1; then
    rc=0
  else
    rc=$?
  fi
  if [ "$rc" -eq 0 ]; then
    echo "ERROR: expected build failure for $df_path" >&2
    return 1
  fi
  if grep -qiE "$expected_re" "$log_path"; then
    return 0
  fi
  echo "ERROR: pattern '$expected_re' missing in $log_path" >&2
  cat "$log_path" >&2
  return 1
}

printf 'APP_DATA_%s\n' "$RUN_ID" > "$CTX_DIR/app.txt"
printf 'ROOT_ONLY_DROP_%s\n' "$RUN_ID" > "$CTX_DIR/svc_data.txt"
printf 'LOG_KEEP_%s\n' "$RUN_ID" > "$CTX_DIR/logs/keep.log"
printf 'LOG_DROP_%s\n' "$RUN_ID" > "$CTX_DIR/logs/drop.log"
printf 'NEST_DROP_%s\n' "$RUN_ID" > "$CTX_DIR/nest/drop.txt"
printf 'NEST_KEEP_%s\n' "$RUN_ID" > "$CTX_DIR/nest/sub/keep.txt"

# 1. Parent exclusion + descendant re-inclusion & last-matching-rule behavior
cat > "$CTX_DIR/.dockerignore" <<'EOF'
logs/
!logs/keep.log
nest/
!nest/sub/keep.txt
svc_data.txt
.dockerignore
Dockerfile.*
EOF
cat > "$CTX_DIR/Dockerfile.base" <<EOF
${SYNTAX_LINE}
FROM ${BASE_IMG}
COPY . /out/
EOF
docker build --no-cache --progress=plain -f "$CTX_DIR/Dockerfile.base" -t "$IMG_OK" "$CTX_DIR" > "$LOG_DIR/order_ok.log" 2>&1
ACTUAL_1=$(docker run --rm "$IMG_OK" sh -eu -c 'cd /out && find . -type f | sed "s|^\./||" | sort')
EXPECTED_1=$(cat <<'EOF'
app.txt
logs/keep.log
nest/sub/keep.txt
EOF
)
if [ "$ACTUAL_1" != "$EXPECTED_1" ]; then
  echo "Unexpected ordered-negation inventory: $ACTUAL_1" >&2
  exit 1
fi

# 2. Reversed negation (!logs/keep.log BEFORE logs/) -> last match wins and excludes keep.log
cat > "$CTX_DIR/.dockerignore" <<'EOF'
!logs/keep.log
logs/
nest/
svc_data.txt
.dockerignore
Dockerfile.*
EOF
docker build --no-cache --progress=plain -f "$CTX_DIR/Dockerfile.base" -t "$IMG_OK" "$CTX_DIR" > "$LOG_DIR/order_rev.log" 2>&1
ACTUAL_2=$(docker run --rm "$IMG_OK" sh -eu -c 'cd /out && find . -type f | sed "s|^\./||" | sort')
if [ "$ACTUAL_2" != "app.txt" ]; then
  echo "Expected only app.txt when negation precedes logs/, got: $ACTUAL_2" >&2
  exit 1
fi

# 3. Dockerfile-specific ignore replacement (not merging)
cat > "$CTX_DIR/.dockerignore" <<'EOF'
svc_data.txt
logs/
nest/
.dockerignore
Dockerfile.*
docker/
EOF
# docker/svc.Dockerfile.dockerignore replaces root .dockerignore (omits svc_data.txt!)
cat > "$CTX_DIR/docker/svc.Dockerfile.dockerignore" <<'EOF'
app.txt
logs/
nest/
.dockerignore
Dockerfile.*
docker/
EOF
cat > "$CTX_DIR/docker/svc.Dockerfile" <<EOF
${SYNTAX_LINE}
FROM ${BASE_IMG}
COPY . /svc_out/
EOF
docker build --no-cache --progress=plain -f "$CTX_DIR/docker/svc.Dockerfile" -t "$IMG_OK" "$CTX_DIR" > "$LOG_DIR/replace.log" 2>&1
ACTUAL_3=$(docker run --rm "$IMG_OK" sh -eu -c 'cd /svc_out && find . -type f | sed "s|^\./||" | sort')
if [ "$ACTUAL_3" != "svc_data.txt" ]; then
  echo "Expected svc.Dockerfile.dockerignore replacement to yield only svc_data.txt, got: $ACTUAL_3" >&2
  exit 1
fi

# Negative control: ignore file in context root does NOT override root .dockerignore for docker/other.Dockerfile
printf 'app.txt\n' > "$CTX_DIR/other.Dockerfile.dockerignore"
cat > "$CTX_DIR/docker/other.Dockerfile" <<EOF
${SYNTAX_LINE}
FROM ${BASE_IMG}
COPY svc_data.txt /out/svc_data.txt
EOF
expect_build_fail "$CTX_DIR/docker/other.Dockerfile" "$LOG_DIR/other_fail.log" "not found"

# 4. Frontend vs COPY visibility split
cat > "$CTX_DIR/.dockerignore" <<'EOF'
docker/self.Dockerfile
.dockerignore
EOF
cat > "$CTX_DIR/docker/self.Dockerfile" <<EOF
${SYNTAX_LINE}
FROM ${BASE_IMG}
RUN printf 'FRONTEND_OK_%s\n' "${RUN_ID}" > /ok.txt
EOF
docker build --no-cache --progress=plain -f "$CTX_DIR/docker/self.Dockerfile" -t "$IMG_OK" "$CTX_DIR" > "$LOG_DIR/self_ok.log" 2>&1
if [ "$(docker run --rm "$IMG_OK" cat /ok.txt)" != "FRONTEND_OK_${RUN_ID}" ]; then
  echo "Frontend failed to read excluded Dockerfile" >&2
  exit 1
fi

cat > "$CTX_DIR/docker/self_copy.Dockerfile" <<EOF
${SYNTAX_LINE}
FROM ${BASE_IMG}
COPY docker/self.Dockerfile /out/self.Dockerfile
EOF
expect_build_fail "$CTX_DIR/docker/self_copy.Dockerfile" "$LOG_DIR/self_copy_fail.log" "not found"

cat > "$CTX_DIR/docker/ign_copy.Dockerfile" <<EOF
${SYNTAX_LINE}
FROM ${BASE_IMG}
COPY .dockerignore /out/ign
EOF
expect_build_fail "$CTX_DIR/docker/ign_copy.Dockerfile" "$LOG_DIR/ign_copy_fail.log" "not found"

if ! cleanup; then
  echo "ERROR: Lab 2 cleanup failed" >&2
  exit 1
fi

echo "CH18_LAB2_PASS"
```

**Expected Output:** `CH18_LAB2_PASS`, proving last-matching-rule ordering, parent exclusion with descendant re-inclusion, `<dockerfile>.dockerignore` replacement semantics, and frontend vs. `COPY` visibility separation.

---

### Lab 3 — Context Filtering Across Source Types

**Goal:** Independently verify `.dockerignore` behavior across local directories, stdin `Dockerfile` with a local directory, stdin tarballs, loopback `127.0.0.1` HTTP tarballs, loopback smart-HTTP Git repositories, and all four named-local-context combinations (`neither`, `main only`, `named own only`, `both`).

```bash
#!/usr/bin/env bash
set -euo pipefail
RUN_ID="lab3-$(date +%s)-$$"
LAB_DIR=$(mktemp -d "/tmp/ch18-run-${RUN_ID}-XXXXXX")
LOCAL_DIR="$LAB_DIR/local"
EXT_DIR="$LAB_DIR/ext"
TAR_DIR="$LAB_DIR/tar_src"
HTTP_DIR="$LAB_DIR/http"
GIT_ROOT="$LAB_DIR/repos"
LOG_DIR="$LAB_DIR/logs"
mkdir -p "$LOCAL_DIR" "$EXT_DIR" "$TAR_DIR" "$HTTP_DIR" "$GIT_ROOT" "$LAB_DIR/git_work/sub" "$LOG_DIR"

BASE_IMG="alpine:3.20@sha256:d9e853e87e55526f6b2917df91a2115c36dd7c696a35be12163d44e6e2a4b6bc"
SYNTAX_LINE="# syntax=docker/dockerfile:1.20@sha256:26147acbda4f14c5add9946e2fd2ed543fc402884fd75146bd342a7f6271dc1d"
IMG_OK="ch18-lab3-${RUN_ID}:ok"
IMG_FAIL="ch18-lab3-${RUN_ID}:fail"
HPID=""
GPID=""
CLEANUP_DONE=0

cleanup() {
  local cleanup_err=0
  cd /tmp || true
  for p in "$HPID" "$GPID"; do
    if [ -n "$p" ]; then
      if kill -0 "$p" 2>/dev/null; then
        kill "$p" 2>/dev/null || true
        wait "$p" 2>/dev/null || true
      fi
      if kill -0 "$p" 2>/dev/null; then
        echo "CLEANUP_WARN: fixture process $p still running" >&2
        cleanup_err=1
      fi
    fi
  done
  for img in "$IMG_OK" "$IMG_FAIL"; do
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

AVAIL_BYTES=$(df -B1 --output=avail / | tail -n 1 | tr -d ' ')
if [ "$AVAIL_BYTES" -lt 2684354560 ]; then
  echo "ABORT: / below 2.5 GiB ($AVAIL_BYTES bytes)" >&2
  exit 1
fi

expect_build_fail() {
  local df_path="$1" ctx_path="$2" log_path="$3" expected_re="$4"
  shift 4
  local rc=0
  if docker build --no-cache --progress=plain "$@" -f "$df_path" -t "$IMG_FAIL" "$ctx_path" > "$log_path" 2>&1; then
    rc=0
  else
    rc=$?
  fi
  if [ "$rc" -eq 0 ]; then
    echo "ERROR: expected build failure for $df_path" >&2
    return 1
  fi
  if grep -qiE "$expected_re" "$log_path"; then
    return 0
  fi
  echo "ERROR: pattern '$expected_re' missing in $log_path" >&2
  cat "$log_path" >&2
  return 1
}

# 1. Local directory & stdin Dockerfile with local directory
printf 'LOCAL_KEEP_%s\n' "$RUN_ID" > "$LOCAL_DIR/keep.txt"
printf 'LOCAL_SECRET_%s\n' "$RUN_ID" > "$LOCAL_DIR/secret.txt"
printf 'secret.txt\n.dockerignore\nDockerfile*\n' > "$LOCAL_DIR/.dockerignore"
cat > "$LOCAL_DIR/Dockerfile" <<EOF
${SYNTAX_LINE}
FROM ${BASE_IMG}
COPY . /out/
EOF

docker build --no-cache --progress=plain -f "$LOCAL_DIR/Dockerfile" -t "$IMG_OK" "$LOCAL_DIR" > "$LOG_DIR/local.log" 2>&1
LOCAL_INV=$(docker run --rm "$IMG_OK" sh -eu -c 'cd /out && find . -type f | sed "s|^\./||" | sort')
if [ "$LOCAL_INV" != "keep.txt" ]; then
  echo "Local dir filtering mismatch: $LOCAL_INV" >&2
  exit 1
fi

cat > "$LAB_DIR/Dockerfile.local_neg" <<EOF
${SYNTAX_LINE}
FROM ${BASE_IMG}
COPY secret.txt /out/secret.txt
EOF
expect_build_fail "$LAB_DIR/Dockerfile.local_neg" "$LOCAL_DIR" "$LOG_DIR/local_neg.log" "not found"

docker build --no-cache --progress=plain -f - -t "$IMG_OK" "$LOCAL_DIR" < "$LOCAL_DIR/Dockerfile" > "$LOG_DIR/stdin_local.log" 2>&1
STDIN_INV=$(docker run --rm "$IMG_OK" sh -eu -c 'cd /out && find . -type f | sed "s|^\./||" | sort')
if [ "$STDIN_INV" != "keep.txt" ]; then
  echo "Stdin + local dir mismatch: $STDIN_INV" >&2
  exit 1
fi

# 2. Stdin tarball & loopback HTTP tarball (.dockerignore inside tarball not applied on BuildKit v0.26.2)
printf 'TAR_KEEP_%s\n' "$RUN_ID" > "$TAR_DIR/keep.txt"
printf 'TAR_SECRET_%s\n' "$RUN_ID" > "$TAR_DIR/secret.txt"
printf 'secret.txt\n' > "$TAR_DIR/.dockerignore"
cat > "$TAR_DIR/Dockerfile" <<EOF
${SYNTAX_LINE}
FROM ${BASE_IMG}
COPY . /raw_out/
COPY --exclude=secret.txt --exclude=.dockerignore --exclude=Dockerfile . /mitigated_out/
EOF

tar -C "$TAR_DIR" -czf - . | docker build --no-cache --progress=plain -t "$IMG_OK" - > "$LOG_DIR/stdin_tar.log" 2>&1
TAR_CHECK=$(docker run --rm "$IMG_OK" sh -eu -c '
  if [ -e /raw_out/secret.txt ]; then echo "RAW_HAS_SECRET=yes"; fi
  cd /mitigated_out && find . -type f | sed "s|^\./||" | sort
')
if ! printf '%s\n' "$TAR_CHECK" | grep -qx "RAW_HAS_SECRET=yes"; then
  echo "Expected raw stdin tar to expose secret.txt without pre-filtering" >&2
  exit 1
fi
if printf '%s\n' "$TAR_CHECK" | grep -qx "secret.txt"; then
  echo "Expected COPY --exclude to omit secret.txt" >&2
  exit 1
fi

tar -C "$TAR_DIR" -czf "$HTTP_DIR/ctx.tar.gz" .
python3 - "$HTTP_DIR" "$LAB_DIR/hport" <<'PY' &
import http.server, sys
root, port_file = sys.argv[1:3]
class Quiet(http.server.SimpleHTTPRequestHandler):
    def __init__(self, *args, **kwargs): super().__init__(*args, directory=root, **kwargs)
    def log_message(self, fmt, *args): pass
srv = http.server.ThreadingHTTPServer(("127.0.0.1", 0), Quiet)
open(port_file, "w").write(str(srv.server_address[1]))
srv.serve_forever()
PY
HPID=$!
for _ in $(seq 1 50); do [ -s "$LAB_DIR/hport" ] && break; sleep 0.1; done
if [ ! -s "$LAB_DIR/hport" ]; then
  echo "HTTP server failed to start" >&2
  exit 1
fi
HPORT=$(cat "$LAB_DIR/hport")

docker build --no-cache --progress=plain -t "$IMG_OK" "http://127.0.0.1:${HPORT}/ctx.tar.gz" > "$LOG_DIR/http_tar.log" 2>&1
HTTP_CHECK=$(docker run --rm "$IMG_OK" sh -eu -c '
  if [ -e /raw_out/secret.txt ]; then echo "HTTP_RAW_HAS_SECRET=yes"; fi
  if [ ! -e /mitigated_out/secret.txt ]; then echo "HTTP_MITIGATED_OK=yes"; fi
  cat /mitigated_out/keep.txt
')
printf '%s\n' "$HTTP_CHECK" | grep -qx "HTTP_RAW_HAS_SECRET=yes"
printf '%s\n' "$HTTP_CHECK" | grep -qx "HTTP_MITIGATED_OK=yes"
printf '%s\n' "$HTTP_CHECK" | grep -qx "TAR_KEEP_${RUN_ID}"

# 3. Remote Git context over 127.0.0.1 smart-HTTP (.dockerignore not applied on BuildKit v0.26.2)
HTTP_BACKEND="$(git --exec-path)/git-http-backend"
if [ ! -x "$HTTP_BACKEND" ]; then
  echo "Missing git-http-backend" >&2
  exit 1
fi
(
  cd "$LAB_DIR/git_work"
  git init -q -b main
  git config user.email "lab@example.com"
  git config user.name "Lab"
  printf 'GIT_KEEP_%s\n' "$RUN_ID" > sub/keep.txt
  printf 'GIT_SECRET_%s\n' "$RUN_ID" > sub/secret.txt
  printf 'secret.txt\n' > sub/.dockerignore
  cat > sub/Dockerfile <<EOF
${SYNTAX_LINE}
FROM ${BASE_IMG}
COPY . /git_raw/
COPY --exclude=secret.txt --exclude=.dockerignore --exclude=Dockerfile . /git_mitigated/
EOF
  git add . && git commit -q -m "init"
  git clone -q --bare "$LAB_DIR/git_work" "$GIT_ROOT/repo.git"
)
python3 - "$GIT_ROOT" "$HTTP_BACKEND" "$LAB_DIR/gport" <<'PY' &
import http.server, os, subprocess, sys
git_root, backend, port_file = sys.argv[1:4]
class GitHandler(http.server.BaseHTTPRequestHandler):
    def log_message(self, fmt, *args): pass
    def handle_cgi(self):
        path_info, _, query = self.path.partition("?")
        env = os.environ.copy()
        env.update({
            "GIT_PROJECT_ROOT": git_root,
            "GIT_HTTP_EXPORT_ALL": "1",
            "PATH_INFO": path_info,
            "QUERY_STRING": query,
            "REQUEST_METHOD": self.command,
            "CONTENT_TYPE": self.headers.get("Content-Type", ""),
        })
        clen = self.headers.get("Content-Length")
        body = self.rfile.read(int(clen)) if clen else b""
        if clen: env["CONTENT_LENGTH"] = clen
        p = subprocess.run([backend], input=body, env=env, capture_output=True)
        head, _, payload = p.stdout.partition(b"\r\n\r\n")
        if not payload and b"\n\n" in p.stdout: head, _, payload = p.stdout.partition(b"\n\n")
        status, headers = 200, []
        for line in head.decode("latin1").splitlines():
            if line.lower().startswith("status:"): status = int(line.split(":", 1)[1].strip().split()[0])
            elif ":" in line: k, v = line.split(":", 1); headers.append((k.strip(), v.strip()))
        self.send_response(status)
        for k, v in headers: self.send_header(k, v)
        self.end_headers()
        self.wfile.write(payload)
    def do_GET(self): self.handle_cgi()
    def do_POST(self): self.handle_cgi()
srv = http.server.ThreadingHTTPServer(("127.0.0.1", 0), GitHandler)
open(port_file, "w").write(str(srv.server_address[1]))
srv.serve_forever()
PY
GPID=$!
for _ in $(seq 1 50); do [ -s "$LAB_DIR/gport" ] && break; sleep 0.1; done
if [ ! -s "$LAB_DIR/gport" ]; then
  echo "Git HTTP server failed to start" >&2
  exit 1
fi
GPORT=$(cat "$LAB_DIR/gport")

docker build --no-cache --progress=plain -t "$IMG_OK" "http://127.0.0.1:${GPORT}/repo.git#main:sub" > "$LOG_DIR/git.log" 2>&1
GIT_CHECK=$(docker run --rm "$IMG_OK" sh -eu -c '
  if [ -e /git_raw/secret.txt ]; then echo "GIT_RAW_HAS_SECRET=yes"; fi
  if [ ! -e /git_mitigated/secret.txt ]; then echo "GIT_MITIGATED_OK=yes"; fi
  cat /git_mitigated/keep.txt
')
printf '%s\n' "$GIT_CHECK" | grep -qx "GIT_RAW_HAS_SECRET=yes"
printf '%s\n' "$GIT_CHECK" | grep -qx "GIT_MITIGATED_OK=yes"
printf '%s\n' "$GIT_CHECK" | grep -qx "GIT_KEEP_${RUN_ID}"

# 4. Named local context 4-way .dockerignore combinations
printf 'EXT_KEEP_%s\n' "$RUN_ID" > "$EXT_DIR/keep.txt"
printf 'EXT_SECRET_%s\n' "$RUN_ID" > "$EXT_DIR/ext_secret.txt"
printf 'EXT_MAIN_RULE_%s\n' "$RUN_ID" > "$EXT_DIR/main_only.txt"
cat > "$LOCAL_DIR/Dockerfile.named" <<EOF
${SYNTAX_LINE}
FROM ${BASE_IMG}
COPY --from=ext . /ext_out/
EOF
cat > "$LOCAL_DIR/Dockerfile.named_neg" <<EOF
${SYNTAX_LINE}
FROM ${BASE_IMG}
COPY --from=ext ext_secret.txt /ext_out/ext_secret.txt
EOF

check_named_case() {
  local label="$1" expected_lines="$2"
  docker build --no-cache --progress=plain --build-context "ext=$EXT_DIR" -f "$LOCAL_DIR/Dockerfile.named" -t "$IMG_OK" "$LOCAL_DIR" > "$LOG_DIR/named_${label}.log" 2>&1
  local got
  got=$(docker run --rm "$IMG_OK" sh -eu -c 'cd /ext_out && find . -type f | sed "s|^\./||" | sort | tr "\n" " " | sed "s/ $//"')
  if [ "$got" != "$expected_lines" ]; then
    echo "Named matrix mismatch ($label): expected '$expected_lines', got '$got'" >&2
    exit 1
  fi
}

# 4a. Neither ignore file present
rm -f "$LOCAL_DIR/.dockerignore" "$EXT_DIR/.dockerignore"
check_named_case "neither" "ext_secret.txt keep.txt main_only.txt"

# 4b. Main context ignore rule only (does NOT filter named local context)
printf 'ext_secret.txt\nmain_only.txt\n' > "$LOCAL_DIR/.dockerignore"
rm -f "$EXT_DIR/.dockerignore"
check_named_case "main_only" "ext_secret.txt keep.txt main_only.txt"

# 4c. Named context's own ignore rule only (filters named context)
rm -f "$LOCAL_DIR/.dockerignore"
printf 'ext_secret.txt\n.dockerignore\n' > "$EXT_DIR/.dockerignore"
check_named_case "ext_only" "keep.txt main_only.txt"
expect_build_fail "$LOCAL_DIR/Dockerfile.named_neg" "$LOCAL_DIR" "$LOG_DIR/named_ext_neg.log" "not found" --build-context "ext=$EXT_DIR"

# 4d. Both ignore files present (named uses its own; main rules ignored on ext)
printf 'main_only.txt\n' > "$LOCAL_DIR/.dockerignore"
printf 'ext_secret.txt\n.dockerignore\n' > "$EXT_DIR/.dockerignore"
check_named_case "both" "keep.txt main_only.txt"

if ! cleanup; then
  echo "ERROR: Lab 3 cleanup failed" >&2
  exit 1
fi

echo "CH18_LAB3_PASS"
```

**Expected Output:** `CH18_LAB3_PASS`, confirming local/stdin-local filtering, non-filtering of stdin/HTTP tarballs and remote Git on `BuildKit v0.26.2`, instruction-scoped `COPY --exclude` filtering on broad `.` sources (not a context-wide security boundary), and the 4-way named local context behavior.

---

### Lab 4 — Cache Optimization and Production Security

**Goal:** Verify exact BuildKit vertex states across excluded, unrelated, and included edits plus comment-only, non-matching-rule, and effective-set `.dockerignore` edits; demonstrate synthetic credential exclusion, `RUN --mount=type=secret`, Dockerfile-specific override risks, and an allowlist configuration.

```bash
#!/usr/bin/env bash
set -euo pipefail
RUN_ID="lab4-$(date +%s)-$$"
LAB_DIR=$(mktemp -d "/tmp/ch18-run-${RUN_ID}-XXXXXX")
CTX_CACHE="$LAB_DIR/ctx_cache"
CTX_SEC="$LAB_DIR/ctx_sec"
CTX_ALLOW="$LAB_DIR/ctx_allow"
LOG_DIR="$LAB_DIR/logs"
mkdir -p "$CTX_CACHE" "$CTX_SEC/docker" "$CTX_ALLOW/src/pkg" "$LOG_DIR"

BASE_IMG="alpine:3.20@sha256:d9e853e87e55526f6b2917df91a2115c36dd7c696a35be12163d44e6e2a4b6bc"
SYNTAX_LINE="# syntax=docker/dockerfile:1.20@sha256:26147acbda4f14c5add9946e2fd2ed543fc402884fd75146bd342a7f6271dc1d"
IMG_BROAD="ch18-lab4-${RUN_ID}:broad"
IMG_SEL="ch18-lab4-${RUN_ID}:sel"
IMG_SEC="ch18-lab4-${RUN_ID}:sec"
IMG_RISK="ch18-lab4-${RUN_ID}:risk"
IMG_ALLOW="ch18-lab4-${RUN_ID}:allow"
IMG_FAIL="ch18-lab4-${RUN_ID}:fail"
CLEANUP_DONE=0

cleanup() {
  local cleanup_err=0
  cd /tmp || true
  for img in "$IMG_BROAD" "$IMG_SEL" "$IMG_SEC" "$IMG_RISK" "$IMG_ALLOW" "$IMG_FAIL"; do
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

AVAIL_BYTES=$(df -B1 --output=avail / | tail -n 1 | tr -d ' ')
if [ "$AVAIL_BYTES" -lt 2684354560 ]; then
  echo "ABORT: / below 2.5 GiB ($AVAIL_BYTES bytes)" >&2
  exit 1
fi

assert_vertex_state() {
  local log_file="$1" pattern="$2" expected_state="$3"
  python3 - "$log_file" "$pattern" "$expected_state" <<'PY'
import re, sys
log_text = open(sys.argv[1], encoding="utf-8", errors="replace").read()
pat, want = sys.argv[2], sys.argv[3]
matches = re.findall(r'^#\d+\s+\[[^\]]+\]\s+.*' + re.escape(pat) + r'.*$', log_text, re.M)
if not matches:
    raise SystemExit(f"Vertex not found for pattern: {pat}")
vid = matches[-1].split()[0]
vlines = [ln for ln in log_text.splitlines() if ln.startswith(vid + " ")]
is_cached = any(ln.strip() == f"{vid} CACHED" for ln in vlines)
is_done = any(ln.startswith(f"{vid} DONE ") for ln in vlines)
actual = "CACHED" if is_cached else ("DONE" if is_done else "UNKNOWN")
if actual != want:
    raise SystemExit(f"Pattern {pat!r} ({vid}) expected {want}, got {actual}\n" + "\n".join(vlines))
PY
}

# --- Part 1: Cache optimization across ignore edits and file changes ---
printf 'APP_V1_%s\n' "$RUN_ID" > "$CTX_CACHE/app.txt"
printf 'UNREL_V1_%s\n' "$RUN_ID" > "$CTX_CACHE/unrelated.txt"
printf 'IGN_V1_%s\n' "$RUN_ID" > "$CTX_CACHE/ignored.log"
# Exclude .dockerignore and Dockerfile.* so rule-set tests isolate effective-source changes
cat > "$CTX_CACHE/.dockerignore" <<'EOF'
ignored.log
.dockerignore
Dockerfile.*
EOF
cat > "$CTX_CACHE/Dockerfile.broad" <<EOF
${SYNTAX_LINE}
FROM ${BASE_IMG}
COPY . /app/
RUN cat /app/app.txt > /app/ran.txt
EOF
cat > "$CTX_CACHE/Dockerfile.sel" <<EOF
${SYNTAX_LINE}
FROM ${BASE_IMG}
COPY app.txt /app/app.txt
RUN cat /app/app.txt > /app/ran.txt
EOF

# 1a. Baseline -> DONE
docker build --progress=plain -f "$CTX_CACHE/Dockerfile.broad" -t "$IMG_BROAD" "$CTX_CACHE" > "$LOG_DIR/c1_b.log" 2>&1
docker build --progress=plain -f "$CTX_CACHE/Dockerfile.sel" -t "$IMG_SEL" "$CTX_CACHE" > "$LOG_DIR/c1_s.log" 2>&1
assert_vertex_state "$LOG_DIR/c1_b.log" "COPY . /app/" "DONE"
assert_vertex_state "$LOG_DIR/c1_b.log" "RUN cat /app/app.txt > /app/ran.txt" "DONE"
assert_vertex_state "$LOG_DIR/c1_s.log" "COPY app.txt /app/app.txt" "DONE"

# 1b. Unchanged inputs -> both CACHED
docker build --progress=plain -f "$CTX_CACHE/Dockerfile.broad" -t "$IMG_BROAD" "$CTX_CACHE" > "$LOG_DIR/c2_b.log" 2>&1
docker build --progress=plain -f "$CTX_CACHE/Dockerfile.sel" -t "$IMG_SEL" "$CTX_CACHE" > "$LOG_DIR/c2_s.log" 2>&1
assert_vertex_state "$LOG_DIR/c2_b.log" "COPY . /app/" "CACHED"
assert_vertex_state "$LOG_DIR/c2_s.log" "COPY app.txt /app/app.txt" "CACHED"

# 1c. Excluded-file modification -> both remain CACHED
printf 'IGN_V2_%s\n' "$RUN_ID" > "$CTX_CACHE/ignored.log"
docker build --progress=plain -f "$CTX_CACHE/Dockerfile.broad" -t "$IMG_BROAD" "$CTX_CACHE" > "$LOG_DIR/c3_b.log" 2>&1
docker build --progress=plain -f "$CTX_CACHE/Dockerfile.sel" -t "$IMG_SEL" "$CTX_CACHE" > "$LOG_DIR/c3_s.log" 2>&1
assert_vertex_state "$LOG_DIR/c3_b.log" "COPY . /app/" "CACHED"
assert_vertex_state "$LOG_DIR/c3_s.log" "COPY app.txt /app/app.txt" "CACHED"

# 1d. Unrelated included file modification -> broad COPY . DONE, selective COPY app.txt CACHED
printf 'UNREL_V2_%s\n' "$RUN_ID" > "$CTX_CACHE/unrelated.txt"
docker build --progress=plain -f "$CTX_CACHE/Dockerfile.broad" -t "$IMG_BROAD" "$CTX_CACHE" > "$LOG_DIR/c4_b.log" 2>&1
docker build --progress=plain -f "$CTX_CACHE/Dockerfile.sel" -t "$IMG_SEL" "$CTX_CACHE" > "$LOG_DIR/c4_s.log" 2>&1
assert_vertex_state "$LOG_DIR/c4_b.log" "COPY . /app/" "DONE"
assert_vertex_state "$LOG_DIR/c4_b.log" "RUN cat /app/app.txt > /app/ran.txt" "DONE"
assert_vertex_state "$LOG_DIR/c4_s.log" "COPY app.txt /app/app.txt" "CACHED"
assert_vertex_state "$LOG_DIR/c4_s.log" "RUN cat /app/app.txt > /app/ran.txt" "CACHED"

# 1e. Comment-only .dockerignore edit -> stays CACHED
cat > "$CTX_CACHE/.dockerignore" <<'EOF'
ignored.log
.dockerignore
Dockerfile.*
# pure comment edit
EOF
docker build --progress=plain -f "$CTX_CACHE/Dockerfile.broad" -t "$IMG_BROAD" "$CTX_CACHE" > "$LOG_DIR/c5_b.log" 2>&1
assert_vertex_state "$LOG_DIR/c5_b.log" "COPY . /app/" "CACHED"

# 1f. Non-matching rule edit (effective source set unchanged) -> stays CACHED
cat > "$CTX_CACHE/.dockerignore" <<'EOF'
ignored.log
.dockerignore
Dockerfile.*
nonexistent_*.tmp
EOF
docker build --progress=plain -f "$CTX_CACHE/Dockerfile.broad" -t "$IMG_BROAD" "$CTX_CACHE" > "$LOG_DIR/c6_b.log" 2>&1
assert_vertex_state "$LOG_DIR/c6_b.log" "COPY . /app/" "CACHED"

# 1g. Rule edit excluding unrelated.txt (effective source set changes!) -> broad DONE, selective CACHED
cat > "$CTX_CACHE/.dockerignore" <<'EOF'
ignored.log
.dockerignore
Dockerfile.*
unrelated.txt
EOF
docker build --progress=plain -f "$CTX_CACHE/Dockerfile.broad" -t "$IMG_BROAD" "$CTX_CACHE" > "$LOG_DIR/c7_b.log" 2>&1
docker build --progress=plain -f "$CTX_CACHE/Dockerfile.sel" -t "$IMG_SEL" "$CTX_CACHE" > "$LOG_DIR/c7_s.log" 2>&1
assert_vertex_state "$LOG_DIR/c7_b.log" "COPY . /app/" "DONE"
assert_vertex_state "$LOG_DIR/c7_b.log" "RUN cat /app/app.txt > /app/ran.txt" "DONE"
assert_vertex_state "$LOG_DIR/c7_s.log" "COPY app.txt /app/app.txt" "CACHED"
if docker run --rm "$IMG_BROAD" test -e /app/unrelated.txt; then
  echo "Expected unrelated.txt to be excluded after rule change" >&2
  exit 1
fi

# 1h. Included app.txt modification -> selective COPY & downstream RUN execute DONE
printf 'APP_V2_%s\n' "$RUN_ID" > "$CTX_CACHE/app.txt"
docker build --progress=plain -f "$CTX_CACHE/Dockerfile.sel" -t "$IMG_SEL" "$CTX_CACHE" > "$LOG_DIR/c8_s.log" 2>&1
assert_vertex_state "$LOG_DIR/c8_s.log" "COPY app.txt /app/app.txt" "DONE"
assert_vertex_state "$LOG_DIR/c8_s.log" "RUN cat /app/app.txt > /app/ran.txt" "DONE"
if [ "$(docker run --rm "$IMG_SEL" cat /app/ran.txt)" != "APP_V2_${RUN_ID}" ]; then
  echo "Unexpected selective /app/ran.txt output" >&2
  exit 1
fi

# --- Part 2: Synthetic credential exclusion, secret mounts, override risks, and allowlist ---
printf 'SYNTH_ENV_SECRET=DEMO_SECRET_%s\n' "$RUN_ID" > "$CTX_SEC/synthetic.env"
printf 'SAFE_CODE_%s\n' "$RUN_ID" > "$CTX_SEC/main.txt"
printf 'SYNTH_MOUNT_TOK_%s' "$RUN_ID" > "$LAB_DIR/api_tok.secret"
cat > "$CTX_SEC/.dockerignore" <<'EOF'
synthetic.env
.dockerignore
Dockerfile*
docker/
EOF

cat > "$CTX_SEC/Dockerfile.neg" <<EOF
${SYNTAX_LINE}
FROM ${BASE_IMG}
COPY synthetic.env /app/synthetic.env
EOF
SEC_RC=0
if docker build --no-cache --progress=plain -f "$CTX_SEC/Dockerfile.neg" -t "$IMG_FAIL" "$CTX_SEC" > "$LOG_DIR/sec_neg.log" 2>&1; then
  SEC_RC=0
else
  SEC_RC=$?
fi
if [ "$SEC_RC" -eq 0 ]; then
  echo "Expected synthetic.env COPY to fail under .dockerignore" >&2
  exit 1
fi

cat > "$CTX_SEC/Dockerfile.safe" <<EOF
${SYNTAX_LINE}
FROM ${BASE_IMG}
COPY . /app/
RUN --mount=type=secret,id=api_tok,target=/run/secrets/api_tok,required=true \
    sh -eu -c 'test -s /run/secrets/api_tok && printf "AUTH_STEP_OK_%s\n" "${RUN_ID}" > /app/auth_status.txt'
EOF
docker build --no-cache --progress=plain \
  --secret "id=api_tok,src=$LAB_DIR/api_tok.secret" \
  -f "$CTX_SEC/Dockerfile.safe" -t "$IMG_SEC" "$CTX_SEC" > "$LOG_DIR/sec_ok.log" 2>&1

SAFE_OUT=$(docker run --rm "$IMG_SEC" sh -eu -c '
  if [ -e /app/synthetic.env ] || [ -e /run/secrets/api_tok ]; then exit 1; fi
  cat /app/auth_status.txt
')
if [ "$SAFE_OUT" != "AUTH_STEP_OK_${RUN_ID}" ]; then
  echo "Unexpected secret-mount verification output: $SAFE_OUT" >&2
  exit 1
fi
if docker history --no-trunc "$IMG_SEC" | grep -q "SYNTH_MOUNT_TOK_${RUN_ID}"; then
  echo "ERROR: synthetic secret appeared in docker history" >&2
  exit 1
fi

# Demonstrate Dockerfile-specific override risk (omits synthetic.env!)
cat > "$CTX_SEC/docker/risky.Dockerfile.dockerignore" <<'EOF'
.dockerignore
docker/
EOF
cat > "$CTX_SEC/docker/risky.Dockerfile" <<EOF
${SYNTAX_LINE}
FROM ${BASE_IMG}
COPY . /app/
EOF
docker build --no-cache --progress=plain -f "$CTX_SEC/docker/risky.Dockerfile" -t "$IMG_RISK" "$CTX_SEC" > "$LOG_DIR/risky.log" 2>&1
if docker run --rm "$IMG_RISK" test -e /app/synthetic.env; then
  :
else
  echo "Expected risky.Dockerfile.dockerignore replacement to expose synthetic.env" >&2
  exit 1
fi

# Allowlist strategy (* + explicit !) vs denylist
printf 'module example.invalid/app\n' > "$CTX_ALLOW/go.mod"
printf 'package main\n' > "$CTX_ALLOW/src/main.go"
printf 'package pkg\n' > "$CTX_ALLOW/src/pkg/util.go"
printf 'SYNTH_ENV_%s\n' "$RUN_ID" > "$CTX_ALLOW/synthetic.env"
printf 'UNWANTED_DOC_%s\n' "$RUN_ID" > "$CTX_ALLOW/README.md"
cat > "$CTX_ALLOW/.dockerignore" <<'EOF'
*
!go.mod
!src/
EOF
cat > "$CTX_ALLOW/Dockerfile" <<EOF
${SYNTAX_LINE}
FROM ${BASE_IMG}
COPY . /src_app/
EOF
docker build --no-cache --progress=plain -f "$CTX_ALLOW/Dockerfile" -t "$IMG_ALLOW" "$CTX_ALLOW" > "$LOG_DIR/allow.log" 2>&1
ALLOW_INV=$(docker run --rm "$IMG_ALLOW" sh -eu -c 'cd /src_app && find . -type f | sed "s|^\./||" | sort')
EXPECTED_ALLOW=$(cat <<'EOF'
go.mod
src/main.go
src/pkg/util.go
EOF
)
if [ "$ALLOW_INV" != "$EXPECTED_ALLOW" ]; then
  echo "Allowlist inventory mismatch: $ALLOW_INV" >&2
  exit 1
fi

if ! cleanup; then
  echo "ERROR: Lab 4 cleanup failed" >&2
  exit 1
fi

echo "CH18_LAB4_PASS"
```

**Expected Output:** `CH18_LAB4_PASS`, verifying cache stability on comment/no-op edits (when `.dockerignore` is excluded), cache invalidation on effective-set edits, synthetic secret absence from the inspected container filesystem and `docker history --no-trunc`, Dockerfile-specific override risks, and allowlist filtering.

---

## 7. Troubleshooting and Diagnostic Workflow

### 7.1 `.dockerignore` Filtering & Cache Diagnostic Flow

```mermaid
flowchart TD
    SYM["Unexpected .dockerignore Filtering,<br/>Missing File, Leak, or Cache Miss"] --> CLS{"What symptom occurred?"}

    CLS -- "COPY failed: source<br/>file not found" --> MISS{"Is file inside<br/>positional context?"}
    MISS -- "Yes" --> MCHK["Check dockerfile.dockerignore next to -f<br/>Check root-anchored vs nested path<br/>Check if negation precedes exclusion"]
    MISS -- "No" --> WIDEN["Adjust context PATH or use --build-context<br/>(ignore files cannot include external dirs)"]

    CLS -- "Unwanted file or secret<br/>leaked into image" --> LEAK{"Which context source<br/>was used?"}
    LEAK -- "Local dir or -f - dir" --> LFIX["Check dockerfile.dockerignore override,<br/>'[!a]' vs Go '[^a]' trap, and late '!' rules<br/>(never rely on RUN rm; use --mount=type=secret)"]
    LEAK -- "Named dir, Git, tar,<br/>or COPY --from=stage" --> BFIX["Put .dockerignore inside named dir itself;<br/>for Git/tar/stages use COPY --exclude or<br/>pre-filter tar before building"]

    CLS -- "Broad COPY cache invalidated<br/>unexpectedly" --> CACHE["Exclude .dockerignore and Dockerfile*<br/>from COPY . ., or switch to selective COPY<br/>and check --progress=plain vertices"]
```

*Figure 3: Troubleshooting flowchart for `.dockerignore` exclusion failures, unexpected leaks across context types, and BuildKit cache invalidation.*

### 7.2 Quick Diagnostic Reference

| Symptom | Likely Root Cause | Diagnostic Command | Fix |
| :--- | :--- | :--- | :--- |
| **`COPY` fails with `not found` despite file existing on disk** | Excluded by `.dockerignore` or `<dockerfile>.dockerignore` | Check ignore file next to `-f` and context root | Add `!path` after broad exclusions (or fix `filepath.Clean`/root anchor) |
| **Root `.dockerignore` ignored when using `-f`** | `<dockerfile>.dockerignore` next to `-f` replaced root rules | `ls -la "$(dirname <dockerfile>)/*.dockerignore"` | Merge desired exclusions into `<dockerfile>.dockerignore` |
| **`[!a]` excluded `a` instead of keeping it** | Go `filepath.Match` treats `[!a]` as literal `!` or `a` | Test rule on a small scratch tree | Use Go character-class negation `[^a]` |
| **Nested `file.txt` not ignored by `file.txt`** | `.dockerignore` patterns anchor to context root `/` | Inspect path depth relative to context root | Use `**/file.txt` |
| **Remote Git or tarball copied ignored files** | `.dockerignore` not applied to remote Git/tar streams on `BuildKit v0.26.2` | `docker run --rm <img> ls -la /dest` | Pre-filter tarballs or use `COPY --exclude=...` / selective `COPY` |
| **Comment edit in `.dockerignore` busts `COPY . .`** | `.dockerignore` itself is not excluded from `COPY . .` | `docker buildx build --progress=plain` | Add `.dockerignore` and `Dockerfile*` to `.dockerignore` |

---

## 8. Architectural Knowledge Checks

### Check 1: Pattern Semantics (`[!a]` vs. `[^a]`, Root Anchoring, and `**`)
**Scenario:** An engineer migrates `.gitignore` directly to `.dockerignore` containing:
```dockerignore
secret.env
[!a].cfg
logs/
!logs/keep.log
```
They expect `sub/secret.env` to be excluded, `a.cfg` to be kept while `b.cfg` is excluded, and `logs/keep.log` to be excluded (as in Git).

**Question:** Which three expectations are wrong on `Docker 29.1.3` / Moby `patternmatcher`?

<details>
<summary>Expected Reasoning, Correct Answer, and Common Misconception</summary>

- **Expected Reasoning:** Contrast `.dockerignore` root-anchoring, Go `filepath.Match` negation syntax (`[^a]` vs. `[!a]`), and top-to-bottom descendant re-inclusion against `.gitignore`.
- **Correct Answer:**
  1. `secret.env` anchors to the context root `/` in `.dockerignore`, so `sub/secret.env` is **not** excluded (requires `**/secret.env`).
  2. `[!a].cfg` in Go `filepath.Match` matches literal `'!'` or `'a'`—so `a.cfg` (and `!.cfg`) is **excluded** and `b.cfg` is **kept**; use `[^a].cfg` for character-class negation.
  3. Because Docker evaluates all rules top-to-bottom without pruning `logs/` before checking negations, `!logs/keep.log` **after** `logs/` **re-includes** `logs/keep.log`.
- **Common Misconception:** Assuming `.gitignore` and `.dockerignore` share identical anchoring, character-class negation, and directory-pruning semantics.

</details>

### Check 2: `<dockerfile>.dockerignore` Replacement Risk and Frontend Visibility
**Scenario:** A monorepo's root `.dockerignore` excludes `.env`, `*.pem`, `.git`, and `Dockerfile*`. A developer adds `docker/dev.Dockerfile` and `docker/dev.Dockerfile.dockerignore` containing only `*.tmp` and `Dockerfile*`. A security reviewer warns that `.env` is now exposed to `COPY . /app/` in `dev.Dockerfile`, while the developer counters that `docker/dev.Dockerfile` could still build even after adding `docker/dev.Dockerfile` to the ignore file.

**Question:** Why is the security reviewer right about `.env`, and why did `dev.Dockerfile` still build?

<details>
<summary>Expected Reasoning, Correct Answer, and Common Misconception</summary>

- **Expected Reasoning:** Distinguish `<dockerfile>.dockerignore` replacement semantics from additive merging, and separate frontend instruction reading from `COPY` context filtering.
- **Correct Answer:** Because `docker/dev.Dockerfile.dockerignore` sits beside `-f docker/dev.Dockerfile`, Buildx/BuildKit **replaces** root `.dockerignore` entirely instead of merging it—so `.env`, `*.pem`, and `.git` are no longer excluded for `dev.Dockerfile`. Meanwhile, excluding `docker/dev.Dockerfile` inside an ignore file only hides it from `COPY`/`ADD` instructions; the BuildKit frontend still reads `-f docker/dev.Dockerfile` and the ignore file to execute the build.
- **Common Misconception:** Assuming `<dockerfile>.dockerignore` extends root `.dockerignore` additively, or assuming ignoring a `Dockerfile` prevents `docker build -f` from executing it.

</details>

### Check 3: Context-Type Filter Boundaries (Named Local, Git, and Tarballs)
**Scenario:** A CI job builds from a local directory with `.dockerignore` excluding `secret.txt`, and also runs three variations: (a) `--build-context shared=../shared` without a `.dockerignore` inside `../shared`, (b) `tar -czf - . | docker build -` from a directory containing `.dockerignore`, and (c) `docker build https://git.example.invalid/repo.git#<40-char-sha>` where the repo root `.dockerignore` lists `secret.txt`. All three builds run `COPY . /out/` (or `COPY --from=shared . /out/`).

**Question:** On `Docker 29.1.3` / `BuildKit v0.26.2`, where does `secret.txt` appear in `/out/`, and how should each case be fixed?

<details>
<summary>Expected Reasoning, Correct Answer, and Common Misconception</summary>

- **Expected Reasoning:** Evaluate ignore-file attachment per context provider (`local` main vs. named local context vs. stdin tar/remote Git).
- **Correct Answer:** `secret.txt` ends up in `/out/` in **all three** cases: (a) a named local context `--build-context shared=...` uses only `../shared/.dockerignore`, never the main context's `.dockerignore`; (b) pre-built stdin tarballs and (c) remote Git contexts did not filter through `.dockerignore` on `BuildKit v0.26.2`. Fix by adding `../shared/.dockerignore` (or `COPY --from=shared --exclude=secret.txt`), pre-excluding `secret.txt` before `tar` (`tar --exclude=secret.txt`), and using `COPY --exclude=secret.txt` or selective `COPY` in Git builds.
- **Common Misconception:** Assuming the main `.dockerignore` filters named `--build-context` directories, or assuming `.dockerignore` inside tarballs and Git URLs filters automatically across every builder.

</details>

### Check 4: `.dockerignore` Cache Isolation and Secret Safety
**Scenario:** A `Dockerfile` has `COPY . /app/` (with `.dockerignore` itself **not** listed inside `.dockerignore`) followed by `RUN ./test.sh`. The developer edits a `# comment` in `.dockerignore` and notices `COPY . /app/` re-executed (`DONE`), then removes `.env` via `RUN rm -f /app/.env` instead of using `.dockerignore` or `RUN --mount=type=secret`.

**Question:** Why did editing a comment bust `COPY . /app/`, and why is `RUN rm -f /app/.env` unsafe?

<details>
<summary>Expected Reasoning, Correct Answer, and Common Misconception</summary>

- **Expected Reasoning:** Separate `.dockerignore` file-content inclusion in `COPY .` from effective rule-set changes, and apply append-only OCI layer semantics (`RUN rm` whiteouts).
- **Correct Answer:** Because `.dockerignore` was not excluded from `COPY . /app/`, the `.dockerignore` file itself was part of `COPY .`'s hashed inputs; changing a comment changed `.dockerignore`'s file bytes and invalidated `COPY . /app/`. (Excluding `.dockerignore` and `Dockerfile*` isolates comment/no-op rule edits so `COPY .` stays `CACHED`.) Second, `RUN rm -f /app/.env` only records a whiteout entry in the `RUN` layer—`.env` bytes remain extractable from the earlier `COPY` layer tarball. Exclude `.env` via `.dockerignore` and supply build credentials exclusively through `RUN --mount=type=secret`.
- **Common Misconception:** Thinking `.dockerignore` is automatically invisible to `COPY .`, or thinking `RUN rm` erases copied files from image layers.

</details>

---

## 9. Engineering Takeaways and Transition to Image Inspection

### Production `.dockerignore` Checklist

1. **Test Against Moby Matcher Rules:** Remember root-anchoring (`**/file` for nested paths), Go `filepath.Match` negation (`[^a]`, not `[!a]`), column-0 `#` comments, `filepath.Clean` normalization, and top-to-bottom last-match ordering.
2. **Exclude `Dockerfile*` and `.dockerignore` from `COPY . .`:** Keeps build definitions out of `/app` and prevents comment/no-op rule edits from busting `COPY` caches.
3. **Audit `<dockerfile>.dockerignore` and Non-Local Contexts:** `<dockerfile>.dockerignore` beside `-f` **replaces** root `.dockerignore`; named local contexts use only their own `.dockerignore`; and pre-built tarballs / remote Git contexts require pre-filtering or `COPY --exclude=...` (`1.19+`).
4. **Never Treat `.dockerignore` as Secret Management:** Use allowlists (`*` + `!src/`) where strict contexts matter, and pass genuine build credentials solely through `RUN --mount=type=secret`.

### Authoritative References & Cross-References

- **Official Documentation:**
  - [Dockerfile Reference: `.dockerignore` file](https://docs.docker.com/reference/dockerfile/#dockerignore-file)
  - [Docker Build Context](https://docs.docker.com/build/building/context/) & [Build Cache Invalidation](https://docs.docker.com/build/cache/invalidation/)
  - [Build Secrets](https://docs.docker.com/build/building/secrets/)
  - [Moby `patternmatcher` / `ignorefile` Package](https://pkg.go.dev/github.com/moby/patternmatcher)
- **Next Topic:** Proceed to [Chapter 19: Docker Image Inspection](19-image-inspection.md) to verify resulting image configurations, layer histories, `rootfs.diff_ids`, and exported tarballs using `docker image inspect`, `docker history`, and `docker save`.
- **Related Deep-Dive Chapters:**
  - [Chapter 03 (`COPY`)](03-copy-instruction.md), [Chapter 04 (`ADD`)](04-add-instruction.md), [Chapter 05 (`RUN`)](05-run-instruction.md), [Chapter 09 (`ARG`)](09-arg-instruction.md), [Chapter 16 (`COPY vs. ADD`)](16-copy-vs-add.md) & [Chapter 17 (`Build Context`)](17-build-context.md)
  - [Chapter 20 (`BuildKit`)](20-buildkit.md), [Chapter 21 (`Layer Caching Internals`)](21-layer-caching-internals.md) & [Chapter 23 (`Container Security`)](23-container-security.md)
