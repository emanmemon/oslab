
================================================================================
                         FINAL TERM EXAMINATION
                        OPERATING SYSTEMS (OS) LAB
================================================================================
Student Name   : Eman Habib
Class / Section: CS 5A
Roll Number    : 242202039
Environment    : Linux Web Terminal (user@webterm:~$) & C Compiler (main.cpp)
================================================================================


################################################################################
QUESTION 1: LINUX DIRECTORY STRUCTURE, FILE SEARCHING & USER MANAGEMENT
################################################################################

--------------------------------------------------------------------------------
PART A: RECURSIVE DIRECTORY LISTING & VIEWING FILE CONTENTS
--------------------------------------------------------------------------------

Command 1:
$ ls -laR department_office

Purpose:
Lists all files and subdirectories inside department_office recursively (-R),
in long listing format (-l) including hidden entries . and .. (-a).

Exact Terminal Output:
department_office:
total 24
drwxrwxr-x 6 user user 4096 Dec 21 04:28 .
drwxr-x--- 5 user user 4096 Dec 21 04:28 ..
drwxrwxr-x 2 user user 4096 Dec 21 04:28 admissions
drwxrwxr-x 2 user user 4096 Dec 21 04:30 examinations
drwxrwxr-x 2 user user 4096 Dec 21 04:30 faculty
drwxrwxr-x 2 user user 4096 Dec 21 04:31 students

department_office/admissions:
total 12
drwxrwxr-x 2 user user 4096 Dec 21 04:28 .
drwxrwxr-x 6 user user 4096 Dec 21 04:28 ..
-rw-rw-r-- 1 user user   64 Dec 21 04:30 applicants.txt

department_office/examinations:
total 20
drwxrwxr-x 2 user user 4096 Dec 21 04:30 .
drwxrwxr-x 6 user user 4096 Dec 21 04:28 ..
-rw-rw-r-- 1 user user   36 Dec 21 04:30 schedule.bak
-rw-rw-r-- 1 user user   36 Dec 21 04:29 schedule.txt
-rw-rw-r-- 1 user user   54 Dec 21 04:30 staff.txt

department_office/faculty:
total 8
(Empty directory containing only . and ..)

department_office/students:
total 16
drwxrwxr-x 2 user user 4096 Dec 21 04:31 .
drwxrwxr-x 6 user user 4096 Dec 21 04:28 ..
-rw-rw-r-- 1 user user   64 Dec 21 04:30 applicants.txt
-rw-rw-r-- 1 user user   50 Dec 21 04:30 records.txt

Command 2:
$ head -n 10 department_office/*/*.txt

Purpose:
Displays up to the first 10 lines of every .txt file located one directory
level inside department_office.

Exact Terminal Output:
==> department_office/admissions/applicants.txt <==
Ali Khan - CS
Sara Ahmed - EE
Usman Tariq - SE
Zainab Raza - DS

==> department_office/examinations/schedule.txt <==
CS101 - Mon
EE202 - Tue
SE303 - Wed

==> department_office/examinations/staff.txt <==
Dr. Kamran - HOD
Prof. Ayesha - Assoc
Mr. Bilal - Lab

==> department_office/students/applicants.txt <==
Ali Khan - CS
Sara Ahmed - EE
Usman Tariq - SE
Zainab Raza - DS

==> department_office/students/records.txt <==
Roll 01 - Active
Roll 02 - Active
Roll 03 - Leave


--------------------------------------------------------------------------------
PART B: PATTERN MATCHING, LINE SLICING & FILE DISCOVERY
--------------------------------------------------------------------------------

Command 1:
$ grep -rn "CS" department_office --include="*.txt"

Purpose:
Recursively searches (-r) for the text pattern "CS" with line numbers (-n).

Exact Terminal Output:
department_office/admissions/applicants.txt:1:Ali Khan - CS
department_office/examinations/schedule.txt:1:CS101 - Mon
department_office/examinations/schedule.bak:1:CS101 - Mon
department_office/students/applicants.txt:1:Ali Khan - CS

Command 2:
$ head -n 5 department_office/students/applicants.txt && tail -n 3 department_office/students/applicants.txt

Purpose:
Prints the first 5 lines of students/applicants.txt (all 4 lines present),
followed immediately by the last 3 lines of the same file.

Exact Terminal Output:
Ali Khan - CS
Sara Ahmed - EE
Usman Tariq - SE
Zainab Raza - DS
Sara Ahmed - EE
Usman Tariq - SE
Zainab Raza - DS

Command 3:
$ find department_office -type f -empty

Purpose:
Searches for empty regular files (0 bytes) under department_office.

Result:
No output (no empty files exist under department_office).

Command 4:
$ find department_office -type f -exec du -b {} + | sort -rn | head -n 1

Purpose:
Calculates byte size of regular files, sorts numerically in descending order,
and displays the largest entry.

Exact Terminal Output:
64      department_office/students/applicants.txt

Command 5:
$ ls -R department_office

Exact Terminal Output:
department_office:
admissions  examinations  faculty  students

department_office/admissions:
applicants.txt

department_office/examinations:
schedule.bak  schedule.txt  staff.txt

department_office/faculty:

department_office/students:
applicants.txt  records.txt


--------------------------------------------------------------------------------
PART C: USERS, GROUPS & FILE PERMISSIONS
--------------------------------------------------------------------------------

Command 1 & 2:
$ id
uid=1000(user) gid=1000(user) groups=1000(user),4(adm),24(cdrom),27(sudo),30(dip),105(lxd)

$ groups
user adm cdrom sudo dip lxd

Command 3 & 4:
$ grep "/home" /etc/passwd | cut -d: -f1
user

$ groups user
user : user adm cdrom sudo dip lxd

Command 5, 6 & 7 (Creating Group and Adding User):
$ sudo groupadd officeteam
$ sudo usermod -aG officeteam user
$ groups user
user : user adm cdrom sudo dip lxd officeteam

Command 8 (Step-by-Step Permission Updates & Verification):
$ chmod 700 department_office/students && ls -ld department_office/students
drwx------ 2 user user 4096 Dec 21 04:31 department_office/students

$ chmod 664 department_office/students/records.txt && ls -l department_office/students/records.txt
-rw-rw-r-- 1 user user 50 Dec 21 04:30 department_office/students/records.txt

$ chmod 440 department_office/students/records.txt && ls -l department_office/students/records.txt
-r--r----- 1 user user 50 Dec 21 04:30 department_office/students/records.txt

$ chmod 777 department_office/students/records.txt && ls -l department_office/students/records.txt
-rwxrwxrwx 1 user user 50 Dec 21 04:30 department_office/students/records.txt

Command 9 (Final Recursive Verification):
$ ls -lR department_office
department_office:
total 16
drwxrwxr-x 2 user user 4096 Dec 21 04:28 admissions
drwxrwxr-x 2 user user 4096 Dec 21 04:30 examinations
drwxrwxr-x 2 user user 4096 Dec 21 04:30 faculty
drwx------ 2 user user 4096 Dec 21 04:31 students

department_office/admissions:
total 4
-rw-rw-r-- 1 user user 64 Dec 21 04:30 applicants.txt

department_office/examinations:
total 12
-rw-rw-r-- 1 user user 36 Dec 21 04:30 schedule.bak
-rw-rw-r-- 1 user user 36 Dec 21 04:29 schedule.txt
-rw-rw-r-- 1 user user 54 Dec 21 04:30 staff.txt

department_office/faculty:
total 0

department_office/students:
total 8
-rw-rw-r-- 1 user user 64 Dec 21 04:30 applicants.txt
-rwxrwxrwx 1 user user 50 Dec 21 04:30 records.txt


################################################################################
QUESTION 2: CPU SCHEDULING (FCFS VS. NON-PREEMPTIVE SJF)
################################################################################

Given Process Set:
- P1: AT = 0, BT = 5
- P2: AT = 1, BT = 8
- P3: AT = 3, BT = 2
- P4: AT = 4, BT = 6
- P5: AT = 6, BT = 3
- P6: AT = 7, BT = 1

Formulas Used:
- Turnaround Time (TAT) = Completion Time (CT) - Arrival Time (AT)
- Waiting Time (WT)     = Turnaround Time (TAT) - Burst Time (BT)
- Average WT            = Sum of WT / Number of Processes (6)
- Average TAT           = Sum of TAT / Number of Processes (6)

--------------------------------------------------------------------------------
PART A: FIRST-COME, FIRST-SERVED (FCFS)
--------------------------------------------------------------------------------

a. Arrangement & Execution Order:
Processes arranged in ascending order of Arrival Time (AT):
P1 (AT=0), P2 (AT=1), P3 (AT=3), P4 (AT=4), P5 (AT=6), P6 (AT=7)

Execution Order: P1 -> P2 -> P3 -> P4 -> P5 -> P6

Gantt Chart:

| P1 | P2 | P3 | P4 | P5 | P6 |
0    5   13   15   21   24   25

b. & c. Completion Time (CT), Turnaround Time (TAT), and Waiting Time (WT):
+---------+----+----+----+---------------+---------------+

| Process | AT | BT | CT | TAT (CT - AT) | WT (TAT - BT) |
+---------+----+----+----+---------------+---------------+

| P1      |  0 |  5 |  5 | 5 - 0 = 5     | 5 - 5 = 0     |
| P2      |  1 |  8 | 13 | 13 - 1 = 12   | 12 - 8 = 4    |
| P3      |  3 |  2 | 15 | 15 - 3 = 12   | 12 - 2 = 10   |
| P4      |  4 |  6 | 21 | 21 - 4 = 17   | 17 - 6 = 11   |
| P5      |  6 |  3 | 24 | 24 - 6 = 18   | 18 - 3 = 15   |
| P6      |  7 |  1 | 25 | 25 - 7 = 18   | 18 - 1 = 17   |
+---------+----+----+----+---------------+---------------+

Processes with Maximum Turnaround Time: P5 and P6 (both have TAT = 18)

d. Averages (FCFS):
Average WT  = (0 + 4 + 10 + 11 + 15 + 17) / 6 = 57 / 6 = 9.5
Average TAT = (5 + 12 + 12 + 17 + 18 + 18) / 6 = 82 / 6 = 13.67

--------------------------------------------------------------------------------
PART B: NON-PREEMPTIVE SHORTEST JOB FIRST (SJF)
--------------------------------------------------------------------------------

e. Scheduling Decisions & Execution Order:
- At t = 0 : Only P1 (BT=5) has arrived -> Execute P1 (0 to 5)
- At t = 5 : P2 (BT=8), P3 (BT=2), P4 (BT=6) are ready -> Shortest is P3 -> Execute P3 (5 to 7)
- At t = 7 : P2 (BT=8), P4 (BT=6), P5 (BT=3), P6 (BT=1) are ready -> Shortest is P6 -> Execute P6 (7 to 8)
- At t = 8 : P2 (BT=8), P4 (BT=6), P5 (BT=3) are ready -> Shortest is P5 -> Execute P5 (8 to 11)
- At t = 11: P2 (BT=8), P4 (BT=6) are ready -> Shortest is P4 -> Execute P4 (11 to 17)
- At t = 17: Only P2 (BT=8) remains -> Execute P2 (17 to 25)

Execution Order: P1 -> P3 -> P6 -> P5 -> P4 -> P2

Gantt Chart:

| P1 | P3 | P6 | P5 | P4 | P2 |
0    5    7    8   11   17   25

f. & g. Completion Time (CT), Turnaround Time (TAT), and Waiting Time (WT):
Use code with caution.
+---------+----+----+----+---------------+---------------+
| Process | AT | BT | CT | TAT (CT - AT) | WT (TAT - BT) |
+---------+----+----+----+---------------+---------------+
| P1      |  0 |  5 |  5 | 5 - 0 = 5     | 5 - 5 = 0     |
| P2      |  1 |  8 | 25 | 25 - 1 = 24   | 24 - 8 = 16   |
| P3      |  3 |  2 |  7 | 7 - 3 = 4     | 4 - 2 = 2     |
| P4      |  4 |  6 | 17 | 17 - 4 = 13   | 13 - 6 = 7    |
| P5      |  6 |  3 | 11 | 11 - 6 = 5    | 5 - 3 = 2     |
| P6      |  7 |  1 |  8 | 8 - 7 = 1     | 1 - 1 = 0     |
+---------+----+----+----+---------------+---------------+
h. Minimum Waiting Time & Averages (SJF):
Processes with Minimum Waiting Time: P1 and P6 (both have WT = 0)
Average WT  = (0 + 16 + 2 + 7 + 2 + 0) / 6 = 27 / 6 = 4.5
Average TAT = (5 + 24 + 4 + 13 + 5 + 1) / 6 = 52 / 6 = 8.67

PART C: COMPARISON & CONCLUSION

i. Difference Between Average Waiting Times:
Difference = Average WT (FCFS) - Average WT (SJF)
Difference = 9.5 - 4.5 = 5.0 units
j. Performance Evaluation:
• FCFS               : Average WT = 9.5 | Average TAT = 13.67
• Non-Preemptive SJF : Average WT = 4.5 | Average TAT = 8.67
Conclusion:
Non-Preemptive SJF performs better for the given workload because it achieves
a significantly lower Average Waiting Time (4.5 vs. 9.5) and lower Average
Turnaround Time (8.67 vs. 13.67). By scheduling shorter processes (P3, P6, P5)
ahead of the long process P2 (BT = 8), SJF avoids the convoy effect present in
FCFS.
Verified Program Output (main.cpp):
=== PART A: FCFS ===
Proc    AT      BT      CT      TAT     WT
P1      0       5       5       5       0
P2      1       8       13      12      4
P3      3       2       15      12      10
P4      4       6       21      17      11
P5      6       3       24      18      15
P6      7       1       25      18      17
Average Waiting Time (FCFS): 9.50
Average Turnaround Time (FCFS): 13.67
=== PART B: NON-PREEMPTIVE SJF ===
Proc    AT      BT      CT      TAT     WT
P1      0       5       5       5       0
P2      1       8       25      24      16
P3      3       2       7       4       2
P4      4       6       17      13      7
P5      6       3       11      5       2
P6      7       1       8       1       0
Average Waiting Time (SJF): 4.50
Average Turnaround Time (SJF): 8.67
=== PART C: COMPARISON ===
Difference in Average Waiting Time (FCFS - SJF): 5.00
Better Algorithm: Non-Preemptive SJF (Lower Avg WT & Avg TAT)
################################################################################
QUESTION 3: ACCESS CONTROL, DISK PARTITIONS & PROCESS MANAGEMENT
################################################################################

PART A: ACCESS CONTROL & OWNERSHIP QUERIES

Command 1:
$ touch access_control.txt && chmod 666 access_control.txt && ls -l access_control.txt
-rw-rw-rw- 1 user user 0 Dec 21 05:04 access_control.txt
Command 2:
$ chmod 775 access_control.txt && ls -l access_control.txt
-rwxrwxr-x 1 user user 0 Dec 21 05:04 access_control.txt
Command 3:
$ mkdir Private_Records && chmod 700 Private_Records && ls -ld Private_Records
drwx------ 2 user user 4096 Dec 21 05:04 Private_Records
Command 4:
$ ls -l access_control.txt && sudo chgrp officeteam access_control.txt && ls -l access_control.txt
-rwxrwxr-x 1 user user       0 Dec 21 05:04 access_control.txt
-rwxrwxr-x 1 user officeteam 0 Dec 21 05:04 access_control.txt
Command 5:
$ ls -la
total 40
drwxr-x--- 6 user user       4096 Dec 21 05:04 .
drwxr-xr-x 3 root root       4096 Dec 21 04:27 ..
-rw-r--r-- 1 user user        220 Dec 21 04:27 .bash_logout
-rw-r--r-- 1 user user       3771 Dec 21 04:27 .bashrc
-rw-r--r-- 1 user user         46 Dec 21 04:27 .gitconfig
-rw-r--r-- 1 user user        807 Dec 21 04:27 .profile
drwx------ 2 user user       4096 Dec 21 05:04 Private_Records
-rwxrwxr-x 1 user officeteam    0 Dec 21 05:04 access_control.txt
drwxrwxr-x 6 user user       4096 Dec 21 04:28 department_office
drwxr-xr-x 2 user user       4096 Dec 21 04:27 documents
drwxr-xr-x 2 user user       4096 Dec 21 04:27 projects
Command 6:
$ find . -type f -perm -o=rw -exec ls -l {} +
-rwxrwxrwx 1 user user 50 Dec 21 04:30 ./department_office/students/records.txt
Command 7:
$ find . -user user -exec ls -ld {} +
Lists home directory entries owned by user including .bash_logout, .bashrc,
.gitconfig, .profile, ./Private_Records, ./access_control.txt,
./department_office (and its subdirectories/files), ./documents (readme.txt:
144 bytes, sample.txt: 106 bytes), and ./projects.

PART B: BLOCK DEVICES, DISK USAGE & MOUNT CONFIGURATION

Command 1:
$ lsblk
NAME    MAJ:MIN RM  SIZE RO TYPE MOUNTPOINTS
sda       8:0    0   20G  0 disk
|-sda1    8:1    0   19G  0 part /
|-sda14   8:14   0    4M  0 part
|-sda15   8:15   0  106M  0 part /boot/efi
`-sda16 259:0    0  913M  0 part /boot
Command 2:
$ df -hT
Filesystem     Type   Size  Used Avail Use% Mounted on
tmpfs          tmpfs  795M  1.1M  794M   1% /run
/dev/sda1      ext4    19G  5.0G   14G  27% /
tmpfs          tmpfs  3.9G     0  3.9G   0% /dev/shm
tmpfs          tmpfs  5.0M     0  5.0M   0% /run/lock
/dev/sda16     ext4   881M   61M  758M   8% /boot
/dev/sda15     vfat   105M  6.1M   99M   6% /boot/efi
tmpfs          tmpfs  795M   12K  795M   1% /run/user/1000
Command 3:
$ cat /etc/fstab
LABEL=cloudimg-rootfs   /          ext4   discard,commit=30,errors=remount-ro 0 1
LABEL=BOOT              /boot      ext4   defaults                            0 2
LABEL=UEFI              /boot/efi  vfat   umask=0077                          0 1
Command 4:
$ mount | grep ^/dev/
/dev/sda1 on / type ext4 (rw,relatime,discard,errors=remount-ro,commit=30)
/dev/sda16 on /boot type ext4 (rw,relatime)
/dev/sda15 on /boot/efi type vfat (rw,relatime,fmask=0077,dmask=0077,codepage=437,iocharset=iso8859-1,shortname=mixed,errors=remount-ro)
Command 5:
$ df -h | sort -k5 -rn | head -n 2
/dev/sda1       19G  5.0G   14G  27% /
/dev/sda16     881M   61M  758M   8% /boot

PART C: MOUNT INSPECTION & PROCESS CONTROL

Command 1 & 2:
$ mount
Displays kernel/virtual filesystems (sysfs, proc, udev, devpts, tmpfs,
securityfs, cgroup2, pstore, bpf, systemd-1, hugetlbfs, mqueue, debugfs,
tracefs, fusectl, configfs, binfmt_misc) alongside /dev/sda1 (/),
/dev/sda16 (/boot), and /dev/sda15 (/boot/efi).
$ mount | grep " / "
/dev/sda1 on / type ext4 (rw,relatime,discard,errors=remount-ro,commit=30)
Command 3 (Process Snapshot):
$ ps aux
USER       PID %CPU %MEM    VSZ   RSS TTY    STAT START   TIME COMMAND
root         1  0.0  0.1 169232 13120 ?      Ss   17:42   0:02 /sbin/init
root         2  0.0  0.0      0     0 ?      S    17:42   0:00 [kthreadd]
root       123  0.3  0.2 120344  9876 ?      Ss   17:42   0:01 /usr/lib/systemd/systemd-journald
systemd+   201  0.0  0.1  24576  6789 ?      Ss   17:42   0:01 /usr/lib/systemd/systemd-resolved
systemd+   301  0.0  0.0   5678  1234 ?      Ss   17:42   0:01 /usr/lib/systemd/systemd-networkd
root       456  0.0  0.1  45672  5432 ?      Ss   04:12   0:00 sshd: /usr/sbin/sshd -D [listener] 0 of 10-100 startups
root       788  0.0  0.3  14748 10468 ?      Ss   04:12   0:00 sshd: user [priv]
user       789  0.1  0.1  15004  7140 ?      S    04:12   0:00 sshd: user@pts/0
user      1234  0.2  0.1  23456  3456 pts/0  Ss   04:12   0:00 -bash
user      2847  1.2  1.5 345678 56789 pts/0  S    04:17   1:23 node server.js
user      3456 98.5  4.2 456789 87654 pts/0  R    04:12  69:33 python3 backup_sync.py
root      5678  0.0  0.0  12345  2345 ?      Ss   17:42   0:00 /usr/sbin/cron -f -P
user     30088  0.0  0.0  11234  1234 pts/0  R+   05:22   0:00 ps aux
Command 4 (Top Memory Consumers):
$ ps aux --sort=-%mem | head -n 5
user      3456 98.5  4.2 456789 87654 pts/0  R    04:12  70:14 python3 backup_sync.py
user      2847  1.2  1.5 345678 56789 pts/0  S    04:17   1:23 node server.js
root       788  0.0  0.3  14748 10468 ?      Ss   04:12   0:00 sshd: user [priv]
root       123  0.3  0.2 120344  9876 ?      Ss   17:42   0:01 /usr/lib/systemd/systemd-journald
$ ps aux | sort -k4 -rn | head -n 5
user      3456 98.5  4.2 456789 87654 pts/0  R    04:12  70:19 python3 backup_sync.py
user      2847  1.2  1.5 345678 56789 pts/0  S    04:17   1:23 node server.js
root       788  0.0  0.3  14748 10468 ?      Ss   04:12   0:00 sshd: user [priv]
root       123  0.3  0.2 120344  9876 ?      Ss   17:42   0:01 /usr/lib/systemd/systemd-journald
user     30094  0.0  0.1  12345  2345 pts/0  S+   05:23   0:00 head -n 5
Command 5 (Background Job, Priority/Nice Inspection & Termination):
$ sleep 300 &
[1] 30096
$ ps -l -p $(pgrep sleep)
ps: -l is not supported in this simulation
$ ps -o pid,pri,ni,comm | grep 30096
30096  19   0 sleep
$ kill 30096 && ps aux | grep 30096
user     30105  0.0  0.1  12345  2345 pts/0  S+   05:25   0:00 grep --color=auto 30096
[1]+  Terminated              sleep 300

================================================================================
OVERALL CONCLUSION

This final term Operating Systems lab examination demonstrated core Linux system
administration and CPU scheduling concepts through practical execution and
verification:
1. File Hierarchy, Search & Account Management (Question 1):
Recursive directory traversal (ls -laR), content inspection (head/tail),
pattern matching (grep -rn "CS"), and byte-size discovery (find with du -b)
mapped the department_office layout and identified the largest regular file
at 64 bytes (department_office/students/applicants.txt) with zero empty
files. Group creation (officeteam), user membership updates via usermod -aG,
and permission changes (700 on department_office/students and 777 on
department_office/students/records.txt) confirmed how Linux enforces owner,
group, and other access rules.
2. CPU Scheduling Performance (Question 2):
Evaluating the six-process workload (P1 to P6, total burst time = 25 units)
showed that Non-Preemptive Shortest 
