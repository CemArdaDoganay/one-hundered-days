# Day 5 – Cloning & Recovery

## Learning Objectives

- Clone an existing Git repository.
- Explore repository history and remote connections.
- Understand different Git reset modes.
- Safely undo changes using Git revert.

## Scenario 11: Cloning a Repository

- Cloned the git-practice repository into a separate directory.
- Inspected downloaded files and commit history.
- Verified automatically configured remote connections.
- Examined local and remote-tracking branches.

### Commands Practiced

- `git clone`
- `git remote -v`
- `git branch -a`
- `git log --oneline --graph --all`

## Scenario 12: Undoing Changes

Created a separate practice branch to experiment with recovery operations without affecting the main branch.

- Removed a file from the staging area.
- Practiced soft, mixed, and hard reset.
- Created an intentionally incorrect commit.
- Reverted the incorrect commit.
- Verified that revert preserved commit history.

### Commands Practiced

- `git reset HEAD -- undo-test.txt`
- `git reset --soft HEAD~1`
- `git reset --mixed HEAD`
- `git reset --hard HEAD~1`
- `git revert HEAD --no-edit`

## Key Takeaways

- Clone creates a local copy of a remote repository.
- Soft reset preserves staged changes.
- Mixed reset preserves working directory changes.
- Hard reset can discard tracked file changes.
- Revert creates a new commit that reverses previous changes.
- Revert is generally safer for shared commit history.

## Status

Completed.

## Practice Repository

https://github.com/CemArdaDoganay/git-practice
