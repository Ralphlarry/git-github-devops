# CodeTrack — Static Site with Full Git Workflow

## Overview

Build a simple static HTML/CSS portfolio site called **CodeTrack**, track every change with Git using professional commit conventions, deploy to AWS EC2, and validate the live deployment via Nginx. The project demonstrates the complete local development → version control → cloud deployment pipeline.

## Architecture

```
Local Machine (WSL/Linux)
    │  git push
    ▼
GitHub Repository (Ralphlarry/CodeTrack)
    │
    │  (manual deploy)
    ▼
AWS EC2 (Amazon Linux)
    └── Nginx → /usr/share/nginx/html
            └── index.html, style.css, contact.html
```

---

## Step-by-Step: Local Git Setup

### 1. Install Git on EC2 (Amazon Linux)

```bash
sudo yum install git -y
git --version
```

> **Note:** Git is not pre-installed on AWS EC2 Amazon Linux instances. Ubuntu uses `apt`, Amazon Linux uses `yum`.

### 2. Create the project directory and initialise Git

```bash
mkdir CodeTrack
cd CodeTrack
git init
git branch -M main
```

### 3. Configure Git identity (repo-level — enterprise best practice)

```bash
git config --local user.name "Olanrewaju Awe"
git config --local user.email "ralphnetwork@gmail.com"
```

To set global identity across all repos on the machine:

```bash
git config --global user.name "Olanrewaju Awe"
git config --global user.email "ralphnetwork@gmail.com"
```

Verify:

```bash
git config --list
```

---

## Step-by-Step: First Commit

### 4. Create project files

```bash
touch index.html style.css
```

Add content to `index.html`:

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>CodeTrack | Olanrewaju Awe</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <header>
        <h1>CodeTrack</h1>
        <p>Tracking my DevOps learning journey — Olanrewaju Awe</p>
    </header>
    <main>
        <p>Week 3 — Git & GitHub fundamentals complete.</p>
    </main>
</body>
</html>
```

### 5. Stage and commit

```bash
git status
git add .
git commit -m "feat: initial CodeTrack project with index.html and style.css"
```

### 6. Make a change and commit separately

```bash
# Edit index.html
git add index.html
git commit -m "feat: update homepage content with DevOps learning summary"
```

---

## Step-by-Step: Feature Branch Workflow

### 7. Create a feature branch

```bash
git checkout -b feature/contact-page
```

### 8. Add contact.html on the branch

```bash
touch contact.html
git add contact.html
git commit -m "feat: add contact page"
```

### 9. Add a link in index.html (separate commit)

```bash
# Edit index.html to add: <a href="contact.html">Contact</a>
git add index.html
git commit -m "feat: add contact page link in homepage navigation"
```

### 10. Verify branch isolation before merging

```bash
git log --oneline         # See commits on feature branch
git switch main
git log --oneline         # contact page commits should NOT appear here
```

### 11. Merge and validate

```bash
git switch main
git merge feature/contact-page
git log --oneline --graph --decorate --all
```

### 12. Delete merged branch

```bash
git branch -d feature/contact-page
```

---

## Step-by-Step: Deploy to EC2 with Nginx

### 13. Install Nginx (Amazon Linux)

```bash
sudo yum install nginx -y
sudo systemctl enable nginx
sudo systemctl start nginx
sudo systemctl status nginx --no-pager
```

### 14. Deploy files to Nginx web root

```bash
sudo cp -r ~/CodeTrack/index.html ~/CodeTrack/style.css ~/CodeTrack/contact.html /usr/share/nginx/html/
```

### 15. Verify live

```bash
curl -I http://<EC2_PUBLIC_IP>
```

Open `http://<EC2_PUBLIC_IP>` in your browser.

---

## ⚠️ Corrections & Notes

| Error in original work | Correct form | Why it matters |
|------------------------|-------------|----------------|
| `git commit -m ""` | `git commit -m "feat: add contact page"` | Empty commit messages are rejected by most teams and CI systems. Use [Conventional Commits](https://www.conventionalcommits.org/): `feat:`, `fix:`, `docs:`, `chore:`, etc. |
| `git commit -m " "` | Same as above | A single space is effectively empty. Git allows it, but it is unprofessional and unsearchable in log history. |

### Conventional Commit Reference

```
feat:     new feature
fix:      bug fix
docs:     documentation only
style:    formatting, no logic change
refactor: code restructure, no behaviour change
test:     adding or fixing tests
chore:    build process, tooling
```

---

## Key Learnings

- `git config --local` overrides `--global` for a specific repo — use local config when working across multiple identities
- Branch isolation must be **verified** before merging: switch to `main` and check `git log` confirms feature commits are absent
- `git log --oneline --graph --decorate --all` is the clearest way to visualise branch history
- Rename `master` → `main` immediately after `git init`: `git branch -M main`
- Deleting a merged branch is safe — commits are preserved in `main`'s history
