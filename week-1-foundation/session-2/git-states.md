# Git States — Week 1, Session 2

## The 3 Git States

### 1. Modified (Working Directory)
A file has been changed but Git has not been told about it yet.

git status

### 2. Staged (Index / Staging Area)
The file has been marked to go into the next commit.

git add .
git diff --staged

### 3. Committed (Repository)
The staged snapshot has been permanently saved to the local repository history.

git commit -m "Your message here"
git log --oneline

## State Flow

Working Directory --> Staging Area --> Repository
   (Modified)           (Staged)       (Committed)
      git add          git commit

Screenshot: screenshots/Screenshot (3593).png
