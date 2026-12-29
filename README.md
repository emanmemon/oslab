# Final Term Examination — Operating Systems (OS) Lab

- **Student Name:** Eman Habib
- **Class / Section:** CS 5A
- **Roll Number:** 242202039

---

## Question 1: Linux Directory Structure, File Searching & User Management

### Part A

- **Command:**
  ```bash
  ls -laR department_office
  ```
- **Purpose:** Lists all files and subdirectories inside `department_office` recursively (`-R`), in long format (`-l`), including hidden entries `.` and `..` (`-a`).

- **Command:**
  ```bash
  head -n 10 department_office/*/*.txt
  ```
- **Purpose:** Displays up to the first 10 lines of every `.txt` file located one directory level inside `department_office`.

### Part B

- **Command:**
  ```bash
  grep -rn "CS" department_office --include="*.txt"
  ```
- **Purpose:** Recursively searches (`-r`) for `"CS"` and prints matching lines with line numbers (`-n`).

- **Command:**
  ```bash
  head -n 5 department_office/students/applicants.txt && tail -n 3 department_office/students/applicants.txt
  ```
- **Purpose:** Prints the first 5 lines of `students/applicants.txt`, followed immediately by its last 3 lines.

- **Command:**
  ```bash
  find department_office -type f -empty
  ```
- **Purpose:** Searches under `department_office` for empty regular files (`0` bytes).

- **Command:**
  ```bash
  find department_office -type f -exec du -b {} + | sort -rn | head -n 1
  ```
- **Purpose:** Calculates the byte size of regular files, sorts them numerically in descending order, and displays the largest file.

- **Command:**
  ```bash
  ls -R department_office
  ```
- **Purpose:** Displays the directory tree and filenames under `department_office` recursively.

### Part C

- **Command:**
  ```bash
  id
  groups
  ```
- **Purpose:** Displays the current user's UID, GID, and group memberships.

- **Command:**
  ```bash
  grep "/home" /etc/passwd | cut -d: -f1
  groups user
  ```
- **Purpose:** Lists usernames whose `/etc/passwd` entries contain `/home` and checks group memberships for `user`.

- **Command:**
  ```bash
  sudo groupadd officeteam
  sudo usermod -aG officeteam user
  groups user
  ```
- **Purpose:** Creates the `officeteam` group, appends `user` to it (`-aG`), and verifies the updated group list.

- **Command:**
  ```bash
  chmod 700 department_office/students && ls -ld department_office/students
  chmod 664 department_office/students/records.txt && ls -l department_office/students/records.txt
  chmod 440 department_office/students/records.txt && ls -l department_office/students/records.txt
  chmod 777 department_office/students/records.txt && ls -l department_office/students/records.txt
  ls -lR department_office
  ```
- **Purpose:** Updates directory and file permission modes (`700`, `664`, `440`, and `777`) and verifies the resulting permissions.

---

## Question 2: CPU Scheduling (FCFS vs. Non-Preemptive SJF)

- **Command:**
  ```bash
  gcc q2_scheduling.c -o q2_scheduling && ./q2_scheduling
  ```
- **Purpose:** Compiles and runs the C program that computes Completion Time (`CT`), Turnaround Time (`TAT`), Waiting Time (`WT`), and averages for First-Come, First-Served (FCFS) and Non-Preemptive Shortest Job First (SJF), then compares both algorithms.

### Part A: First-Come, First-Served (FCFS)

- **a. Arrangement & Execution Order:** Processes arranged in ascending order of Arrival Time (`AT`): `P1 (AT=0)`, `P2 (AT=1)`, `P3 (AT=3)`, `P4 (AT=4)`, `P5 (AT=6)`, `P6 (AT=7)` -> `P1 -> P2 -> P3 -> P4 -> P5 -> P6`

```text

| P1 | P2 | P3 | P4 | P5 | P6 |
0    5   13   15   21   24   25
```

- **b. & c. Completion Time (`CT`), Turnaround Time (`TAT`), and Waiting Time (`WT`):**
  - `Turnaround Time (TAT) = Completion Time (CT) - Arrival Time (AT)`
  - `Waiting Time (WT) = Turnaround Time (TAT) - Burst Time (BT)`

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

### Part C: Comparison & Conclusion

- **i. Difference Between Average Waiting Times:** `9.5 - 4.5 = 5.0 units`
- **j. Performance Evaluation:**

| Algorithm | Average WT | Average TAT |
| :--- | :---: | :---: |
| FCFS | 9.5 | 13.67 |
| Non-Preemptive SJF | 4.5 | 8.67 |

Non-Preemptive SJF performs better for the given workload because it achieves a significantly lower Average Waiting Time (`4.5` vs. `9.5`) and lower Average Turnaround Time (`8.67` vs. `13.67`). By scheduling shorter processes (`P3`, `P6`, `P5`) ahead of the long process `P2` (`BT = 8`), SJF avoids the convoy effect present in FCFS.

#### Verified Program Output (`main.cpp`)

```text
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
```

---

## Question 3: Access Control, Disk Partitions & Process Management

### Part A

- **Command:**
  ```bash
  touch access_control.txt && chmod 666 access_control.txt && ls -l access_control.txt
  chmod 775 access_control.txt && ls -l access_control.txt
  ```
- **Purpose:** Creates `access_control.txt`, sets permissions to `666`, updates them to `775`, and verifies each change.

- **Command:**
  ```bash
  mkdir Private_Records && chmod 700 Private_Records && ls -ld Private_Records
  ```
- **Purpose:** Creates the `Private_Records` directory and restricts access exclusively to the owner (`700`).

- **Command:**
  ```bash
  ls -l access_control.txt && sudo chgrp officeteam access_control.txt && ls -l access_control.txt
  ```
- **Purpose:** Changes the group ownership of `access_control.txt` to `officeteam` and verifies before and after.

- **Command:**
  ```bash
  ls -la
  ```
- **Purpose:** Lists all files and directories in the home directory, including hidden dotfiles, with permissions and ownership.

- **Command:**
  ```bash
  find . -type f -perm -o=rw -exec ls -l {} +
  find . -user user -exec ls -ld {} +
  ```
- **Purpose:** Finds regular files writable and readable by others (`-perm -o=rw`) and lists entries owned by `user`.

### Part B

- **Command:**
  ```bash
  lsblk
  ```
- **Purpose:** Lists block devices and partitions with their sizes and mount points.

- **Command:**
  ```bash
  df -hT
  ```
- **Purpose:** Displays filesystem types along with human-readable total, used, available, and percentage disk usage.

- **Command:**
  ```bash
  cat /etc/fstab
  ```
- **Purpose:** Shows static filesystem mount definitions loaded at boot.

- **Command:**
  ```bash
  mount | grep ^/dev/
  ```
- **Purpose:** Lists currently mounted physical block devices starting with `/dev/`.

- **Command:**
  ```bash
  df -h | sort -k5 -rn | head -n 2
  ```
- **Purpose:** Sorts disk usage numerically by usage percentage in descending order and displays the top two entries.

### Part C

- **Command:**
  ```bash
  mount
  mount | grep " / "
  ```
- **Purpose:** Displays all mounted virtual and physical filesystems and filters for the root (`/`) mount entry.

- **Command:**
  ```bash
  ps aux
  ps aux --sort=-%mem | head -n 5
  ps aux | sort -k4 -rn | head -n 5
  ```
 currently mounted physical block devices starting with `/dev/`.
   ```bash
   mount | grep ^/dev/
   ```
Use code with caution.
5. Finding highest disk usage entries: Sorts df -h output numerically by the usage percentage column (-k5 -rn) and shows the top two entries.bash
df -h | sort -k5 -rn | head -n 2
Use code with caution.

Part C: Mount Inspection & Process Control

1. Inspecting full and root mounts: Lists all mounted virtual and physical filesystems, then filters for the root mount (/).bash
mount
mount | grep " / "
Use code with caution.
2. Listing running processes and top memory consumers: Captures all active processes and ranks the highest memory users.bash
ps aux
ps aux --sort=-%mem | head -n 5
ps aux | sort -k4 -rn | head -n 5
Use code with caution.
3. Managing a background process: Starts sleep 300 in the background, checks its PID, priority (PRI), and nice value (NI), then terminates it and verifies exit.bash
sleep 300 &
ps -l -p $(pgrep sleep)
ps -o pid,pri,ni,comm | grep 30096
kill 30096 && ps aux | grep 30096
Use code with caution.

Overall Conclusion

This final term Operating Systems lab examination demonstrated core Linux system administration and CPU scheduling concepts through practical execution and verification:
1. File Hierarchy, Search & Account Management (Question 1): Recursive directory traversal (ls -laR), content inspection (head/tail), pattern matching (grep -rn "CS"), and byte-size discovery (find with du -b) mapped the department_office layout and identified the largest regular file at 64 bytes (department_office/students/applicants.txt) with zero empty files. Group creation (officeteam), user membership updates via usermod -aG, and permission changes (700 on department_office/students and 777 on department_office/students/records.txt) confirmed how Linux enforces owner, group, and other access rules.
2. CPU Scheduling Performance (Question 2): Evaluating the six-process workload (P1 to P6, total burst time = 25 units) showed that Non-Preemptive Shortest Job First (SJF) outperformed First-Come, First-Served (FCFS) on every key metric. FCFS produced an Average Waiting Time of 9.50 and an Average Turnaround Time of 13.67 (peaking at TAT = 18 for P5 and P6). Non-Preemptive SJF lowered Average Waiting Time to 4.50 (a reduction of 5.00 units) and Average Turnaround Time to 8.67 by running shorter ready jobs (P3, P6, and P5) ahead of the longer process P2 (BT = 8), avoiding the convoy effect.
3. Access Control, Storage & Process Control (Question 3): Permission and ownership checks verified owner-only directory isolation on Private_Records (drwx------ / 700), group assignment of access_control.txt to officeteam (-rwxrwxr-x / 775), and detection of world-writable files via find -perm -o=rw. Storage inspection (lsblk, df -hT, /etc/fstab, and mount) confirmed the active layout across /dev/sda1 (ext4 on /, 27% used), /dev/sda16 (ext4 on /boot, 8% used), and /dev/sda15 (vfat on /boot/efi, 6% used). Finally, process monitoring identified python3 backup_sync.py (PID 3456, 98.5% CPU, 4.2% MEM) as the top resource consumer and verified full job lifecycle control by launching, inspecting (PID 30096, PRI 19, NI 0), and terminating sleep 300.

<FollowUp>
If you want, I can add a **clickable Table of Contents** at the top of this `README.md` or insert your `images/` screenshot tags under each part.
</FollowUp>
Yeh raha updated complete README.md — Question 1 aur Question 3 mein sirf Question, Command, aur Purpose, Question 2 mein poori calculation (Part A FCFS, Part B Non-Preemptive SJF, Gantt charts, tables, Part C comparison, aur main.cpp output), aur end par Overall Conclusion:
markdown
# Final Term Examination — Operating Systems (OS) Lab

- **Student Name:** Eman Habib
- **Class / Section:** CS 5A
- **Roll Number:** 242202039

---

## Question 1: Linux Directory Structure, File Searching & User Management

### Part A

- **Command:**
  ```bash
  ls -laR department_office
  ```
- **Purpose:** Lists all files and subdirectories inside `department_office` recursively (`-R`), in long format (`-l`), including hidden entries `.` and `..` (`-a`).

- **Command:**
  ```bash
  head -n 10 department_office/*/*.txt
  ```
- **Purpose:** Displays up to the first 10 lines of every `.txt` file located one directory level inside `department_office`.

### Part B

- **Command:**
  ```bash
  grep -rn "CS" department_office --include="*.txt"
  ```
- **Purpose:** Recursively searches (`-r`) for `"CS"` and prints matching lines with line numbers (`-n`).

- **Command:**
  ```bash
  head -n 5 department_office/students/applicants.txt && tail -n 3 department_office/students/applicants.txt
  ```
- **Purpose:** Prints the first 5 lines of `students/applicants.txt`, followed immediately by its last 3 lines.

- **Command:**
  ```bash
  find department_office -type f -empty
  ```
- **Purpose:** Searches under `department_office` for empty regular files (`0` bytes).

- **Command:**
  ```bash
  find department_office -type f -exec du -b {} + | sort -rn | head -n 1
  ```
- **Purpose:** Calculates the byte size of regular files, sorts them numerically in descending order, and displays the largest file.

- **Command:**
  ```bash
  ls -R department_office
  ```
- **Purpose:** Displays the directory tree and filenames under `department_office` recursively.

### Part C

- **Command:**
  ```bash
  id
  groups
  ```
- **Purpose:** Displays the current user's UID, GID, and group memberships.

- **Command:**
  ```bash
  grep "/home" /etc/passwd | cut -d: -f1
  groups user
  ```
- **Purpose:** Lists usernames whose `/etc/passwd` entries contain `/home` and checks group memberships for `user`.

- **Command:**
  ```bash
  sudo groupadd officeteam
  sudo usermod -aG officeteam user
  groups user
  ```
- **Purpose:** Creates the `officeteam` group, appends `user` to it (`-aG`), and verifies the updated group list.

- **Command:**
  ```bash
  chmod 700 department_office/students && ls -ld department_office/students
  chmod 664 department_office/students/records.txt && ls -l department_office/students/records.txt
  chmod 440 department_office/students/records.txt && ls -l department_office/students/records.txt
  chmod 777 department_office/students/records.txt && ls -l department_office/students/records.txt
  ls -lR department_office
  ```
- **Purpose:** Updates directory and file permission modes (`700`, `664`, `440`, and `777`) and verifies the resulting permissions.

---

## Question 2: CPU Scheduling (FCFS vs. Non-Preemptive SJF)

- **Command:**
  ```bash
  gcc q2_scheduling.c -o q2_scheduling && ./q2_scheduling
  ```
- **Purpose:** Compiles and runs the C program that computes Completion Time (`CT`), Turnaround Time (`TAT`), Waiting Time (`WT`), and averages for First-Come, First-Served (FCFS) and Non-Preemptive Shortest Job First (SJF), then compares both algorithms.

### Part A: First-Come, First-Served (FCFS)

- **a. Arrangement & Execution Order:** Processes arranged in ascending order of Arrival Time (`AT`): `P1 (AT=0)`, `P2 (AT=1)`, `P3 (AT=3)`, `P4 (AT=4)`, `P5 (AT=6)`, `P6 (AT=7)` -> `P1 -> P2 -> P3 -> P4 -> P5 -> P6`

```text

| P1 | P2 | P3 | P4 | P5 | P6 |
0    5   13   15   21   24   25
```

- **b. & c. Completion Time (`CT`), Turnaround Time (`TAT`), and Waiting Time (`WT`):**
  - `Turnaround Time (TAT) = Completion Time (CT) - Arrival Time (AT)`
  - `Waiting Time (WT) = Turnaround Time (TAT) - Burst Time (BT)`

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

### Part C: Comparison & Conclusion

- **i. Difference Between Average Waiting Times:** `9.5 - 4.5 = 5.0 units`
- **j. Performance Evaluation:**

| Algorithm | Average WT | Average TAT |
| :--- | :---: | :---: |
| FCFS | 9.5 | 13.67 |
| Non-Preemptive SJF | 4.5 | 8.67 |

Non-Preemptive SJF performs better for the given workload because it achieves a significantly lower Average Waiting Time (`4.5` vs. `9.5`) and lower Average Turnaround Time (`8.67` vs. `13.67`). By scheduling shorter processes (`P3`, `P6`, `P5`) ahead of the long process `P2` (`BT = 8`), SJF avoids the convoy effect present in FCFS.

#### Verified Program Output (`main.cpp`)

```text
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
```

---

## Question 3: Access Control, Disk Partitions & Process Management

### Part A

- **Command:**
  ```bash
  touch access_control.txt && chmod 666 access_control.txt && ls -l access_control.txt
  chmod 775 access_control.txt && ls -l access_control.txt
  ```
- **Purpose:** Creates `access_control.txt`, sets permissions to `666`, updates them to `775`, and verifies each change.

- **Command:**
  ```bash
  mkdir Private_Records && chmod 700 Private_Records && ls -ld Private_Records
  ```
- **Purpose:** Creates the `Private_Records` directory and restricts access exclusively to the owner (`700`).

- **Command:**
  ```bash
  ls -l access_control.txt && sudo chgrp officeteam access_control.txt && ls -l access_control.txt
  ```
- **Purpose:** Changes the group ownership of `access_control.txt` to `officeteam` and verifies before and after.

- **Command:**
  ```bash
  ls -la
  ```
- **Purpose:** Lists all files and directories in the home directory, including hidden dotfiles, with permissions and ownership.

- **Command:**
  ```bash
  find . -type f -perm -o=rw -exec ls -l {} +
  find . -user user -exec ls -ld {} +
  ```
- **Purpose:** Finds regular files writable and readable by others (`-perm -o=rw`) and lists entries owned by `user`.

### Part B

- **Command:**
  ```bash
  lsblk
  ```
- **Purpose:** Lists block devices and partitions with their sizes and mount points.

- **Command:**
  ```bash
  df -hT
  ```
- **Purpose:** Displays filesystem types along with human-readable total, used, available, and percentage disk usage.

- **Command:**
  ```bash
  cat /etc/fstab
  ```
- **Purpose:** Shows static filesystem mount definitions loaded at boot.

- **Command:**
  ```bash
  mount | grep ^/dev/
  ```
- **Purpose:** Lists currently mounted physical block devices starting with `/dev/`.

- **Command:**
  ```bash
  df -h | sort -k5 -rn | head -n 2
  ```
- **Purpose:** Sorts disk usage numerically by usage percentage in descending order and displays the top two entries.

### Part C

- **Command:**
  ```bash
  mount
  mount | grep " / "
  ```
- **Purpose:** Displays all mounted virtual and physical filesystems and filters for the root (`/`) mount entry.

- **Command:**
  ```bash
  ps aux
  ps aux --sort=-%mem | head -n 5
  ps aux | sort -k4 -rn | head -n 5
  ```
Use code with caution.
• Purpose: Captures running processes and ranks the highest memory-consuming processes.
• Command:bash
sleep 300 &
ps -l -p $(pgrep sleep)
ps -o pid,pri,ni,comm | grep 30096
kill 30096 && ps aux | grep 30096
Use code with caution.
• Purpose: Starts sleep 300 in the background, inspects its PID, priority (PRI), and nice value (NI), terminates it, and checks that it stopped.

Overall Conclusion

This final term Operating Systems lab examination demonstrated core Linux system administration and CPU scheduling concepts through practical execution and verification:
1. File Hierarchy, Search & Account Management (Question 1): Recursive directory traversal (ls -laR), content inspection (head/tail), pattern matching (grep -rn "CS"), and byte-size discovery (find with du -b) mapped the department_office layout and identified the largest regular file at 64 bytes (department_office/students/applicants.txt) with zero empty files. Group creation (officeteam), user membership updates via usermod -aG, and permission changes (700 on department_office/students and 777 on department_office/students/records.txt) confirmed how Linux enforces owner, group, and other access rules.
2. CPU Scheduling Performance (Question 2): Evaluating the six-process workload (P1 to P6, total burst time = 25 units) showed that Non-Preemptive Shortest Job First (SJF) outperformed First-Come, First-Served (FCFS) on every key metric. FCFS produced an Average Waiting Time of 9.50 and an Average Turnaround Time of 13.67 (peaking at TAT = 18 for P5 and P6). Non-Preemptive SJF lowered Average Waiting Time to 4.50 (a reduction of 5.00 units) and Average Turnaround Time to 8.67 by running shorter ready jobs (P3, P6, and P5) ahead of the longer process P2 (BT = 8), avoiding the convoy effect.
3. Access Control, Storage & Process Control (Question 3): Permission and ownership checks verified owner-only directory isolation on Private_Records (drwx------ / 700), group assignment of access_control.txt to officeteam (-rwxrwxr-x / 775), and detection of world-writable files via find -perm -o=rw. Storage inspection (lsblk, df -hT, /etc/fstab, and mount) confirmed the active layout across /dev/sda1 (ext4 on /, 27% used), /dev/sda16 (ext4 on /boot, 8% used), and /dev/sda15 (vfat on /boot/efi, 6% used). Finally, process monitoring identified python3 backup_sync.py (PID 3456, 98.5% CPU, 4.2% MEM) as the top resource consumer and verified full job lifecycle control by launching, inspecting (PID 30096, PRI 19, NI 0), and terminating sleep 300.

<FollowUp>
If you want, I can write the exact **`git add`, `git commit`, and `git push`** commands to upload this `README.md` to your GitHub repository.
</FollowUp>
  795M   1% /run/user/1000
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
