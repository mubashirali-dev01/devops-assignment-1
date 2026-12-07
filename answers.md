
## Part 1
Q1) Slow releases: Developers finish work quickly, but operations releases it only every three months. DevOps can use automation and continuous delivery to release small changes more often.
Poor teamwork and blame: Developers and operations work separately and blame each other when something goes wrong. DevOps encourages both teams to work together, share responsibility, and solve problems as one team.
Q2) Plan — GitHub Projects
Code — Git
Build — Maven
Test — JUnit
Release — GitHub Releases
Deploy — Docker
Operate — Ansible
Monitor — Prometheus
Q3) Culture: Team members help each other and share responsibility for the project.
Automation: Automatically run tests whenever someone pushes new code.
Lean: Break a large task into small tasks and complete them step by step.
Measurement: Track how many bugs are found and how long tasks take.
Sharing: Share notes, code, and lessons with all team members.
Q4) (a) Four DORA metrics
- Deployment Frequency: How often the team releases changes. (Speed)
- Lead Time for Changes: How long a code change takes to reach production. (Speed)
- Change Failure Rate: How often a release causes a problem. (Stability)
- Time to Restore Service: How long it takes to fix a service after a failure. (Stability)
(b) The Three Ways
- An automated test that fails a push within minutes: Feedback
- A blameless review after an outage: Continual Learning
- Releasing small changes every day instead of one big release every quarter: Flow

## Part 2, Task 1

Commands:

```bash
mkdir -p ~/assignment/linux/data/reports ~/assignment/linux/data/archive
```

Output:

```
```

Commands:

```bash
ls -R ~/assignment/linux
```

Output:

```
/home/mubashir/assignment/linux:
data
report.txt
run.sh
server.log

/home/mubashir/assignment/linux/data:
archive
reports

/home/mubashir/assignment/linux/data/archive:

/home/mubashir/assignment/linux/data/reports:
```


Explanation: mkdir -p creates the whole nested path in one go, including missing parent folders.


## Part 2, Task 2

Commands:

```bash
touch report.txt run.sh
```

Output:

```
```

Commands:

```bash
chmod 640 report.txt
```

Output:

```
```

Commands:

```bash
chmod 754 run.sh
```

Output:

```
```

Commands:

```bash
ls -l
```

Output:

```
total 8
drwxr-xr-x 4 mubashir mubashir 4096 Dec  7 21:25 data
-rw-r----- 1 mubashir mubashir    0 Dec  7 23:04 report.txt
-rwxr-xr-- 1 mubashir mubashir    0 Dec  7 23:04 run.sh
-rw-r--r-- 1 mubashir mubashir  186 Dec  7 21:29 server.log
```


![Part 2 Task 2](screenshots/p2t2.png)


Explanation: (640 means the owner can read and write, the group can read, and others have no permission. 754 means the owner can read, write, and execute; the group and others can only read and execute.)


## Part 2, Task 3

Commands:

```bash
printf "INFO start\nERROR disk full\nINFO user login\nWARN slow response\nERROR timeout\nINFO user logout\nERROR disk full\nINFO backup done\nWARN memory high\nERROR timeout\nINFO restart\nERROR disk full\n" > server.log
```

Output:

```
```

Commands:

```bash
grep ERROR server.log | wc -l
```

Output:

```
5
```

Commands:

```bash
grep WARN server.log | wc -l
```

Output:

```
2
```

Commands:

```bash
grep ERROR server.log | grep disk
```

Output:

```
ERROR disk full
ERROR disk full
ERROR disk full
```


## Part 2, Task 4

Commands:

```bash
sleep 600 >/dev/null 2>&1 &
```

Output:

```
```

Commands:

```bash
ps aux | grep "[s]leep 600"
```

Output:

```
mubashir    6772  0.0  0.1  17652  8220 pts/0    S    23:09   0:00 sleep 600
```

Commands:

```bash
kill 4001
```

Output:

```
-bash: kill: (4001) - No such process
```

Commands:

```bash
kill -9 4050
```

Output:

```
-bash: kill: (4050) - No such process
```

Commands:

```bash
kill 6772
```

Output:

```
-bash: kill: (6772) - No such process
```

Commands:

```bash
kill 3011
```

Output:

```
-bash: kill: (3011) - Operation not permitted
```

Commands:

```bash
sleep 600 >/dev/null 2>&1 &
```

Output:

```
```

Commands:

```bash
ps aux | grep "[s]leep 600"
```

Output:

```
mubashir    6942  0.0  0.1  17652  8104 pts/0    S    23:21   0:00 sleep 600
```


![Part 2 Task 4](screenshots/.png)


![Part 2 Task 4](screenshots/p2t4.png)





## Part 2, Task 5

Commands:

```bash
whoami
```

Output:

```
mubashir
```

Commands:

```bash
groups
```

Output:

```
mubashir adm cdrom sudo dip plugdev users
```

Commands:

```bash
sudo apt update
```

Output:

```

WARNING: apt does not have a stable CLI interface. Use with caution in scripts.

Hit:1 http://security.ubuntu.com/ubuntu resolute-security InRelease
Hit:2 http://archive.ubuntu.com/ubuntu resolute InRelease
Get:3 http://archive.ubuntu.com/ubuntu resolute-updates InRelease [137 kB]
Hit:4 http://archive.ubuntu.com/ubuntu resolute-backports InRelease
Get:5 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 Packages [984 kB]
Get:6 http://archive.ubuntu.com/ubuntu resolute-updates/main Translation-en [218 kB]
Get:7 http://archive.ubuntu.com/ubuntu resolute-updates/universe amd64 Packages [442 kB]
Get:8 http://archive.ubuntu.com/ubuntu resolute-updates/universe Translation-en [142 kB]
Fetched 1924 kB in 10s (190 kB/s)
Reading package lists...
Building dependency tree...
Reading state information...
127 packages can be upgraded. Run 'apt list --upgradable' to see them.
```


Explanation: (sudo gives temporary admin power for one command, while sudo -i opens a full root session where every command runs with root privileges until you exit.)


## Part 3, Task 1

Commands:

```bash
git config user.name
```

Output:

```
Mubashir
```

Commands:

```bash
git config user.email
```

Output:

```
mubashirali.dev01@gmail.com
```


## Part 3, Task 2

Commands:

```bash
cat .gitignore
```

Output:

```
*.log
tmp/
.env
```

Commands:

```bash
ls -a
```

Output:

```
.
..
.env
.git
.gitignore
README.md
answers.md
greeting.txt
notes.md
screenshots
scripts
server.log
tmp
```

Commands:

```bash
git status
```

Output:

```
On branch main
Your branch is up to date with 'origin/main'.

Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
	modified:   answers.md

no changes added to commit (use "git add" and/or "git commit -a")
```

Commands:

```bash
git log --oneline
```

Output:

```
f9b41f7 Part 2 answers
05b0b6d Part 1 answers
6af34e6 Add Part 6 scripts
ef3a0eb Add Part 6 notes. Closes #1
a921c9f Resolve conflict: keep both greetings
ad36df0 Change greeting to B
bd127f4 Change greeting to A
8fa89bc Add greeting.txt
29ba706 Edit notes.md
5f1e984 Add notes.md
ac67b94 Update README
884fd1f Add README, answers.md and .gitignore
```


## Part 3, Task 3

Commands:

```bash
echo "More details" >> README.md
```

Commands:

```bash
git status
```

Output:

```
On branch main
Your branch is up to date with 'origin/main'.

Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
	modified:   README.md
	modified:   answers.md

no changes added to commit (use "git add" and/or "git commit -a")
```

Commands:

```bash
git add README.md
```

Output:

```
```

Commands:

```bash
git status
```

Output:

```
On branch main
Your branch is up to date with 'origin/main'.

Changes to be committed:
  (use "git restore --staged <file>..." to unstage)
	modified:   README.md

Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
	modified:   answers.md

```

Commands:

```bash
git commit -m "Update README again"
```

Output:

```
[main 9e1b940] Update README again
 1 file changed, 1 insertion(+)
```


Explanation: after the edit the change is in the working directory; after git add it is in the staging area; after git commit it is in the repository.


## Part 3, Task 4

Commands:

```bash
git push -u origin main
```

Output:

```
To github.com:mubashirali-dev01/devops-assignment-1.git
   f9b41f7..9e1b940  main -> main
branch 'main' set up to track 'origin/main'.
```

Commands:

```bash
git remote -v
```

Output:

```
origin	git@github.com:mubashirali-dev01/devops-assignment-1.git (fetch)
origin	git@github.com:mubashirali-dev01/devops-assignment-1.git (push)
```

Commands:

```bash
git log --oneline
```

Output:

```
9e1b940 Update README again
f9b41f7 Part 2 answers
05b0b6d Part 1 answers
6af34e6 Add Part 6 scripts
ef3a0eb Add Part 6 notes. Closes #1
a921c9f Resolve conflict: keep both greetings
ad36df0 Change greeting to B
bd127f4 Change greeting to A
8fa89bc Add greeting.txt
29ba706 Edit notes.md
5f1e984 Add notes.md
ac67b94 Update README
884fd1f Add README, answers.md and .gitignore
```


## Part 4, Task 1

Commands:

```bash
git log --oneline --graph --all
```

Output:

```
* 9e1b940 Update README again
* f9b41f7 Part 2 answers
* 05b0b6d Part 1 answers
* 6af34e6 Add Part 6 scripts
* ef3a0eb Add Part 6 notes. Closes #1
*   a921c9f Resolve conflict: keep both greetings
|\  
| * ad36df0 Change greeting to B
* | bd127f4 Change greeting to A
|/  
* 8fa89bc Add greeting.txt
* 29ba706 Edit notes.md
* 5f1e984 Add notes.md
* ac67b94 Update README
* 884fd1f Add README, answers.md and .gitignore
```


Explanation: (Fast-forward merge happened because the target branch had no new commits, so Git simply moved the branch pointer forward without creating a merge commit.)


## Part 4, Task 2

Commands:

```bash
cat greeting.txt
```

Output:

```
<<<<<<< HEAD
Hello from A
=======
Hello from B
>>>>>>> branch-b
```

Commands:

```bash
cat greeting.txt
```

Output:

```
Hello from A
Hello from B
```


Explanation: (<<<<<<< shows the changes from our current branch., =======separates the two versions., >>>>>>>shows the changes coming from the other branch. , Git could not resolve the conflict itself because both branches changed the same part of the file. Git did not know which version to keep, so we had to resolve it manually.)


## Part 4, Task 4


Issue link: https://github.com/mubashirali-dev01/devops-assignment-1/issues/1


## Part 5, Task 1

Commands:

```bash
systemctl status apache2 --no-pager
```

Output:

```
● apache2.service - The Apache HTTP Server
     Loaded: loaded (/usr/lib/systemd/system/apache2.service; enabled; preset: enabled)
     Active: active (running) since Mon 2026-12-07 22:10:31 PKT; 1h 28min ago
 Invocation: 1de2865b90cd4f7cb426346cdac7ff1a
       Docs: https://httpd.apache.org/docs/2.4/
   Main PID: 5121 (apache2)
     Status: "Total requests: 39; Idle/Busy workers 100/0;Requests/sec: 0.00735; Bytes served/sec:  80 B/sec"
      Tasks: 55 (limit: 7050)
     Memory: 7.7M (peak: 8M)
        CPU: 816ms
     CGroup: /system.slice/apache2.service
             ├─5121 /usr/sbin/apache2 -k start -DFOREGROUND
             ├─5124 /usr/sbin/apache2 -k start -DFOREGROUND
             └─5125 /usr/sbin/apache2 -k start -DFOREGROUND

Dec 07 22:10:31 DESKTOP-CBHD84T systemd[1]: Starting apache2.service - The Apache HTTP Server...
Dec 07 22:10:31 DESKTOP-CBHD84T systemd[1]: Started apache2.service - The Apache HTTP Server.
```

Commands:

```bash
sudo systemctl stop apache2
```

Output:

```
```

Commands:

```bash
systemctl is-active apache2
```

Output:

```
inactive
```

Commands:

```bash
sudo systemctl start apache2
```

Output:

```
```

Commands:

```bash
sudo systemctl enable apache2
```

Output:

```
Synchronizing state of apache2.service with SysV service script with /usr/lib/systemd/systemd-sysv-install.
Executing: /usr/lib/systemd/systemd-sysv-install enable apache2
```

Commands:

```bash
systemctl is-enabled apache2
```

Output:

```
enabled
```

Commands:

```bash
journalctl -u apache2 --since today --no-pager
```

Output:

```
Dec 07 21:49:56 DESKTOP-CBHD84T systemd[1]: Starting apache2.service - The Apache HTTP Server...
Dec 07 21:49:56 DESKTOP-CBHD84T apachectl[2939]: (98)Address already in use: AH00072: make_sock: could not bind to address [::]:80
Dec 07 21:49:56 DESKTOP-CBHD84T apachectl[2939]: (98)Address already in use: AH00072: make_sock: could not bind to address 0.0.0.0:80
Dec 07 21:49:56 DESKTOP-CBHD84T apachectl[2939]: no listening sockets available, shutting down
Dec 07 21:49:56 DESKTOP-CBHD84T apachectl[2939]: AH00015: Unable to open logs
Dec 07 21:49:56 DESKTOP-CBHD84T systemd[1]: apache2.service: Main process exited, code=exited, status=1/FAILURE
Dec 07 21:49:56 DESKTOP-CBHD84T systemd[1]: apache2.service: Failed with result 'exit-code'.
Dec 07 21:49:56 DESKTOP-CBHD84T systemd[1]: Failed to start apache2.service - The Apache HTTP Server.
Dec 07 21:52:13 DESKTOP-CBHD84T systemd[1]: Starting apache2.service - The Apache HTTP Server...
Dec 07 21:52:14 DESKTOP-CBHD84T systemd[1]: Started apache2.service - The Apache HTTP Server.
Dec 07 21:53:37 DESKTOP-CBHD84T systemd[1]: Stopping apache2.service - The Apache HTTP Server...
Dec 07 21:53:37 DESKTOP-CBHD84T systemd[1]: apache2.service: Deactivated successfully.
Dec 07 21:53:37 DESKTOP-CBHD84T systemd[1]: Stopped apache2.service - The Apache HTTP Server.
Dec 07 21:53:57 DESKTOP-CBHD84T systemd[1]: Starting apache2.service - The Apache HTTP Server...
Dec 07 21:53:57 DESKTOP-CBHD84T systemd[1]: Started apache2.service - The Apache HTTP Server.
Dec 07 22:10:17 DESKTOP-CBHD84T systemd[1]: Stopping apache2.service - The Apache HTTP Server...
Dec 07 22:10:18 DESKTOP-CBHD84T systemd[1]: apache2.service: Deactivated successfully.
Dec 07 22:10:18 DESKTOP-CBHD84T systemd[1]: Stopped apache2.service - The Apache HTTP Server.
Dec 07 22:10:31 DESKTOP-CBHD84T systemd[1]: Starting apache2.service - The Apache HTTP Server...
Dec 07 22:10:31 DESKTOP-CBHD84T systemd[1]: Started apache2.service - The Apache HTTP Server.
Dec 07 23:39:16 DESKTOP-CBHD84T systemd[1]: Stopping apache2.service - The Apache HTTP Server...
Dec 07 23:39:16 DESKTOP-CBHD84T systemd[1]: apache2.service: Deactivated successfully.
Dec 07 23:39:16 DESKTOP-CBHD84T systemd[1]: Stopped apache2.service - The Apache HTTP Server.
Dec 07 23:39:34 DESKTOP-CBHD84T systemd[1]: Starting apache2.service - The Apache HTTP Server...
Dec 07 23:39:34 DESKTOP-CBHD84T systemd[1]: Started apache2.service - The Apache HTTP Server.
```


![Part 5 Task 1](screenshots/p5t1.png)


Start: It runs a service immediately, but it may not start automatically after reboot.


Enable: It makes a service start automatically whenever the system boots.


## Part 5, Task 2

Commands:

```bash
export APP_ENV=staging
```

Commands:

```bash
echo $APP_ENV
```

Output:

```
staging
```

Commands:

```bash
printenv APP_ENV
```

Output:

```
staging
```


New terminal result:

Commands:

```bash
printenv APP_ENV; echo "exit code: $?"
```

Output:

```
exit code: 1
```


![Part 5 Task 2](screenshots/p5t2.png)


~/.bashrc is a configuration file that runs automatically whenever we open a new Bash terminal. It is used to save aliases, shortcuts, and environment settings for our user account.


## Part 5, Task 3


Note: I did not have a partner machine, so I used ssh localhost on a single machine.

Commands:

```bash
hostname -I
```

Output:

```
172.31.206.136 
```

Commands:

```bash
ls -l ~/.ssh/
```

Output:

```
total 28
-rw------- 1 mubashir mubashir   96 Dec  7 22:04 authorized_keys
-rw------- 1 mubashir mubashir  419 Dec  7 20:57 id_ed25519
-rw-r--r-- 1 mubashir mubashir  109 Dec  7 20:57 id_ed25519.pub
-rw------- 1 mubashir mubashir  411 Dec  7 22:02 id_ed25519_lab
-rw-r--r-- 1 mubashir mubashir   96 Dec  7 22:02 id_ed25519_lab.pub
-rw------- 1 mubashir mubashir 1956 Dec  7 22:04 known_hosts
-rw------- 1 mubashir mubashir 1120 Dec  7 22:03 known_hosts.old
```

Commands:

```bash
sudo apt install -y openssh-server
```

Output:

```

WARNING: apt does not have a stable CLI interface. Use with caution in scripts.

Reading package lists...
Building dependency tree...
Reading state information...
openssh-server is already the newest version (1:10.2p1-2ubuntu3.8).
Solving dependencies...
Summary:
  Upgrading: 0, Installing: 0, Removing: 0, Not Upgrading: 127
```

Commands:

```bash
sudo systemctl enable --now ssh
```

Output:

```
Synchronizing state of ssh.service with SysV service script with /usr/lib/systemd/systemd-sysv-install.
Executing: /usr/lib/systemd/systemd-sysv-install enable ssh
```

Commands:

```bash
ssh -i ~/.ssh/id_ed25519_lab mubashir@localhost "whoami; hostname"
```

Output:

```
mubashir
DESKTOP-CBHD84T
```

Commands:

```bash
scp -i ~/.ssh/id_ed25519_lab ~/hello-from-mubashir.txt mubashir@localhost:~/hello-copy.txt
```

Output:

```
```

Commands:

```bash
cat ~/.ssh/authorized_keys
```

Output:

```
ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIM/5Ji2wgaAUb0uoVEyWxZI7qXc/49F9JX2V5frTp/WF assignment-lab
```


Private Key: A private key is a secret key stored on your own computer. It is used to prove your identity and should never be shared with anyone.


## Part 6, Task 1

Commands:

```bash
cat sys_report.sh
```

Output:

```
#!/bin/bash
HOST=$(hostname)
TODAY=$(date +%Y-%m-%d)
echo "Hostname: $HOST"
echo "Date: $TODAY"
echo "User: $(whoami)"
echo "Disk usage of /:"
df -h /
```

Commands:

```bash
./sys_report.sh
```

Output:

```
Hostname: DESKTOP-CBHD84T
Date: 2026-12-07
User: mubashir
Disk usage of /:
Filesystem      Size  Used Avail Use% Mounted on
/dev/sdd       1007G  1.9G  954G   1% /
```


## Part 6, Task 2

Commands:

```bash
cat backup_linux.sh
```

Output:

```
#!/bin/bash
SRC="$HOME/assignment/linux"
DEST="$HOME/assignment/backups"
TS=$(date +%Y-%m-%d-%H%M)

if [ ! -d "$SRC" ]; then
    echo "Error: source folder $SRC does not exist"
    exit 1
fi

mkdir -p "$DEST"
tar -czf "$DEST/linux-$TS.tar.gz" -C "$HOME/assignment" linux
echo "Backup created: $DEST/linux-$TS.tar.gz"
```

Commands:

```bash
./backup_linux.sh
```

Output:

```
Backup created: /home/mubashir/assignment/backups/linux-2026-12-07-2350.tar.gz
```

Commands:

```bash
tar -tzf $(ls -t ~/assignment/backups/*.tar.gz | head -1)
```

Output:

```
linux/
linux/run.sh
linux/report.txt
linux/data/
linux/data/reports/
linux/data/archive/
linux/server.log
```

Commands:

```bash
./backup_linux.sh; echo "exit code: $?"
```

Output:

```
Error: source folder /home/mubashir/assignment/linux does not exist
exit code: 1
```


## Part 6, Task 3

Commands:

```bash
cat site_check.sh
```

Output:

```
#!/bin/bash
CODE=$(curl -s -o /dev/null -w "%{http_code}" http://localhost)
if [ "$CODE" = "200" ]; then
    echo "OK"
else
    echo "FAIL $CODE"
    exit 1
fi
```

Commands:

```bash
./site_check.sh; echo "exit code: $?"
```

Output:

```
OK
exit code: 0
```

Commands:

```bash
./site_check.sh; echo "exit code: $?"
```

Output:

```
FAIL 000
exit code: 1
```


## Part 6, Task 4

Commands:

```bash
crontab -l
```

Output:

```
# Edit this file to introduce tasks to be run by cron.
# 
# Each task to run has to be defined through a single line
# indicating with different fields when the task will be run
# and what command to run for the task
# 
# To define the time you can provide concrete values for
# minute (m), hour (h), day of month (dom), month (mon),
# and day of week (dow) or use '*' in these fields (for 'any').
# 
# Notice that tasks will be started based on the cron's system
# daemon's notion of time and timezones.
# 
# Output of the crontab jobs (including errors) is sent through
# email to the user the crontab file belongs to (unless redirected).
# 
# For example, you can run a backup of all your user accounts
# at 5 a.m every week with:
# 0 5 * * 1 tar -zcf /var/backups/home.tgz /home/
# 
# For more information see the manual pages of crontab(5) and cron(8)
# 
# m h  dom mon dow   command
*/2 * * * * /home/mubashir/devops-assignment-1/scripts/site_check.sh >> /home/mubashir/assignment/cron.log 2>&1
```

Commands:

```bash
tail -n 6 ~/assignment/cron.log
```

Output:

```
OK
OK
OK
OK
OK
OK
```


Cron fields: (a) every day at 14:30 = 30 14 * * *   (b) Monday to Friday at 06:00 = 0 6 * * 1-5


I renamed the source folder and then ran the script.

