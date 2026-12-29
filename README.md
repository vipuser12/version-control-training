# Version Control Training

A hands-on training repository for practicing **Git** and **GitHub** fundamentals on a simple web project (`index.html` and `styles.css`), covering the everyday workflow from local machine to remote repository.

## Project Structure

- `index.html` — Main HTML page.
- `styles.css` — Styling, layout, and colors.
- `.gitignore` — Excludes temporary, generated, and sensitive files from tracking.
- `README.md` — Project documentation and quick command reference.

## Core Concepts at a Glance

| Term | Practical Meaning |
| :--- | :--- |
| **Fork** | A personal copy of a repository on GitHub for independent work or contributions. |
| **Clone** | Downloading a remote repository to your local machine for the first time. |
| **Branch** | An isolated workspace for developing changes without affecting `main`. |
| **Commit** | A saved local snapshot of your staged changes with a descriptive message. |
| **Push** | Uploading local commits to the matching branch on the remote (`origin`). |
| **Pull** | Fetching changes from the remote branch and merging them into your current branch. |
| **Pull Request (PR)** | A proposal on GitHub to review and merge a branch into `main`. |
| **Merge Conflict** | A collision when conflicting edits hit the same lines and require manual resolution. |

## Daily Workflow

### 1. Start from a New Branch

```powershell
git checkout main
git pull
git checkout -b feature/update-heading
