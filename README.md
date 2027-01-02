# Home-lab
This is my first repository, here I will write all commands and troubles what I will meet during linux + networking learning. On Dec.3 I installed Ubuntu Server on old laptop, and will use it for practice and administrating experience 

Yesterday was first day, so I looked for firewall settings and status, cause I don't have practice, and don't have idea what can make down my server, and my local are network. 
<img width="1252" height="731" alt="Linux 2026-12-04 14 31 33" src="https://github.com/user-attachments/assets/10607d8e-bb1d-4c21-b47d-97a16f60c752" />
Here I used ufw status for be sure it's work, put my local IP for say"Only device from this local area could join by SSH"
About SSH, I understand how it work, but I had no practice with settings or reaper, only using. Also I used timedatectl for set correct date and time. 

12:42 AM 5 Dec. I wanted to run web server nginx, but before, I started search information about my past commands what I used, results? I did not touch any web server topic, but I understand how work '''-u'''- unit, this stuff let us set what port/operation will listen and write in log ''' -s '''-name of virtual session by Tmux, and ''' -f '''-follow, after command done, console will not close it, and we will see operation in real time.
Some list of commands :
```bash
sudo journalctl -u <service> -f # tag what will happen after enter
sudo ufw allow from <IP_address> to any port <port>
sudo ufw deny <port>/tcp
sudo apt update
apt search <app>
sudo install <app>
ip a
sudo nano / < let create new page in your file space>
```
11:04 PM 6 Dec. Today I want try to make second user, and try create some files storage. Right now I know only about ```bash ls /  ``` , and ls its just a program for show file direction, or our whole file root.
Some commands :
```bash 
ls -la <all files in / >
ls -lh <files weight>
ls -h <translate files weight to KB/MB/GB> Upt : Doens't work with small files 
```
First troubles! <img width="1000" height="652" alt="download" src="https://github.com/user-attachments/assets/38d61a75-6ac6-40f3-8308-9b4a5b3f7910" />
Here, in first i looked to my root /, after I noticed usr, i wanted to check what is that, but i forgot space, it's not big deal. But later, i tried write " ls /games" what will not work,and wait, games on Ubuntu server OS?! Okay.
I should write file direction corectly, from last file what have it, in my case in was /usr. After "ls /usr/games" i had no reply, cause file is empty, I think so.  In last one, i looked to file weight by "ls -lh"

10:59 PM 9 Dec. 3 days ago I worked on my school subject, today I want spend 20-30 minutes. Today I want complete settings with second user.
some commands : 
```bash
cat /etc/passwd <Users list>
cat /etc/group 
whoami <Show who right now in Shell>
id <show user's ID, id directory>
sudo -u 'user name' whoami <this command let us to check can we have access to files without authorization>
su - 'user' < move to choose user>
exit <in user sense, mean to jump into uid=1000>
deluser 'user name/ID'
```
<img width="347" height="190" alt="download (1)" src="https://github.com/user-attachments/assets/b4ca6b22-97b4-4967-a3d0-1a58bc26fbc2" />
My today's practice!
12:11 AM 11 Dec. Today I did group, and add my two users 
<img width="539" height="180" alt="download (2)" src="https://github.com/user-attachments/assets/a3285275-5475-4988-a622-5b9c90406e43" />
```bash
sudo groupadd 'name' <create group for users>
sudo usermod -aG 'name' 'user' <add user in your group>
hostname <name of system / server>
getent group "group name" < show who joined in that group /list of users>
```
Why I used "cat" instead "getent" ? Cat /etc/passwd will show only local users, genent - will show users in general on server. 
<img width="830" height="707" alt="download (3)" src="https://github.com/user-attachments/assets/d088369b-c130-4bfa-81c1-048681d1d841" />

x - mean my password is hided, and secured in /etc/shadow, in Ubuntu/Debian first user always has UID and GID 1000, everything before - system's users( 0 -root for example)


<img width="462" height="143" alt="download (4)" src="https://github.com/user-attachments/assets/aec1af1d-6b1f-4b6e-a3c4-00b2ddaea149" />

created my first file storage for new group! Will set right for users 

Commands what should be acknowledge tomorrow! 
```bash
sudo chmod 2770 /svr/"name of file storage"
unmask 0002
touch /svr/"my file storage"/dmetro.txt
ls -l
```
2:22 PM 12 Dec. Yesterday before sleep, I got troubles. 

<img width="718" height="263" alt="image" src="https://github.com/user-attachments/assets/3e857ac6-3309-43ea-bb32-a62cd187cd14" />

chmod - let us to change rights for files and dertctories. 
touch - create new empty file.
UGO, U- owner G -group, O - other 
When we want change some right, we should use that 
```bash
chmod "U/G/O +/-/= r/w/x 'file name'"  
```
11:31 PM 13 Dec. Today I got my error with group and right, I created group with root root
 
<img width="526" height="86" alt="image" src="https://github.com/user-attachments/assets/22a09e2e-223b-491a-b260-4364a598dc23" />

But now, it great.
```bash
chown <let us to change owner of files/group> 
```

File system!
```bash 
/	own file storage. Root
/home	Users, home storage 
/root	Home root's storage 
/etc	System's config 
/var	Logs, cash, changing files 
/var/log	System logs 
/usr	libraries and programs 
/bin	Basic user's command 
/tmp	not permanently files
/dev	Devise files 
/proc	CPU information 
/boot	Files for Linux run (512 KB in grob)
/mnt	<Need time for understand 
/srv	service's files 
```
 11:21 PM 14 Dec. Today I looked more into file  system and today I got how I can change file rights for users and groups. It looks like that 

 <img width="639" height="134" alt="image" src="https://github.com/user-attachments/assets/e54c5e9c-668a-469d-a367-491eefc6a1ca" />

<img width="817" height="207" alt="image" src="https://github.com/user-attachments/assets/a90c0ce2-4b3e-4ed4-952a-a85806482a7c" />

```bash
ls -li <list files with INODI>
stat "file name" <show file info: Date, Date of modify, Access>
```

<img width="789" height="224" alt="image" src="https://github.com/user-attachments/assets/64bc3b22-f102-4c6e-8978-448c983fa43e" />

After "chowm 'user' 'file name'" my file 'test.txt' was changed into owner. 
11:27 PM 15 Dec. Today I will just write some new commands.
```bash
du -sh /srv	<directory weight>
free -h	<RAM checker>
uptime	<how many server/procces work 
lsblk	<list of drivers and lists>
file 'file name' <recognize file type
```
9:21 PM 28 Dec. Today, after project + holiday brake, I will looking into SSH keys.
Okay, I done with SSH key, i generated my first key, but I will not show it here. 
```bash 
ssh-keygen -t ed25519
```
-t - let us to choose type of key
ed25519 - new, and safety algorithm of circus certificate 

<img width="515" height="55" alt="image" src="https://github.com/user-attachments/assets/9b2e17fa-3a77-4848-b9c6-1747e866f07e" />

I putted my public  SSH key into ubuntu txt document(in /.ssh/authorized_key) 
```bash 
dmytro@lab:~$ ls -l ~/.ssh/authorized_keys
-rw------- 1 dmytro dmytro 94 Dec 28 22:36 /home/dmytro/.ssh/authorized_keys
```
~ -home directory current user. About rights, everything nice, only owner can read and write. 94 - file weight by bits. 

<img width="922" height="570" alt="image" src="https://github.com/user-attachments/assets/6ffea5e5-d7aa-4ea1-9a01-416181a76796" />

Already, my SSH key login done, and work very nice and stable. I only wrote pass for my key, and that's all for today.
11:40 PM 29 Dec. Today I will looking for more regular commands for using Linux.
```bash 
dmytro@lab:~$ df -h
Filesystem                         Size  Used Avail Use% Mounted on
tmpfs                              4,6G  1,7M  4,6G   1% /run
/dev/mapper/ubuntu--vg-ubuntu--lv   98G   12G   82G  13% /
tmpfs                               12G     0   12G   0% /dev/shm
efivarfs                           124K   53K   67K  45% /sys/firmware/efi/efivars
none                               1,0M     0  1,0M   0% /run/credentials/systemd-journald.service
none                               1,0M     0  1,0M   0% /run/credentials/systemd-resolved.service
tmpfs                               12G     0   12G   0% /tmp
/dev/sda2                          2,0G  189M  1,7G  11% /boot
/dev/sda1                          1,1G  6,4M  1,1G   1% /boot/efi
none                               1,0M     0  1,0M   0% /run/credentials/systemd-networkd.service
none                               1,0M     0  1,0M   0% /run/credentials/getty@tty1.service
tmpfs                              2,3G  8,0K  2,3G   1% /run/user/1000
dmytro@lab:~$ df -h /
Filesystem                         Size  Used Avail Use% Mounted on
/dev/mapper/ubuntu--vg-ubuntu--lv   98G   12G   82G  13% /
dmytro@lab:~$
``` 
df - (disk free), show every directories in system, they size, and they used size
-h - type of output information, let us to see size not in KB. 
```bash 
dmytro@lab:~$ free -h
               total        used        free      shared  buff/cache   available
Mem:            22Gi       745Mi        21Gi       1,6Mi       740Mi        22Gi
Swap:          8,0Gi          0B       8,0Gi
dmytro@lab:~$
``` 
free - show us RAM of system
```bash 
free -"type" 
df -"type"
ps -ef <show all open operation, they PID and  UID>
```

<img width="1266" height="112" alt="image" src="https://github.com/user-attachments/assets/58fd5b21-186c-4a25-aa4e-adedeff9759d" />

Here, we can search everything by peace of name 

```bash
ps -ef | grep "name" <let us to find open operation in system by they name>
```
10:51 PM 30 Dec. Today I will looking into monitoring commands 

<img width="761" height="89" alt="image" src="https://github.com/user-attachments/assets/824489ef-148c-4817-be96-e54535aa32fd" />

top - service for monitoring almost everything. Memory, tasks, and even Zombie. It's not monsters, ф zombie process is a process that has finished execution, but its parent process has not yet collected its exit status.
Keys inside top:
```bash
P- Sort by CPU %
T-Uptime process 
M-sort by RAM 
Q-exit 
```
```bash
dmytro@lab:~$ uptime
 22:57:50 up 41 min,  2 users,  load average: 0,13, 0,11, 0,12
 ```
 Here, first is CPU by last 1 minute. 5 by second, and 15 by third. I used "nproc", it show how many logical quality of CPU sectors. 
```bash
nproc
lscpu
```
 
11:47 PM 31 Dec. About five years ago, at this time, I would have been sitting at the New Year’s table; but, unfortunately, growing up takes a lot away. Time is your best friend and, at the same time, your worst enemy.
During routine, I noticed about lost in memory how to know about status. 
```bash
systemctl status "service" <let us to know about troubles/status>
```
8:01 PM 1 Jan. Today, some practice and commands using 
```bash 
tmux new -s "name" 
tmux attach -t "name"
```
-s = set name 
-t = target, what session we will join
```bash
lsblk
```
let us to see system block(drivers) 
```bash 
NAME                      MAJ:MIN RM   SIZE RO TYPE MOUNTPOINTS
loop0                       7:0    0  66,8M  1 loop /snap/core24/1643
loop1                       7:1    0   1,5M  1 loop /snap/hwctl/123
loop2                       7:2    0   1,5M  1 loop /snap/hwctl/146
loop3                       7:3    0  50,1M  1 loop /snap/snapd/27710
sda                         8:0    0 476,9G  0 disk
├─sda1                      8:1    0     1G  0 part /boot/efi
├─sda2                      8:2    0     2G  0 part /boot
└─sda3                      8:3    0 473,9G  0 part
  └─ubuntu--vg-ubuntu--lv 252:0    0   100G  0 lvm  /
sr0                        11:0    1   7,4G  0 rom
```
lsblk -p -show all direction into blocks, very important 
Here, sr0 is DVD. I had bug with reading

<img width="337" height="187" alt="image" src="https://github.com/user-attachments/assets/c4973d77-637e-47b3-ab69-a07f1a9bebb8" />

```bash
wich "program"
```
On photo, we can see, ls, ssh, grep have location, but why? It's suppose to be just a commands, right? No, command which show location of program, so, all of them are programs.
```bash
dmytro@lab:~$ which which
/usr/bin/which
```
Wich is program too )
