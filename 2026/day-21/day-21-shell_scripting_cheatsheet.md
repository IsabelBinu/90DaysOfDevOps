# Bash Shell Scripting Cheat Sheet

**Day 16–20 revision · Ubuntu / Linux · Quick reference**

> Examples use **Bash** (`#!/bin/bash`), not generic POSIX `sh`. Replace sample paths and service names before running commands. Test destructive commands on practice files first.

## Quick Reference

| Topic | Key syntax | Example |
|---|---|---|
| Shebang | `#!/bin/bash` | First line of `script.sh` |
| Run script | `chmod +x` + `./` | `chmod u+x script.sh && ./script.sh` |
| Variable | `VAR="value"` | `NAME="DevOps"; echo "$NAME"` |
| Argument | `$1`, `$2`, `$#`, `"$@"` | `./script.sh nginx` |
| Input | `read -r` | `read -r -p "Name: " name` |
| If | `if [[ condition ]]; then` | `if [[ -f notes.txt ]]; then echo yes; fi` |
| Numeric comparison | `(( a > b ))` or `-gt` | `[[ $a -gt $b ]]` |
| For loop | `for x in list; do` | `for x in a b; do echo "$x"; done` |
| While loop | `while condition; do` | `while (( n > 0 )); do ((n-=1)); done` |
| Function | `name() { ...; }` | `greet() { echo "Hi $1"; }` |
| grep | `grep [flags] pattern file` | `grep -in 'error' app.log` |
| awk | `awk '{print $1}' file` | `awk -F: '{print $1}' /etc/passwd` |
| sed | `sed 's/old/new/g' file` | `sed 's/foo/bar/g' notes.txt` |
| Error handling | `set -euo pipefail` | Add after shebang |
| Exit status | `$?`, `exit 0`, `exit 1` | `cmd; echo "$?"` |

---

## Task 1 — Basics

**Shebang** tells the OS which interpreter to use when executing a script directly:

```bash
#!/bin/bash
# This is a comment; Bash ignores it.
echo "Hello, DevOps!"  # Inline comment after a command
```

**Running scripts:**

```bash
chmod u+x hello.sh    # Allow owner to execute
./hello.sh            # Run directly; uses shebang
bash hello.sh         # Explicitly run with Bash; no execute bit needed
```

**Variables and quoting** (no spaces around `=`):

```bash
NAME="Tokyo"
echo "$NAME"          # Tokyo: expansion, safely quoted
echo '$NAME'          # $NAME: literal text
echo $NAME            # Expands, but unquoted; can split/glob — avoid
```

**Read user input:**

```bash
read -r -p "Favourite tool: " tool   # -r preserves backslashes
echo "Tool: $tool"
```

**Arguments and special variables:**

```bash
# Run: ./args.sh nginx 80
printf 'Script: %s\n' "$0"     # ./args.sh
printf 'First: %s\n' "$1"      # nginx
printf 'Count: %s\n' "$#"      # 2
printf 'All: %s\n' "$*"        # All as one string (display only)
for arg in "$@"; do echo "$arg"; done  # Preserves each argument
true; echo "$?"                 # 0 (check immediately after command)
```

`$2` is the second argument (`80`); `$?` is the **previous command's exit status** (`0` usually means success). With `set -u`, use `${1:-}` to handle missing arguments safely.

## Task 2 — Operators & Conditionals

**String tests** (Bash `[[ ... ]]`):

```bash
[[ "$name" = "Tokyo" ]]       # Equal
[[ "$name" != "Berlin" ]]     # Not equal
[[ -z "$name" ]]              # Zero-length / empty
[[ -n "$name" ]]              # Non-empty
```

**Integer tests:**

| Operator | Meaning | Example |
|---|---|---|
| `-eq` | equal | `[[ $a -eq $b ]]` |
| `-ne` | not equal | `[[ $a -ne $b ]]` |
| `-lt` | less than | `[[ $a -lt $b ]]` |
| `-gt` | greater than | `[[ $a -gt $b ]]` |
| `-le` | less than or equal | `[[ $a -le $b ]]` |
| `-ge` | greater than or equal | `[[ $a -ge $b ]]` |

**File tests:**

| Test | Meaning | Example |
|---|---|---|
| `-f` | regular file exists | `[[ -f app.log ]]` |
| `-d` | directory exists | `[[ -d /var/log ]]` |
| `-e` | path exists | `[[ -e notes.txt ]]` |
| `-r` | readable | `[[ -r notes.txt ]]` |
| `-w` | writable | `[[ -w notes.txt ]]` |
| `-x` | executable / traversable | `[[ -x script.sh ]]` |
| `-s` | exists and size > 0 | `[[ -s app.log ]]` |

**If / elif / else:**

```bash
read -r -p "Number: " n
if [[ $n =~ ^-?[0-9]+$ ]] && (( n > 0 )); then
    echo "Positive"
elif [[ $n =~ ^-?[0-9]+$ ]] && (( n < 0 )); then
    echo "Negative"
elif [[ $n = 0 ]]; then
    echo "Zero"
else
    echo "Invalid integer"
fi
```

**Logical operators:**

```bash
mkdir -p /tmp/demo && echo "Created or already exists"  # On success
[[ -f app.log ]] || echo "Missing app.log"             # On failure
if ! systemctl is-active --quiet nginx; then echo "Nginx inactive"; fi
```

**Case statement** (useful for menu/input choices):

```bash
case "${1:-}" in
    start) echo "Start requested" ;;
    stop)  echo "Stop requested" ;;
    *)     echo "Usage: $0 {start|stop}"; exit 1 ;;
esac
```

## Task 3 — Loops

```bash
# For over a list
for fruit in apple banana mango; do echo "$fruit"; done

# C-style for
for (( i=1; i<=5; i++ )); do echo "$i"; done

# While loop
n=3
while (( n > 0 )); do echo "$n"; ((n-=1)); done

# Until loop (runs until condition becomes true)
n=1
until (( n > 3 )); do echo "$n"; ((n+=1)); done

# break stops loop; continue skips to next iteration
for n in 1 2 3 4 5; do
    [[ $n -eq 2 ]] && continue
    [[ $n -eq 5 ]] && break
    echo "$n"
done
```

**Loop over log files:**

```bash
for file in *.log; do
    [[ -f $file ]] || continue  # Handles no matching files
    echo "$file: $(wc -l < "$file") lines"
done
```

**Read a file line by line** (safer than `for line in $(cat file)`):

```bash
while IFS= read -r line || [[ -n $line ]]; do
    echo "Read: $line"
done < notes.txt
```

## Task 4 — Functions

```bash
#!/bin/bash
set -euo pipefail

greet() {                       # Define function
    local name="${1:-Guest}"    # Local variable + default
    echo "Hello, $name!"       # Print text as output
}

add() {
    local a="$1" b="$2"
    echo "$((a + b))"          # Returns data via standard output
}

check_file() {
    [[ -f $1 ]] || return 1     # Return exit status, not a data value
    return 0
}

greet "Tokyo"                  # Call function
sum=$(add 5 7)
echo "Sum: $sum"
if check_file notes.txt; then echo "File exists"; fi
```

**`return 0`** = success; **`return 1`** = failure. `return` supplies a status (0–255); `echo`/`printf` supplies data, which can be captured with `$(...)`. `local` prevents accidental changes to global variables.

## Task 5 — Text Processing

| Command / flag | Purpose | Example |
|---|---|---|
| `grep -i` | case-insensitive match | `grep -i error app.log` |
| `grep -r` | search recursively | `grep -r 'timeout' ./logs/` |
| `grep -c` | count **matching lines** | `grep -c 'ERROR' app.log` |
| `grep -n` | display line numbers | `grep -n 'CRITICAL' app.log` |
| `grep -v` | exclude matching lines | `grep -v 'DEBUG' app.log` |
| `grep -E` | extended regex | `grep -E 'ERROR|Failed' app.log` |
| `awk` | print columns | `awk '{print $1, $3}' data.txt` |
| `awk -F:` | set input delimiter | `awk -F: '{print $1}' /etc/passwd` |
| `awk /pattern/` | filter matching rows | `awk '/ERROR/ {print NR, $0}' app.log` |
| `awk BEGIN/END` | start/end actions | `awk 'BEGIN{n=0} /ERROR/{n++} END{print n}' app.log` |
| `sed s///` | replace first occurrence per line | `sed 's/old/new/' file.txt` |
| `sed s///g` | replace all occurrences on each line | `sed 's/old/new/g' file.txt` |
| `sed '/pattern/d'` | delete matching lines | `sed '/DEBUG/d' app.log` |
| `sed -i` | change file in-place | `sed -i.bak 's/old/new/g' file.txt` |
| `cut -d -f` | select delimiter-separated fields | `cut -d: -f1 /etc/passwd` |
| `sort` | alphabetic sort | `sort names.txt` |
| `sort -n` / `-r` / `-u` | numeric / reverse / unique | `sort -nr numbers.txt` |
| `uniq` / `uniq -c` | remove adjacent duplicates / count them | `sort errors.txt \| uniq -c` |
| `tr` | translate or delete chars | `echo 'ABC' \| tr 'A-Z' 'a-z'` |
| `tr -d` | delete chars | `echo 'a-b' \| tr -d '-'` |
| `wc -l/-w/-m` | lines / words / characters | `wc -l app.log` |
| `head -n` | first N lines | `head -n 5 /etc/passwd` |
| `tail -n`, `tail -f` | last N / follow appended lines | `tail -n 50 app.log` |

> `uniq` only merges **adjacent** duplicates, so sort first when counting all repeated lines. `awk -F,` or `cut -d,` is fine for *simple* CSV, not quoted CSV with embedded commas. `sed -i.bak` saves a backup before editing.

## Task 6 — Useful Real-World One-Liners

```bash
# 1. Preview log files older than 7 days (safe first step)
find /var/log/myapp -type f -name '*.log' -mtime +7 -print

# 2. Delete those files ONLY after reviewing the preview (use a practice directory)
find /tmp/devops-demo -type f -name '*.log' -mtime +7 -delete

# 3. Count total lines across .log files in the current directory
find . -maxdepth 1 -type f -name '*.log' -exec cat -- {} + | wc -l

# 4. Replace a string in multiple .conf files, keeping .bak copies
for f in ./*.conf; do [[ -f $f ]] && sed -i.bak 's/old/new/g' "$f"; done

# 5. Check service health
systemctl is-active --quiet nginx && echo 'nginx OK' || echo 'nginx not active'

# 6. Alert if root disk usage is >= 85%
use=$(df -P / | awk 'NR==2 {gsub(/%/,"",$5); print $5}'); if (( use >= 85 )); then echo "ALERT: / is ${use}% full"; fi

# 7. Show top 5 repeated ERROR messages (exact whole lines)
grep 'ERROR' app.log | sort | uniq -c | sort -nr | head -n 5

# 8. Watch new log entries for errors (Ctrl+C to stop)
tail -F app.log | grep --line-buffered -Ei 'error|failed|critical'

# 9. Read JSON with jq (requires jq installed)
jq -r '.status' response.json
```

**Note:** Exact-line error counting includes timestamps, so strip timestamps before grouping if you want counts by *message*. `-mtime +7` selects files whose age is at least **8 complete 24-hour periods**; choose your retention policy carefully. Do not automatically delete active application logs.

## Task 7 — Error Handling & Debugging

```bash
#!/bin/bash
set -euo pipefail     # Useful strict-mode baseline
```

| Feature | Meaning | Example |
|---|---|---|
| `exit 0` | script ended successfully | `exit 0` |
| `exit 1` | script reports failure | `[[ -f "$file" ]] || exit 1` |
| `$?` | exit status of previous command | `grep ERROR app.log; echo "$?"` |
| `set -e` | exit on **many** unhandled failures | `set -e; false; echo never` |
| `set -u` | unset-variable expansion is an error | `set -u; echo "$MISSING"` |
| `set -o pipefail` | pipeline fails if any stage fails | `set -o pipefail; false \| cat` |
| `set -x` / `set +x` | turn command tracing on/off | `set -x; echo test; set +x` |
| `trap ... EXIT` | run cleanup when shell exits | `trap 'rm -f "$tmp"' EXIT` |

**Useful robust pattern:**

```bash
#!/bin/bash
set -euo pipefail

tmp=$(mktemp)
cleanup() { rm -f -- "$tmp"; }
trap cleanup EXIT

if ! systemctl is-active --quiet nginx; then
    echo "ERROR: nginx is inactive" >&2
    exit 1
fi
printf 'nginx OK\n' | tee "$tmp"
```

**Remember:** `set -e` has exceptions (including commands tested by `if`, `while`, `&&` and `||`); don't assume it replaces explicit checks. Avoid `set -x` around secrets because tracing can expose them. Use quoted variables (`"$file"`) to handle spaces in paths.

---

## Mini Revision Checklist

- [ ] I can explain `#!/bin/bash`, `chmod +x` and `bash script.sh`.
- [ ] I can use `read`, `$1`, `"$@"`, `if`, `case`, `for`, `while` and functions.
- [ ] I can test files, check services and read logs.
- [ ] I understand `return` vs printed output and local vs global variables.
- [ ] I can explain `set -euo pipefail`, exit codes and cleanup traps.
