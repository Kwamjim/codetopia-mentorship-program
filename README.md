# codetopia-mentorship-program






## Why SSH is Safer than HTTPS Passwords

1. SSH uses a key pair (public + private) so no password is ever sent over the network.
2. Your private key never leaves your machine, making it impossible to intercept.
3. HTTPS passwords can be phished or leaked, but SSH keys cannot be guessed or brute-forced easily.
4. SSH authentication is automatic — no need to type credentials on every push.
5. It is the industry standard for secure developer authentication with remote servers.






# 🚀 Codetopia Mentorship Program — Git & GitHub Track

> A hands-on mentorship program focused on mastering Git, GitHub, and version control workflows for real-world software development.

---

## 👤 About Me

**Name:** James (Kwamjim)
**Institution:** Ghana Communication Technology University (GCTU)
**Program:** BSc Information Technology
**Mentorship Track:** Git & GitHub — Codetopia Community

---

## 📚 Program Overview

This repository documents my journey through the **Codetopia Git & GitHub Mentorship Program** — a structured, project-based program designed to take developers from Git basics to confident remote collaboration on GitHub.

Each session builds on the previous, combining theory with practical deliverables.

---

## 🗂️ Sessions Covered

| Session | Topic | Status |
|---------|-------|--------|
| Session 1 | Introduction to Git & Version Control | ✅ Complete |
| Session 2 | Git Basics — init, add, commit | ✅ Complete |
| Session 3 | Branching & Merging | ✅ Complete |
| Session 4 | Working with Remote Repositories | ✅ Complete |
| Session 5 | SSH Keys & Secure GitHub Authentication | ✅ Complete |
| Session 6 | Connecting Local to Remote — Push, Pull & Clone | 🔄 In Progress |

---

## 🔐 Why SSH is Safer than HTTPS Passwords

One of the key lessons from Session 5:

1. SSH uses a key pair (public + private) so no password is ever sent over the network.
2. Your private key never leaves your machine, making it impossible to intercept.
3. HTTPS passwords can be phished or leaked, but SSH keys cannot be guessed or brute-forced easily.
4. SSH authentication is automatic — no need to type credentials on every push.
5. SSH keys can be revoked individually without changing your GitHub password.

---

## ⚙️ Key Git Commands Reference

### Setting Up a Remote
```bash
git remote add origin git@github.com:Kwamjim/codetopia-mentorship-program.git
git remote -v          # verify the remote link
```

### Pushing Code
```bash
git branch -M main          # rename branch to main
git push -u origin main     # first push + set upstream
git push                    # all subsequent pushes
```

### Pulling & Cloning
```bash
# clone = first-time copy of a remote repo to your local machine
git clone git@github.com:Kwamjim/codetopia-mentorship-program.git

# pull = download and merge new changes into an existing local repo
git pull
```

### Clone vs Pull — Key Difference

| | `git clone` | `git pull` |
|---|---|---|
| **When to use** | First time getting a repo | Updating an existing local repo |
| **Creates local folder** | ✅ Yes | ❌ No (folder must exist) |
| **Sets up remote tracking** | ✅ Automatically | Uses existing tracking |
| **Frequency** | Once | Repeatedly |

---

## 📦 Session 6 Project — Remote Sync Challenge

### Deliverables

- [x] Push Week 1 project to GitHub using `git push -u origin main`
- [ ] Edit a file directly on GitHub, then pull it locally with `git pull`
- [ ] Clone the repo into a new local folder and confirm files match
- [ ] Run `git remote -v` and screenshot the linked remote output
- [ ] Add a comment in a file explaining the difference between clone and pull

---

## 🛠️ Tools Used

- **Git** — Version control system
- **GitHub** — Remote repository hosting
- **VS Code** — Code editor
- **Terminal / Git Bash** — Command-line interface
- **SSH** — Secure authentication method

---

## 📬 Connect

- GitHub: [@Kwamjim](https://github.com/Kwamjim)
- Institution: [GCTU](https://gctu.edu.gh)
- Community: [Codetopia](https://codetopia.dev)

---

*Built with consistency, curiosity, and commits. 💻*
