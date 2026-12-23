# Contributing Guide

This guide explains how team members work together in this repository. It assumes no previous experience with Git.

Text such as `[REPOSITORY_URL]` is a placeholder. Replace it, including the square brackets, before running a command.

## Contents

- [Key terms](#key-terms)
- [One-time setup](#one-time-setup)
- [Daily workflow](#daily-workflow)
- [Submitting a pull request](#submitting-a-pull-request)
- [Resolving a merge conflict](#resolving-a-merge-conflict)
- [Maintaining code quality](#maintaining-code-quality)
- [Protecting sensitive information](#protecting-sensitive-information)
- [Large files](#large-files)

## Key Terms

| Term | Meaning |
|---|---|
| Repository | The project folder, together with its full history |
| Clone | A copy of the repository on your computer |
| Branch | A separate line of work that does not affect others until it is merged |
| Commit | A saved set of changes with a message describing them |
| Push | Upload your commits to GitHub |
| Pull | Download the latest commits from GitHub |
| Pull request | A request to merge your branch into `main` after review |

## One-Time Setup

1. Install Git from [git-scm.com](https://git-scm.com/).
2. Tell Git who you are, using the email address linked to your GitHub account:

   ```bash
   git config --global user.name "[YOUR_NAME]"
   git config --global user.email "[YOUR_GITHUB_EMAIL]"
   ```

   To keep your email address private, use the `noreply` address shown in your GitHub email settings.

3. Clone the repository. Copy its URL from the **Code** button on GitHub:

   ```bash
   git clone [REPOSITORY_URL]
   cd [REPOSITORY_NAME]
   ```

4. Follow the [installation steps](README.md#installation-and-execution) in the main README.

## Daily Workflow

### 1. Get the latest version

```bash
git switch main
git pull
```

### 2. Create a branch

Create one branch for each task:

```bash
git switch -c feature/login-page
```

| Branch prefix | Use it for | Example |
|---|---|---|
| `feature/` | New functionality | `feature/login-page` |
| `fix/` | Correcting an error | `fix/incorrect-total` |
| `docs/` | Documentation only | `docs/installation-steps` |
| `test/` | Adding or improving tests | `test/payment-module` |

Use lowercase words separated by hyphens.

### 3. Review and commit your changes

```bash
git status
git diff
git add [FILE_OR_FOLDER]
git commit -m "Add login page validation"
```

Check the `git status` output before every commit. Add specific files instead of running `git add .` without looking, because that is how unwanted files are usually uploaded.

Commit small, complete pieces of work. Start the message with a verb and describe the change:

| Good message | Poor message |
|---|---|
| `Add login page validation` | `update` |
| `Fix incorrect total in monthly report` | `changes done` |
| `Document database setup steps` | `final final version` |

### 4. Push your branch

The first push of a new branch:

```bash
git push -u origin feature/login-page
```

Later pushes on the same branch:

```bash
git push
```

## Submitting a Pull Request

Use pull requests whenever two or more people work on the project. If your team has agreed to commit directly to `main`, always pull before you push.

1. Open the repository on GitHub and select **Compare & pull request**.
2. Set the base branch to `main`.
3. Write a clear title, then describe what changed, why, and how you tested it.
4. Ask at least one team member to review it.
5. Make any requested changes on the same branch and push again. The pull request updates automatically.
6. Merge after approval, then delete the branch on GitHub.

Return to `main` before starting the next task:

```bash
git switch main
git pull
```

## Resolving a Merge Conflict

A conflict occurs when two people change the same lines. It is normal and can be fixed.

1. Commit your work, then bring the latest `main` into your branch:

   ```bash
   git fetch origin
   git merge origin/main
   ```

2. Open each file that Git reports. Conflicting parts are marked with `<<<<<<<`, `=======`, and `>>>>>>>`.
3. Keep the correct content and delete all three markers. If you are unsure, ask the person who wrote the other version.
4. Test the project, then complete the merge:

   ```bash
   git add [RESOLVED_FILE]
   git commit -m "Merge main into feature branch"
   git push
   ```

Avoid `git push --force`. It can permanently remove a team member's work.

## Maintaining Code Quality

- Follow the standard style guide for your language or framework, and use its formatter if one is available.
- Use meaningful names for files, functions, and variables.
- Write comments that explain why something is done, not what each line does.
- Remove unused code and temporary debugging output before committing.
- Add or update tests in [`tests/`](tests/README.md) when behaviour changes.
- Confirm that the project still runs before you push.
- Update the README, documentation, and [CHANGELOG.md](CHANGELOG.md) along with the code.
- Credit any code taken from another source, and check that its license allows your use.

## Protecting Sensitive Information

Never commit any of the following, even to a private repository:

- API keys, access tokens, and passwords
- Database connection strings that contain credentials
- Private keys, certificates, and cloud service credential files
- `.env` files containing real values
- Personal data about students, staff, patients, customers, or survey participants

### Use environment variables

1. Copy `.env.example` to `.env`.
2. Put real values only in `.env`. The [.gitignore](.gitignore) file prevents Git from adding it.
3. When the project needs a new variable, add its name to `.env.example` with a harmless example value.
4. Share real values privately with your team, never through GitHub issues, commits, or screenshots.

Confirm that `.env` is ignored:

```bash
git check-ignore .env
```

The command should print `.env`. If it prints nothing, fix `.gitignore` before you commit.

### If a secret was committed

1. **Revoke or change the secret immediately** in the service that issued it. Deleting the file is not enough, because the secret remains in the Git history and may already have been copied.
2. Inform your team leader and project guide.
3. Stop tracking the file while keeping your local copy, then commit and push:

   ```bash
   git rm --cached [FILE_NAME]
   git commit -m "Stop tracking sensitive file"
   git push
   ```

4. Add the file to `.gitignore`.
5. Ask your project guide whether the repository history must also be cleaned.

## Large Files

GitHub blocks files larger than 100 MB, and large files make a repository slow to clone. Store videos, datasets, trained models, and installers on a platform approved by your department. Document the link, the access requirements, and where to place the downloaded file.
