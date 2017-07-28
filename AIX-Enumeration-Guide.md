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
| usermod      | **chuser** | Modify a user.|
| userdel      | **rmuser** | Delete a user.|
| usermod -s      | **chsh OR passwd -s** | Change a user’s shell.|
| passwd -l      | **chuser login=false** | Lock a user’s account.|

# 3. Drives & Shares:

| Command        | Purpose           | Comments  |
| ------------- |:-------------:| -----:|
| **lspv**      | Prints list of disks on the server. | _**Sample output:**_ hdisk1 004ce4cf0ff6d5c6 rootvg active  hdisk2 00c9b8fa3120beb9 datavg active. In this example the system has 2 physical disks and they are assigned to 2 Volume Groups (rootvg and datavg). Every AIX system has a “rootvg” as this is where AIX is installed and the system is booted from.|
| **lspv hdisk0**     | Prints information about a specified hard disk.      | - |
| **lspv hdisk0**     | Prints a list of all volume groups.      | A VG (Volume Group) is a local disk which can consist of one or more disks or LUNs (logical unit number). VGs enable files to be spread across multiple disks (aka Physical Volumes or PVs). |
| **lsvg -l rootvg**     | Prints information about a specified volume group.      | - |
| **mount**     | Prints information about all mounted filesystems.      | - |
| **df -k / df -h**     | Prints mounted filesystem information; disk usage, mount location etc.      | - |
| **lsps -a**     | Prints paging space information.      | - |
| **lslpp -L \| grep nfs**     | Verifies if NFS is installed.      | - |
| **lssrc -g nfs \| grep active**     | Check NFS/NIS status.      | - |
| **cat /etc/xtab**     | Checks to see if it is an NFS server and what directories are exported.      | - |
| **showmount**     | Show hosts that export NFS directories.      | - |
| **showmount –e**     | Show what directories are exported.      | - |


# 4. Network Info:

| Command        | Purpose           | Comments  |
| ------------- |:-------------:| -----:|
| **ifconfig -a**      | Prints information about the server’s network interfaces.     | - |
| **lsdev -Cc if**      | Prints hardware information about the server's network interfaces.      | - |
| **netstat -i**      | Prints a table of all network interfaces.      | - |
| **netstat -nr**      | Prints the server’s routing table.      | - |
| **arp -a**      | Prints the server’s arp table.      | - |
| **namerslv -Is**      | Prints a list of all the nameservers the server has access to.      | - |
| **hostent -S**      | Prints a list of all host entries on the server.      | - |
| **grep 80 /etc/services**      | Prints information about a specified running service.      | - |



# 5. Process Info:

| Command        | Purpose           | Comments  |
| ------------- |:-------------:| -----:|
| **ps aux**      | Prints running process information.     | - |
| **who -p /var/adm/wtmp**      | Prints the processes from users logged into the server.      | - |



# 6. Software/Packages:

| Command        | Purpose           | Comments  |
| ------------- |:-------------:| -----:|
| **echo $PATH**      | Prints the current user’s path/environment.     | - |
| **whereis ‘program’**      | Locates a specified program on the server.      | - |
| **which ‘program’**      | Locates a specified program on the server (will only search the current user’s path/environment).      | - |
| **lslpp -L**      | Prints a list of the server’s software inventory.      | - |
| **lslpp -h**      | Prints a list of the server’s software history.      | - |
| **lslpp -L \| grep ‘program’**      | Searches the server’s software inventory for a specific program.      | - |
| **rpm -qa**      | Prints a list of all installed rpm packages.      | - |
| **rpm -qa \| grep 'package'**      |  for a specific program in all installed rpm packages.      | - |
| **ls -l /usr/bin**      | /usr/bin directory listing.      | - |


# 7. Config & Miscellaneous:

_**NOTE:**_ There is no exhaustive guide to enumerating every server’s configuration since this is completely dynamic and will vary based on the environment and the respective system’s purpose. The post-exploitation guides at the bottom of this post have a long list of techniques that you will help you out in this phase. That said, I’ll summarise some general strategies that may come in handy.

| Target        | Strategies           | Sample commands  |
| ------------- |:-------------:| -----:|
| **Configuration files**      | Like most Unix systems, AIX has a ‘/etc’ directory where you’re likely to find lots of configuration files, so take your time going through it. Search individual user’s home directories for configuration directories/files e.g. the ‘.ssh’ folder. Also search additional/3rd party software directories and files. AIX is often used for sensitive applications such as core banking systems and you may be fortunate enough to find gems like hard-coded database passwords in these files.      |  **ls -l /etc** AND **ls -lR /etc/ \| grep "conf"** AND **ls -lR /path/to/somewhere/ \| grep "config"** |
| **User activity**      | Show me your shell history and I’ll show you who you are. A user’s history can often reveal a lot of sensitive information. I’ve often come across admin’s echoing passwords into commands to avoid inputting them in interactive prompts. Search home folders and other directories for scripts written by server admins, these can occasionally be gold mines.      | **cat /home/USER/.sh_history** AND **cat /home/USER/.vi_history** AND **cat /home/USER/.profile** AND **grep ^sh /home/\*/.\*hist\*** AND **grep ^ssh /home/\*/.\*hist\*** AND **grep ^telnet /home/\*/.\*hist\*** AND **ls -lR /path/to/somewhere/ \| grep "\.sh"** |
| **Cron jobs**      | Cron allows admins to schedule tasks to run any hour of the day or night, making regular upkeep a breeze. Customs scripts specified in cron jobs can often contain sensitive information like passwords.      | **crontab -l** AND **cat /var/spool/cron/crontabs** AND **cat /var/adm/cron/log** AND **cat /var/adm/cron/cron.deny** AND **cat /var/adm/cron/cron.allow** |
| **Logs**      | Log files can occasionally contain sensitive information. AIX has various directories you should search for potentially sensitive log files. You can also use the ‘alog’ utility to view specific logs. AIX also comes with the ‘errpt’ utility which you can use to generate error reports from entries in an error log. You can read more about its usage [here](https://www.ibm.com/support/knowledgecenter/en/ssw_aix_71/com.ibm.aix.cmds2/errpt.htm). | **ls /var/log/** AND **ls /var/adm** AND **cat /var/log/messages** AND **cat /var/adm/messages** AND **cat /var/adm/ras/errlog** AND **alog -L** (List all available logs) AND **alog -o -t LOG** (Views a specific log e.g. to view the boot log; **alog -o -t boot**) AND **errpt \| head** (View most recent error log entries). |
| **Archive files**      | Archive files are often used to backup data and you may come across archive files which contain sensitive information (e.g. application passwords, configuration files, ssh keys and databases). Use find to discover archive files (e.g. .tar, .gz, .a). AIX libraries with the “.a” extension are ‘ar’ compressed files. ar is a compressing utility of archive files. The tool is installed by default on AIX.      | **ls -lR /path/to/somewhere/ \| grep "\.tar"** AND **ls -lR /path/to/somewhere/ \| grep "\.gz"** AND **ls -lR /path/to/somewhere/ \| grep "\.a"** |
| **“Interesting” files**      | This varies significantly depending on the server’s purpose. The ‘find’ command works on AIX, so the options here are limitless. Some general strategies include; reviewing all SUID/SGID/SETUID/SETGID files, searching and greping for files with interesting string e.g. password and searching the ‘/tmp’ directory.      | **find / -user root -perm -4000 -print 2>/dev/null** AND **find / -perm -1000 -print 2>/dev/null** AND **find / -perm -2000 -print 2>/dev/null** AND **find / -perm -3000 -print 2>/dev/null** AND **grep -rnw /path/to/somewhere/ -e "password"** AND **ls -la /tmp** |