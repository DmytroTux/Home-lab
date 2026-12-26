10:45 PM 16 Dec. Today, I feel my level is enough for my first tiny project with users/groups right.

<img width="392" height="101" alt="image" src="https://github.com/user-attachments/assets/f8b8aedf-cc5b-4a80-9468-b3114fcca8a8" />

Here I created couple new groups, and now I'm ready to put users into them.

<img width="1636" height="286" alt="image" src="https://github.com/user-attachments/assets/84bd8552-9b65-4e56-b767-b8b6552e3dbf" />

Now i have 3 groups, and I setup every users in my groups by hierarchy, dmytro - owner, he has access  to any group, dima - worker, he has access to groups "Workers" and "Visitors", and dmitry - just a visitor, he has access only into "Visitors". Now, I should install a lot of rules into rights.

<img width="674" height="152" alt="image" src="https://github.com/user-attachments/assets/9ba14924-3f6c-4117-8f2c-a1c389529aa4" />

Trouble I put extra "/" because / mean start looking from root directory. Solution was easy, just write "ls" indise directory, or, remove first /

<img width="635" height="37" alt="image" src="https://github.com/user-attachments/assets/fa4d5f22-7782-41d6-b538-2c06cbf29107" />

Today's commands:
```bash
sudo usermod -aG 'group(s)name' "user name" <let us to add users to any groups, "G" mean do not exit from old groups>
mkdir 'name' <create directory>
```
9:49 PM 17 Dec. 5 minutes ago I did group access to file.

<img width="592" height="603" alt="image" src="https://github.com/user-attachments/assets/63d74365-27ae-4bda-8776-7c6d1c55150f" />

Here, Owners has full access, Workers has only rw-, and Visitors has only r--

Commands:
```bash
getfacl "file direction" <let us to see file access control list>
setfacl -m g:'group name''rights, rwx' "file direction" <let us to change group rights"
```
About mask. Mask let us to set up highest rights what user/group can have. If out mask is rw-, file will not have X right.

<img width="464" height="432" alt="image" src="https://github.com/user-attachments/assets/47151b3a-fed0-4843-a2a9-3ab39ad88a55" />

Forgot my 3-rd user password, happens. 

<img width="892" height="153" alt="image" src="https://github.com/user-attachments/assets/304bd7c4-cc1c-4088-900d-e39323430e60" />

Problem, I can't find my file, pwd showed to me my location. 

<img width="268" height="82" alt="image" src="https://github.com/user-attachments/assets/3a01b594-94a7-4075-aced-2857ac22c5d4" />

Well,my file over here, now I should move it for 3 groups 

<img width="416" height="68" alt="image" src="https://github.com/user-attachments/assets/be220847-a05c-43ce-b468-4524fb3cb50e" />

ops

<img width="557" height="61" alt="image" src="https://github.com/user-attachments/assets/0daab75d-cd6f-44f8-a1eb-debaae83bff9" />

Okay, I found, user dmitry doesn't have access to across parent's directory.  

<img width="592" height="149" alt="image" src="https://github.com/user-attachments/assets/ceb26c93-ffb1-471a-94b4-6d82268a0850" />

Yes, I found more accurate list of problems. 
11:53 PM 18 Dec. 

<img width="594" height="155" alt="image" src="https://github.com/user-attachments/assets/0f7df479-23be-4729-b4eb-5f27bf4ee297" />
Okay, probably, other users doesn't have access to group dmytro, I should find how I can put file for everybody, but, with others rights.
/home/dmytro has 750 rights, that's why other can't across this group.

<img width="905" height="562" alt="image" src="https://github.com/user-attachments/assets/2884f177-f404-473f-88f0-45039e22b158" />
Alredy, cat showed empty line, what mean file is empty. Buuut, if "cat" know about it from other user, it's mean my config is done, and group Visitors can across my dmytro group!

2:18 PM 19 Dec. My ACL config done, but I want check it into "Workers" too.
```bash 
dima@lab:~$ cat /home/dmytro/shared/product.txt
dima@lab:~$
```
Yes, everything done. And now I will check editing
```bash
dima@lab:~$ echo "test" >> /home/dmytro/shared/product.txt
dima@lab:~$ cat /home/dmytro/shared/product.txt
test
dima@lab:~$
```

```bash
dmytro@lab:~$ sudo su - dmitry
dmitry@lab:~$ cat /home/dmytro/shared/product.txt
test
dmitry@lab:~$ echo "test" >> /home/dmytro/shared/product.txt
-bash: /home/dmytro/shared/product.txt: Permission denied
dmitry@lab:~$
```
Already, my first project done, but I want make it better. 
```bash
echo "yourwords" >> /'"file direction"/"file" <let us to write something in file. Everything what we write, will added to end> 
```

<img width="1183" height="670" alt="image" src="https://github.com/user-attachments/assets/21a7b23d-4e23-4aa3-9624-5bc746b8dd72" />

<img width="581" height="96" alt="image" src="https://github.com/user-attachments/assets/b7411566-2f86-4e75-9568-79cfeb03cd8c" />

Here, Default ACL set config into groups, so all new files in /home/dmytro/shared will have rights what I wrote in config.
```bash
setfacl -d -m g:"groupname":"rwx" /"direction into file"
```
11:34 AM 26 Dec. After brake, I come back, and want to check my defaultACL settings 

<img width="934" height="600" alt="image" src="https://github.com/user-attachments/assets/1e4efbb4-b5fd-420a-9809-961bf6dcf52e" />

<img width="774" height="331" alt="image" src="https://github.com/user-attachments/assets/80233aff-e459-40df-97ca-4473aaa10f4d" />

Okay, here my directory settings is nice, just my files don't have any changed, because of I set config after, than they was create.
```bash

dmytro@lab:~$ touch /home/dmytro/shared/product3.txt
dmytro@lab:~$ getfacl /home/dmytro/shared/product3.txt
getfacl: Removing leading '/' from absolute path names
# file: home/dmytro/shared/product3.txt
# owner: dmytro
# group: dmytro
user::rw-
group::rwx                      #effective:rw-
group:Owners:rwx                #effective:rw-
group:Workers:rwx               #effective:rw-
group:Visitors:r-x              #effective:r--
mask::rw-
other::---

dmytro@lab:~$
```
Right here, we can notice so our settings work nice
