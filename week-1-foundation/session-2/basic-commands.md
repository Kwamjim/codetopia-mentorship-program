# Basic Git Commands — Week 1, Session 2

## Commands Used to Initialise a Repo

mkdir my-project
cd my-project
git init
git status

## Right Commit Messages When Committing

Good (imperative tense, under 72 characters):
- Add README with project overview
- Fix typo in setup-notes.md
- Update basic commands section
- Initialise week-1 folder structure

Bad (avoid these):
- fix
- asdf
- updated stuff
- WIP

## Command to Check All Commits

git log
git log --oneline

Screenshot: screenshots/Screenshot (3617).png

## Most Used Commands in Git and CLI

git status          - Always first, shows what is going on
git add .           - Stage everything at once
git commit -m ""    - Save progress with a message
git log --oneline   - Quick check of history
git diff --staged   - Review changes before committing
cd ..               - Navigate up a directory
ls                  - List files in current folder
mkdir               - Create a new directory
