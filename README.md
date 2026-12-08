# Fundamentals of Computer Science (26CSE0107) — Lab Portfolio

> Name: Deepak Rawat  
> Roll No.: 2610990544  
> Group: G9 · Semester: 1  
> Course: Fundamentals of Computer Science (26CSE0107)  
> Institution: Chitkara University, Punjab (B.E. Computer Science & Engineering)  
> Submitted to: Dr. Sunil Gupta, Associate Professor

---

## Table of Contents

1. [About this repository](#about-this-repository)
2. [Student & submission details](#student--submission-details)
3. [Repository at a glance](#repository-at-a-glance)
4. [Repository structure](#repository-structure)
5. [Program index](#program-index)
6. [Course overview & lab environment](#course-overview--lab-environment)
7. [Course Outcomes (CO) mapping](#course-outcomes-co-mapping)
8. [Quick start](#quick-start)
9. [Notes, caveats and provenance](#notes-caveats-and-provenance)
10. [Certificate & acknowledgement](#certificate--acknowledgement)
11. [Academic integrity](#academic-integrity)
12. [License](#license)

---

## About this repository

A structured GitHub archive of all 13 laboratory experiments for **Fundamentals of Computer Science (26CSE0107)**, complete with runnable C/Bash sources, Makefiles, and execution screenshots. The original submission is a printed Word document containing 13 laboratory experiments; this repo takes everything inside that document and organises it so that it is easy to browse, run and revise:

-  the **original practical file** (`.docx`) sits in the repository root, untouched;
-  every experiment has its **own folder** under [`Practical File Programs/`](Practical%20File%20Programs/);
-  each folder contains the **runnable programs** - C sources, a Makefile project and Bash lab scripts;
-  each folder contains a **`Program-XX_Details.txt`** with the *complete* aim, theory, requirements, procedure, command tables, observation tables, result and viva questions;
-  each folder contains its own **`README.md`** with an overview, run instructions and the full screenshot gallery;
-  every folder keeps its **execution screenshots** (all 61 figures from the file, named `figure-<program>-<number>.png`).

The course takes a student from installing a virtualised Linux system, through compiling and automating C builds with GCC and Make, to POSIX processes and virtual memory, Git/GitHub collaboration, cloud virtual machines and live performance profiling.

> **Tip:** if you only want to *read* a program, open its folder's `README.md`. If you want the plain-text version of the file exactly as written for the lab, open `Program-XX_Details.txt`.

---

## Student & submission details

| | |
|---|---|
| **Name** | Deepak Rawat |
| **Roll No.** | 2610990544 |
| **Programme** | Bachelor of Engineering - Computer Science & Engineering |
| **Semester / Batch** | Ist (Semester 1) / 2026 |
| **Group / Section** | G9 |
| **Course** | Fundamentals of Computer Science |
| **Course Code** | 26CSE0107 |
| **Submitted To** | Dr. Sunil Gupta, Associate Professor |
| **Institution** | Chitkara University, Chandigarh-Patiala National Highway, Rajpura (Patiala), Punjab - 140401, India |
| **Session** | December 2026 |

---

## Repository at a glance

| Metric | Count |
|---|---|
| Laboratory programs | **13** |
| C source files (`.c`) + header | **11** `.c` + **1** `.h` |
| Bash lab scripts (`.sh`) | **18** |
| Makefiles | **1** |
| Detailed write-ups (`Program-XX_Details.txt`) | **13** |
| Per-program READMEs | **13** |
| Execution screenshots | **61** |
| Viva-voce questions with answers | **42** |
| Course Outcomes covered | **CO1 - CO5** |

---

## Repository structure

```text
FCS/
├── Practical File Programs/
│   ├── Program-01-Linux-Install-GCC-Makefile/
│   ├── Program-02-Basic-Linux-Commands/
│   ├── Program-03-Directory-Commands/
│   ├── Program-04-User-Status-Commands/
│   ├── Program-05-Process-Management-fork-exec-wait/
│   │   ├── screenshots/            # 3 images
│   │   ├── exec_demo.c
│   │   ├── fork_demo.c
│   │   ├── process_inspection.sh
│   │   ├── Program-05_Details.txt
│   │   ├── README.md
│   │   └── wait_demo.c
│   ├── Program-06-Linux-Memory-Management/
│   ├── Program-07-Git-Fundamentals/
│   ├── Program-08-Linux-CLI-Operations/
│   ├── Program-09-GitHub-Repository-Sync/
│   ├── Program-10-Cloud-Service-Models/
│   ├── Program-11-Cloud-VM-Linux-Operations/
│   ├── Program-12-Virtualization-VirtualBox/
│   └── Program-13-System-Performance-Analysis/
├── scripts/
│   └── build_all_c.sh
├── .gitignore
├── LICENSE
└── Deepak_Rawat_FCS_Practical_File_26CSE0107_Print.docx
```

Program-05 is expanded above as an example; every program folder follows the same layout:

| Item | Purpose |
|---|---|
| `README.md` | Overview, aim, learning outcomes, how to run, result, viva questions, screenshot gallery |
| `Program-XX_Details.txt` | The complete write-up from the practical file in plain text |
| `*.c`, `*.h`, `Makefile`, `*.sh` | The programs and lab scripts for that experiment |
| `screenshots/` | Execution/output screenshots taken during the lab |

Additional root files: [`.gitignore`](.gitignore) (ignores compiled binaries), [`LICENSE`](LICENSE) (MIT) and [`scripts/build_all_c.sh`](scripts/build_all_c.sh) (compiles every C program in one go).

---

## Program index

| # | Practical | Key topics | CO | Quick links |
|---|---|---|---|---|
| 1 | **Linux Installation, GCC Compiler, Time Stamping & Makefile**<br>page 1 · C, Bash, Makefile | VirtualBox, Ubuntu 22.04, GCC, stat/touch, GNU Make | CO1, CO2 | [![Open](https://img.shields.io/badge/Open-program-2ea44f?style=flat-square)](Practical%20File%20Programs/Program-01-Linux-Install-GCC-Makefile/) [![Output](https://img.shields.io/badge/Output-23%20screenshots-8250df?style=flat-square)](Practical%20File%20Programs/Program-01-Linux-Install-GCC-Makefile/README.md#execution--output-screenshots) [![Details](https://img.shields.io/badge/Details-txt-1f6feb?style=flat-square)](Practical%20File%20Programs/Program-01-Linux-Install-GCC-Makefile/Program-01_Details.txt) [![Viva](https://img.shields.io/badge/Viva-Q%20and%20A-bf8700?style=flat-square)](Practical%20File%20Programs/Program-01-Linux-Install-GCC-Makefile/README.md#viva-voce--conceptual-review-questions) |
| 2 | **Basic Linux Commands (ls, cd, cp, mv, rm, cat, less, whereis, whatis)**<br>page 19 · Bash | Navigation, file manipulation, viewing, grep/wc/chmod | CO1 | [![Open](https://img.shields.io/badge/Open-program-2ea44f?style=flat-square)](Practical%20File%20Programs/Program-02-Basic-Linux-Commands/) [![Output](https://img.shields.io/badge/Output-6%20screenshots-8250df?style=flat-square)](Practical%20File%20Programs/Program-02-Basic-Linux-Commands/README.md#execution--output-screenshots) [![Details](https://img.shields.io/badge/Details-txt-1f6feb?style=flat-square)](Practical%20File%20Programs/Program-02-Basic-Linux-Commands/Program-02_Details.txt) [![Viva](https://img.shields.io/badge/Viva-Q%20and%20A-bf8700?style=flat-square)](Practical%20File%20Programs/Program-02-Basic-Linux-Commands/README.md#viva-voce--conceptual-review-questions) |
| 3 | **Directory-Oriented Commands (cd, pwd, mkdir, rmdir)**<br>page 25 · Bash | pwd -L/-P, mkdir -pm, rmdir -pv, symlinks | CO1 | [![Open](https://img.shields.io/badge/Open-program-2ea44f?style=flat-square)](Practical%20File%20Programs/Program-03-Directory-Commands/) [![Output](https://img.shields.io/badge/Output-2%20screenshots-8250df?style=flat-square)](Practical%20File%20Programs/Program-03-Directory-Commands/README.md#execution--output-screenshots) [![Details](https://img.shields.io/badge/Details-txt-1f6feb?style=flat-square)](Practical%20File%20Programs/Program-03-Directory-Commands/Program-03_Details.txt) [![Viva](https://img.shields.io/badge/Viva-Q%20and%20A-bf8700?style=flat-square)](Practical%20File%20Programs/Program-03-Directory-Commands/README.md#viva-voce--conceptual-review-questions) |
| 4 | **Basic & User Status Commands (su, sudo, man, who, uname, uptime, free ...)**<br>page 29 · Bash | Identity, privileges, telemetry, help system | CO1 | [![Open](https://img.shields.io/badge/Open-program-2ea44f?style=flat-square)](Practical%20File%20Programs/Program-04-User-Status-Commands/) [![Output](https://img.shields.io/badge/Output-3%20screenshots-8250df?style=flat-square)](Practical%20File%20Programs/Program-04-User-Status-Commands/README.md#execution--output-screenshots) [![Details](https://img.shields.io/badge/Details-txt-1f6feb?style=flat-square)](Practical%20File%20Programs/Program-04-User-Status-Commands/Program-04_Details.txt) [![Viva](https://img.shields.io/badge/Viva-Q%20and%20A-bf8700?style=flat-square)](Practical%20File%20Programs/Program-04-User-Status-Commands/README.md#viva-voce--conceptual-review-questions) |
| 5 | **Process Management using fork(), exec() and wait()**<br>page 33 · C, Bash | POSIX system calls, PID/PPID, zombie & orphan processes | CO3 | [![Open](https://img.shields.io/badge/Open-program-2ea44f?style=flat-square)](Practical%20File%20Programs/Program-05-Process-Management-fork-exec-wait/) [![Output](https://img.shields.io/badge/Output-3%20screenshots-8250df?style=flat-square)](Practical%20File%20Programs/Program-05-Process-Management-fork-exec-wait/README.md#execution--output-screenshots) [![Details](https://img.shields.io/badge/Details-txt-1f6feb?style=flat-square)](Practical%20File%20Programs/Program-05-Process-Management-fork-exec-wait/Program-05_Details.txt) [![Viva](https://img.shields.io/badge/Viva-Q%20and%20A-bf8700?style=flat-square)](Practical%20File%20Programs/Program-05-Process-Management-fork-exec-wait/README.md#viva-voce--conceptual-review-questions) |
| 6 | **Linux Memory Management (free, vmstat, malloc, sbrk, mmap)**<br>page 37 · C, Bash | Virtual memory, heap/brk, mmap, demand paging, RSS vs VIRT | CO3 | [![Open](https://img.shields.io/badge/Open-program-2ea44f?style=flat-square)](Practical%20File%20Programs/Program-06-Linux-Memory-Management/) [![Output](https://img.shields.io/badge/Output-5%20screenshots-8250df?style=flat-square)](Practical%20File%20Programs/Program-06-Linux-Memory-Management/README.md#execution--output-screenshots) [![Details](https://img.shields.io/badge/Details-txt-1f6feb?style=flat-square)](Practical%20File%20Programs/Program-06-Linux-Memory-Management/Program-06_Details.txt) [![Viva](https://img.shields.io/badge/Viva-Q%20and%20A-bf8700?style=flat-square)](Practical%20File%20Programs/Program-06-Linux-Memory-Management/README.md#viva-voce--conceptual-review-questions) |
| 7 | **Version Control & Fundamental Git Operations**<br>page 43 · Bash (Git) | init, status, add, commit, diff, log, branching | CO4 | [![Open](https://img.shields.io/badge/Open-program-2ea44f?style=flat-square)](Practical%20File%20Programs/Program-07-Git-Fundamentals/) [![Output](https://img.shields.io/badge/Output-4%20screenshots-8250df?style=flat-square)](Practical%20File%20Programs/Program-07-Git-Fundamentals/README.md#execution--output-screenshots) [![Details](https://img.shields.io/badge/Details-txt-1f6feb?style=flat-square)](Practical%20File%20Programs/Program-07-Git-Fundamentals/Program-07_Details.txt) [![Viva](https://img.shields.io/badge/Viva-Q%20and%20A-bf8700?style=flat-square)](Practical%20File%20Programs/Program-07-Git-Fundamentals/README.md#viva-voce--conceptual-review-questions) |
| 8 | **Basic Linux Command-Line Operations & Obtaining Help**<br>page 48 · Bash | mkdir -p, touch, head/tail, man -k, whatis | CO1 | [![Open](https://img.shields.io/badge/Open-program-2ea44f?style=flat-square)](Practical%20File%20Programs/Program-08-Linux-CLI-Operations/) [![Output](https://img.shields.io/badge/Output-2%20screenshots-8250df?style=flat-square)](Practical%20File%20Programs/Program-08-Linux-CLI-Operations/README.md#execution--output-screenshots) [![Details](https://img.shields.io/badge/Details-txt-1f6feb?style=flat-square)](Practical%20File%20Programs/Program-08-Linux-CLI-Operations/Program-08_Details.txt) [![Viva](https://img.shields.io/badge/Viva-Q%20and%20A-bf8700?style=flat-square)](Practical%20File%20Programs/Program-08-Linux-CLI-Operations/README.md#viva-voce--conceptual-review-questions) |
| 9 | **Creating & Managing a GitHub Repository (Local & Remote Sync)**<br>page 51 · Bash (Git) | remote, push -u, clone, fetch, pull | CO4 | [![Open](https://img.shields.io/badge/Open-program-2ea44f?style=flat-square)](Practical%20File%20Programs/Program-09-GitHub-Repository-Sync/) [![Output](https://img.shields.io/badge/Output-3%20screenshots-8250df?style=flat-square)](Practical%20File%20Programs/Program-09-GitHub-Repository-Sync/README.md#execution--output-screenshots) [![Details](https://img.shields.io/badge/Details-txt-1f6feb?style=flat-square)](Practical%20File%20Programs/Program-09-GitHub-Repository-Sync/Program-09_Details.txt) [![Viva](https://img.shields.io/badge/Viva-Q%20and%20A-bf8700?style=flat-square)](Practical%20File%20Programs/Program-09-GitHub-Repository-Sync/README.md#viva-voce--conceptual-review-questions) |
| 10 | **Cloud Computing Service Models: IaaS, PaaS, SaaS**<br>page 55 · Bash (cloud shell) | Compute Engine, App Engine, Google Docs | CO5 | [![Open](https://img.shields.io/badge/Open-program-2ea44f?style=flat-square)](Practical%20File%20Programs/Program-10-Cloud-Service-Models/) [![Output](https://img.shields.io/badge/Output-2%20screenshots-8250df?style=flat-square)](Practical%20File%20Programs/Program-10-Cloud-Service-Models/README.md#execution--output-screenshots) [![Details](https://img.shields.io/badge/Details-txt-1f6feb?style=flat-square)](Practical%20File%20Programs/Program-10-Cloud-Service-Models/Program-10_Details.txt) [![Viva](https://img.shields.io/badge/Viva-Q%20and%20A-bf8700?style=flat-square)](Practical%20File%20Programs/Program-10-Cloud-Service-Models/README.md#viva-voce--conceptual-review-questions) |
| 11 | **Cloud-Based Virtual Machine & Basic Linux Operations**<br>page 58 · Bash (cloud shell) | Compute Engine e2-micro, browser SSH, free/df/uname | CO5 | [![Open](https://img.shields.io/badge/Open-program-2ea44f?style=flat-square)](Practical%20File%20Programs/Program-11-Cloud-VM-Linux-Operations/) [![Output](https://img.shields.io/badge/Output-2%20screenshots-8250df?style=flat-square)](Practical%20File%20Programs/Program-11-Cloud-VM-Linux-Operations/README.md#execution--output-screenshots) [![Details](https://img.shields.io/badge/Details-txt-1f6feb?style=flat-square)](Practical%20File%20Programs/Program-11-Cloud-VM-Linux-Operations/Program-11_Details.txt) [![Viva](https://img.shields.io/badge/Viva-Q%20and%20A-bf8700?style=flat-square)](Practical%20File%20Programs/Program-11-Cloud-VM-Linux-Operations/README.md#viva-voce--conceptual-review-questions) |
| 12 | **Virtualization using Oracle VirtualBox & Ubuntu**<br>page 61 · Bash | Type-1 vs Type-2 hypervisors, VDI, hostnamectl | CO1 | [![Open](https://img.shields.io/badge/Open-program-2ea44f?style=flat-square)](Practical%20File%20Programs/Program-12-Virtualization-VirtualBox/) [![Output](https://img.shields.io/badge/Output-2%20screenshots-8250df?style=flat-square)](Practical%20File%20Programs/Program-12-Virtualization-VirtualBox/README.md#execution--output-screenshots) [![Details](https://img.shields.io/badge/Details-txt-1f6feb?style=flat-square)](Practical%20File%20Programs/Program-12-Virtualization-VirtualBox/Program-12_Details.txt) [![Viva](https://img.shields.io/badge/Viva-Q%20and%20A-bf8700?style=flat-square)](Practical%20File%20Programs/Program-12-Virtualization-VirtualBox/README.md#viva-voce--conceptual-review-questions) |
| 13 | **System Performance Analysis (top, htop, vmstat, iostat, free)**<br>page 64 · Bash | CPU, memory, swap, disk I/O, process monitoring | CO5 | [![Open](https://img.shields.io/badge/Open-program-2ea44f?style=flat-square)](Practical%20File%20Programs/Program-13-System-Performance-Analysis/) [![Output](https://img.shields.io/badge/Output-4%20screenshots-8250df?style=flat-square)](Practical%20File%20Programs/Program-13-System-Performance-Analysis/README.md#execution--output-screenshots) [![Details](https://img.shields.io/badge/Details-txt-1f6feb?style=flat-square)](Practical%20File%20Programs/Program-13-System-Performance-Analysis/Program-13_Details.txt) [![Viva](https://img.shields.io/badge/Viva-Q%20and%20A-bf8700?style=flat-square)](Practical%20File%20Programs/Program-13-System-Performance-Analysis/README.md#viva-voce--conceptual-review-questions) |

*"Page" is the page number in the original practical file (Program 1 starts on page 1). Theory, command tables, screenshots and viva questions for each experiment are inside its own folder - use the buttons above.*

---

## Course overview & lab environment

The Fundamentals of Computer Science (26CSE0107) laboratory course establishes hands-on system-level proficiency across modern computing foundations. Students progress from installing and customising a virtualised Linux operating system to compiling modular C software with GCC and GNU Make, mastering POSIX process and virtual-memory system calls, collaborating with Git and GitHub, deploying cloud virtual machines and profiling live system performance.

### Lab environment & software toolchain

| Component | Tool / Platform Used | Version / Configuration | Primary Lab Usage |
|---|---|---|---|
| Hypervisor | Oracle VM VirtualBox | Type-2 Hosted Hypervisor | Virtual machine creation & Linux virtualization (Programs 1, 12) |
| Guest OS | Ubuntu Desktop Linux | 22.04.4 LTS (64-bit, Kernel 6.5) | Primary Linux CLI, C programming & monitoring environment |
| Compiler Suite | GCC (build-essential) | GCC 11.4 + GNU Make | 4-stage compilation, C system calls & Makefiles (Programs 1, 5, 6) |
| Version Control | Git & GitHub | Git 2.34+ (HTTPS/PAT & SSH) | Local commits, branching, remote push/clone/pull (Programs 7, 9) |
| Cloud Platform | Google Cloud Platform | Compute Engine (e2-micro) & App Engine | IaaS VM deployment, PaaS/SaaS evaluation & SSH (Programs 10, 11) |
| Monitoring Suite | procps, htop, sysstat | top, htop, vmstat, iostat, free, pmap | CPU, RAM, swap, disk I/O & process profiling (Programs 6, 13) |

### Minimum requirements to reproduce the labs

- A 64-bit x86_64 host with hardware virtualisation (Intel VT-x / AMD-V) enabled in BIOS/UEFI
- At least 8 GB host RAM (≥ 2 GB assigned to the guest VM) and 25 GB free disk space
- Oracle VM VirtualBox and the Ubuntu 22.04 LTS Desktop 64-bit ISO
- A Google account (Programs 10-11 use Google Cloud Platform) and a GitHub account (Program 9)

---

## Course Outcomes (CO) mapping

| Course Outcome | Description | Mapped Practicals |
|---|---|---|
| CO1 | Install, configure, and administer Linux operating systems in virtualized environments | Programs 1, 2, 3, 4, 8, 12 |
| CO2 | Compile, debug, and automate multi-file C builds using GCC and GNU Make | Program 1 |
| CO3 | Analyze POSIX process lifecycles and Linux virtual memory allocation via system calls | Programs 5, 6 |
| CO4 | Manage collaborative software development workflows using Git and GitHub | Programs 7, 9 |
| CO5 | Deploy cloud VMs, evaluate IaaS/PaaS/SaaS models, and profile Linux system performance | Programs 10, 11, 13 |

**Program × CO matrix**

| Program | CO1 | CO2 | CO3 | CO4 | CO5 |
|---|---|---|---|---|---|
| 1. Linux Installation, GCC Compiler, Time Stamping & Makefile | ● | ● |  |  |  |
| 2. Basic Linux Commands | ● |  |  |  |  |
| 3. Directory-Oriented Commands | ● |  |  |  |  |
| 4. Basic & User Status Commands | ● |  |  |  |  |
| 5. Process Management using fork |  |  | ● |  |  |
| 6. Linux Memory Management |  |  | ● |  |  |
| 7. Version Control & Fundamental Git Operations |  |  |  | ● |  |
| 8. Basic Linux Command-Line Operations & Obtaining Help | ● |  |  |  |  |
| 9. Creating & Managing a GitHub Repository |  |  |  | ● |  |
| 10. Cloud Computing Service Models: IaaS, PaaS, SaaS |  |  |  |  | ● |
| 11. Cloud-Based Virtual Machine & Basic Linux Operations |  |  |  |  | ● |
| 12. Virtualization using Oracle VirtualBox & Ubuntu | ● |  |  |  |  |
| 13. System Performance Analysis |  |  |  |  | ● |

---

## Quick start

### 1. Get a Linux environment

Any of these works; the original lab used the first one.

| Option | Notes |
|---|---|
| **Ubuntu 22.04 in Oracle VirtualBox** | Exactly as in Programs 1 and 12 |
| **Native Ubuntu / Debian** | Everything runs directly |
| **WSL 2 (Ubuntu) on Windows** | Fine for Programs 1-8, 13; the VirtualBox steps are GUI based |
| **Google Cloud VM (e2-micro, Ubuntu 22.04)** | Programs 10-11 |

### 2. Install the toolchain

```bash
sudo apt update
sudo apt install -y build-essential git htop sysstat strace
gcc --version && make --version && git --version
```

### 3. Clone the repository

```bash
git clone https://github.com/deepakrawat0090/FCS.git
cd FCS
```

### 4. Build every C program in one command

```bash
bash scripts/build_all_c.sh      # binaries are written to ./build/
./build/fork_demo
./build/wait_demo
./build/sbrk_demo
./build/test.exe
```

### 5. Or work on one program at a time

```bash
cd "Practical File Programs/Program-05-Process-Management-fork-exec-wait"
gcc -Wall fork_demo.c -o fork_demo && ./fork_demo
```

> The folder name `Practical File Programs` contains spaces - always wrap the path in quotes in the shell.

### 6. The Makefile project (Program 1, Part B.4)

```bash
cd "Practical File Programs/Program-01-Linux-Install-GCC-Makefile/makefile_project"
make          # compiles main.o add.o sub.o mul.o and links test.exe
./test.exe    # Welcome to main / sum is 7 / sub is 1 / mul is 6
make clean    # removes *.o and *.exe
```

---

## Notes, caveats and provenance

**How files were produced**

| Files | Provenance |
|---|---|
| `File1.c`, `makefile_project/*`, `fork_demo.c`, `exec_demo.c`, `wait_demo.c`, `sbrk_demo.c`, `malloc_demo.c`, `rss_demo.c` | Reproduced **verbatim** from the practical file |
| `install_gcc.sh`, `timestamps.sh`, `linux_commands_lab.sh`, `directory_commands_lab.sh`, `git_fundamentals.sh`, `cli_operations_lab.sh`, `github_sync_lab.sh`, `performance_monitoring_lab.sh` | Command blocks reproduced from the practical file (small additions such as a `touch` before `stat` or `ps`/`du` snapshots are marked in comments) |
| `gcc_stages.sh`, `grep_wc_chmod.sh`, `user_status_commands.sh`, `process_inspection.sh`, `memory_commands.sh`, `git_branching.sh`, `cloud_vm_commands.sh`, `cloud_vm_operations.sh`, `virtualization_lab.sh` | **Compiled** from the commands, option tables and figure captions in the practical file, so that every documented command is available as a script |
| `create_vm_gcloud_optional.sh` | Optional `gcloud` CLI equivalent of the console steps - **reference only**, not part of the original lab |
| `Program-XX_Details.txt`, per-program `README.md` | Generated from the full text of the practical file |

**Things worth knowing**

- **`void main()`** - `File1.c` and `makefile_project/main.c` are kept exactly as written in the lab. Modern GCC with `-Wall` prints a `-Wmain` warning; the portable form is `int main(void)`. The programs in Programs 5 and 6 already use `int main()`.
- **Interactive commands** - `less`, `top`, `htop`, `rm -r -i` and the `rss_demo` prompts wait for keyboard input. The `.sh` files are lab *procedures*: run them step by step (or paste block by block) rather than unattended.
- **Paths & identities** - Program 3's script uses `/home/deepakrawat/...`, Program 7 sets the Git identity used in the lab, and Program 9's script points to `github.com/deepakrawat0090/github-sync-demo` (the lab write-up itself shows the original URL). Create that empty repo on GitHub, or change the URL, before running.
- **Destructive commands** - `rm -r`, `rmdir -p` and `reboot` (commented out in Program 4) are in the lab on purpose; read before you run.
- **Output differs per machine** - PIDs, memory addresses, kernel versions and timestamps in the screenshots and result paragraphs are from the lab VM; yours will differ.
- **Cloud costs** - the Compute Engine `e2-micro` VMs of Programs 10-11 should be stopped/deleted after use.
- **Index** - the numbering follows the lab manual (13 experiments); Linux installation and the GCC/Makefile introduction are combined into Program 1.

---

## Certificate & acknowledgement

> *This is to certify that the Practical File of Fundamentals of Computer Science (26CSE0107) submitted by **Deepak Rawat**, Roll No. **2610990544**, Group **G9**, Semester Ist (Batch 2026), in partial fulfilment of the requirements for the award of the degree of Bachelor of Engineering in Computer Science & Engineering at Chitkara University, Punjab, is a bonafide record of practical work carried out under the supervision and guidance of **Dr. Sunil Gupta**, Associate Professor.*

**Acknowledgement.** Sincere gratitude to **Dr. Sunil Gupta**, Associate Professor, Department of Computer Science & Engineering, Chitkara University, Punjab, for invaluable guidance, constant encouragement and insightful feedback throughout the course - and to the Department and laboratory staff for the computing infrastructure, virtualised Linux environments and technical support that made every experiment possible. Thanks also to my peers in Group G9 and my family for their continuous support.

---

## Academic integrity

This repository documents my own lab work for course 26CSE0107 and is shared for reference and revision. If you are a student of the same course, please use it to *understand* the concepts and run the experiments yourself - **do not submit it as your own work**. Copying lab records can violate your institution's academic-integrity policy.

---

## License

Source code and scripts are released under the [MIT License](LICENSE). The practical-file document, its text and the screenshots are course submission material of Deepak Rawat; please attribute when referring to them.

---

<div align="center">

**Deepak Rawat** · Roll No. 2610990544 · Group G9 · Sem Ist, Batch 2026<br>
B.E. Computer Science & Engineering · Chitkara University, Punjab<br>
Submitted to **Dr. Sunil Gupta**, Associate Professor

 *If this repo helped you understand Linux, GCC, Git or the cloud, consider giving it a star.*

</div>
