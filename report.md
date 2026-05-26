#linux assignment
##commands
#file and directory commands
-pwd
-ls
-cd
-mkdir
-touch
-rm
-cp
-clear
-mv
-rmdir
#user management commands
-whoami
-id
-add user
-passwd
-su
-sudo
-man
#file permissions commands
-r
-w
-x
-chmod
-chown
-ls -l
#networking commands
-ping
-ip a
-ifconfig
-netstat
-hostname
-curl
#process management commands
-ps
-ps aux
-top
-htop
-kill
-killall
#package instalation commands
-apt update
-apt upgrade
-apt install
-apt remove
-apt search
##shell scripts
##file backup
#!/bin/bash
cp ~/linux_lab/file1.txt ~/linux_lab/file1_backup.txt
echo "Backup completed"
##folder creation
#!/bin/bash
mkdir linux assignment
echo "Folder Created"
##system information display
#!/bin/bash
echo "System Information"
uname -a

echo ""
echo "Memory Usage"
free -m

echo ""
echo "Disk Usage"
df -h
##cpu and memory monitoring script
#!/bin/bash

# CPU and Memory Monitoring Script

echo "CPU Information"
echo "---------------"

top -bn1 | head -5

echo ""

echo "Memory Information"
echo "------------------"

free -m
##linux development tools
-gcc
-gdb
-make
-vim/nano
-git
-valgrind


