# Day 1 – Git Fundamentals

## Learning Objectives

- Understand Git and version control.
- Initialize a local Git repository.
- Understand the staging area and commits.
- Inspect repository status and commit history.

## Scenario 1: Initializing a Repository

Created a new project directory and initialized Git.

```bash
mkdir git-practice
cd git-practice
pwd
git init
ls -la
git status
```

Verified that the hidden `.git` directory was created successfully.

## Scenario 2: Staging & Committing

Created a README file and made the first commit.

```bash
touch README.md
echo "# My First Git Project" > README.md
git status
git add README.md
git commit -m "Add initial README file"
```

Configured Git username and GitHub email settings.

## Scenario 3: Checking Status & History

Practiced identifying modified, staged and untracked files.

```bash
echo "Learning Git step by step." >> README.md
touch notes.txt
touch hello.txt
git add hello.txt
git status
git add .
git commit -m "Update README and add practice files"
```

Explored commit history using different commands.

```bash
git log
git log --oneline
git log --graph --oneline --all
```

## Key Takeaways

- Git tracks project changes.
- The staging area prepares files for commits.
- A commit represents a snapshot of the project.
- Git status displays the current repository state.
- Git log displays the commit history.

## Results

- Initialized a local Git repository.
- Successfully created two commits.
- Practiced staging and committing files.
- Completed Scenarios 1, 2 and 3.

## Status

Completed.

## Practice Repository

https://github.com/CemArdaDoganay/git-practice