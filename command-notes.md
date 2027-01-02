# Command-Notes
Notes for CLI and Git that I made when learning by doing.

## Reference Websites used:
- [Git User Manual](https://mirrors.edge.kernel.org/pub/software/scm/git/docs/user-manual.html)
- [GNU Bash Reference Manual](https://www.gnu.org/software/bash/manual/bash.html)
- **man command** on terminal

## CLI (Command-Line Commands)

### Navigation
- **cd directory** : change directory
- **cd ..** : move to parent directory
- **mkdir directory** : create directory
- **touch file** : create an empty file if it doesn't exist
- **cat file** : display file contents
- **ls** : list directory contents
- **ls -a** : list all contents, including hidden files

### Output & Redirection
- **echo "text" > file** : overwrite file
- **echo "text" >> file** : append to file
- **echo -e "line1\nline2"** : interpret newline characters
- **command1 | command2** : pass output of first command to second command
- **command1 && command2** : execute second command only if first succeeds


## Git
### 1. Initializing the repository.

#### 1.1 Locally: 
- Create project folder and navigate into it.
- **git init** : initialize local repository (creates hidden `.git` directory).
- Create some files (e.g. README.md).
- **git add .** : stage files.
- **git commit -m "message"** : create first local commit.

#### 1.2 Remote
- Create empty GitHub repository without initializing README or .gitignore.
- Connect local and remote repositories: **git remote add origin git@github.com:USERNAME/REPOSITORY.git**
- Push local branch for the first time: **git push -u origin BRANCH_NAME**
- Subsequent pushes only require **git push**.

### 2. Stage-Commit-Push Cycle
#### 2.1 Basic
- **git add .**
- **git commit -m "message"**
- **git push**

#### 2.2 Ammending last commit (already pushed), without creating a new commit
Replace the latest commit without creating an additional commit in history.
- Modify and save files.
- **git add .**
- **git commit --amend --no-edit**
- If the original commit was already pushed: **git push --force-with-lease**
Note: Amending changes the commit hash and rewrites history.

#### 2.3 Selective Staging
- **git add filename** : stage only a specific file.
- **git add file1 file2** : stage multiple selected files.
- **git restore --staged filename** : unstage a specific file.
- **git restore --staged .** : unstage all files in the current directory and its subdirectories.
Note: Use **git status** to verify which files are staged before committing.

### 3. Remote Operations
- **git fetch** : fetch remote changes without integrating them into current branch.
- **git pull** : fetch and integrate remote changes.
- **git remote set-url origin URL** : update remote repository URL.

### 4. Branches
- **git switch -c BRANCH_NAME** : create "-c" and switch to branch.
    - *git branch BRANCH_NAME* : create branch.
    - *git switch BRANCH_NAME* : switch to existing branch.

### 5. Verification commands
- **git status** : inspect working tree, staging area and branch status.
- **git remote -v** : display configured remote URLs.
- **git branch** : list local branches (* indicates current branch).
- **git branch -vv** : display branches, latest commits and upstream tracking information.
- **git log** : display commit history.

### 6. Commit Identity
- **git config user.name "Name"** : set repository-specific author name.
- **git config user.email "Email"** : set repository-specific author email.
- Add **--global** to configure the default identity across repositories.
- **git commit --amend --reset-author --no-edit** : update latest commit's author.







