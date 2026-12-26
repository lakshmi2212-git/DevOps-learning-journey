# DAY 09 – GIT BRANCHES & GITHUB

## 1. What Is a Branch?

A branch is an independent line of development in Git.

Developers use branches to work on different features without directly changing the main branch.

### Important Points

- Branches help developers work independently.
- Multiple developers can work on different branches.
- Changes can be merged into another branch.
- The default branch is commonly named `main` or `master`.

## 2. Branch Commands

| Command | Purpose |
|---|---|
| `git branch` | List local branches |
| `git branch movies` | Create a new branch |
| `git checkout movies` | Switch to a branch |
| `git checkout -b dth` | Create and switch to a branch |
| `git branch -m old new` | Rename a branch |
| `git branch -D recharge` | Force-delete a local branch |

### Modern Branch Commands

```bash
git switch movies
git switch -c dth
```

## 3. Working with Branches

### Create a Branch

```bash
git branch movies
```

### Switch to a Branch

```bash
git checkout movies
```

### Create and Switch to a Branch

```bash
git checkout -b dth
```

### Check Branches

```bash
git branch
```

### Rename a Branch

```bash
git branch -m oldname newname
```

### Delete a Branch

```bash
git branch -D recharge
```

## 4. What Is GitHub?

GitHub is a cloud-based platform used to host Git repositories and collaborate with other developers.

### Uses of GitHub

- Store project code online.
- Share code with other developers.
- Collaborate on projects.
- Track changes.
- Manage project versions.

## 5. Difference Between Git and GitHub

| Git | GitHub |
|---|---|
| Version control tool | Repository hosting platform |
| Works locally | Works online |
| Tracks code changes | Hosts and shares Git repositories |
| Open-source software | Online service |

## 6. What Is a Remote Repository?

A remote repository is a repository hosted on a remote server or platform such as GitHub.

### Add Remote Repository

```bash
git remote add origin https://github.com/USERNAME/REPOSITORY.git
```

### Check Remote Repository

```bash
git remote -v
```

### Remove Remote Repository

```bash
git remote remove origin
```

## 7. What Is Git Push?

Git push is used to send local commits to a remote repository.

### Syntax

```bash
git push origin branch_name
```

### Example

```bash
git push origin movies
```

- `git push` – Sends local commits.
- `origin` – Remote repository name.
- `movies` – Branch name.

## 8. What Is Personal Access Token (PAT)?

PAT stands for Personal Access Token.

It is used to authenticate Git operations over HTTPS when a token is required.

### Important Points

- It is used for authentication.
- It can have specific permissions.
- It should be kept secret.
- Never upload a token to GitHub or share it with others.

## 9. What Is Git Pull?

Git pull downloads changes from a remote repository and integrates them into the current local branch.

### Syntax

```bash
git pull origin branch_name
```

### Example

```bash
git pull origin recharge
```

## 10. What Is Git Clone?

Git clone creates a local copy of a remote repository.

### Syntax

```bash
git clone https://github.com/USERNAME/REPOSITORY.git
```

## 11. Complete GitHub Workflow

```text
Create Local Repository
         |
         v
Create Branch
         |
         v
Create or Modify Files
         |
         v
git add
         |
         v
git commit
         |
         v
Add Remote Repository
         |
         v
git push
         |
         v
GitHub Repository
```

## 12. Important Commands – Quick Reference

| Command | Purpose |
|---|---|
| `git branch` | List branches |
| `git branch movies` | Create branch |
| `git checkout movies` | Switch branch |
| `git checkout -b dth` | Create and switch branch |
| `git branch -m old new` | Rename branch |
| `git branch -D recharge` | Delete branch forcefully |
| `git remote add origin URL` | Add remote |
| `git remote -v` | View remote URLs |
| `git push origin movies` | Push commits |
| `git pull origin movies` | Pull and integrate changes |
| `git clone URL` | Clone repository |

## 13. Interview Questions and Answers

**Q1. What is a branch in Git?**

Ans: A branch is an independent line of development used to work on different features.

**Q2. Why do we use branches?**

Ans: Branches allow developers to work on different features without directly changing the main branch.

**Q3. What is the default branch in Git?**

Ans: The default branch is commonly named `main` or `master`.

**Q4. How do you create a branch?**

Ans: Use `git branch branch_name`.

**Q5. How do you switch to another branch?**

Ans: Use `git checkout branch_name` or `git switch branch_name`.

**Q6. What is GitHub?**

Ans: GitHub is a cloud-based platform used to host Git repositories and collaborate.

**Q7. What is the difference between Git and GitHub?**

Ans: Git is a version control tool, whereas GitHub is a platform for hosting and sharing Git repositories.

**Q8. What is a remote repository?**

Ans: A remote repository is a repository hosted on a remote server or platform.

**Q9. What is origin?**

Ans: Origin is the commonly used default name for a remote repository.

**Q10. What is git push?**

Ans: It sends local commits to a remote repository.

**Q11. What is git pull?**

Ans: It downloads remote changes and integrates them into the current branch.

**Q12. What is git clone?**

Ans: It creates a local copy of a remote repository.

**Q13. What is PAT?**

Ans: PAT stands for Personal Access Token. It is used for authentication.

## DAY 09 – SUMMARY

Topics Covered:

1. Git Branches
2. Branch Creation
3. Branch Switching
4. Branch Renaming and Deletion
5. Introduction to GitHub
6. Git vs GitHub
7. Remote Repository
8. Git Push
9. Personal Access Token
10. Git Pull
11. Git Clone

**End of Day 09**
