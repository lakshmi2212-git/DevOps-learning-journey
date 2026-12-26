# Git & GitHub Interview Questions and Answers
## For Freshers – Simple English

### Part 1: Git & GitHub Basics (1–20)

**Q1. What is Git?**

**Ans:** Git is a Distributed Version Control System. It is used to track code changes.

**Q2. What is the difference between Git and GitHub?**

**Ans:** Git is a version control tool. GitHub is a cloud platform used to store Git repositories.

**Q3. What is a repository in Git?**

**Ans:** A repository is a place where project files and their history are stored.

**Q4. What is the difference between local and remote repository?**

**Ans:** Local repository is stored on our computer. Remote repository is stored on a server like GitHub.

**Q5. What is the purpose of `git init` command?**

**Ans:** It is used to create a new Git repository.

**Q6. What is the purpose of `git clone` command?**

**Ans:** It is used to copy a remote repository to our local system.

**Q7. What is the difference between `git add` and `git commit`?**

**Ans:** `git add` moves changes to the staging area. `git commit` saves the changes in the repository.

**Q8. What is the purpose of `git status` command?**

**Ans:** It shows the current status of files in Git.

**Q9. What is the difference between Git and GitHub?**

**Ans:** Git is a version control system. GitHub is a platform to host and share Git repositories.

**Q10. What is a branch in Git?**

**Ans:** A branch is an individual line of development.

**Q11. What is the purpose of `git branch` command?**

**Ans:** It is used to list, create, and manage branches.

**Q12. What is the difference between `git merge` and `git rebase`?**

**Ans:** Merge combines branches and creates a merge commit. Rebase applies commits on top of another branch.

**Q13. What is a merge conflict?**

**Ans:** A merge conflict occurs when Git cannot automatically combine changes.

**Q14. How do you resolve a merge conflict?**

**Ans:** We resolve it manually, save the file, add it, and commit the changes.

**Q15. What is the purpose of `git pull`?**

**Ans:** It is used to get and merge the latest changes from a remote repository.

**Q16. What is the purpose of `git push`?**

**Ans:** It is used to send local commits to a remote repository.

**Q17. What is the difference between `git fetch` and `git pull`?**

**Ans:** Fetch downloads changes but does not merge. Pull downloads and merges changes.

**Q18. What is a `.gitignore` file?**

**Ans:** It is used to tell Git which files should not be tracked.

**Q19. What is the purpose of `git log` command?**

**Ans:** It is used to view commit history.

**Q20. What is the purpose of `git diff` command?**

**Ans:** It shows the differences between files or changes.

---

### Part 2: Remote Repository and Branches (21–40)

**Q21. What is the difference between `git fetch` and `git pull`?**

**Ans:** Fetch downloads changes. Pull downloads and merges changes into the current branch.

**Q22. What is a remote repository?**

**Ans:** A remote repository is stored on a server like GitHub.

**Q23. How do you add a remote repository?**

**Ans:** We use `git remote add origin URL`.

**Q24. What is the purpose of `git remote -v`?**

**Ans:** It shows the remote repository URLs.

**Q25. How do you rename a remote?**

**Ans:** We use `git remote rename old new`.

**Q26. How do you remove a remote?**

**Ans:** We use `git remote remove remote_name`.

**Q27. What is the difference between origin and upstream?**

**Ans:** Origin is our default remote repository. Upstream usually refers to the original repository.

**Q28. What is a tracking branch?**

**Ans:** A tracking branch is a local branch connected to a remote branch.

**Q29. How do you set upstream for a branch?**

**Ans:** We use `git push -u origin branch_name`.

**Q30. What is the purpose of `git fetch origin`?**

**Ans:** It downloads the latest changes from the origin remote.

**Q31. How do you create and switch to a new branch?**

**Ans:** We use `git checkout -b branch_name`.

**Q32. What is the difference between `git branch` and `git switch`?**

**Ans:** `git branch` manages branches. `git switch` is used to switch branches.

**Q33. How do you delete a branch?**

**Ans:** We use `git branch -d branch_name`.

**Q34. What is the difference between delete and force delete options?**

**Ans:** `-d` deletes a merged branch. `-D` forcefully deletes a branch.

**Q35. How do you merge a branch into another branch?**

**Ans:** First switch to the target branch, then use `git merge branch_name`.

**Q36. What is a merge conflict?**

**Ans:** It occurs when two branches have conflicting changes.

**Q37. How do you resolve a merge conflict?**

**Ans:** We manually edit the conflicting file, add it, and commit the changes.

**Q38. What is the purpose of `git stash`?**

**Ans:** It temporarily saves uncommitted changes.

**Q39. How do you get stash changes and apply them later?**

**Ans:** We use `git stash` to save changes and `git stash apply` to apply them.

**Q40. What is the purpose of `git clean`?**

**Ans:** It removes untracked files and directories.

---

### Part 3: Merge, Rebase, Tags and Reset (41–60)

**Q41. What is the difference between Git merge and Git rebase?**

**Ans:** Merge combines branches. Rebase applies commits on top of another branch.

**Q42. What is Git rebase?**

**Ans:** Rebase is used to move commits on top of another branch.

**Q43. What are the advantages of Git rebase?**

**Ans:** It creates a clean and linear commit history.

**Q44. What is interactive rebase?**

**Ans:** Interactive rebase is used to edit, combine, reorder, or delete commits.

**Q45. What is the difference between Git merge and Git rebase in real-world use?**

**Ans:** Merge keeps the original branch history. Rebase creates a linear history.

**Q46. What is a fast-forward merge?**

**Ans:** It moves the current branch pointer forward without creating a merge commit.

**Q47. What is a squash merge?**

**Ans:** It combines multiple commits into one commit.

**Q48. What is the purpose of Git cherry-pick?**

**Ans:** It applies a specific commit from one branch to another.

**Q49. How do you undo the last commit?**

**Ans:** We can use `git reset` or `git revert`, depending on the requirement.

**Q50. How do you change changes in the working directory?**

**Ans:** We use `git restore file_name` to discard changes in a tracked file.

**Q51. How do you reset a file to a specific commit?**

**Ans:** We can use `git restore --source=commit_id file_name`.

**Q52. What is the difference between reset, revert and restore?**

**Ans:** Reset moves the HEAD pointer. Revert creates a new commit to undo changes. Restore discards file changes.

**Q53. What is the purpose of `git revert`?**

**Ans:** It creates a new commit that undoes the changes of an earlier commit.

**Q54. How do you rename a branch?**

**Ans:** We use `git branch -m old_name new_name`.

**Q55. What is the purpose of Git tag?**

**Ans:** It is used to mark important points in Git history, like releases.

**Q56. What are the types of Git tags?**

**Ans:** There are two types: Lightweight tags and Annotated tags.

**Q57. How do you push a tag to a remote?**

**Ans:** We use `git push origin tag_name`.

**Q58. What is the purpose of `git describe`?**

**Ans:** It gives a readable name to a commit using the nearest tag.

**Q59. What is the difference between `.gitignore` and `.gitattributes`?**

**Ans:** `.gitignore` tells Git which files to ignore. `.gitattributes` controls how Git handles files.

**Q60. What is the purpose of `.gitkeep` file?**

**Ans:** It is commonly used to keep an empty directory in a Git repository.

---

### Part 4: Pull, Merge Conflicts and Git Commands (61–80)

**Q61. What is the difference between Git pull and Git fetch?**

**Ans:** Pull downloads and merges changes. Fetch only downloads changes.

**Q62. What is the difference between Git pull and Git pull --rebase?**

**Ans:** Normal pull uses merge. Pull with rebase applies local commits on top of the fetched changes.

**Q63. What is the difference between `git pull --rebase` and `git pull`?**

**Ans:** Pull uses merge. Pull with rebase uses rebase instead of merge.

**Q64. How do you deal with merge conflicts?**

**Ans:** We manually resolve the conflict, add the file, and commit the changes.

**Q65. What are the different strategies to resolve merge conflicts?**

**Ans:** We can manually edit the file, choose the required changes, and then commit.

**Q66. What is the difference between ours and theirs in merge?**

**Ans:** Ours means our current branch changes. Theirs means the incoming branch changes.

**Q67. What is the purpose of `git log -p`?**

**Ans:** It shows commit history along with file changes.

**Q68. What is the difference between `git log`, `git reflog` and `git show`?**

**Ans:** Git log shows commit history. Reflog shows reference history. Show displays commit details.

**Q69. How do you find which commit introduced a bug?**

**Ans:** We can use `git bisect` to find the commit that introduced the bug.

**Q70. What is Git bisect?**

**Ans:** Git bisect is used to find a bug-introducing commit by checking commits step by step.

**Q71. How do you use Git bisect?**

**Ans:** We use `git bisect start`, `git bisect bad`, and `git bisect good`.

**Q72. What is the purpose of `git diff`?**

**Ans:** It shows the differences between changes.

**Q73. What is the difference between Git diff and Git status?**

**Ans:** Git diff shows file changes. Git status shows the current status of files.

**Q74. What is the purpose of Git blame?**

**Ans:** It shows who last changed each line of a file.

**Q75. How do you ignore already committed files?**

**Ans:** We must remove them from tracking using `git rm --cached`, then add them to `.gitignore`.

**Q76. What is the purpose of `.gitignore`?**

**Ans:** It prevents selected untracked files from being added to Git.

**Q77. How do you untrack a file but keep it in the working directory?**

**Ans:** We use `git rm --cached file_name`.

**Q78. What is the purpose of `.gitattributes`?**

**Ans:** It controls file-specific Git settings, such as line endings and merge behavior.

**Q79. What is the difference between `.gitignore` and `.gitattributes`?**

**Ans:** `.gitignore` ignores files. `.gitattributes` defines how Git handles files.

**Q80. How do you delete `.gitignore` and `.gitattributes`?**

**Ans:** We can use `rm .gitignore .gitattributes`.

---

### Part 5: Stash, Clean and Amend (81–100)

**Q81. What is the purpose of Git stash?**

**Ans:** It temporarily saves uncommitted changes.

**Q82. How do you list all stashes?**

**Ans:** We use `git stash list`.

**Q83. How do you apply a stash?**

**Ans:** We use `git stash apply`.

**Q84. How do you pop a stash?**

**Ans:** We use `git stash pop`.

**Q85. How do you drop a stash?**

**Ans:** We use `git stash drop`.

**Q86. What is the difference between Git stash apply and Git stash pop?**

**Ans:** Apply keeps the stash. Pop applies the stash and removes it if successful.

**Q87. What is a Git stash branch?**

**Ans:** It creates a new branch and applies the selected stash to it.

**Q88. What is the purpose of Git clean?**

**Ans:** It removes untracked files and directories.

**Q89. How do you remove untracked files?**

**Ans:** We use `git clean -f`.

**Q90. How do you remove untracked directories?**

**Ans:** We use `git clean -fd`.

**Q91. What is the difference between Git clean and Git clean -fd?**

**Ans:** `git clean -f` removes untracked files. `git clean -fd` also removes untracked directories.

**Q92. What is the purpose of `git commit --amend`?**

**Ans:** It is used to modify the previous commit.

**Q93. What is the difference between amend and a new commit?**

**Ans:** Amend changes the previous commit. A new commit creates another commit.

**Q94. When should we use amend?**

**Ans:** We use amend to correct or update the latest commit.

**Q95. What is a signed commit in Git?**

**Ans:** A signed commit uses a digital signature to verify the commit's author.

**Q96. What is the purpose of Git rebase -i?**

**Ans:** It is used to edit, combine, reorder, or remove commits.

**Q97. What is an interactive rebase?**

**Ans:** It allows us to modify commit history before sharing it.

**Q98. What is the purpose of force push? When is it safe?**

**Ans:** Force push overwrites remote history. It should be used carefully, especially on shared branches.

**Q99. What is the difference between force push and force push with lease?**

**Ans:** Force push overwrites remote changes. Force push with lease checks whether the remote branch has changed before updating it.

**Q100. What are the best practices while working with Git?**

**Ans:** Write clear commit messages, create branches, pull regularly, and avoid unnecessary force pushes.

---

### Part 6: Git Hooks, Repository and GitHub (101–120)

**Q101. What is the purpose of Git hooks?**

**Ans:** Git hooks are scripts that run automatically during Git events.

**Q102. What are the types of Git hooks?**

**Ans:** There are two types: Client-side hooks and Server-side hooks.

**Q103. What is a pre-commit hook?**

**Ans:** It runs before a commit is created.

**Q104. What is a pre-push hook?**

**Ans:** It runs before pushing changes to a remote repository.

**Q105. What is a commit-msg hook?**

**Ans:** It checks the commit message before the commit is completed.

**Q106. What is a `.gitconfig` file? Where is it used?**

**Ans:** It stores Git configuration settings like username, email, and other options.

**Q107. What is the difference between --global, --system and --local in Git config?**

**Ans:**
- `--system` – Applies to all users.
- `--global` – Applies to the current user.
- `--local` – Applies to the current repository.

**Q108. How do you list all Git configurations?**

**Ans:** We use `git config --list`.

**Q109. What is the difference between Git and GitHub?**

**Ans:** Git is a version control tool. GitHub is a platform to host Git repositories.

**Q110. What is a Git repository?**

**Ans:** A Git repository stores project files and their history.

**Q111. What is a bare repository?**

**Ans:** A bare repository contains Git data but does not have a working directory.

**Q112. What is the difference between bare and normal repository?**

**Ans:** A normal repository has a working directory. A bare repository does not have one.

**Q113. What is a fork in GitHub?**

**Ans:** A fork creates a copy of another user's repository in our GitHub account.

**Q114. What is the difference between fork and clone?**

**Ans:** Fork creates a copy on GitHub. Clone copies a repository to our local system.

**Q115. What is a Pull Request (PR) in GitHub?**

**Ans:** A Pull Request is a request to merge changes from one branch or repository into another.

**Q116. How does a Pull Request work?**

**Ans:** We create a branch, make changes, push them to GitHub, and create a Pull Request for review.

**Q117. What is GitHub Actions?**

**Ans:** GitHub Actions is used to automate software development workflows.

**Q118. What is the `.github/workflows` directory?**

**Ans:** It stores GitHub Actions workflow files.

**Q119. What is CI/CD in GitHub?**

**Ans:** CI/CD is used to automatically build, test, and deploy applications.

**Q120. What is the purpose of a repository README file?**

**Ans:** README explains the project, installation steps, usage, and other important information.

---

## Important Git Commands – Quick Revision

| Command | Purpose |
|---|---|
| `git init` | Initialize repository |
| `git clone` | Copy remote repository |
| `git status` | Check file status |
| `git add` | Add changes to staging |
| `git commit` | Save changes |
| `git log` | Show commit history |
| `git branch` | List branches |
| `git checkout` | Switch branches |
| `git merge` | Merge branches |
| `git rebase` | Reapply commits |
| `git pull` | Download and merge changes |
| `git push` | Send commits to remote |
| `git fetch` | Download remote changes |
| `git stash` | Temporarily save changes |
| `git restore` | Restore file changes |
| `git revert` | Undo changes with a new commit |
| `git reset` | Move HEAD to another commit |
| `git cherry-pick` | Apply a specific commit |
| `git tag` | Mark an important commit |
| `git diff` | Show differences |
| `git blame` | Show line-wise change details |
| `git bisect` | Find a bug-introducing commit |
| `git clean` | Remove untracked files |
| `git remote -v` | Show remote URLs |

**Practice these questions daily. Understand the answers instead of memorizing every word.**
