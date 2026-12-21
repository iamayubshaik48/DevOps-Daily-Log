# Git and Version Control --- Beginner to DevOps

## 1. What is Version Control?

**Version Control** is a system that tracks and manages changes made to
files over time.

Think of it like keeping multiple versions of a document. If a new
change breaks something, you can review the history and return to a
previous working version.

### Why do we need Version Control?

-   Track changes made to source code.
-   Restore previous working versions.
-   Identify who made a change and when.
-   Allow multiple developers to collaborate.
-   Maintain a history of the project.
-   Reduce the risk of losing code.

### Simple example

  Version   Change
  --------- -----------------------------
  1.0       Initial application
  1.1       Added login functionality
  1.2       Added payment functionality
  1.3       A bug was introduced

With version control, developers can inspect the history and restore or
fix the broken change.

------------------------------------------------------------------------

## 2. What is Git?

**Git is a Distributed Version Control System (DVCS)** used to track
changes in files, maintain project history, and help developers
collaborate.

In simple words, Git remembers the changes you make to your project.

Git was created by Linus Torvalds in 2005.

### What does distributed mean?

Every developer can have a complete local copy of a Git repository,
including its history. Developers can commit changes locally and
exchange changes with remote repositories.

------------------------------------------------------------------------

## 3. Git vs GitHub

  -----------------------------------------------------------------------
  Git                                 GitHub
  ----------------------------------- -----------------------------------
  A version control tool              A cloud-based platform for hosting
                                      Git repositories

  Tracks file changes and history     Hosts repositories and supports
                                      collaboration

  Works locally on your computer      Accessed through a website and Git
                                      tools

  Can work without an internet        Remote collaboration generally
  connection                          requires network access
  -----------------------------------------------------------------------

**Remember:** Git is the tool; GitHub is one platform where Git
repositories can be hosted. Other hosting platforms include GitLab and
Bitbucket.

------------------------------------------------------------------------

## 4. How Git Works

A common Git workflow has four areas:

1.  **Working Directory** --- the project files you create or edit.
2.  **Staging Area** --- the changes you select for the next commit.
3.  **Local Repository** --- the commits saved in your local Git
    repository.
4.  **Remote Repository** --- a repository hosted on a remote platform
    such as GitHub.

``` text
Working Directory
       |
       | git add
       v
  Staging Area
       |
       | git commit
       v
 Local Repository
       |
       | git push
       v
 Remote Repository (GitHub)
```

To bring remote changes into your local branch, you can use `git fetch`
or `git pull`.

------------------------------------------------------------------------

## 5. Git Hands-on: Your First Repository

### Step 1: Check whether Git is installed

``` bash
git --version
```

### Step 2: Configure your name and email

Use the name and email you want Git to record in your commits.

``` bash
git config --global user.name "Your Name"
git config --global user.email "your-email@example.com"
```

Check the configuration:

``` bash
git config --global --list
```

### Step 3: Create a project directory

``` bash
mkdir devops-project
cd devops-project
```

### Step 4: Initialize a Git repository

``` bash
git init
```

This creates a hidden `.git` directory that stores repository metadata
and history.

### Step 5: Create a README file

``` bash
echo "# My DevOps Project" > README.md
```

### Step 6: Check the status

``` bash
git status
```

Git should show `README.md` as an untracked file.

### Step 7: Add the file to the staging area

``` bash
git add README.md
```

To stage all current changes in the directory:

``` bash
git add .
```

Review what is staged:

``` bash
git status
git diff --staged
```

### Step 8: Commit the staged changes

``` bash
git commit -m "Initial commit"
```

A commit records the staged changes in the local repository.

### Step 9: View commit history

``` bash
git log
```

A compact history view:

``` bash
git log --oneline
```

Congratulations --- you have created your first Git repository and
commit!

------------------------------------------------------------------------

## 6. Important Git Commands

  Command                     Purpose
  --------------------------- --------------------------------------------------
  `git --version`             Check the installed Git version
  `git config`                View or change Git configuration
  `git init`                  Initialize a repository
  `git clone <url>`           Copy a remote repository locally
  `git status`                Show the working tree and staging status
  `git add <file>`            Stage a file
  `git add .`                 Stage changes under the current directory
  `git commit -m "message"`   Create a commit
  `git log`                   View commit history
  `git diff`                  Show unstaged changes
  `git diff --staged`         Show staged changes
  `git branch`                List branches
  `git switch <branch>`       Switch branches
  `git switch -c <branch>`    Create and switch to a branch
  `git merge <branch>`        Merge a branch into the current branch
  `git fetch`                 Download remote updates without integrating them
  `git pull`                  Fetch and integrate remote changes
  `git push`                  Send local commits to a remote repository
  `git revert <commit>`       Undo a commit by creating a new commit

------------------------------------------------------------------------

## 7. What is Branching in Git?

A **branch** is an independent line of development. It lets developers
work on features or fixes without making changes directly on the main
development line.

Example:

``` text
main
  |
  +------ feature-login
  |
  +------ feature-payment
```

### Create and use a feature branch

``` bash
# Create and switch to a new branch
git switch -c feature-login

# Make a code change, then stage and commit it
git add .
git commit -m "Add login feature"

# Switch back to main
git switch main

# Merge the feature branch into main
git merge feature-login
```

### Why use branches?

-   Keep unfinished work separate from the main branch.
-   Develop multiple features in parallel.
-   Review changes before merging.
-   Fix bugs without mixing unrelated work.

------------------------------------------------------------------------

## 8. Git in a DevOps CI/CD Pipeline

Git is commonly used as the source-control foundation of a CI/CD
pipeline.

``` text
Developer
    |
    | git push
    v
GitHub / GitLab
    |
    | Webhook or pipeline trigger
    v
Jenkins / CI Platform
    |
    v
Build and Test
    |
    v
Security Scanning
    |
    v
Build Container Image
    |
    v
Deploy to Kubernetes
    |
    v
Monitor Application
```

### Example workflow

1.  A developer writes or updates application code.
2.  The developer commits and pushes changes to a remote Git repository.
3.  A CI system such as Jenkins detects the update.
4.  The pipeline builds and tests the application.
5.  Security tools scan source code, dependencies, and container images.
6.  A container image is built and stored in a registry.
7.  The application is deployed to an environment such as Kubernetes.
8.  Monitoring tools track application health and performance.

**Why Git matters in DevOps:** It provides change history,
collaboration, traceability, and a consistent source of code for
automated pipelines.

------------------------------------------------------------------------

## 9. Common Interview Questions

### Q1. What is Git?

Git is a distributed version control system used to track file changes,
maintain project history, and support collaboration.

### Q2. What is the difference between Git and GitHub?

Git is the version control tool. GitHub is a platform for hosting Git
repositories and collaborating on projects.

### Q3. What is a Git repository?

A repository is a project tracked by Git. It contains the project files
and Git metadata, including commit history.

### Q4. What is a Git commit?

A commit is a recorded snapshot of staged changes in a Git repository.

### Q5. What is Git branching?

Branching creates an independent line of development so work can happen
separately from other branches.

### Q6. What is the difference between `git fetch` and `git pull`?

-   `git fetch` downloads remote updates but does not integrate them
    into the current branch.
-   `git pull` fetches remote updates and then integrates them into the
    current branch, usually by merge or rebase depending on
    configuration and options.

### Q7. What is the difference between `git revert` and `git reset`?

-   `git revert` creates a new commit that reverses the effect of an
    earlier commit. It is generally suitable for shared history.
-   `git reset` moves the current branch pointer and can change the
    staging area or working directory depending on the option. Use care,
    especially with commits already shared with others.

------------------------------------------------------------------------

## 10. Practice Tasks

Complete these tasks to build confidence:

-   [ ] Check your Git version.
-   [ ] Configure your Git name and email.
-   [ ] Create a directory named `devops-project`.
-   [ ] Initialize a Git repository.
-   [ ] Create a `README.md` file.
-   [ ] Stage and commit the file.
-   [ ] Check the commit history.
-   [ ] Create a branch named `feature-login`.
-   [ ] Make a change and commit it on the feature branch.
-   [ ] Merge the feature branch into `main`.
-   [ ] Create a remote repository on GitHub.
-   [ ] Connect your local repository to the remote repository and push
    your code.

### Connect a local repository to GitHub

After creating an empty repository on GitHub, use its actual URL:

``` bash
git remote add origin https://github.com/YOUR-USERNAME/devops-project.git

# Check the remote
git remote -v

# Push the main branch and set its upstream
git push -u origin main
```

If your local branch is not named `main`, check its name with:

``` bash
git branch
```

------------------------------------------------------------------------

## Key Takeaways

-   **Version Control** tracks and manages changes over time.
-   **Git** is a distributed version control system.
-   **GitHub** hosts Git repositories and supports team collaboration.
-   **Commit** records staged changes.
-   **Branch** supports independent development.
-   **Push** sends local commits to a remote repository.
-   **Pull** fetches and integrates remote changes.

**Next learning step:** Practice Git locally, then learn GitHub pull
requests, merge conflicts, `.gitignore`, tags, and how to integrate Git
with Jenkins CI/CD.
