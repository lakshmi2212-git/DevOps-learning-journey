# DAY 06 – AWS ACCOUNT SIGNUP, VIM COMMANDS & FILE PERMISSIONS

## 1. AWS Account Signup

AWS stands for **Amazon Web Services**.

AWS is a cloud computing platform used to create and manage cloud resources such as EC2, S3, VPC and RDS.

### Basic Account Signup Steps

1. Open the AWS website.
2. Select Create an AWS Account.
3. Enter the required account details.
4. Verify the email address.
5. Complete the required account verification.
6. Select an appropriate support plan.
7. Sign in to the AWS Management Console.

**Note:** A parent or guardian should create and manage the account if you are under 18. Never share passwords, OTPs or payment details.

---

## 2. What Is an Editor?

An editor is a tool used to create and edit files in Linux.

### Types of Editors

1. Vim / Vi
2. Nano

## 3. What Is Vim?

Vim stands for **Vi Improved**.

It is a text editor used to create and edit files in Linux.

### Open a File

```bash
vim file1
```

## 4. Vim Modes

Vim has three main modes:

1. Command Mode
2. Insert Mode
3. Save Mode (Last-Line / Command-Line Mode)

### Insert Mode

Used to insert or edit content in a file.

| Key | Purpose |
|---|---|
| `i` | Insert before cursor |
| `a` | Insert after cursor |
| `I` | Insert at beginning of line |
| `A` | Insert at end of line |
| `o` | Open a new line below |
| `O` | Open a new line above |

### Exit Insert Mode

```text
Esc
```

### Save Mode

| Command | Purpose |
|---|---|
| `:w` | Save file |
| `:q` | Quit |
| `:wq` | Save and quit |
| `:wq!` | Force save and quit |
| `:q!` | Quit without saving |

## 5. Vim Command Mode

| Command | Purpose |
|---|---|
| `gg` | Go to top of file |
| `Shift + G` | Go to bottom of file |
| `:set nu` | Show line numbers |
| `:n` | Go to a specific line number |
| `yy` | Copy one line |
| `10yy` | Copy 10 lines |
| `p` | Paste copied content below |
| `5p` | Paste 5 times |
| `dd` | Delete one line |
| `10dd` | Delete 10 lines |
| `u` | Undo |
| `Ctrl + r` | Redo |
| `/word` | Search for a word |

---

## 6. Types of Files in Linux

| Symbol | File Type |
|---|---|
| `-` | Regular file |
| `b` | Block device file |
| `c` | Character device file |
| `d` | Directory |
| `l` | Symbolic link |

Example:

```bash
ls -l
```

This displays file types, permissions and ownership information.

---

## 7. Linux File Permissions

File permissions control who can read, write and execute files.

### Types of Permissions

| Permission | Symbol | Numeric Value |
|---|---|---|
| Read | `r` | 4 |
| Write | `w` | 2 |
| Execute | `x` | 1 |

### Permission Categories

1. User (Owner)
2. Group
3. Others

### Example

```text
-rw-r--r--
```

- User: `rw-` = 6
- Group: `r--` = 4
- Others: `r--` = 4

Therefore, the numeric permission is:

```text
644
```

### How to Change Permissions

Use the `chmod` command.

```bash
chmod 644 file1
```

### More Examples

```bash
chmod 755 file1
chmod 777 file1
```

**Note:** `777` gives read, write and execute permissions to everyone. Avoid using it unnecessarily.

---

## 8. Important Commands – Quick Reference

| Command | Purpose |
|---|---|
| `vim file1` | Open file in Vim |
| `i` | Insert content |
| `Esc` | Exit Insert Mode |
| `:w` | Save file |
| `:q` | Quit Vim |
| `:wq` | Save and quit |
| `:set nu` | Show line numbers |
| `gg` | Go to top |
| `Shift + G` | Go to bottom |
| `yy` | Copy a line |
| `dd` | Delete a line |
| `u` | Undo |
| `Ctrl + r` | Redo |
| `/word` | Search a word |
| `ls -l` | Show file permissions |
| `chmod` | Change file permissions |

---

## 9. Interview Questions and Answers

**Q1. What is Vim?**

Ans: Vim is a text editor used to create and edit files in Linux.

**Q2. What are the three main Vim modes?**

Ans: Command Mode, Insert Mode and Last-Line Mode.

**Q3. How do you insert content in Vim?**

Ans: Press `i` to enter Insert Mode.

**Q4. How do you save a file in Vim?**

Ans: Use `:w`.

**Q5. How do you save and quit Vim?**

Ans: Use `:wq`.

**Q6. How do you quit without saving?**

Ans: Use `:q!`.

**Q7. What is the use of gg?**

Ans: It moves the cursor to the beginning of the file.

**Q8. What is the use of dd?**

Ans: It deletes the current line.

**Q9. What is the use of yy?**

Ans: It copies the current line.

**Q10. What is chmod?**

Ans: chmod is a Linux command used to change file permissions.

**Q11. What are the three types of permissions?**

Ans: Read, Write and Execute.

**Q12. What are the numeric values of permissions?**

Ans: Read = 4, Write = 2 and Execute = 1.

**Q13. What are User, Group and Others?**

Ans: They are the three categories used to assign Linux file permissions.

**Q14. What does chmod 644 mean?**

Ans: Owner has read and write permissions. Group and Others have read-only permissions.

**Q15. What is the use of ls -l?**

Ans: It displays detailed file information, including permissions and ownership.

---

## DAY 06 – SUMMARY

### Topics Covered

1. AWS Account Signup
2. Linux Editors
3. Vim Editor
4. Vim Modes
5. Vim Commands
6. Types of Files in Linux
7. Linux File Permissions
8. chmod Command

**End of Day 06**
