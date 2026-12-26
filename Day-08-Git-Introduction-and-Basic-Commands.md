# DAY 08 – INTRODUCTION TO GIT & BASIC COMMANDS

## 1. What Is Git?

Git is a Distributed Version Control System (DVCS) used to track changes in source code and maintain different versions of files.

### Important Points

- Git is free and open-source.
- Git is a distributed version control system.
- Git was created by Linus Torvalds in 2005.
- Git is written mainly in C.
- Git helps developers track changes.
- Git supports collaboration between developers.

## 2. What Is VCS?

VCS stands for Version Control System.

It is used to track and manage changes in source code over time.

**Example:**
- Version 1 – Initial code.
- Version 2 – Updated code.
- Version 3 – Final code.

## 3. What Is a Repository?

A repository (Repo) is a location where project files and their version history are stored.

### Types of Repository

1. **Local Repository:** Stored on our local computer or server.
2. **Remote Repository:** Stored on a remote platform such as GitHub.

## 4. Types of Version Control Systems

### CVCS – Centralized Version Control System

- CVCS stands for Centralized Version Control System.
- It stores code in a central server.
- Developers access the central repository.
- Example: SVN.

### DVCS – Distributed Version Control System

- DVCS stands for Distributed Version Control System.
- Each developer gets a local copy of the repository and its history.
- Developers can work locally and share changes.
- Example: Git.

## 5. What Is Rollback?

Rollback means returning to a previous version of code or an application.

It helps recover an earlier version when unwanted changes occur.

## 6. Three Stages of Git

1. **Working Directory:** The place where we create and modify files.
2. **Staging Area:** The place where we prepare changes before committing.
3. **Repository:** The place where committed changes are stored.

### Git Workflow

```text
Working Directory
       |
       | git add
       v
  Staging Area
       |
       | git commit
       v
 Local Repository
```

## 7. Installing Git on an AWS EC2 Server

```bash
mkdir swiggy
cd swiggy
yum install git -y
```

### Check Git Version

```bash
git --version
```

### Initialize Git Repository

```bash
git init
```

`git init` creates a new local Git repository in the current directory.

## 8. Basic Git Commands

| Command | Purpose |
|---|---|
| `git --version` | Check Git version |
| `git init` | Initialize a repository |
| `git status` | Check repository status |
| `git add index.html` | Add a file to staging area |
| `git add .` | Stage all changes in the current directory |
| `git commit -m "commit-1"` | Save staged changes |
| `git log` | Display commit history |
| `git log -2` | Display the last two commits |
| `git log --oneline` | Display commits in one line |
| `git show commit_id` | Display details of a commit |

## 9. Configure Git Username and Email

Git stores the username and email in commit information.

### Configure Locally

```bash
git config user.name "Your Name"
git config user.email "your@email.com"
```

### Configure Globally

```bash
git config --global user.name "Your Name"
git config --global user.email "your@email.com"
```

### Check Configuration

```bash
git config --list
```

## 10. What Is Git Commit?

A commit is a saved snapshot of staged changes in the local repository.

Example:

```bash
git add .
git commit -m "Initial commit"
```

## 11. What Is Git Log?

`git log` displays the commit history of a repository.

```bash
git log
git log --oneline
git log -2
```

## 12. What Is Git Show?

`git show` displays information about a particular commit, including the changes introduced by it.

```bash
git show commit_id
```

## 13. Interview Questions and Answers

**Q1. What is Git?**

Ans: Git is a distributed version control system used to track changes in source code.

**Q2. Why do we use Git?**

Ans: We use Git to track changes, maintain versions, collaborate and restore previous versions of code.

**Q3. What is VCS?**

Ans: VCS stands for Version Control System. It manages different versions of source code.

**Q4. What is the difference between CVCS and DVCS?**

Ans: CVCS uses a central repository, whereas DVCS provides developers with local copies of the repository and its history.

**Q5. What is a repository?**

Ans: A repository stores project files and their version history.

**Q6. What are the three stages of Git?**

Ans: Working Directory, Staging Area and Repository.

**Q7. What is git init?**

Ans: It initializes a new Git repository.

**Q8. What is git add?**

Ans: It adds changes to the staging area.

**Q9. What is git commit?**

Ans: It saves staged changes in the local repository.

**Q10. What is git status?**

Ans: It displays the current state of the working directory and staging area.

**Q11. What is git log?**

Ans: It displays the commit history.

**Q12. What is rollback?**

Ans: Rollback means returning to a previous version of code or an application.

**Q13. Who created Git and when?**

Ans: Linus Torvalds created Git in 2005.

## DAY 08 – SUMMARY

Topics Covered:

1. Introduction to Git
2. Version Control System (VCS)
3. Repository
4. CVCS and DVCS
5. Rollback
6. Three Stages of Git
7. Git Installation
8. Git Initialization
9. Basic Git Commands
10. Git Configuration
11. Git Commit and Log

**End of Day 08**
