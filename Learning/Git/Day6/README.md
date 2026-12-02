# Day 6 – Interactive Rebase & Cherry-Picking

## Learning Objectives

- Understand interactive rebase.
- Combine multiple commits using squash.
- Understand commit history rewriting.
- Transfer individual commits between branches.

## Scenario 13: Interactive Rebase

Created a dedicated practice branch and generated three separate commits representing login feature development.

- Created the login page.
- Added the login button.
- Added login validation.
- Started an interactive rebase session.
- Successfully combined three commits into one using squash.

### Commands Practiced

- `git switch -c practice-rebase`
- `git rebase -i HEAD~3`
- `git log --oneline`

### Interactive Rebase Concepts

- Pick
- Reword
- Edit
- Squash
- Fixup
- Drop

## Scenario 14: Cherry-Picking

Created separate source and target branches to practice selective commit integration.

- Created payment, security, and notification commits.
- Identified the security fix commit.
- Applied only the security fix to the target branch.
- Verified that unrelated changes were not transferred.

### Commands Practiced

- `git switch -c practice-cherry-source`
- `git switch -c practice-cherry-target`
- `git cherry-pick 7edbce9`
- `git log --oneline`
- `git status`

## Key Takeaways

- Interactive rebase can rewrite commit history.
- Squash combines multiple commits into one.
- Cherry-pick applies selected commit changes without merging an entire branch.
- History rewriting should be handled carefully on shared branches.

## Status

Squash and cherry-pick completed. Reword practice pending verification.

## Practice Repository

https://github.com/CemArdaDoganay/git-practice

Advanced exercises were performed in a separate local clone.