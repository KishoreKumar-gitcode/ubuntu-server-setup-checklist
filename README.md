# ubuntu-server-setup-checklist
Production Ubuntu Server Provisioning and DevOps Setup Checklist
Basic Server Setup Checklist (Ubuntu) 

1. Update Operating System 

Update package repositories: 

$ sudo apt-get update 

Upgrade installed packages: 

$ sudo apt-get upgrade 

 

2. Configure NTP Synchronization (Chrony) 

Install Chrony: 

$ sudo apt install chrony* 

Edit Chrony configuration: 

$ sudo vi /etc/chrony/chrony.conf 

Add the NTP server: 

## add the ntp server ip## 
 
server <server ip> iburst 

Restart Chrony: 

$ sudo systemctl restart chronyd 

Configure timezone: 

$ sudo timedatectl set-timezone Asia/Kolkata 

Check syncing: 

$ sudo chronyc sources -v 

 
3. Create User 

Create the user: 

$ sudo adduser arihant 

Grant sudo privileges: 

$ sudo usermod –aG sudo $user$ 

Switch to the user: 

$ sudo su – $user$ 

Date and Time	
$$ sudo timedatectl set-timezone Asia/Kolkata
Server Architecture (x86/x64bit)
X64 bit ( $$uname -m )

Server OS (Ubuntu/Redhat)	
$$cat /etc/lsb-release ( Redhat /ubuntu )

Customize Bash Prompt 	"# vim ~/.bashrc

add below line in ~/.bashrc
export MSF_HOME=/home/$USER
export HISTTIMEFORMAT=`echo -e ""\033[1;34m%F \033[1;34m%T \033[0m""`
HISTSIZE=5000
HISTFILESIZE=20000
M_NAME=""SERVER NAME""
if [ ""$color_prompt"" = yes ]; then
PS1='${debian_chroot:+($debian_chroot)}\[\033[01;32m\]\u@\h\[\033[00m\]:\[\033[01;34m\]\w\[\033[00m\]\$ '
  else
PS1='\[\033[01;32m\]$M_NAME \[\033[00m\]\[\e]0;\u@\h: \w\a\]${debian_chroot:+($debian_chroot)}\u@\h:\w\$ '
   fi
alias monit='/usr/local/bin/monit -c /home/$USER/etc/monit/monitrc'
alias crontab='crontab -i'"

Customize Bash Prompt  For ROOT user	"# vim ~/.bashrc
add below line in ~/.bashrc

#### BEGIN - Location block starts ####
export MSF_HOME=/home/$USER
export HISTTIMEFORMAT=`echo -e ""\033[1;34m%F \033[1;34m%T \033[0m""`
HISTSIZE=5000
HISTFILESIZE=20000
M_NAME=""SERVER_NAME""
if [ ""$color_prompt"" = yes ]; then

    PS1='${debian_chroot:+($debian_chroot)}\[\033[01;32m\]\u@\h\[\033[00m\]:\[\033[01;34m\]\w\[\033[00m\]\$ '

else

    PS1='\[\033[01;31m\]$M_NAME \[\033[00m\]\[\e]0;\u@\h: \w\a\]${debian_chroot:+($debian_chroot)}\u@\h:\w\$ '

 fi
alias monit='/usr/local/bin/monit -c /etc/monit/monitrc'
alias crontab='crontab -i'
#### END- Location block starts  ##
" 

$ source .bashrc 

6. Configure User Limits (ulimit) 

Edit limits configuration: 

$ sudo vi /etc/security/limits.conf 

Update values as shown below: 

## Change the user name accrodingly## 
 
arihant soft nofile 40000 #ubuntu 
 
arihant hard nofile 40000 #ubuntu 
 
root soft nofile 40000 #root 
 
root hard nofile 40000 #root 
 
nginx soft nofile 40000 #nginx 
 
nginx hard nofile 40000 #nginx 

 

7. Configure systemd Limits 

Edit: 

$ sudo vi /etc/systemd/system.conf 

Uncomment and configure the following values: 

## uncomment and add below value like below ## 
 
DefaultTasksMax=65000 
 
DefaultLimitNOFILE=65000 
 
DefaultLimitNPROC=65000 

 

8. Verify Sudo Privileges 

Verify sudo permissions: 

$ sudo –l 

 

9. Configure Home Directory Permissions 

Set permissions: 

$ sudo chmod -R 755 /home/$user$

 

10. Create Standard Directory Structure 

Create required directories: 

$ mkdir –p {Backup,Broker,etc/{config,init.d,monit},Libraries,Logs,Middleware,var/{log,run,www},tmp} 

Directory structure created: 

/home/$user$/ 
 
├── Backup 
├── Broker 
├── Libraries 
├── Logs 
├── Middleware 
├── tmp 
├── etc 
│   ├── config 
│   ├── init.d 
│   └── monit 
└── var 
    ├── log 
    ├── run 
    └── www 

 

11. Configure Library Path 

Edit ld configuration: 

$ sudo vi /etc/ld.so.conf 

Add: 

/usr/local/lib/ 

Reload library cache: 

$ sudo ldconfig 

 

12. Configure Ephemeral Port Range 

Edit sysctl configuration: 

$ sudo vim /etc/sysctl.conf 

Add: 

net.ipv4.ip_local_port_range=10504 65535 

Apply changes: 

$ sudo sysctl -p 

 

13. Install Basic Utility Packages 

Install required packages: 

$ sudo apt-get install lsof telnet ngrep gcc lftp gzip unzip curl make zlib1g-dev 

 

14. Create Curl Symlink 

Create symbolic link: 

$ ln -s /usr/bin/curl /usr/local/bin/curl 

 

15. Post Configuration Validation 

Verify Time Synchronization 

$ timedatectl 

Verify User Limits 

$ ulimit -n 

Verify Port Range 

$ cat /proc/sys/net/ipv4/ip_local_port_range 

Expected: 

10504 65535 

Verify Library Cache 

$ ldconfig -p 

Verify Directory Structure 

$ ls -ltr /home/arihant 

Verify Curl Symlink 

$ which curl 

Verify Sudo Privileges 

$ sudo -l 
