# 1. Introduction to Git and GitHub

## What problem are we solving?

Imagine you are writing a project. You make a change, then another change, and later discover that the latest version has a bug. You may want to compare versions or return to an earlier working version.

This is one of the problems **version control** solves.

Version control helps you record changes to files over time. It makes it easier to understand what changed, when it changed, and how to recover an earlier version.

## What is Git?

**Git** is a distributed version control system. It runs on your computer and records snapshots of your project as you work.

With Git, you can:

- Track changes in files.
- Save project snapshots called commits.
- Compare different versions.
- Create separate lines of work using branches.
- Work offline on your local repository.

Git is a tool. It is not a website.

## What is GitHub?

**GitHub** is an online platform for hosting Git repositories and collaborating with other people.

GitHub adds features such as:

- Remote repository hosting.
- Pull requests and code review.
- Issues for tracking bugs and tasks.
- Team collaboration and project management.
- Documentation through files such as `README.md`.

GitHub uses Git, but Git and GitHub are not the same thing.

## Git vs. GitHub

| Git | GitHub |
|---|---|
| A version control tool | An online collaboration platform |
| Runs locally on your computer | Runs as a web service |
| Tracks project history | Hosts repositories and supports collaboration |
| Works without an internet connection for local tasks | Usually needs internet access to sync with the service |

A useful way to remember it:

- **Git** tracks the history of your project.
- **GitHub** helps you store and collaborate on that project online.

## Important terms

- **Repository (repo):** A project tracked by Git.
- **Commit:** A saved snapshot in the project's history.
- **Branch:** An independent line of development.
- **Remote:** A version of the repository hosted somewhere else, often on GitHub.
- **Push:** Send local commits to a remote repository.
- **Pull:** Fetch and integrate changes from a remote repository.
- **Clone:** Download a copy of a remote repository, including its Git history.

You do not need to memorize everything now. These terms will become clearer as you practise.

## Quick knowledge check

1. Which tool tracks changes on your computer: Git or GitHub?
2. Which platform can host your repository online?
3. Is a commit the same thing as a GitHub repository?

<details>
<summary>Show the answers</summary>

1. Git.
2. GitHub (among other Git hosting services).
3. No. A commit is a saved snapshot in a repository's history.

</details>

## Next lesson

Continue to [Create your first repository](02-first-repository.md).
