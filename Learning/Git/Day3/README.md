# Day 3 – Merging, Merge Conflicts & Remote Repositories

## Learning Objectives

- Understand Git merging strategies.
- Merge feature branches into the main branch.
- Identify and resolve merge conflicts.
- Connect a local repository to GitHub.
- Understand remote repository connections.

## Scenario 6: Merging

Merged the feature-login branch into the main branch.

```bash
git checkout main
git merge --no-ff feature-login -m "Merge login feature into main"
ls
git log --graph --oneline --all
git status
```

Practiced non-fast-forward merging and verified
that login.txt was integrated into the main branch.

## Scenario 7: Resolving Merge Conflicts

Created a new feature branch and modified login.txt.

```bash
git switch -c feature-security
echo "Login with username" > login.txt
git add login.txt
git commit -m "Add username login"
```

Made a conflicting change on the main branch.

```bash
git switch main
echo "Login with email" > login.txt
git add login.txt
git commit -m "Add email login"
```

Intentionally created a merge conflict.

```bash
git merge feature-security
git status
cat login.txt
```

Manually resolved the conflict using nano.

```bash
nano login.txt
```

Final resolved content:

```text
Login with email
Login with username
```

Completed the merge and verified the result.

```bash
git add login.txt
git commit -m "Resolve login merge conflict"
git status
git log --graph --oneline --all
cat login.txt
```

## Scenario 8: Connecting to a Remote

Created a GitHub repository and connected
the local practice repository.

```bash
git remote add origin https://github.com/CemArdaDoganay/git-practice.git
git remote -v
```

Verified the configured fetch and push URLs.

## Key Takeaways

- Git merge combines changes from different branches.
- Non-fast-forward merging creates a merge commit.
- Merge conflicts occur when changes cannot be
  combined automatically.
- Conflicts can be resolved manually.
- Git add marks conflicting files as resolved.
- Git commit completes the merge.
- Remote repositories enable collaboration.
- Origin is an alias for a remote repository.

## Results

- Successfully merged feature branches.
- Created and resolved a merge conflict.
- Configured a GitHub remote repository.
- Completed Scenarios 6, 7 and 8.

## Practice Repository Statistics

- 8 commits
- 3 branches
- 2 merge commits
- 1 resolved merge conflict
- 1 configured remote repository

## Status

Completed.

## Practice Repository

https://github.com/CemArdaDoganay/git-practice