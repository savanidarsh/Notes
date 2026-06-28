# Git & GitHub Notes

Based on "Complete Git and GitHub Tutorial for Beginners" by Apna College (Shradha Khapra), plus the official GitHub cheat sheet.

---

## 1. What is Git?

Git is a **Version Control System (VCS)**. A VCS is a tool that tracks changes in code over time.

Analogy: think of a bank account statement. It records every transaction, when money was credited, debited, taxed, and so on. Git does the same for your project. It tracks the full history of your code: when a file was added, when a file was deleted, what line changed, what was updated, what was removed.

Git is one of the most popular version control systems in the world.

### Why use Git?
- **Most popular VCS in the world.** Used daily for personal projects and inside companies for managing real codebases.
- **Free and open source.** Anyone can use it, no payment needed.
- **Fast and scalable.** Works for tiny projects and huge projects alike.

### What Git is mainly used for (two jobs)
1. **Track history of your code.** Example: building a website feature by feature (signup page, then buttons, then a help form). If a new feature breaks things or takes too long, Git lets you roll back to an earlier point instead of manually deleting every change. Git remembers exactly what the code looked like at each saved point.
2. **Collaborate.** When many developers work on one project, Git tracks who changed what and prevents people from overwriting each other's work (e.g. two people editing the same file). Git helps resolve these conflicts.

Git is not just a tool, it's a skill every developer should know.

---

## 2. What is GitHub?

- **Git** is software that runs on your own computer (local machine).
- **GitHub** is a website (github.com) where developers store and manage their code online.

You upload your projects to GitHub. The link to your GitHub profile is what you put on a resume so an interviewer or HR can verify and inspect your actual work.

Analogy: GitHub is like an Instagram profile for your code. A model or actor links their Instagram in a portfolio; a developer links their GitHub.

### Repository (repo)
A project uploaded to GitHub lives in a folder called a **repository** (or **repo** for short). A repo is just a folder containing your project code.

On GitHub you can also view other people's repos, copy them, and add your own changes.

---

## 3. Creating a GitHub account

1. Go to github.com and sign up (or log in if you already have an account).
2. Use an email you'll keep long-term. A **personal email** is better than a college email, because the college email stops working after you graduate. (College emails do give some extra student benefits.)
3. Enter email, password, username, verify you're human, create the account.
4. Enter the code sent to your email to verify.
5. Answer the basic onboarding questions (team size, "I am a student"), then choose **Continue for free**.

Your dashboard opens. Ignore the busy dashboard. Go to **top-right > Your Profile**. There you see your username, your activity graph (green squares mean you made a contribution that day), an Overview tab, and a Repositories tab.

---

## 4. Creating a repository on GitHub

1. Go to **Repositories > New**.
2. Set the **owner** (you) and a **repo name** (e.g. `apna-college-demo`).
3. Optionally add a short **description** (e.g. "This is my first git repository").
4. Choose **Public** or **Private**:
   - **Private repo** = only you can see it (like a private Instagram story).
   - **Public repo** = everyone can see it (like a public Instagram account).
5. Tick **Add a README** to initialize the repo with a README.
6. Click **Create repository**.

### README file
A README is a special file (`README.md`) that describes the project: what it is, its name, how to use it, why it was built, what features it has. Initializing a repo with a README is good practice.

### Commits on GitHub
A **commit** = a finalized change, like a saved snapshot.

When you first create the repo, GitHub makes an **Initial commit** (the empty project plus the README = your first change). This shows GitHub is already tracking your history.

To make another change directly on GitHub:
1. Open `README.md`, click the **edit (pencil)** icon.
2. Make a change (e.g. add an author line).
3. Click **Commit changes**.
4. Write a **commit message** (e.g. "Update README"). The message explains what changed, so it's stored meaningfully in history.
5. Confirm. The change is now saved as a new commit.

Every file shows its **latest commit** next to it, so you always see what last changed.

### Markdown / HTML in README
`.md` stands for **Markdown**. README files aren't plain text; they use special syntax. You can also use basic HTML inside a README. Example: a `<br>` tag forces a new line. So editing the README and committing "Add next line" with a `<br>` pushes text onto a new line.

---

## 5. The "add vs commit" idea (core concept)

Finalizing any change in Git is a **two-step process**:

| Step | Git term | Marriage analogy |
|------|----------|------------------|
| 1. Mark the change as ready | **add** (stage it) | Engagement |
| 2. Lock the change into history | **commit** | Wedding |

- **add** = "this change is ready to be committed" (the staging step).
- **commit** = "this change is now final / permanent" (the record).

On **GitHub directly**, the `add` step is skipped and you commit straight away. On **Git locally**, you do both `add` and `commit` yourself.

A commit is like taking a **screenshot** and storing it in memory: "at this time, this change happened." Git's history = all the commit screenshots saved over time.

---

## 6. Installing & setting up Git locally

Download these:

1. **VS Code** (Visual Studio Code): a free, open-source, popular code editor (made by Microsoft). Works on Windows, Mac, Linux, and supports almost every language. Search "download VS Code", go to `code.visualstudio.com/download`, pick your OS (most systems are 64-bit), tick all checkboxes during install.
2. **Git Bash** (Windows users) OR **Terminal** (Mac users):
   - Windows: download Git from `git-scm.com`, click the Windows option, run the installer. Click Next through the defaults. Tick the **desktop icon** option. For the editor/branch step you can set the default branch name to `main`. Choose **"Use Git and optional Unix tools"** (the third option). Finish install. A **Git Bash** icon appears on your desktop.
   - Mac: Terminal is usually preinstalled. Open Finder, search "Terminal". If Git isn't installed, get it from `git-scm.com`.

### Verify the install
```
git --version
```
If it prints a version number, Git is installed and working.

### Git Bash / Terminal basics
- The `~` (tilde) symbol means you're in your **root / home directory** (the main folder of your system). A directory = a folder.
- Try `ls` to list files/folders, `clear` to clear the screen, `pwd` to print the working directory.

---

## 7. Configuring Git

Configuring tells Git **who** is making changes (which name and email get attached to commits).

```
git config --global user.name "Your Name"
git config --global user.email "your-email@example.com"
```

- **Global** config = applies system-wide; every repo uses this identity by default.
- **Local** config = applies to one specific repo only (use this if you have multiple Git accounts).

Use the same name/email you signed up to GitHub with.

Check what's configured:
```
git config --list
```

Git stores these in a **credentials helper**. (The official cheat sheet also lists `git config --global color.ui auto` to turn on colored output for easier reading.)

---

## 8. Local vs Remote

- **Local** = your own laptop or computer, and the files on it.
- **Remote** = files/folders stored on GitHub.

You move code between local and remote using Git commands (clone, push, pull).

---

## 9. Basic commands: clone & status

### `git clone`
Makes a copy (clone = duplicate) of a remote repo onto your local machine.

```
git clone <repo-link>
```

How to get the link: on the GitHub repo, click the green **Code** button, choose **HTTPS**, copy the link. HTTPS is the easiest and recommended way for beginners (SSH also works but we skip it here).

After cloning, the repo folder appears locally with all its files (even if it had 100 files, all come down).

### Navigating in the terminal
- `cd <folder>` = **change directory** (go into a folder). `cd ..` = go up/out one folder.
- Press **Tab** for auto-complete.
- `ls` = **list** files and folders.
- `ls -a` = list **all** files including **hidden** files.
- `clear` = clear the terminal.

### The `.git` folder
Every folder Git is tracking contains a hidden `.git` folder. Run `ls -a` to see it. If `.git` is present, that folder is a Git repository.

### `git status`
Shows the current state of your code.
```
git status
```

It tells you things like "On branch main", "up to date", or "nothing to commit". If you change a file locally, VS Code marks it (an **M** symbol, file turns yellow) and `git status` shows it as modified.

### The four file states in `git status`
1. **Untracked** = a new file Git doesn't know about yet (never committed). Git won't track changes inside it; it just sees a new file.
2. **Modified** = a tracked file that you changed.
3. **Staged** = a file that has been `add`-ed and is ready to be committed (the in-between "engagement" stage).
4. **Unmodified / unchanged** = no changes, or already committed.

Typical flow: file starts **modified** or **untracked** > you `add` it so it becomes **staged** > you `commit` it so it becomes **unmodified**.

---

## 10. add & commit

### `git add`
Adds new and changed files to Git's **staging area** (the in-between zone before commit).

```
git add <filename>      # stage one file
git add .               # stage ALL changed/new files at once
```

After adding, `git status` shows the files in green under "Changes to be committed".

### `git commit`
Records the staged changes as a permanent snapshot in history.

```
git commit -m "descriptive message"
```

Keep messages meaningful: "Add new button", "Add new feature", "Fix old bug", etc.

After committing, `git status` shows "nothing to commit", and often "Your branch is ahead of 'origin/main' by 1 commit" (your local is ahead of GitHub until you push).

### `git reset [file]` (unstage)
Cheat sheet: unstage a file while keeping the changes in your working directory.

### `git diff` family
- `git diff` = diff of what changed but is **not staged**.
- `git diff --staged` = diff of what's **staged but not yet committed**.

---

## 11. push

Your local commits don't appear on GitHub until you **push** them.

```
git push origin main
```

- `git push` = upload local repo content to the remote repo.
- `origin` = the default name for your remote GitHub repo (the one you cloned from). You could name it anything, but `origin` is the convention.
- `main` = the branch you're pushing to.

First time pushing, VS Code asks for permission and to **Authorize Visual Studio Code** with GitHub. Allow it. After a successful push, refresh GitHub and your new changes appear there.

### `git push -u origin main` (set upstream)
The `-u` flag **sets the upstream**. It tells Git "I'll keep pushing to origin/main", so next time you can just type:
```
git push
```
This is a shortcut so you don't retype `origin main` every time.

---

## 12. Starting a project locally: `git init`

Sometimes you start a project on your own computer first (not on GitHub). Use `init` to turn an existing folder into a Git repo.

```
git init        # initialize a new git repo in the current folder
```

After `git init`, it says "Initialized empty Git repository", and `ls -a` now shows a `.git` folder.

### Full local-to-GitHub flow
1. Make a folder and `cd` into it. (`mkdir <name>` creates a new folder/subdirectory.)
2. `git init` inside it.
3. Create files, write code.
4. `git add .`
5. `git commit -m "Add initial files"`
6. Create a **new empty repo on GitHub** (don't initialize a README, or you'll have to pull it down first).
7. Connect local to remote:
   ```
   git remote add origin <repo-link>
   ```
   This adds a remote (your GitHub repo) and names it `origin`. ("Remote" here means the GitHub repo, not a TV remote.)
8. Verify the remote:
   ```
   git remote -v
   ```
   Confirms which remote repo you're pointing at.
9. Check your branch:
   ```
   git branch
   ```

### `master` vs `main`
Older Git used `master` as the default branch. Because "master" is seen as a derogatory term, Git changed its policy and the default is now `main`. If you're on `master`, rename it:
```
git branch -m main      # rename current branch to main
```
Then push:
```
git push -u origin main
```

You can also create README files locally afterward, then add > commit > push the same way. (Tip: in Markdown, `#` needs a space after it to become a heading.)

---

## 13. Standard workflow (memorize this)

```
GitHub repo  ->  git clone  ->  make changes  ->  git add  ->  git commit  ->  git push  ->  GitHub repo
```

Generally it's easier to **create the repo on GitHub first, then clone it locally**, rather than starting locally.

---

## 14. Branches

A **branch** is a separate copy of the project. Different teams/developers work on their own branches so they don't have to wait for each other or overwrite each other's work, then merge back into the main branch later.

Analogy: a tree trunk (main) with branches splitting off. Feature 1 team, Feature 2 team, and bug-fix team each take their own branch from a point, work independently, then merge back.

### Branch commands
```
git branch                       # list branches (current one is highlighted/green, marked with *)
git branch -m <new-name>         # rename the current branch
git checkout <branch>            # switch to another branch
git checkout -b <new-branch>     # create AND switch to a new branch
git branch -d <branch>           # delete a branch
```

- `checkout` = like checking out of a hotel, you leave one branch and enter another.
- You **cannot delete the branch you're currently on**. Switch to another branch first (`git checkout main`), then delete.
- Changes you make exist only in the branch you're on. Switch branches and they "disappear" (they're safely stored in the other branch).

The whole branch structure is called the **working tree**. "Working tree clean" = nothing to commit.

### Pushing a branch
```
git push origin feature-1
```
GitHub auto-creates that branch online. The main branch stays untouched until you merge.

---

## 15. Merging branches

**Merge** = make two branches' code the same (bring one branch's changes into another).

### Compare first with `git diff`
```
git diff <branch>        # e.g. git diff main   -> shows differences vs main
```

### Two ways to merge

**Way 1: command line (`git merge`)**
While on the target branch, run:
```
git merge <branch-name>     # merges that branch's history into your current one
```

**Way 2: Pull Request (PR) on GitHub** (the collaborative way)

A **Pull Request** lets you tell others about changes you've pushed to a branch and request that they be merged. In a team, a senior developer or project manager **reviews** the PR (checks the changes, comments, requests fixes) before deciding to merge.

Steps on GitHub:
1. After pushing your feature branch, click **Compare & pull request**.
2. Confirm it's merging your feature branch into the base (main) branch.
3. Write a message, click **Create pull request**.
4. GitHub checks if it can auto-merge (green = no conflicts).
5. Click **Merge pull request > Confirm merge**.
6. A new "Merge pull request" commit is added (merging is itself a tracked change).
7. The PR shows "successfully merged and closed".

Only create a PR when you have a **useful** change (a bug fix or new feature), not unnecessary ones.

---

## 16. `git pull`

After merging on GitHub, those changes are only on the remote. To bring remote changes down into your local repo:

```
git pull origin main
```

`git pull` = **fetch and download** content from the remote repo and merge it into your local branch. (Cheat sheet: `git pull` alone fetches and merges from the tracking remote branch.)

---

## 17. Merge conflicts

A **merge conflict** happens when two branches change the **same line in the same file**, and Git can't automatically decide which version to keep. Git can't resolve the difference, so you resolve it **manually**.

VS Code (a smart editor) shows options:
- **Accept Current Change** = keep what's in your current branch.
- **Accept Incoming Change** = keep what's coming from the other branch.
- **Accept Both Changes** = keep both, one after another.

To resolve manually, delete the conflict marker lines that Git inserts (the `<<<<<<<`, `=======`, `>>>>>>>`, and `HEAD` markers). Whatever code you leave behind is what you keep. Then:
```
git add .
git commit -m "Add both features"   # or whatever resolution you chose
git push
```

Conflicts don't appear when the changes are in **different lines**, because Git can merge those automatically.

---

## 18. Undoing changes

### Unstage staged changes (added but not committed)
```
git reset <filename>     # reset one file
git reset                # reset all staged files
```
Output: "Unstaged changes after reset". Changes stay in your working directory but are no longer staged.

### Undo the last commit (one commit back)
```
git reset HEAD~1
```
- **HEAD** = the name of your latest commit (last screenshot you took).
- `HEAD~1` = move HEAD one step back. The latest commit is "forgotten" and the previous one becomes the latest. Your changes return to the unstaged state (before add/commit).

### See commit history
```
git log
```
Shows all commits (newest on top). Press **q** to quit.

### Undo multiple commits back (using a hash)
Every commit has a unique **hash** (a fixed ID code). To jump back to a specific commit:
1. `git log`, copy the hash of the commit you want to return to.
2. Run:
   ```
   git reset <hash>
   ```
All commits made after that one are removed from history; their changes return to your working directory as uncommitted.

### Fully discard changes too: `--hard`
A normal `git reset` keeps the changes in your files (VS Code still shows them). To also wipe the changes from your files:
```
git reset --hard <hash>
```
This clears the staging area and rewrites your working tree to match the chosen commit. Everything after it is gone from both Git and your editor.

---

## 19. Forking

A **fork** creates a new repo in **your** account that's a full copy (code + settings) of someone else's repo. It's a rough personal copy.

Use it when contributing to open source, a company's repo, or a friend's project.

Steps:
1. On GitHub, search for the project (e.g. `express`), open the official repo.
2. Click **Fork**.
3. Optionally rename it, choose to copy the main branch only or the whole project.
4. Click **Create fork**. (Large projects can take a while.)

The full code now appears under **your** account, separate from the original owner. You can make changes and, when they're useful, open a Pull Request back to the original repo. Note: many big repos limit who can open PRs to filter out junk contributions, so only open a PR with a genuinely useful change.

---

## 20. Official GitHub Cheat Sheet (full reference)

### Setup
| Command | What it does |
|---------|--------------|
| `git config --global user.name "[firstname lastname]"` | set a name attached to your commits |
| `git config --global user.email "[valid-email]"` | set an email attached to your commits |
| `git config --global color.ui auto` | enable colored command line output |

### Setup & Init
| Command | What it does |
|---------|--------------|
| `git init` | initialize an existing directory as a Git repo |
| `git clone [url]` | retrieve an entire repo from a hosted URL |

### Stage & Snapshot
| Command | What it does |
|---------|--------------|
| `git status` | show modified files in working directory, staged for next commit |
| `git add [file]` | stage a file for your next commit |
| `git reset [file]` | unstage a file but keep the changes |
| `git diff` | diff of what changed but not staged |
| `git diff --staged` | diff of what's staged but not committed |
| `git commit -m "[message]"` | commit staged content as a new snapshot |

### Branch & Merge
| Command | What it does |
|---------|--------------|
| `git branch` | list branches (`*` marks the active one) |
| `git branch [branch-name]` | create a new branch at the current commit |
| `git checkout` | switch to another branch and check it out |
| `git merge [branch]` | merge a branch's history into the current one |
| `git log` | show all commits in the current branch's history |

### Share & Update
| Command | What it does |
|---------|--------------|
| `git remote add [alias] [url]` | add a remote repo URL as an alias |
| `git fetch [alias]` | fetch all branches from that remote |
| `git merge [alias]/[branch]` | merge a remote branch into your current branch |
| `git push [alias] [branch]` | send local commits to the remote branch |
| `git pull` | fetch and merge commits from the tracking remote branch |

### Tracking Path Changes
| Command | What it does |
|---------|--------------|
| `git rm [file]` | delete a file and stage the removal |
| `git mv [old-path] [new-path]` | move/rename a file and stage it |
| `git log --stat -M` | show logs with moved-path indicators |

### Temporary Commits (Stash)
| Command | What it does |
|---------|--------------|
| `git stash` | save modified and staged changes temporarily |
| `git stash list` | list stashed changes |
| `git stash pop` | reapply the top stash |
| `git stash drop` | discard the top stash |

### Rewrite History
| Command | What it does |
|---------|--------------|
| `git rebase [branch]` | apply current branch's commits ahead of the specified one |
| `git reset --hard [commit]` | clear staging and rewrite working tree from a commit |

### Inspect & Compare
| Command | What it does |
|---------|--------------|
| `git log` | commit history for the active branch |
| `git log branchB..branchA` | commits on branchA not on branchB |
| `git log --follow [file]` | commits that changed a file, across renames |
| `git diff branchB...branchA` | diff of what's in branchA not in branchB |
| `git show [SHA]` | show any Git object in readable format |

### Ignoring Patterns (.gitignore)
| Command | What it does |
|---------|--------------|
| `git config --global core.excludesfile [file]` | system-wide ignore pattern |

Save a file named `.gitignore` with patterns to keep files out of version control. Examples:
```
logs/
*.notes
pattern*/
```

> Git for all platforms: https://git-scm.com

---

## Quick recall: the everyday loop

```
git clone <url>          # (once) get the repo
# ...edit files...
git status               # see what changed
git add .                # stage changes
git commit -m "message"  # save snapshot
git push                 # upload to GitHub
git pull                 # (when needed) get others' changes
```

Branch workflow:
```
git checkout -b feature-x   # branch off
# ...work, add, commit...
git push origin feature-x   # push branch
# open Pull Request on GitHub, review, merge
git checkout main
git pull origin main        # sync main locally
```
