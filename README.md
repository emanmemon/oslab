
# Final Term Examination — Operating Systems (OS) Lab

- **Student Name:** Eman Habib
- **Class / Section:** CS 5A
- **Roll Number:** 242202039
- **Environment:** Linux Web Terminal (`user@webterm:~$`) & C Compiler (`main.cpp`)

---

## Question 1: Linux Directory Structure, File Searching & User Management

### Part A: Recursive Directory Listing & Viewing File Contents

#### 1. Recursive Long Listing (Including Hidden Entries)

Lists all files and subdirectories inside `department_office` recursively (`-R`), in long listing format (`-l`), including hidden entries `.` and `..` (`-a`).

```bash
ls -laR department_office
```

```text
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
```

#### 2. Viewing First 10 Lines of `.txt` Files

Displays up to the first 10 lines of every `.txt` file located one directory level inside `department_office`.

```bash
head -n 10 department_office/*/*.txt
```

```text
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

==> department_office/students/records.txt  `P1 -> P2 -> P3 -> P4 -> P5 -> P6`

```text

| P1 | P2 | P3 | P4 | P5 | P6 |
0    5   13   15   21   24   25
```

- **b. & c. Completion Time (`CT`), Turnaround Time (`TAT`), and Waiting Time (`WT`):**

| Process | AT | BT | CT | TAT (`CT - AT`) | WT (`TAT - BT`) |
| :---: | :---: | :---: | :---: | :---: | :---: |
| P1 | 0 | 5 | 5 | `5 - 0 = 5` | `5 - 5 = 0` |
| P2 | 1 | 8 | 13 | `13 - 1 = 12` | `12 - 8 = 4` |
| P3 | 3 | 2 | 15 | `15 - 3 = 12` | `12 - 2 = 10` |
| P4 | 4 | 6 | 21 | `21 - 4 = 17` | `17 - 6 = 11` |
| P5 | 6 | 3 | 24 | `24 - 6 = 18` | `18 - 3 = 15` |
| P6 | 7 | 1 | 25 | `25 - 7 = 18` | `18 - 1 = 17` |

- **Processes with Maximum Turnaround Time:** `P5` and `P6` (both have `TAT = 18`)
- **d. Averages (FCFS):**
  - `Average WT = (0 + 4 + 10 + 11 + 15 + 17) / 6 = 57 / 6 = 9.5`
  - `Average TAT = (5 + 12 + 12 + 17 + 18 + 18) / 6 = 82 / 6 = 13.67`

### Part B: Non-Preemptive Shortest Job First (SJF)

- **e. Scheduling Decisions & Execution Order:**
  - At `t = 0`: Only `P1 (BT=5)` has arrived -> Execute `P1` (`0` to `5`)
  - At `t = 5`: `P2 (BT=8)`, `P3 (BT=2)`, `P4 (BT=6)` are ready -> Shortest is `P3` -> Execute `P3` (`5` to `7`)
  - At `t = 7`: `P2 (BT=8)`, `P4 (BT=6)`, `P5 (BT=3)`, `P6 (BT=1)` are ready -> Shortest is `P6` -> Execute `P6` (`7` to `8`)
  - At `t = 8`: `P2 (BT=8)`, `P4 (BT=6)`, `P5 (BT=3)` are ready -> Shortest is `P5` -> Execute `P5` (`8` to `11`)
  - At `t = 11`: `P2 (BT=8)`, `P4 (BT=6)` are ready -> Shortest is `P4` -> Execute `P4` (`11` to `17`)
  - At `t = 17`: Only `P2 (BT=8)` remains -> Execute `P2` (`17` to `25`)
  - **Execution Order:** `P1 -> P3 -> P6 -> P5 -> P4 -> P2`

```text

| P1 | P3 | P6 | P5 | P4 | P2 |
0    5    7    8   11   17   25
```

- **f. & g. Completion Time (`CT`), Turnaround Time (`TAT`), and Waiting Time (`WT`):**

| Process | AT | BT | CT | TAT (`CT - AT`) | WT (`TAT - BT`) |
| :---: | :---: | :---: | :---: | :---: | :---: |
| P1 | 0 | 5 | 5 | `5 - 0 = 5` | `5 - 5 = 0` |
| P2 | 1 | 8 | 25 | `25 - 1 = 24` | `24 - 8 = 16` |
| P3 | 3 | 2 | 7 | `7 - 3 = 4` | `4 - 2 = 2` |
| P4 | 4 | 6 | 17 | `17 - 4 = 13` | `13 - 6 = 7` |
| P5 | 6 | 3 | 11 | `11 - 6 = 5` | `5 - 3 = 2` |
| P6 | 7 | 1 | 8 | `8 - 7 = 1` | `1 - 1 = 0` |

- **h. Minimum Waiting Time & Averages (SJF):**
  - **Processes with Minimum Waiting Time:** `P1` and `P6` (both have `WT = 0`)
  - `Average WT = (0 + 16 + 2 + 7 + 2 + 0) / 6 = 27 / 6 = 4.5`
  - `Average TAT = (5 + 24 + 4 + 13 + 5 + 1) / 6 = 52 / 6 = 8.67`

### Part C: Comparison & Evaluation

- **i. Difference Between Average Waiting Times:** `9.5 - 4.5 = 5.0 units`
- **j. Performance Evaluation:**

| Algorithm | Average WT | Average TAT |
| :--- | :---: | :---: |
| FCFS | 9.5 | 13.67 |
| Non-Preemptive SJF | 4.5 | 8.67 |

Use code with caution.
Non-Preemptive SJF performs better for the given workload because it achieves a significantly lower Average Waiting Time (4.5 vs. 9.5) and lower Average Turnaround Time (8.67 vs. 13.67). By scheduling shorter processes (P3, P6, P5) ahead of the long process P2 (BT = 8), SJF avoids the convoy effect present in FCFS.

Verified Program Output (main.cpp)

text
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
Use code with caution.

Question 3: Access Control, Disk Partitions & Process Management


Part A: Access Control & Ownership Queries

bash
touch access_control.txt && chmod 666 access_control.txt && ls -l access_control.txt
chmod 775 access_control.txt && ls -l access_control.txt
mkdir Private_Records && chmod 700 Private_Records && ls -ld Private_Records
ls -l access_control.txt && sudo chgrp officeteam access_control.txt && ls -l access_control.txt
Use code with caution.
text
-rw-rw-rw- 1 user user 0 Dec 21 05:04 access_control.txt
-rwxrwxr-x 1 user user 0 Dec 21 05:04 access_control.txt
drwx------ 2 user user 4096 Dec 21 05:04 Private_Records
-rwxrwxr-x 1 user user       0 Dec 21 05:04 access_control.txt
-rwxrwxr-x 1 user officeteam 0 Dec 21 05:04 access_control.txt
Use code with caution.
bash
ls -la
Use code with caution.
text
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
Use code with caution.
bash
find . -type f -perm -o=rw -exec ls -l {} +
find . -user user -exec ls -ld {} +
Use code with caution.
• find . -type f -perm -o=rw -exec ls -l {} + matched:
-rwxrwxrwx 1 user user 50 Dec 21 04:30 ./department_office/students/records.txt
• find . -user user -exec ls -ld {} + listed home directory entries owned by user, including .bash_logout, .bashrc, .gitconfig, .profile, ./Private_Records, ./access_control.txt, ./department_office (and its subdirectories/files), ./documents (readme.txt: 144 bytes, sample.txt: 106 bytes), and ./projects.

Part B: Block Devices, Disk Usage & Mount Configuration

bash
lsblk
df -hT
cat /etc/fstab
mount | grep ^/dev/
df -h | sort -k5 -rn | head -n 2
Use code with caution.
text
NAME    MAJ:MIN RM  SIZE RO TYPE MOUNTPOINTS
sda       8:0    0   20G  0 disk
|-sda1    8:1    0   19G  0 part /
|-sda14   8:14   0    4M  0 part
|-sda15   8:15   0  106M  0 part /boot/efi
`-sda16 259:0    0  913M  0 part /boot

Filesystem     Type   Size  Used Avail Use% Mounted on
tmpfs          tmpfs  795M  1.1M  794M   1% /run
/dev/sda1      ext4    19G  5.0G   14G  27% /
tmpfs          tmpfs  3.9G     0  3.9G   0% /dev/shm
tmpfs          tmpfs  5.0M     0  5.0M   0% /run/lock
/dev/sda16     ext4   881M   61M  758M   8% /boot
/dev/sda15     vfat   105M  6.1M   99M   6% /boot/efi
tmpfs          tmpfs  795M   12K  795M   1% /run/user/1000

LABEL=cloudimg-rootfs   /          ext4   discard,commit=30,errors=remount-ro 0 1
LABEL=BOOT              /boot      ext4   defaults                            0 2
LABEL=UEFI              /boot/efi  vfat   umask=0077                          0 1

/dev/sda1 on / type ext4 (rw,relatime,discard,errors=remount-ro,commit=30)
/dev/sda16 on /boot type ext4 (rw,relatime)
/dev/sda15 on /boot/efi type vfat (rw,relatime,fmask=0077,dmask=0077,codepage=437,iocharset=iso8859-1,shortname=mixed,errors=remount-ro)

/dev/sda1       19G  5.0G   14G  27% /
/dev/sda16     881M   61M  758M   8% /boot
Use code with caution.

Part C: Mount Inspection & Process Control


1. Mount Table Inspection

mount displays kernel and virtual filesystems (sysfs, proc, udev, devpts, tmpfs, securityfs, cgroup2, pstore, bpf, systemd-1, hugetlbfs, mqueue, debugfs, tracefs, fusectl, configfs, binfmt_misc) alongside /dev/sda1 (/), /dev/sda16 (/boot), and /dev/sda15 (/boot/efi).
bash
mount | grep " / "
Use code with caution.
text
/dev/sda1 on / type ext4 (rw,relatime,discard,errors=remount-ro,commit=30)
Use code with caution.

2. Process Snapshot & Top Memory Consumers

bash
ps aux
Use code with caution.
text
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
Use code with caution.
bash
ps aux --sort=-%mem | head -n 5
ps aux | sort -k4 -rn | head -n 5
Use code with caution.
text
user      3456 98.5  4.2 456789 87654 pts/0  R    04:12  70:14 python3 backup_sync.py
user      2847  1.2  1.5 345678 56789 pts/0  S    04:17   1:23 node server.js
root       788  0.0  0.3  14748 10468 ?      Ss   04:12   0:00 sshd: user [priv]
root       123  0.3  0.2 120344  9876 ?      Ss   17:42   0:01 /usr/lib/systemd/systemd-journald
Use code with caution.

3. Background Job, Priority/Nice Inspection & Termination

bash
sleep 300 &
ps -l -p $(pgrep sleep)
ps -o pid,pri,ni,comm | grep 30096
kill 30096 && ps aux | grep 30096
Use code with caution.
text
[1] 30096
ps: -l is not supported in this simulation
30096  19   0 sleep
user     30105  0.0  0.1  12345  2345 pts/0  S+   05:25   0:00 grep --color=auto 30096
[1]+  Terminated              sleep 300
Use code with caution.

Overall Conclusion

This final term Operating Systems lab examination demonstrated core Linux system administration and CPU scheduling concepts through practical execution and verification:
1. File Hierarchy, Search & Account Management (Question 1): Recursive directory traversal (ls -laR), content inspection (head/tail), pattern matching (grep -rn "CS"), and byte-size discovery (find with du -b) mapped the department_office layout and identified the largest regular file at 64 bytes (department_office/students/applicants.txt) with zero empty files. Group creation (officeteam), user membership updates via usermod -aG, and permission changes (700 on department_office/students and 777 on department_office/students/records.txt) confirmed how Linux enforces owner, group, and other access rules.
2. CPU Scheduling Performance (Question 2): Evaluating the six-process workload (P1 to P6, total burst time = 25 units) showed that Non-Preemptive Shortest Job First (SJF) outperformed First-Come, First-Served (FCFS) on every key metric. FCFS produced an Average Waiting Time of 9.50 and an Average Turnaround Time of 13.67 (peaking at TAT = 18 for P5 and P6). Non-Preemptive SJF lowered Average Waiting Time to 4.50 (a reduction of 5.00 units) and Average Turnaround Time to 8.67 by running shorter ready jobs (P3, P6, and P5) ahead of the longer process P2 (BT = 8), avoiding the convoy effect.
3. Access Control, Storage & Process Control (Question 3): Permission and ownership checks verified owner-only directory isolation on Private_Records (drwx------ / 700), group assignment of access_control.txt to officeteam (-rwxrwxr-x / 775), and detection of world-writable files via find -perm -o=rw. Storage inspection (lsblk, df -hT, /etc/fstab, and mount) confirmed the active layout across /dev/sda1 (ext4 on /, 27% used), /dev/sda16 (ext4 on /boot, 8% used), and /dev/sda15 (vfat on /boot/efi, 6% used). Finally, process monitoring identified python3 backup_sync.py (PID 3456, 98.5% CPU, 4.2% MEM) as the top resource consumer and verified full job lifecycle control by launching, inspecting (PID 30096, PRI 19, NI 0), and terminating sleep 300.

------+----+----+----+---------------+---------------+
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
