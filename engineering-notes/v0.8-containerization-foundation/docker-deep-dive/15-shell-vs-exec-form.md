# Shell Form vs. Exec Form Explained: Argument Parsing, Shell Semantics, Process Trees, and Signal Safety

---

## 1. Shell Form vs. Exec Form — Overview and Mental Model

### 1.1 Command Strings vs. Argument Vectors

Every `Dockerfile` instruction that executes a command—at build time (`RUN`), at container startup (`CMD`, `ENTRYPOINT`), or on a periodic health timer (`HEALTHCHECK`)—ultimately results in an **argument vector (`argv[]`)** passed to the operating system's executable loader. The difference between **shell form** and **exec form** determines *who* turns your `Dockerfile` text into that `argv[]` array:

- **Shell form** supplies a single **command string** (for example, `CMD python3 app.py --port $PORT`). Docker's builder wraps that string in a shell invocation (`["/bin/sh", "-c", "<command>"]` by default on Linux) so a command interpreter parses quotes, expands `$VAR`, resolves pipelines, and splits words at execution time.
- **Exec form** supplies an explicit **JSON string array** (for example, `CMD ["python3", "app.py", "--port", "8080"]`). Each JSON element maps one-to-one into `argv[0]`, `argv[1]`, ..., bypassing any implicit shell parser.

> [!IMPORTANT]
> **Separate Six Parsing and Execution Boundaries Before Debugging:**
> Failures attributed to "Docker" almost always arise at a different stage than the engineer expects. Keep these six boundaries strictly distinct:
> 1. **Dockerfile Frontend Parsing:** Tokenizing instructions, validating JSON arrays (or falling back where grammar permits), and recording `SHELL` rewrites into image config or LLB steps.
> 2. **Dockerfile-Supported Environment Replacement:** Substituting `ARG`/`ENV` placeholders on instructions that support frontend substitution—distinct from BuildKit terminal progress display rendering, which can display substituted values even when the container step actually received literal strings.
> 3. **Shell Parsing & Expansion (Only If a Shell Runs):** Tokenizing quotes, parameter expansion (`$VAR`), word splitting, pathname globbing (`*`), pipelines, and redirection inside `/bin/sh` (or custom `SHELL`).
> 4. **Executable Resolution:** Looking up an unqualified binary name across `PATH` (handled by the shell or container runtime launcher) versus executing an explicit filesystem path (`/usr/bin/...`), and distinguishing shell built-ins from standalone binaries.
> 5. **Application Argument Interpretation:** How the target program itself parses flags, subcommands, and operands from `argv[]` once started.
> 6. **Runtime Process Creation vs. Executable Replacement:** Creating a child process (`fork`/`clone`) versus replacing the current process image in place (`execve(2)`).

```dockerfile
# syntax=docker/dockerfile:1.20
FROM alpine:3.20

ENV GREETING="hello world"

# Shell form: active SHELL (/bin/sh -c) runs at execution time and expands $GREETING
CMD echo "msg=$GREETING"

# Exec form: /bin/echo runs directly with literal "$GREETING" (no implicit shell)
CMD ["/bin/echo", "$GREETING"]

# Exec form explicitly launching a shell: shell dependency is visible and intentional
CMD ["/bin/sh", "-c", "printf 'msg=%s\n' \"$GREETING\""]
```

### 1.2 Choosing the Form Based on Required Behavior

Do not treat exec form as blindly superior in every context. Build steps that intentionally chain commands (`&&`), redirect streams (`>`), or pipe data (`|`) rely on shell features, whereas runtime service entrypoints usually benefit from direct executable ownership (`argv[]` preservation and PID 1 clarity):

- **Use exec form (`["bin", "arg"]`)** when starting applications cleanly, shipping minimal or distroless images without `/bin/sh`, preserving multiword or empty arguments, or pairing `ENTRYPOINT` with `CMD` default parameters.
- **Use shell form or explicit `["/bin/sh", "-c", "..."]`** only when shell features (runtime `$ENV` expansion, pipelines, redirection, multi-step initialization) are genuinely required—and use `exec "$@"` when a wrapper script hands off to a long-running runtime service.

---

## 2. Visual Command Parsing and Execution Lifecycle

### 2.1 Four-Stage Execution Architecture

The architecture below traces command forms from `Dockerfile` compilation and `SHELL` resolution through POSIX `argv[]` rules, `execve(2)` PID 1 behavior, and production hardening:

![Shell Form vs. Exec Form Parsing, Argument Boundaries, Process Creation, and Signal Lifecycle](assets/shell-vs-exec/shell-vs-exec-command-execution-lifecycle.svg)

1. **Dockerfile Frontend Parsing:** Validates strict JSON double quotes (`"..."`) and escaped backslashes (`\\`). Malformed bracketed syntax on `RUN`, `CMD`, `ENTRYPOINT`, and `HEALTHCHECK` may fall back to shell form with warnings, whereas `SHELL` requires valid JSON and rejects invalid syntax at parse time.
2. **Shell vs. Exec Resolution:** Applies custom `SHELL` rewrites to subsequent shell-form `RUN`, `CMD`, and `ENTRYPOINT` steps within a stage (and derived stages), while leaving exec arrays untouched, bypassing `SHELL` on `docker run` CLI overrides, and leaving `HEALTHCHECK` probes on Docker's `CMD` / `CMD-SHELL` path.
3. **Argument & Process Creation:** Applies POSIX shell quoting, splitting, globbing, and `sh -c` `$0`/`$@` mapping when a shell runs; passes intact tokens directly otherwise. Distinguishes `fork`/`clone` from `execve(2)` in-place image replacement, single-command shell optimization vs. persistent shell wrappers, `--init`, and `docker inspect` vs. `/proc/1/cmdline`.
4. **Signals & Production Hardening:** Connects PID 1 signal delivery (`docker stop` -> `SIGTERM` -> grace timeout -> `SIGKILL`) to wrapper forwarding, minimal/distroless images without `/bin/sh`, `pipefail` portability (`POSIX.1-2024` vs. older shells), injection-safe argument handling, and Compose/Kubernetes mapping.

### 2.2 Command Parsing and Execution Decision Flow

```mermaid
flowchart TD
    SRC["Dockerfile Instruction<br/>(RUN / CMD / ENTRYPOINT / HEALTHCHECK)"] --> CHK{"Valid JSON String<br/>Array [...]?"}
    CHK -->|"Yes"| EXEC["Exec Form<br/>Store Exact argv Array"]
    CHK -->|"No (string or<br/>rejected JSON)"| IS_HC{"Instruction is<br/>HEALTHCHECK?"}
    IS_HC -->|"Yes"| HCSH["Store CMD-SHELL String<br/>(Daemon runs /bin/sh -c)"]
    IS_HC -->|"No (RUN / CMD / EP)"| PRE["Prepend Active SHELL<br/>(Linux default: /bin/sh -c)"]

    EXEC --> NEEDSH{"Target Binary<br/>Is a Shell?"}
    NEEDSH -->|"No (app binary)"| DIRECT["Pass Literal Tokens Directly<br/>(No word split, glob, or $VAR expansion)"]
    NEEDSH -->|"Yes (explicit sh -c)"| SHRUN["Run Shell Parser &amp; Expansion"]
    PRE --> SHRUN
    HCSH --> SHRUN

    SHRUN --> INTERP["Expand Quotes, $VAR, Globs &amp; Pipes<br/>Check $0 vs $@ Arg Mapping"]
    DIRECT --> PROC["Runtime Loader / execve()"]
    INTERP --> OPT{"Explicit exec or<br/>Single-Cmd Shell Optimization?"}
    OPT -->|"Yes"| PROC
    OPT -->|"No (wrapper / compound / pipe)"| PARENT["Shell Stays PID 1<br/>Application Runs as Child PID"]
    PROC --> PID1["Application Owns Target PID<br/>(Exec Form / exec Handoff)"]
```

---

## 3. Syntax, Argument Boundaries, and Shell Interpretation

### 3.1 JSON Exec Syntax, Escaping, and Malformed JSON Behavior

According to the [Dockerfile reference](https://docs.docker.com/reference/dockerfile/#exec-form-entrypoint-example), exec form is parsed as a **JSON array of double-quoted strings**:

- **Double Quotes Only:** JSON mandates double quotes (`"..."`). Single-quoted strings (`['echo', 'hi']`) are invalid JSON.
- **Backslash Escaping:** Inside JSON strings, backslashes must be escaped (`\\`). This matters especially for Windows paths (`["C:\\app\\bin.exe"]`) or escaped quotes inside explicit `sh -c` payloads (`["/bin/sh", "-c", "printf '%s\\n' \"$VAR\""]`).

When an instruction contains malformed JSON-like brackets, **do not assume every instruction falls back identically**. Empirical verification on `Docker 29.1.3` / `BuildKit v0.26.2` (`docker/dockerfile:1.20`) establishes:

| Malformed Case | Parser Outcome (`dockerfile:1.20`) | Resulting Image Config / Execution |
| :--- | :--- | :--- |
| **`CMD ['/bin/echo', 'sq']`** | Builds (`RC=0`) with `JSONArgsRecommended` warning | Falls back to shell form: `["/bin/sh", "-c", "['/bin/echo', 'sq']"]` |
| **`CMD ["/bin/echo", "uc"`** *(unclosed)* | Builds (`RC=0`) with `JSONArgsRecommended` warning | Falls back to shell form: `["/bin/sh", "-c", "[\"/bin/echo\", \"uc\""]` |
| **`CMD ["/bin/echo", "tc",]`** *(trailing comma)* | Builds (`RC=0`) with `JSONArgsRecommended` warning | Falls back to shell form: `["/bin/sh", "-c", "[\"/bin/echo\", \"tc\",]"]` |
| **`RUN ["/bin/echo", "tc",]`** | Falls back to shell form, then fails step (`RC=1`, inner exit `127`) | BuildKit runs `/bin/sh -c '["/bin/echo", "tc",]'` -> command not found |
| **`HEALTHCHECK CMD ['/bin/true']`** | Builds (`RC=0`) cleanly | Stored as `{"Test": ["CMD-SHELL", "['/bin/true']"]}`; fails probes at runtime |
| **`SHELL ['/bin/sh', '-c']`** | **Build rejected immediately at parse time (`RC=1`)** | `dockerfile parse error ... SHELL requires the arguments to be in JSON form` |

Because `SHELL` accepts JSON-array syntax exclusively, malformed JSON triggers an immediate parse error, whereas instructions with a shell-form grammar treat invalid bracketed text as a shell command string.

### 3.2 Frontend Substitution vs. Build Display vs. Runtime Shell Expansion

A subtle diagnostic trap in BuildKit is confusing **progress output rendering** with **actual execution input**:

- On `docker/dockerfile:1.20` with `ARG BARG=val_arg` and `ENV EENV=val_env`:
  - `RUN ["/bin/sh", "-c", "printf '%s|%s\n' '$BARG' '$EENV' > /tmp/out"]` displayed `val_arg` in BuildKit's terminal progress step summary (`RUN ["/bin/sh", "-c", "printf ... 'val_...`), **yet the container wrote literal `$BARG|$EENV` into `/tmp/out`** because `/bin/sh -c` saw single-quoted `'$BARG'`!
  - Meanwhile, `CMD ["/bin/echo", "$BARG", "${EENV}"]` stored `["/bin/echo", "$BARG", "${EENV}"]` verbatim in `Config.Cmd` and printed `$BARG ${EENV}` at runtime.

Always verify variable substitution from **written artifacts, runtime output, or `docker image inspect`**, never from BuildKit progress display lines alone. For full `ARG`/`ENV` scoping rules, see [Chapter 08 (`ENV`)](08-env-instruction.md) and [Chapter 09 (`ARG`)](09-arg-instruction.md).

### 3.3 Quoting, Word Splitting, Globbing, and Empty Arguments

When a shell executes commands—either via shell form or inside an explicit `sh -c` / shell wrapper—[POSIX Shell Command Language](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap02.html) rules apply:

- **Double quotes (`"$VAR"`, `"$@"`):** Allow `$VAR` and `$(cmd)` substitution while suppressing `IFS` word splitting and pathname globbing, and preserving empty string (`""`) tokens.
- **Single quotes (`'$VAR'`):** Preserve every character literally inside the quotes; no parameter expansion, splitting, or globbing occurs.
- **Unquoted expansions (`$VAR`, `$@`, `$*`):** Subject the expanded text to **field splitting** (splitting on whitespace/`IFS`), **pathname expansion** (expanding `*`, `?`, `[...]` against matching files), and **complete removal of empty strings** (`""` vanishes!).
- **Literal shell operators in exec form:** Tokens such as `"&&"`, `"|"`, `">"`, `"$(id)"`, and `"*.cfg"` inside `["bin", ...]` bypass shell parsing completely and arrive as literal `argv[]` elements unless the invoked program itself chooses to parse them.

### 3.4 Explicit `sh -c` and Positional Parameters (`$0`, `$1`, `$@`, `$*`)

When launching a shell explicitly via exec form (e.g., `ENTRYPOINT ["/bin/sh", "-c", "..."]`) and appending runtime arguments via `CMD` or `docker run IMAGE arg1 arg2`, POSIX `sh -c command_string [command_name [argument ...]]` binds the **very first trailing argument to `$0`** (not `$1`!) and puts remaining tokens into `$1`, `$2`, and `"$@"`:

- **Buggy pattern:** `ENTRYPOINT ["/bin/sh", "-c", "exec mybin \"$@\""]` with `CMD ["serve", "--port=8080"]` runs `mybin --port=8080`, silently dropping `"serve"` into `$0`!
- **Correct pattern:** Include an explicit placeholder for `$0` such as `"_"` (or a meaningful command name):
  ```dockerfile
  ENTRYPOINT ["/bin/sh", "-c", "exec mybin \"$@\"", "_"]
  CMD ["serve", "--port=8080"]
  ```
  Here `"_"` fills `$0`, and `"$@"` expands cleanly to two discrete tokens `"serve"` and `"--port=8080"`. By contrast, `"$*"` joins all positional arguments into a single string separated by the first character of `IFS` (losing boundaries), and unquoted `$@` re-splits tokens containing spaces or globs.

### 3.5 Argument Boundaries vs. Shell Syntax Re-Parsing (`eval` & Command Injection)

> [!CAUTION]
> **Do Not Conflate Unquoted Expansion With Arbitrary Shell Command Execution:**
> Expanding an unquoted variable (`$INPUT` or unquoted `$@`) inside `/bin/sh` performs **word splitting and globbing**, *not* a fresh lexical scan for `;`, `&&`, or `|`. A literal `;` inside `"hello; touch /tmp/x"` expanded via unquoted `$1` splits on whitespace into `"hello;"`, `"touch"`, `"/tmp/x"`—it does **not** run `touch` as a second command.

Command injection happens when an extra **shell-parsing pass** re-reads expanded strings as shell syntax—for example via `eval "$@"`, `eval "mybin $USER_ARG"`, or concatenating untrusted tokens into `/bin/sh -c "... $1 ..."`:

| Pattern | Input Token `"; touch /tmp/inj"` | Result | Security & Boundary Takeaway |
| :--- | :--- | :--- | :--- |
| **`exec mybin "$@"`** *(quoted)* | Preserved as 1 literal `argv[1]` | `mybin` sees exact string `"; touch /tmp/inj"`; `/tmp/inj` **not** created | Preserves boundaries safely; **note:** does *not* block application-level flag/option injection (e.g., `"--admin"`) |
| **`mybin $@`** *(unquoted)* | Split on whitespace (`IFS`) into 3 args | `mybin` sees `";"`, `"touch"`, `"/tmp/inj"`; `/tmp/inj` **not** created | Breaks filenames/messages with spaces, drops `""`, expands `*` globs |
| **`eval "mybin $@"` / `sh -c "mybin $1"`** | Re-parsed by shell grammar | `mybin` executes, then `;` starts `touch /tmp/inj`! | **Command injection:** never pass external input into `eval` or concatenated `sh -c` strings |

---

## 4. Execution Semantics Across Dockerfile Instructions

Chapters [05 (`RUN`)](05-run-instruction.md), [06 (`CMD`)](06-cmd-instruction.md), [07 (`ENTRYPOINT`)](07-entrypoint-instruction.md), and [14 (`HEALTHCHECK`)](14-healthcheck-instruction.md) detail each instruction's layer caching, inheritance resets, wrapper scripts, and probe scheduling. The unified matrix below summarizes how shell form, exec form, `SHELL`, and CLI overrides interact across all five:

| Instruction / Context | Build vs. Runtime | Shell Form Stored / Executed As | Exec Form Stored / Executed As | Custom `SHELL` Effect (`Engine 29.1.3`) | Override / Composition Behavior |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`RUN`** ([Ch 05](05-run-instruction.md)) | **Build time** (commits snapshot on exit `0`) | Runs `<active SHELL> "<cmd>"` inside build sandbox | Runs exact `argv[]` inside build sandbox (no implicit shell) | Preceding `SHELL` wraps subsequent shell-form `RUN` & inherits into derived `FROM` stages; ignored by exec `RUN` | Multiple `RUN` lines execute sequentially; only filesystem state persists |
| **`CMD`** ([Ch 06](06-cmd-instruction.md)) | **Runtime default** (`empty_layer: true` metadata) | Frontend writes `<active SHELL> + ["<cmd>"]` into `Config.Cmd` | Writes JSON array verbatim into `Config.Cmd` | Preceding `SHELL` bakes into shell-form `Config.Cmd`; derived stage inherits `Config.Shell` | Last `CMD` wins; replaced positionally by `docker run IMAGE arg...` or cleared by `--entrypoint` |
| **`ENTRYPOINT`** ([Ch 07](07-entrypoint-instruction.md)) | **Runtime primary executable** (`empty_layer: true` metadata) | Frontend writes `<active SHELL> + ["<cmd>"]` into `Config.Entrypoint` | Writes JSON array verbatim into `Config.Entrypoint` | Preceding `SHELL` bakes into shell-form `Config.Entrypoint` | Shell-form `ENTRYPOINT` prevents `CMD` / CLI args from reaching the inner binary (`$0` trap); exec `ENTRYPOINT` prepends to `CMD` / CLI args |
| **`HEALTHCHECK`** ([Ch 14](14-healthcheck-instruction.md)) | **Periodic runtime probe** (`empty_layer: true` metadata) | Stored as `{"Test": ["CMD-SHELL", "<cmd>"]}` (no `SHELL` prefix expanded in `Test`) | Stored as `{"Test": ["CMD", "bin", "arg"]}` | **`CMD-SHELL` ignored custom `SHELL` on Engine `29.1.3`**—daemon executed probes via `/bin/sh -c` | `HEALTHCHECK NONE` disables base probe; `--health-cmd` / `--no-healthcheck` overrides at `docker run` |
| **`SHELL`** ([Dockerfile Ref](https://docs.docker.com/reference/dockerfile/#shell)) | **Metadata modifier** (`empty_layer: true` metadata) | *Not allowed* — parse error on non-JSON input | Updates `Config.Shell` (default Linux `["/bin/sh", "-c"]`) | Governs subsequent shell-form `RUN`, `CMD`, `ENTRYPOINT` in stage & derived stages; independent `FROM` resets | Runtime `docker run` positional overrides **never** apply `Config.Shell` |
| **`docker run IMAGE arg...`** | **Container create / start** | String command treated as positional **executable name**, *not* passed to `sh -c` | Exact positional `argv[]` (`Path` + `Args` or args to exec `ENTRYPOINT`) | **Does not use `Config.Shell`** | Replaces `Config.Cmd` entirely; pass `/bin/sh -c '...'` explicitly if shell features are needed |

> [!NOTE]
> **Why `HEALTHCHECK` Diverges From `RUN`, `CMD`, and `ENTRYPOINT`:**
> For `RUN`, `CMD`, and `ENTRYPOINT`, the Dockerfile frontend rewrites shell-form lines directly with the active `SHELL` array (`["<shell>", "<flag>", "<cmd>"]`). For `HEALTHCHECK CMD <cmd>`, the frontend records `["CMD-SHELL", "<cmd>"]` inside `Config.Healthcheck.Test` and delegates execution to the Docker daemon's health monitor at runtime. On `Docker 29.1.3` / `BuildKit v0.26.2`, a custom `SHELL ["/usr/local/bin/mysh", "-c"]` visibly wrapped `RUN`, `CMD`, and `ENTRYPOINT`, yet `HEALTHCHECK CMD ...` still ran via `/bin/sh -c` rather than invoking `/usr/local/bin/mysh`. If a probe requires custom shell flags (such as `bash -euo pipefail`), invoke that shell explicitly using `HEALTHCHECK CMD ["/bin/bash", "-euo", "pipefail", "-c", "..."]`.

---

## 5. Process Lifecycle, Signals, and Production Engineering

### 5.1 Executable Resolution, Process Creation (`fork`), and `execve(2)`

At container start, the OCI runtime (`runc`) launches `process.args` inside the new namespaces:

1. **Path Lookup & Built-ins:** An unqualified executable (`python3` instead of `/usr/bin/python3`) requires a `PATH` search. External binaries exist on the filesystem (for example `/bin/echo`), whereas shell built-ins (`cd`, `export`, `echo`, `[`, `eval`, `set`) live inside the shell process itself. Calling `CMD ["cd", "/tmp"]` in exec form fails with `"cd": executable file not found in $PATH` because `cd` is a shell built-in, not a binary!
2. **`fork`/`clone` vs. `execve(2)`:** According to [`execve(2)`](https://man7.org/linux/man-pages/man2/execve.2.html), **`execve()` does not create a new process**—it replaces the current process's code, data, and stack in place while keeping the same PID and open file descriptors (unless `FD_CLOEXEC` is set). Spawning a sub-process requires creating a child first (via `fork()`/`clone()`) followed by `execve()` inside the child. In shell scripts, `exec "$@"` therefore performs **in-place replacement** so the application inherits PID 1 directly instead of becoming PID `>1` beneath `/bin/sh`.

### 5.2 PID 1 Reality: Wrappers, Shell Optimization, and `--init`

Do **not** assume every shell-form command retains a persistent shell parent, and **do not** infer live container processes solely from `docker inspect .Path` and `.Args`:

- **Verified Behavior on `Alpine 3.20` (`BusyBox v1.36.1 ash`):**
  1. **Exec Form (`CMD ["/bin/sleep", "20"]`):** `docker inspect` shows `Path=/bin/sleep`, `Args=["20"]`; `/proc/1/cmdline` is `/bin/sleep 20` directly at PID 1.
  2. **Explicit `exec` (`CMD ["/bin/sh", "-c", "exec /bin/sleep 20"]`):** `docker inspect` reports `Path=/bin/sh`, `Args=["-c", "exec /bin/sleep 20"]`, yet POSIX `exec` replaces PID 1 so live `/proc/1/cmdline` is `/bin/sleep 20`.
  3. **Simple-Command Shell Optimization (`CMD /bin/sleep 20`):** `docker inspect` still shows `Path=/bin/sh`, `Args=["-c", "/bin/sleep 20"]`, **yet live `/proc/1/cmdline` inside Alpine `3.20` was `/bin/sleep 20`!** BusyBox `ash` (like several modern shells) optimized away the trailing `fork()` when running a single simple command with no post-commands, redirects forcing retention, or background operators, executing `/bin/sleep 20` via `execve()` as PID 1. This optimization is **implementation-specific and fragile**—adding `; echo done`, a pipeline, or a `trap` immediately defeats it and leaves `/bin/sh` at PID 1.
  4. **Compound / Persistent Wrapper (`CMD /bin/sleep 20; echo after`):** Live `/proc/1/cmdline` remains `/bin/sh -c /bin/sleep 20; echo after` at PID 1, while `sleep 20` runs as a child PID (`PPID=1`). Unforwarded `SIGTERM` hits `/bin/sh` rather than `sleep`, risking a full `--timeout` hang before `SIGKILL`.
  5. **`docker run --init`:** `docker inspect` still displays `Path=/bin/sleep`, `Args=["20"]`, while Docker injects `/sbin/docker-init` (`tini`) as PID 1 (`/proc/1/cmdline` = `/sbin/docker-init -- /bin/sleep 20`), running the target process at child `PPID=1` to reap zombies and forward signals.

### 5.3 Signals, Shutdown Escalation, and Bounded Verification

As covered in [Chapter 06 §5](06-cmd-instruction.md), Linux [`pid_namespaces(7)`](https://man7.org/linux/man-pages/man7/pid_namespaces.7.html) grants namespace PID 1 signal-handler immunity for uncaught termination signals such as `SIGTERM`, while [`docker container stop`](https://docs.docker.com/reference/cli/docker/container/stop/) sends `SIGTERM` (or `STOPSIGNAL`), waits `--timeout` seconds, and escalates to `SIGKILL` from the host namespace if PID 1 has not exited:

- **Neither exec form nor `--init` guarantees graceful shutdown:** Exec form ensures `SIGTERM` targets the application directly, and `--init` avoids PID 1 handler immunity for uncaught processes—yet graceful cleanup still requires the application itself to handle `SIGTERM`, flush state, and exit before `--timeout`.
- **Do not treat exit codes `137` or `143` alone as proof:** Exit `143` (`128 + 15`) or `137` (`128 + 9`) does not prove whether an application performed its own shutdown sequence or whether `OOM` vs. stop-timeout vs. `docker kill` occurred without inspecting logs, container state, and daemon events.

### 5.4 Minimal Images, Shell Portability (`pipefail`), and Safe Wrappers

- **Minimal & Distroless Images Without `/bin/sh`:** `FROM scratch` and distroless images contain no `/bin/sh`. Any shell-form `RUN`, `CMD`, or `ENTRYPOINT` fails because `/bin/sh` does not exist. Use **exec form** (`ENTRYPOINT ["/srv/app"]`) strictly on shell-less images.
- **Pipelines and `pipefail` Portability:** In traditional Bourne shells and older POSIX editions, `cmd1 | cmd2` masks upstream failures (for example `false | true` exits `0`). **POSIX.1-2024** ([POSIX Issue 8 `set`](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap02.html#tag_19_25)) standardized `set -o pipefail`, and `Alpine 3.20` (`BusyBox v1.36.1 ash`) as well as GNU `bash` support it—**however, shells such as Debian `dash` or older `/bin/sh` builds may reject `set -o pipefail`**. Either target an explicitly installed shell whose options you verify (`#!/bin/bash` or `SHELL ["/bin/ash", "-eo", "pipefail", "-c"]`), avoid pipelines for critical build steps by writing checked intermediate files (`cmd1 > out.tmp && cmd2 < out.tmp`), or verify exit statuses explicitly.
- **Hardened Wrapper Pattern:** Use `#!/bin/sh`, `set -eu`, double quotes (`"$var"`, `"$@"`), idempotent preflight setup, and finish with `exec "$@"` so initialization drops out of the process table before application runtime begins.

### 5.5 Compose and Kubernetes Execution Semantics (Documentation-Only)

| Platform | Field Mapping | Shell Wrapping Behavior | Argument & Override Semantics (Documented) |
| :--- | :--- | :--- | :--- |
| **Docker Compose** ([Compose Services](https://docs.docker.com/reference/compose-file/services/)) | `entrypoint:` -> `ENTRYPOINT`; `command:` -> `CMD` | **Neither** inherits image `Config.Shell`; string syntax does not inject `/bin/sh -c` automatically (use `["sh", "-c", "..."]` explicitly and escape literal `$` as `$$` against YAML interpolation) | Setting `entrypoint:` replaces image `ENTRYPOINT` and ignores image `CMD` unless `command:` is also set; `[]` or `""` clears the field while `null` keeps image default |
| **Kubernetes** ([K8s Command & Args](https://kubernetes.io/docs/tasks/inject-data-application/define-command-argument-container/)) | `command:` -> `ENTRYPOINT`; `args:` -> `CMD` | Strict exec-form string arrays; kubelet never wraps Pod `command` in `/bin/sh -c` implicitly (`["/bin/sh", "-c", "..."]` required for shell features; supports `$(ENV)` substitution) | Specifying `command:` alone overrides **both** image `ENTRYPOINT` and `CMD`; empty `command: []` or `args: []` falls back to image defaults |

---

## 6. Hands-on Engineering Laboratories

All four labs run sequentially under `bash -euo pipefail`, pin cached `alpine:3.20@sha256:d9e853e87e55526f6b2917df91a2115c36dd7c696a35be12163d44e6e2a4b6bc` and `# syntax=docker/dockerfile:1.20@sha256:26147acbda4f14c5add9946e2fd2ed543fc402884fd75146bd342a7f6271dc1d`, verify a `>= 2.5 GiB` disk floor, isolate artifacts in `/tmp`, protect unrelated workloads (`tws-labs-labs-1`, `freellmapi_freellmapi-data`), clean up all chapter-owned resources, and print `CH15_LAB*_PASS` as their final line.

### Lab 1: Argument Boundaries and Shell Expansion

**Goal:** Prove exact `argc`/`argv[]` token counts and delimiters across quoted vs. unquoted expansions, empty `""` arguments, pathname globbing, literal `$VAR` and shell operators (`&&`, `|`, `>`) in exec form, explicit `sh -c`, and `$0`/`$1`/`"$@"`/`"$*"` parameter handling.

```bash
set -euo pipefail
RUN_ID="lab1-$(date +%s)-$$"
LAB_DIR=$(mktemp -d "/tmp/ch15-run-${RUN_ID}-XXXXXX")
CTX_DIR="$LAB_DIR/ctx"
LOG_DIR="$LAB_DIR/logs"
mkdir -p "$CTX_DIR" "$LOG_DIR"

BASE_IMG="alpine:3.20@sha256:d9e853e87e55526f6b2917df91a2115c36dd7c696a35be12163d44e6e2a4b6bc"
SYNTAX_LINE="# syntax=docker/dockerfile:1.20@sha256:26147acbda4f14c5add9946e2fd2ed543fc402884fd75146bd342a7f6271dc1d"
IMG_PROBE="ch15-lab1-${RUN_ID}:probe"

cleanup() {
  local rc=$? cleanup_err=0
  cd /tmp || true
  if docker image inspect "$IMG_PROBE" >/dev/null 2>&1; then
    docker rmi "$IMG_PROBE" >/dev/null || { echo "CLEANUP_WARN: failed rmi $IMG_PROBE" >&2; cleanup_err=1; }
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

cat > "$CTX_DIR/dump-argv" <<'EOF'
#!/bin/sh
printf 'ARGC=%d\n' "$#"
i=1
for a in "$@"; do
  printf 'ARGV[%d]=<%s>\n' "$i" "$a"
  i=$((i + 1))
done
EOF
chmod 0755 "$CTX_DIR/dump-argv"

cat > "$CTX_DIR/Dockerfile" <<EOF
${SYNTAX_LINE}
FROM ${BASE_IMG}
ENV DEMO_ENV=expanded_${RUN_ID}
COPY dump-argv /usr/local/bin/dump-argv
RUN mkdir -p /globdir && touch /globdir/alpha.cfg /globdir/beta.cfg
EOF
docker build --no-cache -f "$CTX_DIR/Dockerfile" -t "$IMG_PROBE" "$CTX_DIR" > "$LOG_DIR/build.log" 2>&1

# 1. Exec form preserves multiword, empty "", literal $VAR, glob, and shell operators
OUT_EXEC=$(docker run --rm "$IMG_PROBE" /usr/local/bin/dump-argv "two words" "" '$DEMO_ENV' '*.cfg' '&&' '|' '>/tmp/never')
EXPECTED_EXEC=$'ARGC=7\nARGV[1]=<two words>\nARGV[2]=<>\nARGV[3]=<$DEMO_ENV>\nARGV[4]=<*.cfg>\nARGV[5]=<&&>\nARGV[6]=<|>\nARGV[7]=<>/tmp/never>'
[ "$OUT_EXEC" = "$EXPECTED_EXEC" ]

# 2. Shell context: quoted "$@" vs unquoted $@ vs quoted "$*" vs single/double quotes
OUT_SH=$(docker run --rm -w /globdir "$IMG_PROBE" /bin/sh -c '
  f_quoted()   { /usr/local/bin/dump-argv "$@"; }
  f_unquoted() { /usr/local/bin/dump-argv $@; }
  f_star()     { IFS=","; /usr/local/bin/dump-argv "$*"; }
  echo "---QUOTED---"
  f_quoted "a b" "" "$DEMO_ENV" '\''$DEMO_ENV'\'' "*.cfg"
  echo "---UNQUOTED---"
  f_unquoted "a b" "" "*.cfg"
  echo "---STAR---"
  f_star "one" "two words" ""
')
QUOTED_BLOCK=$(printf '%s\n' "$OUT_SH" | sed -n '/^---QUOTED---$/,/^---UNQUOTED---$/{/^---/d;p}')
EXPECTED_QUOTED=$'ARGC=5\nARGV[1]=<a b>\nARGV[2]=<>\nARGV[3]=<expanded_'"${RUN_ID}"$'>\nARGV[4]=<$DEMO_ENV>\nARGV[5]=<*.cfg>'
[ "$QUOTED_BLOCK" = "$EXPECTED_QUOTED" ]

# Check unquoted output split "a b", dropped "", and globbed *.cfg -> alpha.cfg beta.cfg
UNQ_BLOCK=$(printf '%s\n' "$OUT_SH" | sed -n '/^---UNQUOTED---$/,/^---STAR---$/{/^---/d;p}')
EXPECTED_UNQ=$'ARGC=4\nARGV[1]=<a>\nARGV[2]=<b>\nARGV[3]=<alpha.cfg>\nARGV[4]=<beta.cfg>'
[ "$UNQ_BLOCK" = "$EXPECTED_UNQ" ]

# Check "$*" collapsed 3 args into 1 comma-joined string
STAR_BLOCK=$(printf '%s\n' "$OUT_SH" | sed -n '/^---STAR---$/,$ {/^---/d;p}')
EXPECTED_STAR=$'ARGC=1\nARGV[1]=<one,two words,>'
[ "$STAR_BLOCK" = "$EXPECTED_STAR" ]

# 3. Shell-form operators execute when invoked via shell
OUT_OP=$(docker run --rm "$IMG_PROBE" /bin/sh -c 'echo step1 >/tmp/op_out && echo step2 >>/tmp/op_out && cat /tmp/op_out | tr "\n" ":"')
[ "$OUT_OP" = "step1:step2:" ]

# 4. sh -c $0 vs $1/$@ positional boundary check (with and without placeholder "_")
OUT_NO_P0=$(docker run --rm "$IMG_PROBE" /bin/sh -c 'printf "P0=%s|" "$0"; /usr/local/bin/dump-argv "$@"' "FIRST" "SECOND")
[ "$OUT_NO_P0" = $'P0=FIRST|ARGC=1\nARGV[1]=<SECOND>' ]

OUT_WITH_P0=$(docker run --rm "$IMG_PROBE" /bin/sh -c 'printf "P0=%s|" "$0"; /usr/local/bin/dump-argv "$@"' "_" "FIRST" "SECOND")
[ "$OUT_WITH_P0" = $'P0=_|ARGC=2\nARGV[1]=<FIRST>\nARGV[2]=<SECOND>' ]

cleanup
trap - EXIT
echo "CH15_LAB1_PASS"
```

### Lab 2: Cross-Instruction Execution, Custom `SHELL`, `HEALTHCHECK`, and Malformed JSON

**Goal:** Verify `RUN` shell vs. exec, custom `SHELL` affecting `RUN`/`CMD`/`ENTRYPOINT` and derived stages while independent stages reset, `HEALTHCHECK` (`CMD-SHELL` and exec) ignoring custom `SHELL` on Engine `29.1.3`, `ENTRYPOINT` + `CMD` composition vs. shell-form `ENTRYPOINT`, `docker run` bypassing `Config.Shell`, frontend/progress vs. output, and malformed JSON distinctions (`CMD`/`RUN`/`HEALTHCHECK` fallback vs. `SHELL` parse rejection).

```bash
set -euo pipefail
RUN_ID="lab2-$(date +%s)-$$"
LAB_DIR=$(mktemp -d "/tmp/ch15-run-${RUN_ID}-XXXXXX")
CTX_DIR="$LAB_DIR/ctx"
LOG_DIR="$LAB_DIR/logs"
mkdir -p "$CTX_DIR" "$LOG_DIR"

BASE_IMG="alpine:3.20@sha256:d9e853e87e55526f6b2917df91a2115c36dd7c696a35be12163d44e6e2a4b6bc"
SYNTAX_LINE="# syntax=docker/dockerfile:1.20@sha256:26147acbda4f14c5add9946e2fd2ed543fc402884fd75146bd342a7f6271dc1d"

IMG_SH="ch15-lab2-${RUN_ID}:sh"
IMG_DER="ch15-lab2-${RUN_ID}:der"
IMG_IND="ch15-lab2-${RUN_ID}:ind"
IMG_COMP="ch15-lab2-${RUN_ID}:comp"
IMG_SHEP="ch15-lab2-${RUN_ID}:shep"
IMG_SUB="ch15-lab2-${RUN_ID}:sub"
IMG_SQ="ch15-lab2-${RUN_ID}:sq"
IMG_BADUC="ch15-lab2-${RUN_ID}:uc"
IMG_BADTC="ch15-lab2-${RUN_ID}:tc"
CTN_HC="ch15-lab2-${RUN_ID}-hc"

cleanup() {
  local rc=$? cleanup_err=0
  cd /tmp || true
  if docker container inspect "$CTN_HC" >/dev/null 2>&1; then
    docker rm -f "$CTN_HC" >/dev/null || { echo "CLEANUP_WARN: rm $CTN_HC" >&2; cleanup_err=1; }
  fi
  for img in "$IMG_SH" "$IMG_DER" "$IMG_IND" "$IMG_COMP" "$IMG_SHEP" "$IMG_SUB" "$IMG_SQ" "$IMG_BADUC" "$IMG_BADTC"; do
    if docker image inspect "$img" >/dev/null 2>&1; then
      docker rmi "$img" >/dev/null || { echo "CLEANUP_WARN: rmi $img" >&2; cleanup_err=1; }
    fi
  done
  if [ -n "${LAB_DIR:-}" ] && [ -e "$LAB_DIR" ]; then
    rm -rf "$LAB_DIR" || { echo "CLEANUP_WARN: rm -rf $LAB_DIR" >&2; cleanup_err=1; }
  fi
  [ "$rc" -ne 0 ] && return "$rc"
  return "$cleanup_err"
}
trap cleanup EXIT

AVAIL_BYTES=$(df -B1 --output=avail / | tail -n 1 | tr -d ' ')
[ "$AVAIL_BYTES" -ge 2684354560 ] || { echo "ABORT: / below 2.5 GiB ($AVAIL_BYTES bytes)"; exit 1; }

# 1. Custom SHELL across RUN, CMD, ENTRYPOINT, HEALTHCHECK, derived vs independent stage
cat > "$CTX_DIR/custom-sh" <<'EOF'
#!/bin/sh
printf 'RUN_COUNT_MARK\n' >> /tmp/custom_shell_hits
shift
exec /bin/sh -c "$@"
EOF
chmod 0755 "$CTX_DIR/custom-sh"

cat > "$CTX_DIR/Df.main" <<EOF
${SYNTAX_LINE}
FROM ${BASE_IMG} AS base_custom
COPY custom-sh /usr/local/bin/custom-sh
RUN ["/bin/sh", "-c", "echo RUN_EXEC_OK > /tmp/run_exec"]
RUN echo RUN_DEFAULT_SH_OK > /tmp/run_defsh
SHELL ["/usr/local/bin/custom-sh", "-c"]
RUN echo RUN_CUSTOM_SH_OK > /tmp/run_custsh
CMD echo CMD_SHELL_VAL
ENTRYPOINT echo EP_SHELL_VAL
HEALTHCHECK --interval=1s --timeout=2s --retries=2 CMD touch /tmp/hc_ran && cat /tmp/custom_shell_hits | wc -l

FROM base_custom AS derived
CMD echo DERIVED_CMD

FROM ${BASE_IMG} AS independent
CMD echo INDEP_CMD
EOF

docker build --no-cache -f "$CTX_DIR/Df.main" --target base_custom -t "$IMG_SH" "$CTX_DIR" > "$LOG_DIR/b_sh.log" 2>&1
docker build -f "$CTX_DIR/Df.main" --target derived -t "$IMG_DER" "$CTX_DIR" > "$LOG_DIR/b_der.log" 2>&1
docker build -f "$CTX_DIR/Df.main" --target independent -t "$IMG_IND" "$CTX_DIR" > "$LOG_DIR/b_ind.log" 2>&1

[ "$(docker image inspect -f '{{json .Config.Shell}}' "$IMG_SH")" = '["/usr/local/bin/custom-sh","-c"]' ]
[ "$(docker image inspect -f '{{json .Config.Cmd}}' "$IMG_SH")" = '["/usr/local/bin/custom-sh","-c","echo CMD_SHELL_VAL"]' ]
[ "$(docker image inspect -f '{{json .Config.Entrypoint}}' "$IMG_SH")" = '["/usr/local/bin/custom-sh","-c","echo EP_SHELL_VAL"]' ]
[ "$(docker image inspect -f '{{json .Config.Healthcheck.Test}}' "$IMG_SH")" = '["CMD-SHELL","touch /tmp/hc_ran && cat /tmp/custom_shell_hits | wc -l"]' ]
[ "$(docker image inspect -f '{{json .Config.Shell}}' "$IMG_DER")" = '["/usr/local/bin/custom-sh","-c"]' ]
[ "$(docker image inspect -f '{{json .Config.Cmd}}' "$IMG_DER")" = '["/usr/local/bin/custom-sh","-c","echo DERIVED_CMD"]' ]
[ "$(docker image inspect -f '{{json .Config.Shell}}' "$IMG_IND")" = 'null' ]
[ "$(docker image inspect -f '{{json .Config.Cmd}}' "$IMG_IND")" = '["/bin/sh","-c","echo INDEP_CMD"]' ]

# Verify HEALTHCHECK CMD-SHELL ran probe without incrementing /tmp/custom_shell_hits (count stayed 1 from RUN)
docker run -d --name "$CTN_HC" --entrypoint /bin/sleep "$IMG_SH" 20 >/dev/null
HC_OK=0
for _ in $(seq 1 30); do
  if [ "$(docker inspect -f '{{.State.Health.Status}}' "$CTN_HC")" = "healthy" ]; then
    HC_OK=1
    break
  fi
  sleep 0.25
done
[ "$HC_OK" -eq 1 ]
HC_OUT=$(docker inspect -f '{{(index .State.Health.Log 0).Output}}' "$CTN_HC" | tr -d '[:space:]')
[ "$HC_OUT" = "1" ]
docker exec "$CTN_HC" test -e /tmp/hc_ran

# Verify runtime CLI positional override bypasses Config.Shell
OUT_CLI_OVR=$(docker run --rm --entrypoint /bin/echo "$IMG_SH" "CLI_LITERAL")
[ "$OUT_CLI_OVR" = "CLI_LITERAL" ]
docker rm -f "$CTN_HC" >/dev/null

# 2. Exec ENTRYPOINT + Exec CMD composition vs Shell-form ENTRYPOINT swallowing CMD
cat > "$CTX_DIR/Df.comp" <<EOF
${SYNTAX_LINE}
FROM ${BASE_IMG}
ENTRYPOINT ["/bin/echo", "EP"]
CMD ["DEFAULT_ARG"]
EOF
docker build -f "$CTX_DIR/Df.comp" -t "$IMG_COMP" "$CTX_DIR" > "$LOG_DIR/b_comp.log" 2>&1
[ "$(docker run --rm "$IMG_COMP")" = "EP DEFAULT_ARG" ]
[ "$(docker run --rm "$IMG_COMP" OVERRIDE_ARG)" = "EP OVERRIDE_ARG" ]

cat > "$CTX_DIR/Df.shep" <<EOF
${SYNTAX_LINE}
FROM ${BASE_IMG}
ENTRYPOINT /bin/echo SHEP
CMD ["IGNORED_ARG"]
EOF
docker build -f "$CTX_DIR/Df.shep" -t "$IMG_SHEP" "$CTX_DIR" > "$LOG_DIR/b_shep.log" 2>&1
[ "$(docker run --rm "$IMG_SHEP")" = "SHEP" ]
[ "$(docker run --rm "$IMG_SHEP" ALSO_IGNORED)" = "SHEP" ]

# 3. Build-time substitution vs exec-form literal $VAR (and progress display caution)
cat > "$CTX_DIR/Df.sub" <<'EOF'
__SYNTAX__
FROM __BASE__
ARG BARG=val_arg___RID__
ENV EENV=val_env___RID__
RUN ["/bin/sh", "-c", "printf '%s|%s\n' '$BARG' '$EENV' > /tmp/lit_chk"]
CMD ["/bin/echo", "$BARG", "${EENV}"]
EOF
sed -i "s|__SYNTAX__|${SYNTAX_LINE}|; s|__BASE__|${BASE_IMG}|; s|__RID__|${RUN_ID}|g" "$CTX_DIR/Df.sub"
docker build --no-cache -f "$CTX_DIR/Df.sub" -t "$IMG_SUB" "$CTX_DIR" > "$LOG_DIR/b_sub.log" 2>&1
[ "$(docker run --rm --entrypoint /bin/cat "$IMG_SUB" /tmp/lit_chk)" = '$BARG|$EENV' ]
[ "$(docker run --rm "$IMG_SUB")" = '$BARG ${EENV}' ]

# 4. Malformed JSON cases: CMD falls back to shell form (warnings), RUN fails step 127, SHELL fails parse
for tag_line in \
  "${IMG_SQ}|CMD ['/bin/echo', 'sq']" \
  "${IMG_BADUC}|CMD [\"/bin/echo\", \"uc\"" \
  "${IMG_BADTC}|CMD [\"/bin/echo\", \"tc\",]"; do
  tag="${tag_line%%|*}"
  line="${tag_line#*|}"
  printf '%s\nFROM %s\n%s\n' "$SYNTAX_LINE" "$BASE_IMG" "$line" > "$CTX_DIR/Df.bad"
  docker build --no-cache -f "$CTX_DIR/Df.bad" -t "$tag" "$CTX_DIR" > "$LOG_DIR/bad.log" 2>&1
  grep -q 'JSONArgsRecommended' "$LOG_DIR/bad.log"
  set +e
  docker run --rm "$tag" > /dev/null 2>&1
  BAD_RC=$?
  set -e
  [ "$BAD_RC" -eq 127 ]
done

printf '%s\nFROM %s\nRUN ["/bin/echo", "tc",]\n' "$SYNTAX_LINE" "$BASE_IMG" > "$CTX_DIR/Df.runtc"
set +e
docker build --no-cache -f "$CTX_DIR/Df.runtc" -t "ch15-lab2-${RUN_ID}:never" "$CTX_DIR" > "$LOG_DIR/runtc.log" 2>&1
RUNTC_RC=$?
set -e
[ "$RUNTC_RC" -ne 0 ]
grep -q 'exit code: 127' "$LOG_DIR/runtc.log"

printf "%s\nFROM %s\nSHELL ['/bin/sh', '-c']\n" "$SYNTAX_LINE" "$BASE_IMG" > "$CTX_DIR/Df.shsq"
set +e
docker build --no-cache -f "$CTX_DIR/Df.shsq" -t "ch15-lab2-${RUN_ID}:never2" "$CTX_DIR" > "$LOG_DIR/shsq.log" 2>&1
SHSQ_RC=$?
set -e
[ "$SHSQ_RC" -ne 0 ]
grep -q 'SHELL requires the arguments to be in JSON form' "$LOG_DIR/shsq.log"

cleanup
trap - EXIT
echo "CH15_LAB2_PASS"
```

### Lab 3: PID 1, Process Trees, and Signals

**Goal:** Compare exec-form PID 1, kept-alive shell wrapper, explicit `exec` handoff, observed BusyBox `ash` simple-command optimization, and `--init` (`docker-init`), verifying `/proc/1/cmdline` vs. `docker inspect .Path`/`.Args`, process trees, readiness synchronization, bounded `SIGTERM` shutdown, and exit status propagation.

```bash
set -euo pipefail
RUN_ID="lab3-$(date +%s)-$$"
LAB_DIR=$(mktemp -d "/tmp/ch15-run-${RUN_ID}-XXXXXX")
CTX_DIR="$LAB_DIR/ctx"
LOG_DIR="$LAB_DIR/logs"
mkdir -p "$CTX_DIR" "$LOG_DIR"

BASE_IMG="alpine:3.20@sha256:d9e853e87e55526f6b2917df91a2115c36dd7c696a35be12163d44e6e2a4b6bc"
SYNTAX_LINE="# syntax=docker/dockerfile:1.20@sha256:26147acbda4f14c5add9946e2fd2ed543fc402884fd75146bd342a7f6271dc1d"
IMG_APP="ch15-lab3-${RUN_ID}:app"
CTNS=()

cleanup() {
  local rc=$? cleanup_err=0
  cd /tmp || true
  for c in "${CTNS[@]:-}"; do
    if docker container inspect "$c" >/dev/null 2>&1; then
      docker rm -f "$c" >/dev/null || { echo "CLEANUP_WARN: rm $c" >&2; cleanup_err=1; }
    fi
  done
  if docker image inspect "$IMG_APP" >/dev/null 2>&1; then
    docker rmi "$IMG_APP" >/dev/null || { echo "CLEANUP_WARN: rmi $IMG_APP" >&2; cleanup_err=1; }
  fi
  if [ -n "${LAB_DIR:-}" ] && [ -e "$LAB_DIR" ]; then
    rm -rf "$LAB_DIR" || { echo "CLEANUP_WARN: rm -rf $LAB_DIR" >&2; cleanup_err=1; }
  fi
  [ "$rc" -ne 0 ] && return "$rc"
  return "$cleanup_err"
}
trap cleanup EXIT

AVAIL_BYTES=$(df -B1 --output=avail / | tail -n 1 | tr -d ' ')
[ "$AVAIL_BYTES" -ge 2684354560 ] || { echo "ABORT: / below 2.5 GiB ($AVAIL_BYTES bytes)"; exit 1; }

cat > "$CTX_DIR/sigapp.sh" <<'EOF'
#!/bin/sh
echo "APP_PID=$$"
trap 'echo "TERM_CAUGHT"; rm -f /tmp/ready; exit 0' TERM INT
touch /tmp/ready
while true; do
  sleep 1
done
EOF
chmod 0755 "$CTX_DIR/sigapp.sh"

cat > "$CTX_DIR/Dockerfile" <<EOF
${SYNTAX_LINE}
FROM ${BASE_IMG}
COPY sigapp.sh /usr/local/bin/sigapp.sh
EOF
docker build --no-cache -f "$CTX_DIR/Dockerfile" -t "$IMG_APP" "$CTX_DIR" > "$LOG_DIR/build.log" 2>&1

wait_ready() {
  local ctn="$1"
  for _ in $(seq 1 40); do
    if docker exec "$ctn" test -e /tmp/ready >/dev/null 2>&1; then
      return 0
    fi
    sleep 0.1
  done
  echo "ERROR: $ctn did not become ready" >&2
  return 1
}

read_pid1_cmd() {
  docker exec "$1" /bin/sh -c 'tr "\0" "|" < /proc/1/cmdline'
}

# 1. Exec form: sigapp.sh owns PID 1 directly, catches SIGTERM, exits 0 cleanly
C_EXEC="ch15-lab3-${RUN_ID}-exec"
CTNS+=("$C_EXEC")
docker run -d --name "$C_EXEC" "$IMG_APP" /usr/local/bin/sigapp.sh >/dev/null
wait_ready "$C_EXEC"
[ "$(docker inspect -f '{{.Path}}|{{json .Args}}' "$C_EXEC")" = '/usr/local/bin/sigapp.sh|[]' ]
[ "$(read_pid1_cmd "$C_EXEC")" = '/bin/sh|/usr/local/bin/sigapp.sh|' ]
docker stop -t 2 "$C_EXEC" >/dev/null
[ "$(docker inspect -f '{{.State.ExitCode}}' "$C_EXEC")" -eq 0 ]
docker logs "$C_EXEC" | grep -q 'TERM_CAUGHT'

# 2. Persistent shell wrapper (compound command prevents shell exec optimization; /bin/sh stays PID 1)
C_WRAP="ch15-lab3-${RUN_ID}-wrap"
CTNS+=("$C_WRAP")
docker run -d --name "$C_WRAP" "$IMG_APP" /bin/sh -c '/usr/local/bin/sigapp.sh; echo AFTER_APP' >/dev/null
wait_ready "$C_WRAP"
[ "$(read_pid1_cmd "$C_WRAP")" = '/bin/sh|-c|/usr/local/bin/sigapp.sh; echo AFTER_APP|' ]
# Child app PPID must be 1 while /bin/sh holds PID 1
docker exec "$C_WRAP" ps -o pid,ppid,args | grep -E '^\s*[0-9]+\s+1\s+.*sigapp\.sh' >/dev/null
# Stopping with short 1s timeout forces escalation because PID 1 /bin/sh waits on sigapp without forwarding TERM
docker stop -t 1 "$C_WRAP" >/dev/null
[ "$(docker inspect -f '{{.State.ExitCode}}' "$C_WRAP")" -eq 137 ]
! docker logs "$C_WRAP" | grep -q 'TERM_CAUGHT'

# 3. Explicit exec replacement hands PID 1 directly to sigapp.sh even when inspect shows Path=/bin/sh
C_REXP="ch15-lab3-${RUN_ID}-rexp"
CTNS+=("$C_REXP")
docker run -d --name "$C_REXP" "$IMG_APP" /bin/sh -c 'exec /usr/local/bin/sigapp.sh' >/dev/null
wait_ready "$C_REXP"
[ "$(docker inspect -f '{{.Path}}|{{json .Args}}' "$C_REXP")" = '/bin/sh|["-c","exec /usr/local/bin/sigapp.sh"]' ]
[ "$(read_pid1_cmd "$C_REXP")" = '/bin/sh|/usr/local/bin/sigapp.sh|' ]
docker stop -t 2 "$C_REXP" >/dev/null
[ "$(docker inspect -f '{{.State.ExitCode}}' "$C_REXP")" -eq 0 ]
docker logs "$C_REXP" | grep -q 'TERM_CAUGHT'

# 4. Observed BusyBox ash simple-command optimization (single trailing command replaces PID 1)
C_OPT="ch15-lab3-${RUN_ID}-opt"
CTNS+=("$C_OPT")
docker run -d --name "$C_OPT" "$IMG_APP" /bin/sh -c '/usr/local/bin/sigapp.sh' >/dev/null
wait_ready "$C_OPT"
[ "$(docker inspect -f '{{.Path}}' "$C_OPT")" = '/bin/sh' ]
[ "$(read_pid1_cmd "$C_OPT")" = '/bin/sh|/usr/local/bin/sigapp.sh|' ]
docker stop -t 2 "$C_OPT" >/dev/null
[ "$(docker inspect -f '{{.State.ExitCode}}' "$C_OPT")" -eq 0 ]

# 5. --init introduces /sbin/docker-init at PID 1 while inspect Path stays /usr/local/bin/sigapp.sh
C_INIT="ch15-lab3-${RUN_ID}-init"
CTNS+=("$C_INIT")
docker run -d --init --name "$C_INIT" "$IMG_APP" /usr/local/bin/sigapp.sh >/dev/null
wait_ready "$C_INIT"
[ "$(docker inspect -f '{{.Path}}' "$C_INIT")" = '/usr/local/bin/sigapp.sh' ]
[ "$(read_pid1_cmd "$C_INIT")" = '/sbin/docker-init|--|/usr/local/bin/sigapp.sh|' ]
docker exec "$C_INIT" ps -o pid,ppid,args | grep -E '^\s*[0-9]+\s+1\s+.*sigapp\.sh' >/dev/null
docker stop -t 2 "$C_INIT" >/dev/null
[ "$(docker inspect -f '{{.State.ExitCode}}' "$C_INIT")" -eq 0 ]
docker logs "$C_INIT" | grep -q 'TERM_CAUGHT'

cleanup
trap - EXIT
echo "CH15_LAB3_PASS"
```

### Lab 4: Production Failure Modes and Safe Wrappers

**Goal:** Distinguish unquoted `$@` word splitting from `eval`/dynamic `sh -c` synthetic command injection (`; touch /tmp/injected_marker`), prove safe `exec "$@"` wrapper preservation of whitespace/empty/metacharacter tokens and exact non-zero exit propagation, verify missing-interpreter and exec-form shell-operator errors, and test pipeline failure masking vs. explicit `pipefail` / failure handling.

```bash
set -euo pipefail
RUN_ID="lab4-$(date +%s)-$$"
LAB_DIR=$(mktemp -d "/tmp/ch15-run-${RUN_ID}-XXXXXX")
CTX_DIR="$LAB_DIR/ctx"
LOG_DIR="$LAB_DIR/logs"
mkdir -p "$CTX_DIR" "$LOG_DIR"

BASE_IMG="alpine:3.20@sha256:d9e853e87e55526f6b2917df91a2115c36dd7c696a35be12163d44e6e2a4b6bc"
SYNTAX_LINE="# syntax=docker/dockerfile:1.20@sha256:26147acbda4f14c5add9946e2fd2ed543fc402884fd75146bd342a7f6271dc1d"
IMG_PROD="ch15-lab4-${RUN_ID}:prod"

cleanup() {
  local rc=$? cleanup_err=0
  cd /tmp || true
  if docker image inspect "$IMG_PROD" >/dev/null 2>&1; then
    docker rmi "$IMG_PROD" >/dev/null || { echo "CLEANUP_WARN: rmi $IMG_PROD" >&2; cleanup_err=1; }
  fi
  if [ -n "${LAB_DIR:-}" ] && [ -e "$LAB_DIR" ]; then
    rm -rf "$LAB_DIR" || { echo "CLEANUP_WARN: rm -rf $LAB_DIR" >&2; cleanup_err=1; }
  fi
  [ "$rc" -ne 0 ] && return "$rc"
  return "$cleanup_err"
}
trap cleanup EXIT

AVAIL_BYTES=$(df -B1 --output=avail / | tail -n 1 | tr -d ' ')
[ "$AVAIL_BYTES" -ge 2684354560 ] || { echo "ABORT: / below 2.5 GiB ($AVAIL_BYTES bytes)"; exit 1; }

cat > "$CTX_DIR/target-bin" <<'EOF'
#!/bin/sh
printf 'PID=%d|ARGC=%d\n' "$$" "$#"
i=1
for a in "$@"; do
  printf 'ARG%d=<%s>\n' "$i" "$a"
  i=$((i + 1))
done
if [ "${1:-}" = "exit42" ]; then
  exit 42
fi
EOF
chmod 0755 "$CTX_DIR/target-bin"

cat > "$CTX_DIR/ep-safe.sh" <<'EOF'
#!/bin/sh
set -eu
exec /usr/local/bin/target-bin "$@"
EOF
chmod 0755 "$CTX_DIR/ep-safe.sh"

cat > "$CTX_DIR/ep-unquoted.sh" <<'EOF'
#!/bin/sh
set -eu
exec /usr/local/bin/target-bin $@
EOF
chmod 0755 "$CTX_DIR/ep-unquoted.sh"

cat > "$CTX_DIR/ep-eval.sh" <<'EOF'
#!/bin/sh
set -eu
eval "/usr/local/bin/target-bin $1"
EOF
chmod 0755 "$CTX_DIR/ep-eval.sh"

cat > "$CTX_DIR/Dockerfile" <<EOF
${SYNTAX_LINE}
FROM ${BASE_IMG}
COPY target-bin /usr/local/bin/target-bin
COPY ep-safe.sh /usr/local/bin/ep-safe.sh
COPY ep-unquoted.sh /usr/local/bin/ep-unquoted.sh
COPY ep-eval.sh /usr/local/bin/ep-eval.sh
ENTRYPOINT ["/usr/local/bin/ep-safe.sh"]
CMD ["default msg", ""]
EOF
docker build --no-cache -f "$CTX_DIR/Dockerfile" -t "$IMG_PROD" "$CTX_DIR" > "$LOG_DIR/build.log" 2>&1

# 1. Safe wrapper preserves multiword, empty "", and semicolon token without injection
PAYLOAD="hello; touch /tmp/injected_${RUN_ID}"
OUT_SAFE=$(docker run --rm --entrypoint /bin/sh "$IMG_PROD" -c '
  /usr/local/bin/ep-safe.sh "multi word" "" "'"$PAYLOAD"'"
  [ ! -e /tmp/injected_'"${RUN_ID}"' ] && echo "MARKER=ABSENT"
')
grep -qF 'ARGC=3' <<< "$OUT_SAFE"
grep -qF 'ARG1=<multi word>' <<< "$OUT_SAFE"
grep -qF 'ARG2=<>' <<< "$OUT_SAFE"
grep -qF "ARG3=<${PAYLOAD}>" <<< "$OUT_SAFE"
grep -qF 'MARKER=ABSENT' <<< "$OUT_SAFE"

# 2. Unquoted $@ splits tokens & drops empty args, yet semicolon stays plain text (not executed)
OUT_UNQ=$(docker run --rm --entrypoint /bin/sh "$IMG_PROD" -c '
  /usr/local/bin/ep-unquoted.sh "multi word" "" "'"$PAYLOAD"'"
  [ ! -e /tmp/injected_'"${RUN_ID}"' ] && echo "UNQUOTED_MARKER=ABSENT"
')
grep -qF 'ARGC=5' <<< "$OUT_UNQ"
grep -qF 'ARG1=<multi>' <<< "$OUT_UNQ"
grep -qF 'ARG3=<hello;>' <<< "$OUT_UNQ"
grep -qF 'UNQUOTED_MARKER=ABSENT' <<< "$OUT_UNQ"

# 3. Unsafe eval re-parses command syntax and triggers synthetic command injection marker
OUT_EVAL=$(docker run --rm --entrypoint /bin/sh "$IMG_PROD" -c '
  /usr/local/bin/ep-eval.sh "'"$PAYLOAD"'"
  [ -e /tmp/injected_'"${RUN_ID}"' ] && echo "INJECTION_TRIGGERED=YES"
')
grep -qF 'INJECTION_TRIGGERED=YES' <<< "$OUT_EVAL"

# 4. Exact non-zero application exit status propagation through exec "$@"
set +e
docker run --rm "$IMG_PROD" "exit42" >/dev/null 2>&1
RC42=$?
set -e
[ "$RC42" -eq 42 ]

# 5. Missing executable and shell operator misused in exec form
set +e
ERR_NOBIN=$(docker run --rm --entrypoint /bin/sh "$IMG_PROD" -c 'exec /usr/local/bin/nonexistent-cmd' 2>&1)
RC_NOBIN=$?
set -e
[ "$RC_NOBIN" -eq 127 ]

OUT_LITOP=$(docker run --rm --entrypoint /usr/local/bin/target-bin "$IMG_PROD" "arg1" "&&" "echo" "done")
grep -qF 'ARGC=4' <<< "$OUT_LITOP"
grep -qF 'ARG2=<&&>' <<< "$OUT_LITOP"

# 6. Pipeline failure masking vs BusyBox ash pipefail support on alpine:3.20
OUT_PIPE=$(docker run --rm --entrypoint /bin/sh "$IMG_PROD" -c '
  set +e
  false | true
  echo "MASKED=$?"
  set -o pipefail
  false | true
  echo "CAUGHT=$?"
')
grep -qF 'MASKED=0' <<< "$OUT_PIPE"
grep -qF 'CAUGHT=1' <<< "$OUT_PIPE"

cleanup
trap - EXIT
echo "CH15_LAB4_PASS"
```

**Expected Outputs:** `CH15_LAB1_PASS`, `CH15_LAB2_PASS`, `CH15_LAB3_PASS`, and `CH15_LAB4_PASS`, verifying exact argument counts/boundaries, `SHELL` vs. `HEALTHCHECK` isolation, malformed JSON differences, PID 1 `/proc/1/cmdline` and signal exits, unquoted vs. `eval` injection semantics, and BusyBox `ash` `pipefail` enforcement.

---

## 7. Troubleshooting and Diagnostic Workflow

### 7.1 Command Form, Argument, and PID 1 Troubleshooting Flow

```mermaid
flowchart TD
    SYM["Unexpected Command, Arg,<br/>or Shutdown Behavior"] --> TYP{"Primary Symptom?"}
    TYP -->|"$VAR or && printed literally"| LIT["Exec Form Passed Raw Tokens<br/>Switch to explicit sh -c or handle in app"]
    TYP -->|"Spaces split or empty arg lost"| SPL["Unquoted $VAR / $@ or Missing Quote<br/>Use exec form or double-quote arg expansion"]
    TYP -->|"First CLI arg disappeared"| P0["sh -c Bound arg[0] to $0<br/>Add dummy placeholder '_' before $@"]
    TYP -->|"docker stop hits timeout (137)"| SIG{"Inspect /proc/1/cmdline<br/>and App Logs"}
    SIG -->|"Shell wrapper at PID 1"| WRAP["End wrapper with quoted exec $@ or use --init"]
    SIG -->|"App already PID 1"| HAND["App lacks SIGTERM handler or exceeded --timeout"]
    TYP -->|"not found (127) or exec error"| ENV{"Check Image Rootfs & Syntax"}
    ENV -->|"Minimal / distroless image"| NOSH["No /bin/sh in image: switch to pure exec form"]
    ENV -->|"Shell builtin or bad JSON"| BJS["Use external binary or valid double-quoted JSON"]
```

### 7.2 Quick Diagnostic Reference

| Symptom | Root Cause | Diagnostic Command | Remediation |
| :--- | :--- | :--- | :--- |
| **`$VAR`, `&&`, or `\|` passed literally** | Exec form invoked target binary directly with no shell | `docker image inspect -f '{{json .Config.Cmd}}' <img>` | Use explicit `["/bin/sh", "-c", "..."]` if shell features are required |
| **Multiword arg splits or `""` disappears** | Unquoted `$@` / `$VAR` inside wrapper script | Reproduce with `dump-argv` helper inside container | Wrap variable expansions as `"$@"` and `"$VAR"` |
| **First argument silently vanished under `sh -c`** | POSIX `sh -c '...' arg1` maps `arg1` to `$0` | Inspect `-c` array elements in `.Config.Entrypoint` / `.Cmd` | Append `"_"` placeholder before `CMD` / runtime args |
| **Container hits `docker stop` timeout** | Persistent shell parent at PID 1 or unhandled `SIGTERM` | `docker exec <ctn> tr '\0' ' ' </proc/1/cmdline` | Terminate wrapper via `exec "$@"`, use `--init`, and implement `SIGTERM` handler |
| **`['/bin/cmd']` fails at runtime with `127`** | Single quotes caused malformed-JSON fallback to `/bin/sh -c` | Check `JSONArgsRecommended` build warning & `.Config.Cmd` | Use strict JSON double quotes `["/bin/cmd"]` |
| **Custom `SHELL` ignored by `HEALTHCHECK` or `docker run`** | `HEALTHCHECK` delegates `CMD-SHELL` to daemon; `docker run` bypasses `Config.Shell` | Inspect `.Config.Healthcheck` & `.State.Health.Log` | Invoke target shell explicitly (`CMD ["/bin/bash", "-c", "..."]`) |

---

## 8. Architectural Knowledge Checks

### Check 1: Unquoted `$VAR` Expansion vs. Command Injection vs. Literal Exec Form
**Scenario:** A container entrypoint passes an environment variable `TARGET_MSG="hello; touch /tmp/pwned"` into a small binary `/usr/local/bin/printer`. Team A uses `CMD ["/usr/local/bin/printer", "$TARGET_MSG"]`. Team B uses `sh -c '/usr/local/bin/printer $TARGET_MSG'`. Team C uses `sh -c 'eval "/usr/local/bin/printer $1"' _ "$TARGET_MSG"`.

**Question:** Exactly what happens in all three cases, and which one triggers creation of `/tmp/pwned`?

<details>
<summary>Expected Reasoning, Correct Answer, and Common Misconception</summary>

- **Expected Reasoning:** Separate exec-form literal passing, shell word splitting, and `eval` shell re-parsing.
- **Correct Answer:** Team A passes literal `"$TARGET_MSG"` because exec form runs no shell. Team B expands `TARGET_MSG` unquoted and splits on whitespace into `"hello;"`, `"touch"`, `"/tmp/pwned"` as plain arguments—`/tmp/pwned` is **not** created because unquoted variable expansion does not re-parse `;` as a command separator. **Only Team C (`eval`)** triggers command injection and creates `/tmp/pwned` because `eval` re-parses the expanded string through the shell grammar.
- **Common Misconception:** Assuming either that exec form expands `$ENV` automatically or that unquoted `$VAR` turns semicolons inside a variable into executable commands without `eval` or string concatenation into `sh -c`.

</details>

---

### Check 2: Custom `SHELL`, `HEALTHCHECK CMD-SHELL`, and `docker run` Overrides
**Scenario:** A Dockerfile includes `SHELL ["/bin/customsh", "-c"]`, `RUN echo build_ok`, `CMD echo cmd_ok`, and `HEALTHCHECK CMD echo probe_ok`. Later, an operator runs `docker run --rm myimg echo cli_ok` and expects `/bin/customsh` to wrap both the `HEALTHCHECK` probe and `echo cli_ok`.

**Question:** Which instructions actually used `/bin/customsh`, and why did `HEALTHCHECK` and `docker run` behave differently?

<details>
<summary>Expected Reasoning, Correct Answer, and Common Misconception</summary>

- **Expected Reasoning:** Trace build-time `SHELL` compilation against `Config.Healthcheck` storage and runtime override resolution.
- **Correct Answer:** Only build-time shell-form `RUN` and persisted shell-form `CMD` (baked into `Config.Cmd = ["/bin/customsh", "-c", "echo cmd_ok"]`) used `/bin/customsh`. `docker run ... echo cli_ok` replaced `Config.Cmd` directly (`Path="echo"`, `Args=["cli_ok"]`) without consulting `Config.Shell`. Likewise, `HEALTHCHECK CMD echo probe_ok` stored `["CMD-SHELL", "echo probe_ok"]`, and on `Docker 29.1.3` the daemon executed the probe via `/bin/sh -c` rather than `/bin/customsh`.
- **Common Misconception:** Assuming `Config.Shell` acts as an implicit runtime wrapper for `docker run` overrides or all `HEALTHCHECK CMD-SHELL` probes.

</details>

---

### Check 3: PID 1 Identity Discrepancies (`docker inspect` vs. `/proc/1/cmdline`)
**Scenario:** Two Alpine `3.20` containers use shell-form startup: Container 1 runs `CMD /usr/local/bin/worker`, while Container 2 runs `CMD /usr/local/bin/worker; echo exited`. When inspecting both with `docker inspect`, both report `.Path = "/bin/sh"`. Yet `docker stop -t 1` stops Container 1 immediately with exit `0`, while Container 2 hangs for `1s` and exits `137`.

**Question:** Why do identical `.Path` inspection values yield completely different `/proc/1/cmdline` process trees and shutdown behavior?

<details>
<summary>Expected Reasoning, Correct Answer, and Common Misconception</summary>

- **Expected Reasoning:** Distinguish image/container `.Path`/`.Args` launch metadata from in-container process replacement (`execve(2)`).
- **Correct Answer:** Container 1's single trailing command allowed Alpine BusyBox `ash` to optimize away the intermediate shell process via `execve(2)`, placing `/usr/local/bin/worker` directly at PID 1 where it handled `SIGTERM` cleanly. Container 2's compound `; echo exited` forced `/bin/sh -c` to remain alive at PID 1 as parent of `worker`; because `/bin/sh` did not forward `SIGTERM`, `docker stop` escalated to `SIGKILL` (`137`). Use explicit exec form (`CMD ["/usr/local/bin/worker"]`) or `exec "$@"` rather than relying on fragile shell optimization.
- **Common Misconception:** Believing `docker inspect .Path` always matches live PID 1, or assuming every shell-form command leaves a shell wrapper alive (or conversely always optimizes it away).

</details>

---

### Check 4: Quoted `exec "$@"` Safety Scope and `pipefail` Portability
**Scenario:** An API team replaces `sh -c "/srv/api $@"` in their wrapper script with `exec /srv/api "$@"`, assuming their container is now immune to *all* malicious input, and adds `set -o pipefail` to `RUN` commands claiming it works identically on every `/bin/sh` distribution.

**Question:** What security exposure remains despite `exec "$@"`, and why is `set -o pipefail` under `/bin/sh` still a portability concern?

<details>
<summary>Expected Reasoning, Correct Answer, and Common Misconception</summary>

- **Expected Reasoning:** Separate POSIX shell word/syntax boundaries from application-level option parsing, and distinguish POSIX.1-2024 vs. historical `/bin/sh` implementations.
- **Correct Answer:** First, `exec "$@"` guarantees intact argument boundaries (preventing shell splitting and shell command injection), yet an attacker supplying an argument like `--debug-dump` still passes that string verbatim into `/srv/api`'s CLI flag parser (**option injection** requires application validation or `--` end-of-options markers). Second, although POSIX.1-2024 standardized `set -o pipefail` and `Alpine 3.20` BusyBox `ash` supports it, `/bin/sh` implementations linked to Debian `dash` or older POSIX shells may fail when `set -o pipefail` is invoked—explicitly invoke a verified shell or avoid unchecked pipelines.
- **Common Misconception:** Treating `exec "$@"` as full input validation or assuming every Linux container's `/bin/sh` implements identical options.

</details>

---

## 9. Engineering Takeaways and Transition to COPY vs. ADD

### Production Shell vs. Exec Checklist

1. **Default to Exec Form for Runtime Entrypoints:** Keep `ENTRYPOINT` and `CMD` in valid double-quoted JSON arrays (`["bin", "arg"]`) so `argv[]` stays exact, minimal/distroless images work without `/bin/sh`, and PID 1 receives signals without wrapper interference.
2. **Make Any Shell Dependency Explicit and Bounded:** Invoke `["/bin/sh", "-c", "..."]` intentionally when runtime `$ENV` expansion or shell features are needed, remember the `"_"` `$0` placeholder before `"$@"`, and end initialization wrappers with `exec "$@"`.
3. **Never Rely on Unverified Assumptions:** Check actual container outputs, `/proc/1/cmdline`, and `docker inspect` instead of trusting BuildKit progress rendering, `.Path`/`.Args` alone, fragile shell optimization, or malformed JSON fallbacks; never feed untrusted input to `eval` or concatenated `sh -c`.

### Cross-References & Next Chapter

- **Next Topic:** Proceed to [Chapter 16: COPY vs ADD](16-copy-vs-add.md) to examine build-context file transfer, archive auto-extraction, remote URL behavior, and cache-invalidation differences between `COPY` and `ADD`.
- **Related Deep-Dive Chapters:**
  - [Chapter 05 (`RUN`)](05-run-instruction.md), [Chapter 06 (`CMD`)](06-cmd-instruction.md), [Chapter 07 (`ENTRYPOINT`)](07-entrypoint-instruction.md), [Chapter 08 (`ENV`)](08-env-instruction.md), [Chapter 09 (`ARG`)](09-arg-instruction.md) & [Chapter 14 (`HEALTHCHECK`)](14-healthcheck-instruction.md)
  - [Chapter 19 (`Image Inspection`)](19-image-inspection.md), [Chapter 23 (`Container Security`)](23-container-security.md), [Chapter 26 (`Container Lifecycle`)](26-container-lifecycle.md) & [Chapter 35 (`Production Checklist`)](35-production-docker-checklist.md)
