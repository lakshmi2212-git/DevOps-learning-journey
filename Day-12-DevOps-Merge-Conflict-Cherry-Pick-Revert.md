
# DAY 12 – DEVOPS MERGE CONFLICT

## 1. MERGE CONFLICT

**What is Merge Conflict?**

When we try to merge two branches that have changes in the same file with different content, a merge conflict may occur.

So, we need to resolve the conflict manually.

**Important Point:**
- Merge conflict occurs when Git cannot automatically combine changes.
- We need to resolve the conflict manually.

## 2. CHERRY-PICK

**What is Cherry-Pick?**

Cherry-pick is used to apply a specific commit from one branch to another branch with the help of a commit ID.

**Command:**
```bash
git cherry-pick commit_id
```

## 3. SHOW

**What is Git Show?**

Git Show is used to display the details and changes of a particular commit.

**Command:**
```bash
git show commit_id
```

**Other Commands:**

```bash
git log --patch
git log --stat
```

- `git log --patch` – Displays commit history along with the changes introduced in each commit.
- `git log --stat` – Displays commit history with a summary of changed files and line counts.

## 4. REVERT

**What is Git Revert?**

Git Revert is used to undo the changes introduced by a previous commit by creating a new commit.

**Command:**
```bash
git revert commit_id
```

## 5. INTERVIEW QUESTIONS AND ANSWERS

**Q1. What is a Merge Conflict?**

Ans. A merge conflict occurs when Git cannot automatically combine changes from different branches.

**Q2. Why does a merge conflict occur?**

Ans. It occurs when two branches contain different changes in the same part of a file.

**Q3. How do we resolve a merge conflict?**

Ans. We need to resolve the conflict manually and complete the merge.

**Q4. What is Git Cherry-Pick?**

Ans. Git Cherry-Pick is used to apply a specific commit from one branch to another branch.

**Q5. Which command is used for Cherry-Pick?**

Ans.
```bash
git cherry-pick commit_id
```

**Q6. What is Git Show?**

Ans. Git Show is used to display the details and changes of a particular commit.

**Q7. What is the use of `git log --patch`?**

Ans. It displays commit history along with the changes introduced in each commit.

**Q8. What is the use of `git log --stat`?**

Ans. It displays commit history with a summary of changed files.

**Q9. What is Git Revert?**

Ans. Git Revert is used to undo the changes introduced by a previous commit by creating a new commit.

**Q10. Which command is used to revert a commit?**

Ans.
```bash
git revert commit_id
```
