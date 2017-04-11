# 1. System Info:

| Command        | Purpose           | Comments  |
| ------------- |:-------------:| -----:|
| **prtconf**      | Prints system configuration | This will give you a significant amount of information about the system; architecture, processor and memory information, network information, storage information etc. This is probably the first command you should run on AIX systems since it will give you a lot of useful information about the server.|
| **uname -a**     | Prints the OS name, hostname, release number of the operating system, operating system version and machine ID.      | - |
| **uname -x**     | Prints the information specified with the ‘-a’ flag as well as the LAN network number, as specified by the ‘-l’ flag.      | - |
| **uname -M**     | Prints the system model.      | - |
| **uname -u**     | Displays the system ID/serial number.      | - |
| **oslevel -s**     | Prints AIX version information.      | _**Sample output:**_ 6100-07-05-1228. The first four digits are the major release e.g. AIX 6.1. The next two digits denote the TL (Technology Level) e.g. TL07. The third set of digits are the SP (Service Pack) e.g. SP05. The final four digits are the (US format) date of this release e.g. 28th December. |
| **lscfg -p**     | Prints list of all installed resources.      | - |
| **lsdev -C \| sort -d**     | Prints list of all hardware attached to the server.      | - |
| **lssrc -a**     | Prints list of all system resources on the server.      | - |


# 2. Users and Groups:

| Command        | Purpose           | Comments  |
| ------------- |:-------------:| -----:|
| **id**      | Prints current user’s details and group information. | -|
| **who -a / w / last -a**     | Prints information about logged in users.      | - |
| **cat /etc/passwd**      | Prints list of all users. | -|
| **lsuser ALL**      | Prints list of all users and their attributes. | -|
| **cat /etc/group**      | Prints list of all groups. | -|
| **lsgroup ALL**      | Prints list of all groups and their attributes (including members). | -|
| **cat /etc/security/passwd**      | Prints list of all user’s password hashes (requires root). | AIX password hashes aren’t stored in a similar format to other Unix systems. More on this later.|

## AIX User Management:
If you manage to get access to an account with user management privileges, this section might come in handy:

| Unix Command        | AIX Command           | Comments  |
| ------------- |:-------------:| -----:|
| useradd      | **mkuser** | Create a user.|
| useradd      | **mkuser** | Create a user.|
| useradd      | **mkuser** | Create a user.|
| useradd      | **mkuser** | Create a user.|


