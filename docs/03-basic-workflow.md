# 3. Your First Git Workflow

In this lesson, you will use Git on your computer to track a small project and send it to GitHub.

## Before you start

Install Git from [git-scm.com](https://git-scm.com/downloads).

After installation, open a terminal:

- **Windows:** Git Bash or PowerShell
- **macOS:** Terminal
- **Linux:** Your preferred terminal

Check that Git is available:

```bash
git --version
```

Git should print its installed version.

## Step 1: Set your commit identity

Set the name and email that Git should associate with your commits:

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

Use an email address you are comfortable associating with your Git commits. You can review these settings with:

```bash
git config --global --list
```

## Step 2: Create a practice project

Create a folder named `git-practice`, open a terminal in that folder, and create a file named `README.md`.

Add this text to the file:

```text
# Git Practice

This is my first project tracked with Git.
```

## Step 3: Initialize Git

Run:

```bash
git init
```

This creates a Git repository in the current folder.

## Step 4: Check the repository status

Run:

```bash
git status
```

Git shows which files are untracked or modified and whether they are ready to be committed.

## Step 5: Stage your file

Run:

```bash
git add README.md
```

Staging means selecting the changes you want to include in your next commit.

To stage all changes in the current directory, you can use `git add .`. For this first exercise, stage only the README file.

## Step 6: Create your first commit

Run:

```bash
git commit -m "Add practice README"
```

A commit records the staged changes in the repository's history. A good commit message briefly explains what the commit changes.

## Step 7: Review your history

Run:

```bash
git log --oneline
```

You should see your new commit.

## Step 8: Connect the project to GitHub

Create an empty repository on GitHub named `git-practice`. For this exercise, do not initialize it with a README, license, or .gitignore, because you already created a local project.

GitHub will show a repository URL. Copy that URL and use it in the command below:

```bash
git remote add origin https://github.com/YOUR-USERNAME/git-practice.git
```

Replace `YOUR-USERNAME` with your GitHub username.

Check the remote:

```bash
git remote -v
```

## Step 9: Push your commit

First, check your current branch:

```bash
git branch --show-current
```

For a new practice repository, you can name the branch `main`:

```bash
git branch -M main
git push -u origin main
```

Follow GitHub's authentication prompts if they appear. Never put a password or personal access token directly into a command that you share publicly.

Refresh your GitHub repository page. Your README should now be visible online.

## The four commands to remember

| Command | Purpose |
|---|---|
| `git status` | Check what changed |
| `git add` | Stage changes |
| `git commit` | Save staged changes in local history |
| `git push` | Send local commits to a remote repository |

## Common beginner confusion

- `git add` does not upload files to GitHub. It stages changes locally.
- `git commit` does not upload files either. It records a local snapshot.
- `git push` sends commits to the configured remote.
- If Git says there is nothing to commit, check `git status` and make sure you actually changed a file.

## Practice task

1. Add a new file named `notes.txt`.
2. Write one sentence in it.
3. Run `git status`.
4. Stage the file with `git add notes.txt`.
5. Commit it with a clear message.
6. Push the commit to GitHub.
7. Open the repository on GitHub and confirm that the file is there.

## Next lessons

Upcoming topics:

- Branches and switching between branches.
- Pulling updates from GitHub.
- Pull requests and code review.
- A simple team collaboration workflow.
