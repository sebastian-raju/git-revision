---
tags: [git, github, reference]
source: "Git - 0 to Pro Reference (supersimple.dev)"
tutorial: https://www.youtube.com/watch?v=hrTQipWp6co
---

# Git & GitHub Reference

> Notes marked **⚠️ Note** are additions, not part of the original PDF (2022). They flag newer commands or traps.

## Command Line (Terminal / PowerShell)

| Command | What it does |
|---|---|
| `ls` | List the files and folders in the current folder |
| `cd ~/Desktop/folder` | Change the folder the command line is running in |

Git commands must be run inside the folder that contains the code.

---

## Creating Commits

- **Version = commit**
- **Version history = commit history**

| Command | What it does |
|---|---|
| `git init` | Start tracking all changes in the current folder |
| `git status` | Show all changes since the previous commit |
| `git add file` | Pick an individual file for the next commit |
| `git add folder/` | Pick all files inside a folder (and subfolders) |
| `git add .` | Pick all files (in the folder the command line is running in) |
| `git commit -m "message"` | Create a commit with a message attached |
| `git commit -m "message" --amend` | Update the previous commit instead of creating a new one |
| `git log` | View the commit history |
| `git log --all` | Show all commits (not just the current branch) |
| `git log --all --graph` | Show branching visually in the command line |

> ⚠️ Note: only `--amend` a commit you haven't pushed yet. Amending a pushed commit rewrites history and forces a force-push.

### Configure name & email for commits

```bash
git config --global user.name "Your Name"
git config --global user.email "email@example.com"
```

---

## Working Area vs Staging Area

- **Working area**: where changes start
- **Staging area**: changes that will go into the next commit

```
working area  --git add .-->  staging area  --git commit -m "..."-->  commit history
```

| Command | Direction | Example |
|---|---|---|
| `git add <file\|folder>` | working → staging | `git add .` |
| `git commit -m "message"` | staging → commit history | |
| `git reset <file\|folder>` | staging → working (unstage) | `git reset file`, `git reset folder/`, `git reset .` |
| `git checkout -- <file\|folder>` | working → discard the changes | `git checkout -- file`, `git checkout -- folder/`, `git checkout -- .` |

> ⚠️ Note: `git checkout -- .` permanently throws away uncommitted changes. There is no undo.
> Modern equivalents (Git 2.23+): `git restore --staged <file>` (unstage) and `git restore <file>` (discard changes).

---

## Viewing Previous Commits

| Command | What it does |
|---|---|
| `git checkout <commit_hash\|branch_name>` | View a previous commit |

- **`master` / `main`** = a branch name
  1. You can `git checkout` a branch
  2. A branch always points to the latest commit on that branch
- **HEAD** = which commit you're currently viewing

> ⚠️ Note: checking out a commit hash puts you in "detached HEAD" state. Run `git checkout main` to get back before making new commits.

---

## Restoring to a Previous Commit

| Command | What it does |
|---|---|
| `git checkout <hash\|branch> file` | Restore a file to how it was in that commit |
| `git checkout <hash\|branch> folder/` | Restore all files in a folder (and subfolders) |
| `git checkout <hash\|branch> .` | Restore all files in the project |

> ⚠️ Note: modern equivalent: `git restore --source <hash> <file>`.

---

## Other Features of Git

| Command | What it does |
|---|---|
| `git config --global alias.shortcut <command>` | Create an alias (a shortcut) |
| `git config --global alias.s "status"` | Now `git s` = `git status` |
| `.gitignore` | File that tells Git which files/folders it should **not** track |
| `rm -rf .git` | Remove Git from the project |

> ⚠️ Note: `rm -rf .git` deletes the entire commit history of the project. Double-check the folder first.

---

## GitHub

- **Repository**: a folder of code where Git tracks all changes. To create one, make a new folder and run `git init`.
- **GitHub**: a service for saving Git repositories online. It lets you:
  - back up your code in case you delete it on your computer
  - see the history of your code changes more easily
  - Alternatives: Bitbucket, GitLab
- **Local repository**: saved on your computer
- **Remote repository**: saved online (e.g. on GitHub)

---

## Uploading Code to GitHub

| Command | What it does |
|---|---|
| `git remote add <remote_name> <url>` | Link a local repo to a remote repo and give the link a name |
| `git remote` | List all linked remote repositories |
| `git remote -v` | List all remotes with more detail (URLs) |
| `git remote remove <remote_name>` | Remove a link to a remote repo |
| `git config --global credential.username <username>` | Configure your GitHub username |
| `git branch` | List available branches |
| `git push <remote_name> <branch>` | Upload a branch to the remote repo |
| `git push <remote_name> <branch> --set-upstream` | Push and set up a shortcut for this branch + remote |
| `git push <remote_name> <branch> -f` | Force-push: overwrites what's on the remote |

Examples:

```bash
git remote add origin https://github.com/SuperSimpleDev/repository1
# links the local repo to that GitHub repo and names the link "origin"

git remote remove origin
git push origin main                   # upload branch "main" to remote "origin"
git push origin main --set-upstream    # after this, plain `git push` on main pushes to origin
```

> ⚠️ Note: GitHub no longer accepts your account password over HTTPS (since 2021). Use a personal access token, the GitHub CLI (`gh auth login`), or SSH keys.
> ⚠️ Note: never force-push to a shared branch like `main`. On a team branch prefer `git push --force-with-lease`, which refuses if someone else pushed in the meantime.

---

## Downloading Code from GitHub

| Command | What it does |
|---|---|
| `git clone <url>` | Download a remote repository |
| `git clone <url> <folder_name>` | Download it into a folder with a different name |
| `git fetch` | Update all remote-tracking branches (e.g. `origin/main` shows what `main` looks like on the remote). Doesn't change your local branches |
| `git pull <remote_name> <branch>` | Download new commits from the remote branch and update the local branch |
| `git pull origin main --set-upstream` | After this, plain `git pull` on main pulls from origin |

```bash
git clone https://github.com/SuperSimpleDev/repository1
git pull origin main
```

> ⚠️ Note: `git pull` = `git fetch` + `git merge`. Interviewers like asking this.

---

## Branching

**Branching** = create a copy of the version history that you can work on without affecting the original. This lets you work on several things (features and fixes) at the same time.

| Command | What it does |
|---|---|
| `git branch <branch_name>` | Create a new branch (e.g. `git branch feature1`) |
| `git checkout <branch_name>` | Switch to a branch. New commits go onto it |
| `git branch -D <branch_name>` | Delete a branch (e.g. `git branch -D feature1`) |

- **HEAD** = which branch you're currently working on
- **`HEAD -> feature1`** = you're on `feature1`; new commits are added there

> ⚠️ Note: modern equivalents: `git switch feature1` (switch) and `git switch -c feature1` (create + switch in one step). `-D` force-deletes even unmerged work; `-d` refuses if the branch isn't merged.

---

## Merging

| Command | What it does |
|---|---|
| `git merge <branch_name> -m "message"` | Merge another branch into the current branch (`HEAD ->`). The result is saved as a commit on the current branch |

```bash
git checkout main                 # 1. switch to main
git merge feature1 -m "message"   # 2. merge feature1 into main → creates a "merge commit"
```

---

## Merge Conflicts

If Git doesn't know what the final code should be, it adds markers to your file:

```
<<<<<<< HEAD
code1     <-- code in the current branch (HEAD ->)
=======
code2     <-- code from the branch being merged in
>>>>>>> branch
```

The markers are only there to help you. They have no special meaning to Git.

**To resolve:**

1. Delete the markers and the extra code, leaving only the final code you want (e.g. just `code2`).
2. Repeat for every conflict in the code.
3. Commit:
   ```bash
   git add .
   git commit -m "message"
   ```

---

## Feature Branch Workflow

A common process companies use when adding new features.

1. **Create a feature branch and commit to it**
   ```bash
   git branch new-feature
   git checkout new-feature
   # make changes...
   git add .
   git commit -m "new feature message"
   ```
2. **Upload the feature branch to GitHub**
   ```bash
   git push origin new-feature
   ```
3. **Create a pull request on GitHub**: lets teammates review the code and comment.
4. **Merge** the feature branch into `main` (open the PR in the browser → "Merge pull request").
5. **Update your local repo** so it stays in sync:
   ```bash
   git checkout main
   git pull origin main
   ```

---

## Merge Conflicts in the Feature Branch Workflow

A conflict can happen when two or more pull requests change the same line of the same file.

**Option 1:** resolve it on GitHub.

**Option 2:** resolve it on your computer:

1. Get the latest `main`
   ```bash
   git checkout main
   git pull origin main
   ```
2. Get the latest feature branch
   ```bash
   git checkout feature4
   git pull origin feature4
   ```
3. Merge `main` **into** the feature branch. The direction matters: the merge commit should stay on the feature branch so teammates can review it.
   ```bash
   git checkout feature4
   git merge main
   ```
4. Push the resolved feature branch
   ```bash
   git push origin feature4
   ```

The pull request can now be merged again.

> ⚠️ Note: the original PDF says `git merge master` in step 3 while using `main` everywhere else. Use whatever your default branch is called (usually `main`).