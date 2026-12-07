Task 1 – For Loops
for_loop.sh
#!/bin/bash
for fruit in apple banana orange mango grape; do
    echo "$fruit"
done

count.sh
#!/bin/bash
for number in {1..10}; do
    echo "$number"
done
Observation: for repeats commands for each item; the first script prints 5 fruits and the second prints 1–10.


Task 2 – While Loop
countdown.sh
#!/bin/bash
read -r -p "Enter a non-negative number: " number
while [ "$number" -ge 0 ]; do
    echo "$number"
    number=$((number - 1))
done
echo "Done!"
Observation: while repeats while a condition is true. Input validation prevents invalid numbers.

Task 3 – Command-Line Arguments
greet.sh uses $1 for the first argument; if missing, prints Usage: ./greet.sh <name>.

args_demo.sh prints $0 (script name), $# (argument count), and each argument using "$@".
echo "Hello, $1"
echo "The total number of arguments $#"
echo "Prints all the arguments $@"
echo "Prints the script $0"

Try:
./greet.sh Tokyo
./greet.sh
./args_demo.sh Tokyo "DevOps Engineer" 3
Observation: Quoted "$@" keeps multiword arguments together.


Task 4 – Install Packages
install_packages.sh checks for root, then loops over nginx, curl, and wget. It uses dpkg -s to check installed status, skips installed packages, and installs missing packages with apt-get.
sudo ./install_packages.sh
Observation: Checking first avoids unnecessary installations. Run only if you intend to change packages on the server.

#!/bin/bash
for pkg in nginx curl wget; do
        if dpkg -s "$pkg" &>/dev/null; then
                echo "$pkg already installed, skipping"
        else
                apt-get install -y "$pkg"
        fi
done

Task 5 – Error Handling
safe_script.sh uses set -e and || { ...; exit 1; } to stop with an explanation if creating, entering, or writing in /tmp/devops-test fails.

set -e
mkdir -p /tmp/devops-test || { echo "Error: could not create /tmp/devops-test" >&2; exit 1; }
cd /tmp/devops-test || { echo "Error: could not enter /tmp/devops-test" >&2; exit 1; }
touch test.txt || { echo "Error: could not create test.txt" >&2; exit 1; }
echo "Success: created $(pwd)/test.txt"