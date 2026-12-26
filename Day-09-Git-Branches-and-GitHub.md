
# DAY 09 – GIT BRANCHES AND GITHUB

## 1. Git Show

`git show` is used to display the files and changes attached to a particular commit.

**Commands:**
```bash
git log --oneline
git show commit_id
```

- `git log --oneline` – Displays commit history in a short format.
- `git show commit_id` – Displays details of a specific commit.

## 2. Git Branches

**What is a Branch?**

A branch is an individual line of development.

- Developers write code on branches.
- Initially, branches are created in Git.
- After writing source code in Git, we push it to GitHub.
- The default branch in the class example is Master.
- Note: When we make the initial commit, the default branch is created.

**Workflow:**

```text
Developer
   |
   v
Git (Movies Branch)
   |
   v
Write Code
   |
   v
GitHub
```

## 3. Git Branch Commands

| Command | Description |
|---|---|
| `git branch` | To list the branches. |
| `git branch movies` | To create a branch named movies. |
| `git checkout movies` | To switch between branches. |
| `git checkout -b dth` | To create and switch to the dth branch at the same time. |
| `git branch -m old new` | To rename a branch. |
| `git branch -D recharge` | To delete a branch forcefully. |

**Note:** To recover a deleted branch, we need to know the commit from which it should be recreated.

## 4. Git Pull

Git pull is used to get changes from GitHub into the local Git repository and integrate them into the current branch.

**Commands:**
```bash
git pull origin recharge
git checkout recharge
```

## 5. Branch Process – Practical

**Step 1: Create a branch**
```bash
git branch movies
```

**Step 2: Switch to the branch**
```bash
git checkout movies
```

**Step 3: Create five files**
```bash
touch movies{1..5}
```

**Step 4: Add files to the staging area**
```bash
git add movies*
```

**Step 5: Commit the files**
```bash
git commit -m "dev-1" movies*
```

## 6. Push the Code to GitHub

**Step 1:** Create a repository on GitHub.

**Step 2:** Connect the local repository to the GitHub remote repository.

```bash
git remote add origin https://github.com/USERNAME/REPOSITORY.git
```

**Push:** Push is used to send local commits from Git to GitHub.

- Local repository: `.git`
- Remote repository: GitHub repository (`paytm.git` in the class example).

**Command:**
```bash
git push origin movies
```

During authentication, GitHub may ask for a username and token when using HTTPS.

## 7. GitHub Personal Access Token (PAT) Generation

**What is a Personal Access Token?**

A Personal Access Token (PAT) is used for authentication when performing Git operations over HTTPS.

**Steps to Generate a Token:**

1. Open your GitHub account.
2. Go to **Settings**.
3. Select **Developer settings**.
4. Select **Personal access tokens**.
5. Select **Tokens (classic)**.
6. Click **Generate new token**.
7. Select **Generate new token (classic)**.
8. Enter a token name, for example: `abcd`.
9. Select the required permissions (the class notes mention six options).
10. Click **Generate token**.
11. Copy and save the generated token securely.

**Important Note:**
- The generated token is visible only once.
- Copy and store it securely.
- Never share your token with anyone.
- Never upload the token to GitHub.

## 8. Interview Questions and Answers

**Q1. What is Git Show?**

Ans. Git show is used to display the details and changes of a particular commit.

**Q2. What is a Git branch?**

Ans. A branch is an individual line of development.

**Q3. Why do developers use branches?**

Ans. Developers use branches to work on code independently.

**Q4. What is the default branch?**

Ans. In our class example, the default branch is Master.

**Q5. Which command is used to list branches?**

Ans. `git branch`

**Q6. Which command is used to create a branch?**

Ans. `git branch branch_name`

**Q7. Which command is used to switch branches?**

Ans. `git checkout branch_name`

**Q8. Which command creates and switches to a branch?**

Ans. `git checkout -b branch_name`

**Q9. Which command is used to rename a branch?**

Ans. `git branch -m old_name new_name`

**Q10. Which command is used to delete a branch forcefully?**

Ans. `git branch -D branch_name`

**Q11. What is Git Pull?**

Ans. Git pull downloads changes from a remote repository and integrates them into the current branch.

**Q12. What is Git Push?**

Ans. Git push sends local commits to a remote repository.

**Q13. What is a Personal Access Token?**

Ans. A PAT is used to authenticate Git operations over HTTPS.

**Q14. How many times can we view a newly generated classic token?**

Ans. The complete token is displayed only once when it is generated.
