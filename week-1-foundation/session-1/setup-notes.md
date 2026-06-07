# Setup Notes — Week 1, Session 1

## Git Installation Verification
After installing Git, the version was confirmed using:

git --version

Screenshot: screenshots/Screenshot (3277).png

## Git Configuration Commands
Global identity configured so every commit is properly attributed:

git config --global user.name "Kwamjim"
git config --global user.email "your@email.com"
git config --list

Screenshot: screenshots/Screenshot (3587).png

## Git Commands Learned During Week 1

| Command | Purpose |
|---|---|
| git init | Initialise a new local repository |
| git status | Check the current state of the working tree |
| git add . | Stage all changed files |
| git commit -m "message" | Save a snapshot with a descriptive message |
| git log --oneline | View compact commit history |
| git diff --staged | See staged changes before committing |
| git commit --amend | Correct the most recent commit |
| git push -u origin main | Push commits to GitHub |
