# 4. Working with Git Branches

Branches let you work on a change without making it directly on your main line of work. They are useful for experiments, bug fixes, and new features.

## Before you start

Make sure you completed the previous lesson and have a Git repository with at least one commit.

Check your current branch and working tree:

```bash
git branch --show-current
git status
```

If you have unfinished changes, commit or safely set them aside before switching branches.

## Step 1: List your branches

Run:

```bash
git branch
```

The branch marked with `*` is the branch you are currently using.

## Step 2: Create a branch

Create a branch for a small change:

```bash
git branch add-notes
```

This creates the branch but does not switch to it. Switch to it with:

```bash
git switch add-notes
```

You can also create and switch in one command:

```bash
git switch -c add-notes
```

If you already created the branch in the previous command, use only `git switch add-notes`.

## Step 3: Make a change on the branch

Create a file named `notes.txt` and add a short sentence. Then check what changed:

```bash
git status
```

Stage and commit the file:

```bash
git add notes.txt
git commit -m "Add practice notes"
```

Your commit is now on the `add-notes` branch.

## Step 4: Switch back to main

Run:

```bash
git switch main
```

The file created on `add-notes` may not appear on `main`, because the change has not been merged there.

## Step 5: Merge the branch

While on `main`, merge the work:

```bash
git merge add-notes
```

Git combines the branch's changes into the current branch. Check the result:

```bash
git log --oneline --graph --all
git status
```

## Step 6: Push the updated main branch

If your repository is connected to GitHub, send the merged commit:

```bash
git push origin main
```

To publish the feature branch as well, use:

```bash
git push -u origin add-notes
```

## Step 7: Delete the finished branch (optional)

After confirming that the merge succeeded, you can delete the local branch:

```bash
git branch -d add-notes
```

The `-d` option asks Git to delete a branch that has been merged. Do not force-delete a branch if you are unsure whether its work is saved.

## Important commands

| Command | Purpose |
|---|---|
| `git branch` | List local branches |
| `git branch NAME` | Create a branch |
| `git switch NAME` | Switch branches |
| `git switch -c NAME` | Create and switch to a branch |
| `git merge NAME` | Merge a branch into the current branch |
| `git branch -d NAME` | Delete a merged local branch |

## What is a merge conflict?

A merge conflict happens when Git cannot automatically combine overlapping changes. Git marks the affected files so you can review them, decide what the final content should be, and then complete the merge. Do not delete conflict markers without checking both versions of the change.

## Practice task

1. Start from the `main` branch and check that your working tree is clean.
2. Create and switch to a branch named `update-readme`.
3. Add a short section to your README.
4. Commit the change with a clear message.
5. Switch back to `main` and merge `update-readme`.
6. Push `main` to GitHub.
7. Review the commit history and confirm that the README update is present.

## Next lesson

Next, you will learn how to use GitHub Pull Requests to propose changes, review them, and merge work through GitHub.
