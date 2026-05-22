# GitHub Collaboration — Fork, Branch, Pull Request Workflow

## Overview

Contribute to an upstream repository using the standard open-source collaboration model: fork the repo, clone the fork, configure both `origin` and `upstream` remotes, develop on an isolated branch, sync with upstream before submitting, then open a pull request. This is the workflow used in every real engineering team on GitHub.

## Architecture

```
Upstream Repo (pravinmishraaws/dmi-devops-exercises)
    │
    │  Fork (GitHub UI)
    ▼
Your Fork (Ralphlarry/dmi-devops-exercises)
    │
    │  git clone
    ▼
Local Machine (WSL/Linux)
    ├── remote: origin   → your fork on GitHub
    └── remote: upstream → original repo on GitHub
         │
         │  git fetch upstream + git rebase upstream/main
         ▼
    Feature Branch → git push origin → Pull Request on GitHub
```

---

## Step-by-Step: Fork and Clone

### 1. Fork the upstream repository

On GitHub, navigate to the upstream repository and click **Fork** → **Create fork**.

This creates `https://github.com/Ralphlarry/dmi-devops-exercises` — your personal copy.

### 2. Clone your fork locally

```bash
git clone https://github.com/Ralphlarry/dmi-devops-exercises.git
cd dmi-devops-exercises
```

### 3. Verify the default remote

```bash
git remote -v
```

Expected output:
```
origin  https://github.com/Ralphlarry/dmi-devops-exercises.git (fetch)
origin  https://github.com/Ralphlarry/dmi-devops-exercises.git (push)
```

---

## Step-by-Step: Configure Upstream Remote

### 4. Add the upstream remote

```bash
git remote add upstream https://github.com/pravinmishraaws/dmi-devops-exercises.git
```

### 5. Verify both remotes are configured

```bash
git remote -v
```

Expected output:
```
origin    https://github.com/Ralphlarry/dmi-devops-exercises.git (fetch)
origin    https://github.com/Ralphlarry/dmi-devops-exercises.git (push)
upstream  https://github.com/pravinmishraaws/dmi-devops-exercises.git (fetch)
upstream  https://github.com/pravinmishraaws/dmi-devops-exercises.git (push)
```

> **Why two remotes?** `origin` is your fork — you have write access. `upstream` is the original — you can fetch from it but cannot push directly. This separation lets you pull in updates from the upstream without touching your fork's main branch manually.

---

## Step-by-Step: Feature Branch Development

### 6. Create a feature branch

```bash
git checkout -b feature/add-linux-notes
```

> Branch names should be descriptive and kebab-case. Never commit directly to `main` in a collaborative repo.

### 7. Make your changes and commit

```bash
# Make edits to relevant files
git add .
git commit -m "docs: add Linux command reference notes"
```

### 8. Push the branch to your fork

```bash
git push origin feature/add-linux-notes
```

---

## Step-by-Step: Sync with Upstream Before PR

This step is critical — always sync before opening a pull request to avoid merge conflicts.

### 9. Fetch latest changes from upstream

```bash
git fetch upstream
```

### 10. Rebase your branch onto upstream/main

```bash
git rebase upstream/main
```

> **Rebase vs merge:** Rebase replays your commits on top of the latest upstream commits, producing a clean linear history. This is preferred over `git merge upstream/main` for pull request preparation because it eliminates unnecessary merge commits.

### 11. Resolve any conflicts (if present)

```bash
# If conflicts occur, Git pauses and lists conflicting files
# Edit the files to resolve conflicts, then:
git add <resolved-file>
git rebase --continue

# To abort if needed:
git rebase --abort
```

### 12. Force-push to update your remote branch after rebase

```bash
git push origin feature/add-linux-notes --force-with-lease
```

> `--force-with-lease` is safer than `--force` — it fails if someone else has pushed to your branch in the meantime, preventing accidental overwrites.

---

## Step-by-Step: Open a Pull Request

### 13. Create the pull request on GitHub

Navigate to your fork on GitHub. GitHub will display a banner:
**"Your branch is 1 commit ahead of pravinmishraaws:main — Compare & pull request"**

Click **Compare & pull request**, then:

- **Title:** Use conventional commit format: `docs: add Linux command reference notes`
- **Description:** Explain what was changed and why
- **Base:** `pravinmishraaws/dmi-devops-exercises` → `main`
- **Compare:** `Ralphlarry/dmi-devops-exercises` → `feature/add-linux-notes`

Click **Create pull request**.

### 14. Review and merge (as maintainer)

```bash
# After PR is approved and merged on GitHub, sync your local main:
git switch main
git fetch upstream
git merge upstream/main
git push origin main
```

### 15. Delete the feature branch after merge

```bash
# Delete locally
git branch -d feature/add-linux-notes

# Delete remote branch on your fork
git push origin --delete feature/add-linux-notes
```

---

## ⚠️ Corrections & Notes

| Error in original work | Correct form | Why it matters |
|------------------------|-------------|----------------|
| Missing `git remote add upstream` step | Always add upstream remote after cloning a fork | Without upstream configured, `git fetch upstream` fails. The fork and upstream remotes are two distinct connections. |
| `git merge upstream/main` before PR | `git rebase upstream/main` before PR | Merge creates an extra merge commit that pollutes PR history. Rebase produces a clean, linear set of commits that reviewers can read clearly. |
| `git push origin feature/... --force` | `git push origin feature/... --force-with-lease` | `--force` blindly overwrites. `--force-with-lease` checks the remote first — it fails safely if someone else has pushed. |
| PR title: "my changes" | `docs: add Linux command reference notes` | Meaningless PR titles make code review history unsearchable. Use the same Conventional Commit format for PR titles as for commit messages. |

---

## Key Learnings

- A fork is not just a copy — it is your writable clone of a repo you don't own. `upstream` is the source of truth; `origin` is yours.
- **Always rebase onto upstream before opening a PR.** A PR opened without syncing is disrespectful to reviewers — it may have conflicts they have to resolve.
- `git fetch upstream` is a read-only operation — it downloads changes but does not modify your working tree. Safe to run at any time.
- `--force-with-lease` is the professional default whenever force-pushing to a shared branch is unavoidable.
- Deleting a merged branch is safe and expected — leaving stale branches around creates confusion on team repos.
- The complete upstream sync workflow: `git fetch upstream` → `git rebase upstream/main` → `git push origin <branch> --force-with-lease`
