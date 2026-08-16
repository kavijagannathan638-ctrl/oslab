UNIX COMMANDS REFERENCE - EXPERIMENT 02
=========================================

GENERAL COMMANDS
----------------
1.  date                          - Display current date and time
2.  date "+%H-%M-%S"              - Formatted date/time
3.  cal <year>                    - Calendar for year (e.g., cal 2026)
4.  cal <month> <year>            - Calendar for month (e.g., cal 6 2026)
5.  echo <text>                   - Print text to screen
6.  who                           - Users logged in
7.  who -H                        - Logged-in users with headers
8.  who -b                        - Last system boot time
9.  who am i                      - Current user session info
10. tty                           - Terminal name
11. bc                            - Binary calculator
12. clear                         - Clear terminal screen
13. man <command>                 - Manual/help page
14. tput clear                    - Clear screen via terminal capabilities
15. tput longname                 - Terminal description
16. tput smso / tput rmso          - Enable/disable standout mode

DIRECTORY COMMANDS
------------------
1. pwd                            - Print working directory
2. mkdir <dir>                    - Create directory
3. cd <dir>                       - Change directory
4. rmdir <dir>                    - Remove empty directory
5. ls                             - List files
6. ls -a                          - List including hidden files
7. ls -l                          - Long listing
8. ls -r                          - Reverse order
9. ls -t                          - Sort by modification time

FILE COMMANDS
-------------
1.  cat > file                    - Create file and enter data
2.  cat file                      - Display file contents
3.  cat source > dest             - Copy (overwrite)
4.  cat source >> dest            - Append
5.  cat -n file                   - Display with line numbers
6.  sort file                     - Sort alphabetically
7.  cp source dest                - Copy file
8.  mv source dest                - Move/rename
9.  rm file                       - Remove file
10. wc file                       - Count lines, words, characters
11. wc -l / wc -w / wc -c file    - Line/word/char count only
12. lp file                       - Send to printer
13. pg file                       - Page-by-page display

FILTERS AND PIPES
-----------------
1. head file                      - First 10 lines
2. tail file                      - Last 10 lines
3. more file                      - Display page by page
4. grep pattern file              - Search pattern in file
5. sort file                      - Sort data
6. command1 | command2            - Pipe output (e.g., ls | wc -l)
7. tr "[a-z]" "[A-Z]"             - Translate characters

COMMUNICATION COMMANDS
----------------------
1. mesg y                         - Allow messages to terminal
2. write username                 - Send message to user
3. wall "message"                 - Broadcast to all users
4. mail username                  - Send email
5. reply username                 - Reply to mail

SAMPLE OUTPUT:
$ date
Sun Aug 16 11:30:00 IST 2026

$ pwd
/home/kali

$ ls -l
total 8
-rw-r--r-- 1 kali kali  128 Aug 16 11:00 file1.txt

$ echo "Hello World"
Hello World

$ ls | wc -l
5

RESULT:
UNIX commands were studied and executed successfully.
