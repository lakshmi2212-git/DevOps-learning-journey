
# DAY 10 – GIT IGNORE AND GIT RESTORE

## 1. Git Branch Workflow

**Steps:**
1. Create a branch.
2. Switch to the branch.
3. Create files.
4. Add files.
5. Commit the files.
6. Push the code to GitHub.

**Practical Commands:**
```bash
git branch movies
git checkout movies
touch movies{1..5}
git add movies*
git commit -m "dev-1" movies*
git push origin movies
```

## 2. Git Ignore

**What is Git Ignore?**

`.gitignore` is a file used to tell Git which files and folders should be ignored and not tracked.

**Practical Example:**
```bash
touch java{1..5}
git status
vim .gitignore
```

Add this line inside `.gitignore`:

```gitignore
j*
```

Save and exit:

```vim
:wq
```

Check status:

```bash
git status
```

Now, untracked files whose names start with `j` will be ignored by Git.

**Important Notes:**
- `.gitignore` is used to ignore untracked files.
- Files already tracked by Git are not automatically ignored.
- `j*` ignores names beginning with the letter `j`.

## 3. Git Restore

**What is Git Restore?**

`git restore` is used to restore files, discard changes, and unstage files.

### A. Unstage a File

Unstage means removing a file from the staging area without deleting it from the working directory.

**Practical Example:**

```bash
touch laxmi
git status
git add laxmi
git status
git restore --staged laxmi
git status
```

The file is removed from the staging area but remains in the working directory.

### B. Get Back a Deleted File

If a tracked file is deleted, we can restore it using `git restore`.

**Example:**

```bash
rm -f file1
git restore file1
```

**Important Note:**

We can restore a deleted file using `git restore` only if Git has a saved version of that file in the index or another available Git source. A newly created, untracked file that was never staged or committed cannot be recovered using `git restore`.

## 4. Git History

**What is History?**

The `history` command displays previously executed commands in the Linux terminal.

**Command:**
```bash
history
```

**Some Commands from Class History:**

| Command | Description |
|---|---|
| `df -h` | Displays disk space usage. |
| `du -sh` | Displays the total size of a directory. |
| `ll` | Lists files and directories in long format. |
| `mkdir paytm` | Creates a directory named paytm. |
| `git init` | Initializes a Git repository. |
| `history` | Displays previously executed commands. |

## 5. Interview Questions and Answers

**Q1. What is Git Ignore?**

Ans. Git Ignore is used to tell Git which files and folders should not be tracked.

**Q2. What is a `.gitignore` file?**

Ans. `.gitignore` is a file that contains patterns of files and folders Git should ignore.

**Q3. What does `j*` mean in a `.gitignore` file?**

Ans. It ignores untracked files and directories whose names start with the letter `j`.

**Q4. What is Git Restore?**

Ans. Git Restore is used to restore files, discard changes, and unstage files.

**Q5. Which command is used to unstage a file?**

Ans.
```bash
git restore --staged filename
```

**Q6. Which command is used to restore a deleted tracked file?**

Ans.
```bash
git restore filename
```

**Q7. What is staging?**

Ans. Staging is the process of preparing changes for the next commit.

**Q8. Can we restore a file that was never tracked or staged?**

Ans. No. Git restore cannot recover a file that Git has never saved.

**Q9. Which command displays previously executed terminal commands?**

Ans.
```bash
history
```

**Q10. What is the purpose of `git push`?**

Ans. Git push sends local commits to a remote repository such as GitHub.
