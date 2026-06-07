# Reflection — Week 1 Capstone

## What Are the 3 Git States?

1. Modified - A file has been changed in the working directory but not yet staged.
2. Staged - The change has been added using git add and is queued for the next commit.
3. Committed - The snapshot has been saved permanently to the local repository with a unique SHA hash.

## Why Is Git Useful?

Git acts as a time machine for code. Every commit is a safe restore point. It also makes collaboration possible — multiple developers can work on the same project without overwriting each other's work. For me personally, it means I can experiment freely knowing the main code is always safe.

## Why Do Commit Messages Matter?

Commit messages are the story of a project. When you read git log --oneline months later, a message like "Add user authentication module" tells you exactly what happened. A message like "fix" or "asdf" tells you nothing. Good messages also help pinpoint exactly where a bug was introduced.

## What Did I Learn During Week 1?

Week 1 gave me a foundation I did not have before. The biggest shift was understanding that Git is not just a backup tool — it is a workflow. The staging area changed how I think: instead of saving everything at once, I can be intentional and group related changes into clean commits. Using git diff --staged before committing helped me catch mistakes early. And git commit --amend taught me it is okay to correct a commit rather than leave a messy history.

Screenshot: screenshots/Screenshot (3305).png

## Final Note
This capstone marks the completion of Week 1. I now have a solid Git foundation and am ready to tackle branching and collaboration workflows in Week 2.
