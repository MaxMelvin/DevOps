# EXPERIMENT 1 – GIT ESSENTIALS

**Course Code:** 24CS2019 – DevOps Laboratory  
**Experiment Title:** Git Essentials – Commit, Push, Merge, and Pull Requests

---

## 1. Aim

To understand and implement Git version control operations by creating an individual GitHub repository, tracking changes, committing files, creating branches, pushing changes to GitHub, and merging branches through pull requests.

## 2. Student Details

- **Name:** Melvin Philip
- **Register Number:** URK24CS9065
- **Repository Name:** DevOps
- **GitHub Username:** MaxMelvin

## 3. Software Requirements

- Git
- GitHub Account
- Windows Command Prompt
- Internet Connection
- Notepad / VS Code (Text Editor)

## 4. Procedure

### Step 1: Create GitHub Repository
Created an individual public GitHub repository named `DevOps`.

### Step 2: Install and Configure Git
Installed Git and configured the username and email.

```bash
git --version
git config --global user.name "Melvin Philip"
git config --global user.email "your-email@example.com"
git config --list
```

### Step 3: Clone Repository

Cloned the GitHub repository into the local system.

```bash
git clone https://github.com/MaxMelvin/DevOps.git
cd DevOps
```

### Step 4: Create Experiment Directory

```bash
mkdir student-work
mkdir student-work/Experiment-01
```

### Step 5: Create README File

Created a README.md file containing the experiment details.

### Step 6: Stage and Commit Changes

```bash
git status
git add student-work/Experiment-01/README.md
git commit -m "Completed Experiment 1"
```

### Step 7: Push Changes to GitHub

```bash
git push -u origin main
```

### Step 8: Create Feature Branch

```bash
git switch -c feature-update
git branch
```

### Step 9: Modify README File

Added a Feature Update section to demonstrate branching.

### Step 10: View and Commit Modifications

```bash
git diff
git add student-work/Experiment-01/README.md
git commit -m "Added feature update"
```

### Step 11: Push Feature Branch

```bash
git push -u origin feature-update
```

### Step 12: Create Pull Request

Created a pull request on GitHub with:

- **Base Branch:** main
- **Compare Branch:** feature-update

### Step 13: Merge Pull Request

Reviewed and successfully merged Pull Request #1 into the main branch.

### Step 14: Synchronize Local Repository

```bash
git switch main
git pull origin main
```

### Step 15: Verify Git History and Branches

```bash
git log --oneline --graph --all
git branch -a
```

## 5. Important Git Commands

| Command | Purpose |
|---|---|
| `git --version` | Check Git version |
| `git config` | Configure Git |
| `git clone` | Clone remote repository |
| `git status` | Check repository status |
| `git add` | Stage changes |
| `git commit` | Save changes |
| `git log` | View commit history |
| `git branch` | List branches |
| `git switch -c` | Create a new branch |
| `git diff` | View modifications |
| `git push` | Upload commits |
| `git pull` | Retrieve and integrate changes |
| `git merge` | Combine branches |
| `git remote -v` | View remote repository |

## 6. Expected Output

The following operations were successfully demonstrated:

1. Git installation and configuration.
2. GitHub repository creation.
3. Repository cloning.
4. File creation and staging.
5. Commit and push operations.
6. Feature branch creation and modification.
7. Pull request creation.
8. Successful pull request merging.
9. Local repository synchronization and verification.

## 7. Result

Git version control operations, including repository creation, cloning, staging, committing, pushing, branching, pull request creation, merging, and synchronization, were successfully performed.

---

## 8. Repository Link

**GitHub Repository:**  
https://github.com/MaxMelvin/DevOps

---

**Experiment 1 – Git Essentials Completed Successfully.**
