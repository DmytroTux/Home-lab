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
sudo apt update
apt search <app>
sudo install <app>
ip a
sudo nano / < let create new page in your file space>

