<a href="https://github.com/govind-prakash">
  <img width="100%" src="https://github.com/Govind-Prakash/Govind-Prakash/blob/main/Images/Github.jpg?raw=true?raw=true">
</a>

# Github
Git is a version control software

## Install Github for linux

To install Git on a Linux system, follow the steps below based on your Linux distribution:

1. Check if Git is Already Installed
Open a terminal and run:
```bash
git --version
```
If Git is installed, you'll see the version number (e.g., git version 2.30.0). If not, proceed with the installation steps.

2. Install Git on Linux
For Debian/Ubuntu-based Systems:
Update the package index:
```bash
sudo apt update
```
3. Install Git:
```bash
sudo apt install git
```
4. Verify the installation:
```bash
git --version
```
## Once Installed we need to learn the basics of git

1. Setup and Configuration
Set global username:
```bash
git config --global user.name "Your Name"
```
Set global email:
```bash
git config --global user.email "youremail@example.com"
```
Check configuration:
```bash
git config --list
```

2. Working with Repositories
Initialize a new Git repository:
```bash
git init
```
Clone an existing repository:
```bash
git clone <repository-url>
```
3. Staging and Committing Changes
Check the status of the repository:
```bash
git status
```

Add files to the staging area:
```bash
git add <filename>   # Add a specific file
git add .            # Add all files
```
Commit staged changes:
```bash
git commit -m "Commit message"
```
Amend the last commit (if you forgot to add something):
```bash
git commit --amend
```
4. Branching
List branches:
```bash
git branch
```
Create a new branch:
```bash
git branch <branch-name>
```
Switch to a branch:
```bash
git checkout <branch-name>   # Older Git versions
git switch <branch-name>     # Modern Git versions
```
Create and switch to a branch:
```bash
git checkout -b <branch-name>
```
Delete a branch:
```bash
git branch -d <branch-name>   # Delete a merged branch
git branch -D <branch-name>   # Force delete an unmerged branch
```
5. Merging
Merge a branch into the current branch:
```bash
git merge <branch-name>
```
Abort a merge:
```bash
git merge --abort
```
6. Viewing History
View commit history:
```bash
Copy code
git log
```
View a compact commit history:
```bash
git log --oneline
```
Show changes in commits:
```bash
git show <commit-hash>
```
7. Undoing Changes
Undo changes in a file (unstaged changes):
```bash
git checkout -- <filename>   # Older versions
git restore <filename>       # Modern versions
```
Unstage a file:
```bash
git reset <filename>
```
Reset to a previous commit:
```bash
git reset --soft <commit-hash>  # Keep changes staged
git reset --mixed <commit-hash> # Unstage changes
git reset --hard <commit-hash>  # Discard all changes
```
8. Remote Repositories
Add a remote repository:
```bash
git remote add origin <repository-url>
```
Check remote repositories:
```bash
git remote -v
```
Push changes to a remote repository:
```bash
git push origin <branch-name>
```
Pull changes from a remote repository:
```bash
git pull origin <branch-name>
```
Fetch changes without merging:
```bash
git fetch origin
```
9. Tags
Create a tag:
```bash
git tag <tag-name>
```
Push tags to a remote repository:
```bash
git push origin <tag-name>
```
List tags:
```bash
git tag
```
10. Stashing
Stash changes (save for later):
```bash
git stash
```
List stashed changes:
```bash
git stash list
```
Apply stashed changes:
```bash
git stash apply
```
Drop a stash:
```bash
git stash drop
```

11. Collaboration
See who made changes to a file:
```bash
git blame <filename>
```
View differences between commits:
```bash
git diff
git diff <commit-hash1> <commit-hash2>
```
12. Helpful Tips
Check current branch:
```bash
git branch --show-current
```
Clean untracked files:
```bash
git clean -f
```

This covers the essential Git commands to get started. 