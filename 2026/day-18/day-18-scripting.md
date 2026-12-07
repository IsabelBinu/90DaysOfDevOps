Task 1
File: functions.sh

Defines greet and add, passes function arguments, and prints the result.
#!/bin/bash
set -e
greet(){
        name="$1"
        echo "Hello, $name"
}
add(){
        first="$1"
        second="$2"
        echo "Sum: $((first + second))"
}
greet "Tokyo"
add 5 7

Task 2

#!/bin/bash
set -e
check_disk(){
        echo "Disk Space: "
        df -h /
}
check_memory(){
        echo "Disk Memory: " 
        free -h 
}
main(){
        check_disk
        check_memory
}
main 


Task 3

set -e → stops on when the error comes.
set -u → errors when using an unset variable.
set -o pipefail → a pipeline fails if any command in it fails.

Task 4
#!/bin/bash
set -u
add_numbers(){
        local first=1
        local second=6
        echo "Sum of numbers: $((first + second))"
}
add_numbers
echo "The numbers are $first and $second"

Task 5

#!/bin/bash

check_memory() {
        echo "Available Memory is: $(free -h | awk 'NR==2 {print $4}')"
}

check_storage() {
        echo "Available Storage is: $(df -h | awk 'NR==2 {print $4}')"
}
check_host(){
        echo "Hostname: $(hostname)"
        echo "OS: $(grep PRETTY_NAME /etc/os-release)"
}
show_uptime() {
    echo "Uptime: $(uptime -p)"
}
show_disk() {
    echo "== Disk Usage (top 5 filesystems by size) =="
    df -h | head -5
}
show_cpu() {
    echo "== Top 5 CPU-consuming processes =="
    ps -eo pid,user,%cpu,%mem,comm --sort=-%cpu | head -6
}
echo "===== System Info ======"
check_memory
check_storage
check_host
show_uptime
show_disk
show_cpu