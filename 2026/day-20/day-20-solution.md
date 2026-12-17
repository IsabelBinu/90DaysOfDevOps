#!/bin/bash
set -euo pipefail

# 1. Validate command-line arguments
if [ "$#" -ne 2 ]; then
    echo "Usage: $0 <log_file_path> <num_lines>"
    exit 1
fi

# 2. Store arguments in variables
log_file_path="$1"
num_lines="$2"

# Validate number of lines
if ! [[ "$num_lines" =~ ^[1-9][0-9]*$ ]]; then
    echo "Error: Number of lines must be a positive integer."
    exit 1
fi

# 3. Check if file already exists
if [ -e "$log_file_path" ]; then
    echo "Error: File already exists."
    exit 1
fi

# 4. Define log levels and error messages
log_levels=("INFO" "DEBUG" "ERROR" "WARNING" "CRITICAL")

error_messages=(
    "Failed to connect"
    "Disk full"
    "Segmentation fault"
    "Invalid input"
    "Out of memory"
)

# 5. Function to generate random log lines
generate_log_line() {

    # Select a random log level
    local log_level="${log_levels[$((RANDOM % ${#log_levels[@]}))]}"
    local message="System running"

    # Assign messages based on log level
    if [ "$log_level" == "ERROR" ]; then
        message="${error_messages[$((RANDOM % ${#error_messages[@]}))]}"

    elif [ "$log_level" == "CRITICAL" ]; then
        message="Critical system failure"
    fi

    # Print log entry with timestamp
    echo "$(date '+%Y-%m-%d %H:%M:%S') [$log_level] $message"
}

# 6. Create log file
touch "$log_file_path"

# 7. Generate requested number of log lines
for ((i=0; i<num_lines; i++)); do
    generate_log_line >> "$log_file_path"
done

# 8. Display confirmation
echo "Log file created: $log_file_path with $num_lines lines."