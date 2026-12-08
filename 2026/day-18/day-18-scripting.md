# Shell Scripting Practice

## Task 1: Functions and arguments

**File:** `functions.sh`

Defines `greet` and `add`, passes function arguments, and prints the result.

```bash
#!/bin/bash
set -e

greet() {
    name="$1"
    echo "Hello, $name"
}

add() {
    first="$1"
    second="$2"
    echo "Sum: $((first + second))"
}

greet "Tokyo"
add 5 7
```

**Output**

```text
Hello, Tokyo
Sum: 12
```

---

## Task 2: System checks with a `main` function

```bash
#!/bin/bash
set -e

check_disk() {
    echo "Disk Space:"
    df -h /
}

check_memory() {
    echo "Memory:"
    free -h
}

main() {
    check_disk
    check_memory
}

main
```

**Notes**

- Call a function by name only. `check_disk()` is the syntax for defining one.
- `free` takes no path argument, so `free -h /` is an error.

---

## Task 3: Safer scripts with `set` options

| Option | Meaning |
|--------|---------|
| `set -e` | Stops the script when a command fails. |
| `set -u` | Errors when an unset variable is used. |
| `set -o pipefail` | A pipeline fails if any command in it fails. |

Common combined form:

```bash
set -euo pipefail
```

---

## Task 4: Local variables with `set -u`

```bash
#!/bin/bash
set -u

add_numbers() {
    local first=1
    local second=6
    echo "Sum of numbers: $((first + second))"
}

add_numbers
echo "The numbers are $first and $second"
```

**Result:** the function prints `Sum of numbers: 7`. The last line then fails with `first: unbound variable`.

**Why:** `local` limits `first` and `second` to the function. Outside it they are unset, and `set -u` turns that into an error.

---

## Task 5: System info report

```bash
#!/bin/bash

check_memory() {
    echo "Available Memory is: $(free -h | awk 'NR==2 {print $7}')"
}

check_storage() {
    echo "Available Storage is: $(df -h / | awk 'NR==2 {print $4}')"
}

check_host() {
    echo "Hostname: $(hostname)"
    echo "OS: $(grep PRETTY_NAME /etc/os-release | cut -d= -f2 | tr -d '"')"
}

show_uptime() {
    echo "Uptime: $(uptime -p)"
}

show_disk() {
    echo "== Disk Usage (top 5 filesystems by size) =="
    df -h --output=source,size,used,pcent,target | tail -n +2 | sort -k2 -h -r | head -5
}

show_cpu() {
    echo "== Top 5 CPU-consuming processes =="
    ps -eo pid,user,%cpu,%mem,comm --sort=-%cpu | head -6
}

echo "===== System Info ====="
check_memory
check_storage
check_host
show_uptime
show_disk
show_cpu
```

**Changes from the first draft**

- Memory uses column 7 (`available`) instead of column 4 (`free`), which understates usable memory.
- Storage checks `/` explicitly, because `df -h` row 2 can be any filesystem.
- The OS line strips `PRETTY_NAME=` and the quotes.
- `show_disk` sorts by size. `df -h | head -5` only shows the first five lines.
