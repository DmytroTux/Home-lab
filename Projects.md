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
