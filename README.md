# Git & GitHub Workflow Cheatsheet

![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)
![Workflow](https://img.shields.io/badge/Focus-Team_Workflows-0A66C2?style=for-the-badge)

A practical, no-fluff reference guide for day-to-day collaborative Git workflows—covering forking, Pull Requests, code reviews, `git stash`, and `git rebase` recovery.

---

## Table of Contents
1. [Forking a Repository](#1-forking-a-repository)
2. [Pull Request Workflow (End-to-End)](#2-pull-request-workflow-end-to-end)
3. [Reviewing & Merging Pull Requests](#3-reviewing--merging-pull-requests)
4. [Git Stash (Saving Unfinished Work)](#4-git-stash-saving-unfinished-work)
5. [Git Rebase & Conflict Recovery](#5-git-rebase--conflict-recovery)

---

## 1. Forking a Repository

When you don't have direct push permissions to a repository, **forking** creates your own independent copy on GitHub so you can make changes freely and submit a Pull Request back to the original project.

1. Open the target repository on GitHub and click **Fork**.
2. Clone **your** fork locally:
   ```bash
   git clone <your-fork-https-url>
   ```

---

## 2. Pull Request Workflow (End-to-End)

A Pull Request (PR) is how developers share changes from a feature branch and propose merging them into the main codebase.

### Local Setup & Push
```bash
# 1. Connect local repo to GitHub (if not already cloned)
git remote add origin <repo-url>

# 2. Sync your local main branch first
git pull origin main

# 3. Create and switch to a new feature branch
git checkout -b feature-demo

# 4. Make your changes, then stage and commit
git add .
git commit -m "feat: add demo changes"

# 5. Push the feature branch to GitHub
git push -u origin feature-demo
```

### Opening the PR on GitHub
1. Open your repository on GitHub and switch to your branch (`feature-demo`).
2. Click **Contribute** → **Open pull request**.
3. Verify the branches: **Base:** `main` ← **Compare:** `feature-demo`.
4. Add a clear **Title** and a short **Description** of what changed, then click **Create pull request**.

---

## 3. Reviewing & Merging Pull Requests

### Reviewing a PR
Navigate to **Pull Requests** → select the PR → **Files changed** → **Submit review**. You have three options:
* **Comment:** Leave feedback or ask questions without blocking the merge.
* **Approve:** Confirm the changes are ready to merge into the base branch.
* **Request Changes:** Flag issues that must be fixed before merging.

> [!NOTE]
> GitHub disables **Approve** and **Request Changes** on your own Pull Requests—only collaborators can formally approve or block your PR.

### Merging & Cleanup
1. After approval, return to the PR page and click **Merge pull request** → **Confirm merge**.
2. *(Optional)* Click **Delete branch** to keep the repository clean.

---

## 4. Git Stash (Saving Unfinished Work)

`git stash` temporarily saves uncommitted (modified + staged) changes and restores a clean working directory—useful when you need to switch branches quickly without committing half-done code.

| Action | Command |
| :--- | :--- |
| Save changes temporarily | `git stash` |
| Save with a descriptive label | `git stash push -m "message"` |
| List all saved stashes | `git stash list` |
| View short summary of latest stash | `git stash show` |
| View full diff of latest stash | `git stash show -p` |
| Restore latest stash (keeps it in list) | `git stash apply` |
| Restore a specific stash (`0` = latest) | `git stash apply stash@{n}` |
| Restore latest stash & remove from list | `git stash pop` |
| Delete a specific stash | `git stash drop stash@{n}` |
| Delete all saved stashes | `git stash clear` |

> [!TIP]
> **PowerShell Gotcha:** In Windows PowerShell, wrap the stash index in single quotes so curly braces aren't parsed as a script block:
> ```powershell
> git stash apply 'stash@{n}'
> ```

---

## 5. Git Rebase & Conflict Recovery

`git rebase` replays your feature branch commits on top of the latest commits from `master`/`main`, keeping your commit history clean and linear.

```bash
# Switch to your feature branch and replay it on top of master
git checkout feature
git rebase master
```

### Handling Rebase Conflicts
* **Fix and continue:** Resolve the conflict markers manually in the affected files, stage them (`git add <file>`), and run:
  ```bash
  git rebase --continue
  ```
* **Cancel and roll back:** If the rebase gets too messy or you change your mind, abort it to return your branch to its exact previous state:
  ```bash
  git rebase --abort
  ```

---

*Compiled while completing the 119-problem Git & GitHub track on CodeChef.*