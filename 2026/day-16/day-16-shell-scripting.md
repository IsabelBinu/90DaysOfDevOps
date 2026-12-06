Task 1 – First script (hello.sh)
chmod +x hello.sh
./hello.sh
Expected: Hello, DevOps!
- #!/bin/bash tells the OS to use Bash when the script is executed directly.
- Without the shebang, ./hello.sh may fail or the calling shell may try to run it; bash hello.sh still works because Bash is specified explicitly.

Task 2 – Variables (variables.sh)
NAME="Ubuntu Learner"
ROLE="DevOps Engineer"
echo "Hello, I am $NAME and I am a $ROLE"
- NAME="..." assigns a value (no spaces around =).
- "$NAME" expands the variable; '$NAME' prints $NAME literally.

Task 3 – Input (greet.sh)
read -r -p "Enter your name: " name
read -r -p "Enter your favourite tool: " tool
echo "Hello $name, your favourite tool is $tool"
Note: read accepts input; -r stops backslashes being treated specially.

Task 4 – If/else (check_number.sh, file_check.sh)
- check_number.sh reads an integer and prints Positive, Negative, or Zero (or asks for a valid number).
#!/bin/bash
read -r -p "Enter the number: " number
if [[ $number >  0 ]]; then
        echo "The number is Positive"
elif  [[ $number < 0 ]]; then
        echo "The number is Negative"
else 
        echo "The number is Zero"
fi

- file_check.sh uses [[ -f "$filename" ]] to test whether a regular file exists.
- Pattern: if condition; then ... elif ...; then ... else ... fi.

<<note
This shell cript takes a user input as file name 
the if condition checks the file exists
we are using the shortcut -f to see if file exists
-d is used to check if directory exists
note
read -p "Enter the filename you have to check" file_name

if [[ -f $file_name ]]; then
        echo "File $file_name exists"
else
        echo "File $file_name does not exist"
fi

Task 5 – Service check (server_check.sh)
- Stores SERVICE="nginx", asks y/n with read.
- For y, runs systemctl status nginx --no-pager and checks systemctl is-active --quiet nginx.
- For n, prints Skipped.; other answers prompt y or n.

ubuntu@devops-ai-powered:~$ cat check_service.sh
SERVICE=nginx
read -r -p "Do you want to check the status of service $SERVICE : y/n " answer
if [[ $answer == 'y' ]] ; then
        systemctl status nginx --no-pager
else
        echo "Skipped"
fi
