# Day 7 – Stashing & Tagging Releases

## Learning Objectives

- Temporarily save uncommitted changes.
- Switch branches without losing work in progress.
- Restore stashed changes.
- Understand Git tags and software versioning.
- Publish tags to a remote repository.

## Scenario 15: Stashing Changes

- Modified README.md without creating a commit.
- Temporarily saved changes using Git stash.
- Verified a clean working directory.
- Switched to the main branch.
- Returned to the original practice branch.
- Successfully restored the saved changes using stash pop.

### Commands Practiced

- `git stash push -m "Unfinished feature"`
- `git stash list`
- `git switch main`
- `git switch practice-stash`
- `git stash pop`

## Scenario 16: Tagging Releases

- Created a lightweight tag named v1.0.0.
- Created an annotated tag named v1.0.1.
- Added release information to the annotated tag.
- Successfully pushed both tags to GitHub.
- Verified local and remote tags.

### Commands Practiced

- `git tag v1.0.0`
- `git show v1.0.0`
- `git push origin v1.0.0`
- `git tag -a v1.0.1 -m "Git practice release"`
- `git push origin v1.0.1`
- `git tag -n`
- `git ls-remote --tags origin`

## Key Takeaways

- Stash temporarily stores uncommitted changes.
- Stash pop restores changes and removes the stash entry on success.
- Tags identify specific points in commit history.
- Annotated tags contain additional metadata.
- Semantic versioning uses MAJOR.MINOR.PATCH numbering.

## Status

Completed.

## Practice Repository

https://github.com/CemArdaDoganay/git-practice

## Published Tags

https://github.com/CemArdaDoganay/git-practice/tags