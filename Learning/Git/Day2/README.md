# Day 2 – Gitignore & Branching

## Learning Objectives

- Understand how to ignore unnecessary files.
- Configure a .gitignore file.
- Understand Git branches.
- Create and switch between branches.
- Practice independent feature development.

## Scenario 4: Ignoring Files

Created sample files and directories to practice Git ignore rules.

```bash
touch debug.log
touch .env
mkdir -p build
touch build/output.txt
touch .gitignore
```

Configured the .gitignore file.

```gitignore
*.log
.env
build/
.DS_Store
```

Verified that ignored files were excluded from Git tracking.

```bash
git status
git status --ignored
git add .gitignore
git commit -m "Add gitignore rules"
```

## Git Foundations Checkpoint

Completed the Git Foundations assessment on
MasterFabric Academy.

Reviewed repository initialization, staging,
committing, commit history and ignore rules.

## Scenario 5: Branching

Created a new feature branch.

```bash
git branch
git branch feature-login
git switch feature-login
```

Created a sample login feature and committed
the changes on the feature branch.

```bash
echo "Login feature implementation" > login.txt
git add login.txt
git commit -m "Add login feature"
git log --graph --oneline --all
```

Switched back to the main branch and verified
that the login feature was isolated.

```bash
ls
git switch main
ls
```

## Key Takeaways

- .gitignore prevents unwanted untracked files
  from being added to Git.
- Sensitive configuration files should not be
  committed.
- Branches allow independent development.
- Git switch changes the active branch.
- New features can be developed without
  affecting the main branch.

## Results

- Successfully configured Git ignore rules.
- Completed the Git Foundations Checkpoint.
- Created and tested a feature branch.
- Completed Scenarios 4 and 5.

## Status

Completed.

## Practice Repository

https://github.com/CemArdaDoganay/git-practice