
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

