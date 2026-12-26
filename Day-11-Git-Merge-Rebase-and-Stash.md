
# DAY 11 – GIT MERGE, REBASE AND STASH

## 1. MERGE

**What is Merge?**

Merge means adding the changes from one branch into another branch.

**Command:**
```bash
git merge branch_name
```

## 2. REBASE

**What is Rebase?**

Rebase is used to apply the changes of one branch onto another branch.

**Command:**
```bash
git rebase branch_name
```

## 3. MERGE VS REBASE

| Merge | Rebase |
|---|---|
| Merge will show files. | Rebase will not show files. |
| Merge will not show branches. | Rebase will show branches. |
| Merge will show entire history. | Rebase will not show entire history. |

## 4. STASH

**What is Stash?**

Stash is used to temporarily hide the changes which are not committed.

**Note:** The file needs to be tracked but not committed.

### Stash Commands

**Step 1: Create a file**
```bash
touch file2
```

**Step 2: Stash the changes**
```bash
git stash
```

**Step 3: Apply the stashed changes**
```bash
git stash apply
```

**Step 4: List the stashes**
```bash
git stash list
```

**Step 5: Clear all stashes**
```bash
git stash clear
```

**Step 6: Apply and remove the latest stash**
```bash
git stash pop
```

## 5. HISTORY

The `history` command displays previously executed commands in the Linux terminal.


## 6. INTERVIEW QUESTIONS AND ANSWERS

**Q1. What is Git Merge?**

Ans. Git Merge is used to combine changes from one branch into another branch.

**Q2. What is Git Rebase?**

Ans. Git Rebase is used to apply changes from one branch onto another branch.

**Q3. What is Git Stash?**

Ans. Git Stash is used to temporarily save changes that are not committed.

**Q4. Which command is used to merge a branch?**

Ans.
```bash
git merge branch_name
```

**Q5. Which command is used to rebase a branch?**

Ans.
```bash
git rebase branch_name
```

**Q6. Which command is used to apply stashed changes?**

Ans.
```bash
git stash apply
```

**Q7. Which command displays the stash list?**

Ans.
```bash
git stash list
```

**Q8. Which command clears all stashes?**

Ans.
```bash
git stash clear
```

**Q9. What is the difference between `git stash apply` and `git stash pop`?**

Ans. `git stash apply` applies the stashed changes but keeps the stash entry. `git stash pop` applies the latest stash and removes that stash entry if the application succeeds.
