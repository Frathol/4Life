# Introduction to Bash Scripting — Engineering Reference

**Track:** HTB Academy — Junior Cybersecurity Analyst (CJCA)  
**Scope:** Execution Model, Quoting & Expansion, Variables & Arrays, Comparison & Arithmetic Operators, I/O & FD Redirection, Flow Control, Functions, Debugging & Defensive Scripting.  
**Related:** [Linux Fundamentals](linux-fundamentals.md) | [Bash Cheatsheet](../../cheatsheets/bash.md)

---

## 1. Execution Model & Exit Code Mechanics

Bash is a **process and text-stream orchestrator** rather than a general-purpose memory-managed language. Scripts glue OS utilities together using **exit codes**, **pipes**, and **File Descriptors (FDs)**.

* **Shebang (`#!/usr/bin/env bash`):** Instructs the kernel to spawn `bash` as a child process (*subshell*) with the script path as its argument. Using `env` improves portability across Unix/Linux distributions and prevents shell-specific mismatches (e.g., `bash` arrays are **0-indexed**, whereas `zsh` defaults to **1-indexed**).
* **`./script.sh` vs. `source script.sh`:** Direct execution spawns an isolated subshell (variables die on exit). `source` (or `.`) executes commands inside the current shell session (required for modifying active environment variables).
* **Exit Code Law (`$?`):** Conditionals (`if`, `while`, `&&`, `||`) evaluate **command exit codes**, not booleans:
  * **`0`** = Success (**True**)
  * **`1–255`** = Failure / Error (**False**)

---

## 2. Quoting, Special Variables & Arrays

### Quoting Rules (Preventing Word Splitting & Injection)
| Syntax | Behavior | Risk / Rule |
| :--- | :--- | :--- |
| **`"$VAR"`** *(Double Quotes)* | Expands `$VAR` and `$(...)`, preserves whitespace & disables globbing. | **Default standard** for all variable references. |
| **`'$VAR'`** *(Single Quotes)* | Strict literal; zero expansion. | Use for regex patterns, `awk` blocks, and literal strings. |
| **`$VAR`** *(Unquoted)* | Triggers **Word Splitting** (via `IFS`) and **Globbing** (`*`). | Breaks on filenames with spaces; common source of bugs & injection. |

### Special Variables & Positional Arguments
| Variable | Meaning | Typical Usage |
| :--- | :--- | :--- |
| **`$0`** | Script name | Usage banners (`Usage: $0 <target>`) |
| **`$1`..`$9`, `${10}`** | Positional CLI arguments | Capturing user inputs (`${10}` required past 9) |
| **`$#`** | Total argument count | Input validation (`[[ $# -lt 1 ]]`) |
| **`"$@"`** | All arguments (preserving boundaries) | Safely forwarding arguments to functions/tools |
| **`$?`** | Exit status of last command | Checking command success/failure |
| **`$$`** | Current Bash process PID | Unique temporary files (`/tmp/triage_$$.tmp`) |

### Variables & Arrays
* **No spaces in assignment:** `target="10.10.10.5"` (spaces cause Bash to treat the variable name as a command).
* **Arrays (0-indexed):** Declared with parentheses `domains=("a.com" "b.com")`. Quoted strings keep internal spaces inside a single element.
  * Access element: `${domains[0]}` *(curly braces required)*
  * All elements: `"${domains[@]}"`
  * Array length: `${#domains[@]}` | String length: `${#var}` (in-memory, avoids `echo | wc -m` trailing-newline traps)

---

## 3. Comparison Operators & Arithmetic

Always prefer **`[[ ... ]]`** (Bash keyword) over **`[ ... ]`** (`test` command) to avoid word-splitting errors, accidental `<`/`>` file redirection, and to enable `&&`, `||`, wildcards (`*`), and regex (`=~`).

| Category | Core Operators | Critical Gotchas |
| :--- | :--- | :--- |
| **String** | `==`, `!=`, `<`, `>` *(ASCII order)*, `-z` *(empty)*, `-n` *(non-empty)* | `<` and `>` compare **alphabetically**, not numerically (`[[ 10 > 2 ]]` is False). Put `*` **outside** quotes for substring match: `[[ "$var" == *"$sub"* ]]`. |
| **Integer** | `-eq`, `-ne`, `-lt`, `-le`, `-gt`, `-ge` | Throws `integer expression expected` if given non-numeric strings. |
| **File** | `-e` *(exists)*, `-f` *(regular file)*, `-d` *(dir)*, `-s` *(size > 0)*, `-r`, `-w`, `-x`, `-L` *(symlink)* | `-s` is ideal in SOC/recon scripts to verify an output file is non-empty before parsing. |
| **Logical** | `&&` *(AND)*, `\|\|` *(OR)*, `!` *(NOT)* | Short-circuit evaluation applies inside `[[ ... ]]` and command chains. |

### Arithmetic Mechanics
* **Expansion vs. Evaluation:** `$((10 % 4))` returns a value (`2`); `((counter++))` modifies in-place with no output (no `$` needed inside).
* **Integer-Only:** Bash truncates decimals (`$((10 / 4))` → `2`). Offload floating-point math to `awk` or `bc`.
* **`set -e` Post-Increment Trap:** If `x=0`, `((x++))` evaluates to `0` (exit code `1`), aborting scripts under `set -e`. Use `((++x))` or `x=$((x + 1))`.

---

## 4. I/O Control, Redirection & Flow Control

### File Descriptors (FDs) & `tee`
* **Standard FDs:** `0` (`stdin`), `1` (`stdout`), `2` (`stderr`).
* **Silencing Output:** `cmd > /dev/null 2>&1` — redirections parse **left to right** (`stdout` → `/dev/null`, then `stderr` → current `stdout` target). Reversing the order leaks `stderr` to the terminal.
* **Splitting Streams (`tee`):** Writes `stdin` to both `stdout` and a file simultaneously. Use `tee -a` (*append*) inside loops to avoid overwriting previous iterations, and `| sudo tee` when writing to root-owned files.

### Input & Branching
* **`read`:** Use `read -r -p "Prompt: " var` (`-r` prevents backslash escaping; `-s` hides secrets; `-t` sets timeout).
* **`case` Statements:** Cleaner than deep `elif` chains for CLI menus. Always leave the catch-all wildcard **unquoted**: `*) exit 0 ;;` (quoting `"*"` matches a literal asterisk).

### Loops & Safe File Parsing
| Loop | Runs While | Best Use Case |
| :--- | :--- | :--- |
| **`for`** | Iterating fixed lists, ranges (`{1..28}`), or arrays | Known IP/port lists, fixed-count encoding |
| **`while`** | Condition is **True** (`exit 0`) | Reading files line-by-line, counter-based loops |
| **`until`** | Condition is **False** (`exit != 0`) | Polling until a service/host comes online |

* **Loop Controls:** `continue` skips to the next iteration; `break` exits the loop immediately.
* **Safe Line Reading:** Never use `for line in $(cat file)` (splits on spaces). Always use `while IFS= read -r line; do ... done < file`.

---

## 5. Debugging, Hardening & Security Lens

### Debugging & Static Analysis
| Command / Flag | Function |
| :--- | :--- |
| **`bash -x script.sh`** | *xtrace* — prints every expanded command prefixed with `+` as it executes. |
| **`bash -v script.sh`** | *verbose* — prints raw script lines as they are read. |
| **`bash -n script.sh`** | *noexec* — syntax check only without executing any command. |
| **`set -x` / `set +x`** | Toggles tracing only around a specific block inside a large script. |
| **`set -euo pipefail`** | Defensive header: exit on error (`-e`), unset variable (`-u`), or failed pipe stage (`-o pipefail`). |
| **`shellcheck script.sh`** | Static linter that catches unquoted variables, word splitting, and logic traps pre-run. |

> **SOC / Red Team Lens:**
> * **Malware / Dropper Triage Warning:** `bash -x` reveals de-obfuscated commands from `base64`/`eval` scripts, **but it still executes the payload**. Never run `bash -x` on untrusted scripts outside an isolated sandbox—replace `eval`/`bash` at the end of the pipe with `echo` for passive inspection.
> * **Command Injection Awareness:** Understanding Bash word splitting, command substitution (`$(...)`), and command chaining (`;`, `&&`, `|`) directly maps to identifying and preventing OS Command Injection in web applications and automation pipelines.
> * **Trailing Newline Pitfalls:** `echo $var` appends `\n`, which shifts byte counts in `wc -m` and `tail -c`. Prefer `${#var}`, `${var: -20}` (note the space before `-20`), or `printf '%s' "$var"` for exact byte/character operations.