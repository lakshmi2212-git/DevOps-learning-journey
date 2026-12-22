# DAY 07 – GREP, SED COMMANDS, FILTERING & USERS

## 1. GREP – Global Regular Expression Print

GREP is used to search for specific words or patterns in a file.

| Command | Purpose |
|---|---|
| `grep raham file1` | Search for the word raham |
| `grep -i raham file1` | Search without case sensitivity |
| `grep -c raham file1` | Count matching lines |
| `grep -v raham file1` | Display lines without raham |
| `grep -w raham file1` | Search for the exact word |
| `cat file1 \| grep raham` | Filter file content using grep |

## 2. SED – Stream Editor

SED is used to search, replace and filter text in a file.

| Command | Purpose |
|---|---|
| `sed 's/word1/word2/' file1` | Replace first occurrence in each line |
| `sed 's/word1/word2/g' file1` | Replace all occurrences |
| `sed -n '5,12p' file1` | Display lines 5 to 12 |
| `sed -n '10p' file1` | Display line 10 |

### Vim Search and Replace

| Command | Purpose |
|---|---|
| `:%s/word1/word2/` | Replace first occurrence in each line |
| `:%s/word1/word2/g` | Replace all occurrences in the file |

## 3. PIPE ( | )

Pipe is used to send the output of one command as input to another command.

Example:

```bash
cat file1 | grep raham
```

Purpose: Displays only the lines containing raham.

## 4. LINUX USERS

To work with a Linux server, we need to log in as a user.

### Types of Users

- **ec2-user:** Default user on many Amazon Linux EC2 instances.
- **root:** Superuser with administrative privileges.

### User Commands

| Command | Purpose |
|---|---|
| `useradd raham` | Create a user |
| `cat /etc/passwd` | Display user account entries |
| `passwd raham` | Set or change user's password |
| `sudo command` | Run a command with elevated privileges |
| `su - raham` | Switch to raham user |
| `sudo su -` | Switch to root user (if permitted) |

### Important Password Points

- Passwords should not be shared.
- A username is not the same as a password.
- Use a strong password.
- Follow the system's password policy.

## 5. IMPORTANT COMMANDS – QUICK REFERENCE

| Command | Purpose |
|---|---|
| `grep` | Search words in files |
| `grep -i` | Case-insensitive search |
| `grep -c` | Count matching lines |
| `grep -v` | Show non-matching lines |
| `sed` | Search and replace text |
| `sed -n` | Print selected lines |
| `|` | Pass output to another command |
| `useradd` | Create a user |
| `passwd` | Set or change password |
| `su` | Switch user |
| `sudo` | Run command with elevated privileges |

## 6. INTERVIEW QUESTIONS AND ANSWERS

**Q1. What is grep?**

Ans: GREP stands for Global Regular Expression Print. It is used to search for words or patterns in files.

**Q2. What is the use of grep -i?**

Ans: It searches without considering uppercase and lowercase differences.

**Q3. What is the use of grep -c?**

Ans: It counts the number of matching lines.

**Q4. What is the use of grep -v?**

Ans: It displays lines that do not match the given pattern.

**Q5. What is sed?**

Ans: SED stands for Stream Editor. It is used to search, replace and filter text.

**Q6. What is the use of the pipe symbol?**

Ans: The pipe symbol sends the output of one command as input to another command.

**Q7. What is useradd?**

Ans: useradd is used to create a new user in Linux.

**Q8. What is the use of /etc/passwd?**

Ans: It stores Linux user account information. It does not store users' actual passwords.

**Q9. What is the use of passwd?**

Ans: It is used to set or change a user's password.

**Q10. What is the difference between sudo and su?**

Ans: sudo runs a command with elevated privileges. su switches to another user account.

**Q11. Who is the root user?**

Ans: Root is the superuser in Linux and has administrative privileges.

## DAY 07 – SUMMARY

Topics Covered:

1. GREP Commands
2. SED Commands
3. Text Filtering
4. Pipe Operator
5. Linux Users
6. User Creation
7. Password Management
8. sudo and su Commands

**End of Day 07**
