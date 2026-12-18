# DAY 04 – DEVOPS SERVER & LINUX COMMANDS

# PART 1: OPERATING SYSTEM (OS)

## 1. What is an Operating System?

An Operating System (OS) is system software that manages computer hardware and software resources and provides an interface between users and the computer.

In simple words, an Operating System helps users communicate with and operate a computer.

### Main Functions of an Operating System

1. Manages hardware resources.
2. Manages memory.
3. Manages files and folders.
4. Manages running programs and processes.
5. Controls input and output devices.
6. Provides security and user management.
7. Provides an interface for users.

### Examples of Operating Systems

1. Windows
2. Linux
3. macOS
4. Android
5. iOS

## 2. Why Do We Use an Operating System?

1. To manage computer hardware.
2. To run applications.
3. To manage files and directories.
4. To manage memory and CPU.
5. To manage users and permissions.
6. To communicate with other systems through networks.

## 3. What is a Server Operating System?

A Server Operating System is an operating system designed to run and manage server computers.

It manages server resources and provides services to clients over a network.

### Examples

1. Linux
2. Windows Server
3. Unix-based operating systems

---

# PART 2: LINUX OPERATING SYSTEM

## 4. What is Linux?

Linux is a free and open-source operating system based on the Linux kernel.

It is widely used in servers, cloud computing, supercomputers, smartphones, and embedded devices.

### Features of Linux

1. Free and Open Source
2. Security
3. Good Performance
4. Multi-User
5. Multitasking
6. Stability
7. Flexibility
8. Customization

### 4.1 Free and Open Source

- Linux is available without a license fee for many distributions.
- Its source code is publicly available.
- Developers can study, modify, and distribute it according to its license.

### 4.2 Security

- Linux provides user and permission management.
- It supports authentication and access control.
- Administrators can control access to files and system resources.

### 4.3 Performance

- Linux can run efficiently on different types of hardware.
- It is widely used for server workloads.
- Performance depends on the system configuration and workload.

### 4.4 Multi-User

- Multiple users can use a Linux system.
- Each user can have separate accounts and permissions.
- Administrators can manage users and groups.

### 4.5 Multitasking

- Linux can run multiple processes at the same time.
- Users can execute different programs simultaneously.
- The operating system manages CPU resources between processes.

---

## 5. Why Do We Use Linux?

Linux is used in many types of devices and computing environments.

### 5.1 Smartphones

- Android uses the Linux kernel.
- The Linux kernel helps manage hardware and system resources in Android devices.

### 5.2 Supercomputers

- Linux is widely used in supercomputers.
- It supports large-scale computing workloads.
- It provides flexibility and performance.

### 5.3 Servers

- Linux is widely used for web servers.
- It is used in cloud infrastructure.
- It supports application hosting and database services.

### 5.4 Smart Watches and TVs

- Linux-based systems are used in some smart TVs and embedded devices.
- They help manage hardware and run device applications.

### 5.5 Cloud Computing

- Linux is commonly used in cloud virtual machines.
- Many AWS EC2 instances run Linux distributions.
- DevOps engineers frequently work with Linux servers.

---

# PART 3: ADVANTAGES OF LINUX

## 6. Advantages of Linux

1. Free and Open Source
2. Security
3. Good Performance
4. Multi-User Support
5. Multitasking
6. Stability
7. Flexibility
8. Customization

### Why Is Linux Important for DevOps?

1. Many cloud servers use Linux.
2. DevOps tools commonly run on Linux.
3. Linux provides powerful command-line tools.
4. It supports automation and scripting.
5. It is used to host web applications.
6. It helps manage servers and infrastructure.

---

# PART 4: LINUX MODES

## 7. Modes of Linux

Linux provides different ways to interact with the operating system.

The two modes discussed in class are:

1. GUI – Graphical User Interface
2. CLI – Command Line Interface

## 7.1 GUI – Graphical User Interface

GUI stands for Graphical User Interface.

- It allows users to interact with a computer using graphical elements.
- Users can work with windows, icons, menus, and buttons.
- It is easy for beginners to use.

### Examples

1. Desktop environment
2. File Manager
3. Graphical Settings

## 7.2 CLI – Command Line Interface

CLI stands for Command Line Interface.

- It allows users to interact with the operating system by typing commands.
- Commands are executed through a terminal.
- It is widely used by system administrators and DevOps engineers.
- It is useful for server administration and automation.

### Examples

```bash
pwd
ls
whoami
hostname
```

### Difference Between GUI and CLI

| GUI                            | CLI                                  |
| ------------------------------ | ------------------------------------ |
| Graphical User Interface       | Command Line Interface               |
| Uses windows, icons and menus  | Uses text commands                   |
| Easy for beginners             | Requires command knowledge           |
| Mostly mouse-based interaction | Mostly keyboard-based interaction    |
| Uses more graphical resources  | Often uses fewer graphical resources |

---

# PART 5: ROOT USER AND SUDO COMMANDS

## 8. What is a Root User?

The root user is the superuser account in Linux.

- Root has administrative privileges.
- Root can manage system files and settings.
- Root can create and manage users.
- Root can install and remove software.
- Root can change system configurations.

### What is a Normal User?

A normal user has limited permissions.

- A normal user can perform permitted operations.
- Some administrative tasks require elevated privileges.
- Permissions control what the user can access or modify.

## 9. What is sudo?

sudo stands for "Superuser Do".

It allows an authorized user to execute a command with elevated privileges.

### Why Do We Use sudo?

1. To perform administrative tasks.
2. To install software.
3. To manage system configurations.
4. To manage users and permissions.
5. To execute commands that require root privileges.

---

# PART 6: IMPORTANT ROOT USER COMMANDS

## 10. sudo -i

### Command

```bash
sudo -i
```

### Purpose

- Switches the current user to the root user.
- Starts a root login shell.
- Loads the root user's login environment.

### Example

```bash
ec2-user$ sudo -i
root#
```

### Explanation

The prompt changes from the normal user to the root user.

**Remember:** `sudo -i` = Start a root login shell.

## 11. sudo su -

### Command

```bash
sudo su -
```

### Purpose

- Switches to the root user.
- Starts a root login shell.
- Loads the root user's login environment.

### Example

```bash
ec2-user$ sudo su -
root#
```

**Remember:** `sudo su -` = Switch to root with a login shell.

## 12. sudo su

### Command

```bash
sudo su
```

### Purpose

- Switches to the root user.
- Starts a root shell.
- It does not start a full login shell in the same way as `sudo su -`.

### Example

```bash
ec2-user$ sudo su
root#
```

**Remember:** `sudo su` = Switch to a root shell.

## 13. logout

### Command

```bash
logout
```

### Purpose

- Exits the current login shell.
- If the current shell is a root login shell, it returns to the previous user session.

### Example

```bash
root# logout
ec2-user$
```

**Remember:** `logout` = Exit the current login shell.

## 14. exit

### Command

```bash
exit
```

### Purpose

- Exits the current shell.
- It is commonly used to return from a root shell to the previous user shell.

**Remember:** `exit` = Exit the current shell.

### Difference Between Root Commands

| Command   | Purpose                           |
| --------- | --------------------------------- |
| sudo -i   | Start a root login shell          |
| sudo su - | Switch to root with a login shell |
| sudo su   | Switch to a root shell            |
| logout    | Exit a login shell                |
| exit      | Exit the current shell            |

---

# PART 7: LINUX SYSTEM INFORMATION COMMANDS

## 15. cat /proc/cpuinfo

### Command

```bash
cat /proc/cpuinfo
```

### Purpose

Displays detailed CPU information.

### Information It Shows

1. Processor information.
2. CPU model.
3. CPU cores and processor entries.
4. CPU architecture-related information.
5. CPU features.

### Explanation

- `/proc` is a virtual filesystem in Linux.
- `cpuinfo` contains information about the CPU.
- `cat` displays the contents of a file.

**Remember:** `cat /proc/cpuinfo` = Display detailed CPU information.

## 16. lscpu

### Command

```bash
lscpu
```

### Purpose

Displays CPU architecture and processor information in a readable summary.

### Information It Shows

1. CPU architecture.
2. CPU model name.
3. CPU count.
4. Number of cores.
5. Number of threads.
6. CPU-related details.

### Difference Between cat /proc/cpuinfo and lscpu

| cat /proc/cpuinfo                 | lscpu                                         |
| --------------------------------- | --------------------------------------------- |
| Displays detailed CPU information | Displays a summarized CPU report              |
| Reads information from /proc      | Presents CPU information in a readable format |
| Output can be lengthy             | Output is usually shorter                     |

**Remember:** `lscpu` = Show CPU information in summary format.

## 17. cat /proc/meminfo

### Command

```bash
cat /proc/meminfo
```

### Purpose

Displays detailed memory information.

### Information It Shows

1. Total memory.
2. Free memory.
3. Available memory.
4. Cached memory.
5. Swap memory information.

**Remember:** `cat /proc/meminfo` = Display detailed memory information.

## 18. lsmem

### Command

```bash
lsmem
```

### Purpose

Displays information about the system's memory blocks.

### Information It Shows

1. Memory block information.
2. Memory block sizes.
3. Online and offline memory information.
4. Memory ranges.

**Important:** `lsmem` does not show the same summary as `free -h`. It displays memory block information.

## 19. free -h

### Command

```bash
free -h
```

### Purpose

Displays memory usage in a human-readable format.

### Information It Shows

1. Total memory.
2. Used memory.
3. Free memory.
4. Shared memory.
5. Buffers and cache.
6. Available memory.
7. Swap usage.

### Why Do We Use It?

To check how much RAM is used and how much memory is available.

**Remember:** `free -h` = Show RAM and swap usage in a readable format.

---

# PART 8: DISK AND STORAGE INFORMATION COMMANDS

## 20. fdisk -l

### Command

```bash
sudo fdisk -l
```

### Purpose

Displays partition information about available disks.

### Information It Shows

1. Disk devices.
2. Disk sizes.
3. Partition information.
4. Partition types.
5. Disk identifiers.

### Why Do We Use It?

To inspect disk and partition information.

**Note:** Administrative privileges may be required to display complete disk information.

**Remember:** `fdisk -l` = List disk partition information.

## 21. lsblk

### Command

```bash
lsblk
```

### Purpose

Displays information about block devices.

### Information It Shows

1. Disk devices.
2. Partitions.
3. Device names.
4. Mount points.
5. Device sizes.

### Example Output

```text
NAME        SIZE TYPE MOUNTPOINT
nvme0n1      8G disk
└─nvme0n1p1  8G part /
```

The actual output depends on the system.

### Why Do We Use It?

To understand the disk and partition structure of a Linux server.

**Remember:** `lsblk` = List block devices.

### Difference Between fdisk -l and lsblk

| fdisk -l                             | lsblk                                               |
| ------------------------------------ | --------------------------------------------------- |
| Shows disk partition details         | Shows block device structure                        |
| Provides partition table information | Displays disks and partitions in a tree-like format |
| May require sudo                     | Often works without sudo                            |

---

# PART 9: NETWORK INFORMATION COMMANDS

## 22. What is an IP Address?

An IP Address stands for Internet Protocol Address.

It is a numerical address used to identify a device or network interface on an IP network.

### Types of IP Addresses

1. IPv4
2. IPv6

### Example of IPv4

```text
192.168.1.10
```

## 23. ifconfig

### Command

```bash
ifconfig
```

### Purpose

Displays and configures network interfaces on Linux systems.

### Information It Shows

1. Network interface names.
2. IP addresses.
3. MAC addresses.
4. Network status.
5. Network statistics.

### Important Note

`ifconfig` is an older networking command from the net-tools package. It may not be installed by default on modern Linux distributions.

**Remember:** `ifconfig` = Display network interface information.

## 24. ip addr

### Command

```bash
ip addr
```

### Purpose

Displays IP address information for network interfaces.

### Information It Shows

1. Network interface names.
2. IPv4 addresses.
3. IPv6 addresses.
4. Interface status.
5. Network interface details.

**Remember:** `ip addr` = Display IP addresses of network interfaces.

## 25. ip addr show

### Command

```bash
ip addr show
```

### Purpose

Displays detailed address information for network interfaces.

It is commonly used to check the IP addresses configured on a Linux server.

**Remember:** `ip addr show` = Show network interface address details.

## 26. hostname -i

### Command

```bash
hostname -i
```

### Purpose

Displays the IP address associated with the system's hostname resolution.

### Why Do We Use It?

To check the IP address associated with the server hostname.

**Important:** The result depends on hostname and DNS configuration. It may show a loopback address or another resolved address, so use `ip addr` to inspect interface addresses directly.

**Remember:** `hostname -i` = Show IP address resolved for the hostname.

---

# PART 10: CLEAR SCREEN COMMAND

## 27. clear

### Command

```bash
clear
```

### Purpose

Clears the terminal screen.

It does not delete files or command history. It only clears the visible terminal display.

### Keyboard Shortcut

```text
Ctrl + L
```

**Remember:** `clear` or `Ctrl + L` = Clear the terminal screen.

---

# PART 11: COMMANDS QUICK REFERENCE

## 28. All Commands Learned in Class

| Command           | Purpose                               |
| ----------------- | ------------------------------------- |
| sudo -i           | Switch to root login shell            |
| sudo su -         | Switch to root login shell            |
| sudo su           | Switch to root shell                  |
| logout            | Exit login shell                      |
| exit              | Exit current shell                    |
| cat /proc/cpuinfo | Display detailed CPU information      |
| lscpu             | Display CPU summary                   |
| cat /proc/meminfo | Display detailed memory information   |
| lsmem             | Display memory block information      |
| free -h           | Display RAM and swap usage            |
| sudo fdisk -l     | Display disk partition information    |
| lsblk             | List block devices                    |
| ifconfig          | Display network interface information |
| ip addr           | Display IP address information        |
| ip addr show      | Display network address details       |
| hostname -i       | Display hostname-resolved IP address  |
| clear             | Clear terminal screen                 |
| Ctrl + L          | Clear terminal screen                 |

---

# PART 12: PRACTICAL COMMAND EXAMPLES

## 29. Check Current User

```bash
whoami
```

Displays the username of the current user.

## 30. Check Hostname

```bash
hostname
```

Displays the hostname of the system.

## 31. Check Current Directory

```bash
pwd
```

Displays the present working directory.

## 32. List Files and Directories

```bash
ls
```

Displays files and directories in the current directory.

## 33. Check CPU Information

```bash
lscpu
```

## 34. Check Memory Information

```bash
free -h
```

## 35. Check Disk Information

```bash
lsblk
```

## 36. Check IP Address

```bash
ip addr
```

## 37. Clear Terminal

```bash
clear
```

---

# PART 13: INTERVIEW QUESTIONS AND ANSWERS

## Operating System Interview Questions

### Q1. What is an Operating System?

**Ans:** An Operating System is system software that manages computer hardware and software resources and provides an interface between users and the computer.

### Q2. What are the examples of Operating Systems?

**Ans:** Windows, Linux, macOS, Android, and iOS.

### Q3. What is Linux?

**Ans:** Linux is a free and open-source operating system based on the Linux kernel.

### Q4. Why do we use Linux?

**Ans:** Linux is used because it is open source, secure, stable, flexible, and suitable for server and cloud environments.

### Q5. What are the advantages of Linux?

**Ans:**

1. Free and Open Source.
2. Security.
3. Good Performance.
4. Multi-User.
5. Multitasking.
6. Stability.
7. Flexibility.

### Q6. What is Open Source?

**Ans:** Open Source means the source code is publicly available and can be studied, modified, and distributed according to its license.

### Q7. What is Multi-User?

**Ans:** Multi-User means multiple users can use the same operating system with separate accounts and permissions.

### Q8. What is Multitasking?

**Ans:** Multitasking means an operating system can run and manage multiple processes at the same time.

### Q9. Why is Linux used in servers?

**Ans:** Linux is widely used in servers because of its stability, flexibility, security features, performance, and command-line tools.

### Q10. Is Android based on Linux?

**Ans:** Yes. Android uses the Linux kernel.

---

## Linux Modes Interview Questions

### Q11. What are the two modes of Linux discussed in class?

**Ans:**

1. GUI – Graphical User Interface.
2. CLI – Command Line Interface.

### Q12. What is GUI?

**Ans:** GUI stands for Graphical User Interface. It allows users to interact with a computer using windows, icons, menus, and buttons.

### Q13. What is CLI?

**Ans:** CLI stands for Command Line Interface. It allows users to interact with the operating system by typing commands.

### Q14. Which interface is commonly used by DevOps engineers?

**Ans:** CLI is widely used by DevOps engineers for server administration, automation, and troubleshooting.

### Q15. What is the difference between GUI and CLI?

**Ans:** GUI uses graphical elements such as windows and icons, whereas CLI uses text commands to interact with the operating system.

---

## Root and Sudo Interview Questions

### Q16. Who is the root user?

**Ans:** The root user is the superuser account in Linux with administrative privileges.

### Q17. What is sudo?

**Ans:** sudo stands for Superuser Do. It allows authorized users to execute commands with elevated privileges.

### Q18. What is the use of sudo -i?

**Ans:** It starts a root login shell.

### Q19. What is the use of sudo su -?

**Ans:** It switches the current user to root and starts a root login shell.

### Q20. What is the use of sudo su?

**Ans:** It switches the current user to a root shell without starting a full login shell.

### Q21. What is the use of logout?

**Ans:** It exits the current login shell.

### Q22. What is the use of exit?

**Ans:** It exits the current shell.

### Q23. What is the difference between a root user and a normal user?

**Ans:** The root user has administrative privileges, while a normal user has limited permissions based on the assigned access rights.

---

## Linux System Information Interview Questions

### Q24. Which command displays CPU information?

**Ans:** `cat /proc/cpuinfo` displays detailed CPU information.

### Q25. What is the use of lscpu?

**Ans:** `lscpu` displays CPU architecture and processor information in a readable summary.

### Q26. Which command displays detailed memory information?

**Ans:** `cat /proc/meminfo`.

### Q27. What is the use of free -h?

**Ans:** It displays RAM and swap usage in a human-readable format.

### Q28. What is the use of lsmem?

**Ans:** It displays information about the system's memory blocks.

### Q29. What is the difference between lscpu and cat /proc/cpuinfo?

**Ans:** `lscpu` displays a readable CPU summary, while `cat /proc/cpuinfo` displays detailed CPU information.

### Q30. What is the difference between free -h and cat /proc/meminfo?

**Ans:** `free -h` displays a memory usage summary, while `/proc/meminfo` provides detailed memory information.

---

## Disk and Storage Interview Questions

### Q31. What is the use of fdisk -l?

**Ans:** It displays disk and partition table information.

### Q32. What is the use of lsblk?

**Ans:** It lists block devices such as disks and partitions along with their sizes and mount points.

### Q33. What is the difference between fdisk -l and lsblk?

**Ans:** `fdisk -l` displays disk partition details, while `lsblk` displays the block device structure in a readable format.

### Q34. What is a Block Device?

**Ans:** A block device is a storage device that reads and writes data in fixed-size blocks, such as a disk or an SSD.

---

## Networking Interview Questions

### Q35. What is an IP Address?

**Ans:** An IP Address is a numerical address used to identify a device or network interface on an IP network.

### Q36. What is the use of ifconfig?

**Ans:** `ifconfig` displays and configures network interface information.

### Q37. What is the use of ip addr?

**Ans:** `ip addr` displays IP address information for network interfaces.

### Q38. What is the use of hostname -i?

**Ans:** It displays the IP address associated with the system's hostname resolution.

### Q39. What is the difference between ifconfig and ip addr?

**Ans:** `ifconfig` is an older networking command, while `ip addr` is part of the modern Linux `ip` utility.

### Q40. Which command is used to clear the terminal?

**Ans:** `clear` or the `Ctrl + L` keyboard shortcut.

---

# PART 14: PRACTICE CHECKLIST

## Day 04 Practical Revision

- [ ] Understand what an Operating System is.
- [ ] Learn the meaning of Linux.
- [ ] Understand the advantages of Linux.
- [ ] Understand GUI and CLI.
- [ ] Learn about root and normal users.
- [ ] Practice sudo -i.
- [ ] Understand sudo su - and sudo su.
- [ ] Practice logout and exit.
- [ ] Check CPU information using lscpu.
- [ ] Check detailed CPU information using cat /proc/cpuinfo.
- [ ] Check memory using free -h.
- [ ] Check memory details using cat /proc/meminfo.
- [ ] Understand lsmem.
- [ ] Check disk information using lsblk.
- [ ] Check partition information using sudo fdisk -l.
- [ ] Check network information using ip addr.
- [ ] Understand ifconfig.
- [ ] Practice hostname -i.
- [ ] Clear the terminal using clear or Ctrl + L.

---

# PART 15: DAY 04 – FINAL SUMMARY

In this session, we learned about Operating Systems and Linux.

We understood why Linux is widely used in servers, cloud computing, smartphones, supercomputers, and embedded devices.

We learned the advantages of Linux, including Free and Open Source, Security, Performance, Multi-User support, and Multitasking.

We also learned the two modes of Linux:

1. GUI – Graphical User Interface.
2. CLI – Command Line Interface.

Finally, we learned important Linux commands to switch between normal and root users, check CPU and memory information, inspect disks, view IP addresses, and clear the terminal.

**End of Day 04 – DevOps Server & Linux Commands**
