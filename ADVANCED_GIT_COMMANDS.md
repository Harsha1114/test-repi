# Advanced Git Commands Guide

## Overview
This guide covers essential advanced Git commands including `git stash`, `git cherry-pick`, `git revert`, and `git reset` with practical examples for each.

---

## Table of Contents
1. [git stash](#git-stash)
2. [git cherry-pick](#git-cherry-pick)
3. [git revert](#git-revert)
4. [git reset](#git-reset)
5. [Quick Reference](#quick-reference)
6. [Best Practices](#best-practices)

---

## git stash

### Purpose
Temporarily save uncommitted changes without committing them, freeing your working directory for other work.

### Basic Syntax
```bash
git stash
git stash save "descriptive message"
git stash push -m "descriptive message"
```

### Common Examples

#### Save current changes
```bash
git stash
```

#### Save with a descriptive message
```bash
git stash save "work in progress on authentication feature"
# or (newer syntax)
git stash push -m "work in progress on authentication feature"
```

#### View all stashes
```bash
git stash list
```

Output:
```
stash@{0}: WIP on feature-branch: a1b2c3d Add login form
stash@{1}: WIP on main: e4f5g6h Fix database connection
stash@{2}: On develop: i7j8k9l Update API documentation
```

#### Restore stashed changes (removes stash)
```bash
git stash pop
# or specify which stash
git stash pop stash@{0}
```

#### Apply stashed changes (keeps stash)
```bash
git stash apply
# or specific stash
git stash apply stash@{2}
```

#### Delete a stash
```bash
git stash drop stash@{1}
# Delete all stashes
git stash clear
```

### Real-World Scenario
```bash
# You're working on a feature but need to switch branches urgently
$ git status
On branch feature-branch
Changes not staged for commit:
  modified: auth.js
  modified: login.html

$ git stash save "auth feature work"
Saved working directory and index state On feature-branch: auth feature work

$ git checkout main          # Switch to main without losing work
$ git checkout hotfix        # Work on hotfix
$ git commit -m "Fix critical bug"
$ git checkout feature-branch
$ git stash pop              # Restore your changes
```

---

## git cherry-pick

### Purpose
Apply the changes from specific commits to your current branch without merging the entire branch.

### Basic Syntax
```bash
git cherry-pick <commit-hash>
git cherry-pick <commit-hash1> <commit-hash2>
```

### Common Examples

#### Cherry-pick a single commit
```bash
git cherry-pick a1b2c3d
```

#### Cherry-pick multiple non-consecutive commits
```bash
git cherry-pick a1b2c3d e4f5g6h i7j8k9l
```

#### Cherry-pick a range of commits (inclusive)
```bash
# Includes both the first and last commit
git cherry-pick a1b2c3d^..e4f5g6h
```

#### Cherry-pick without automatic commit
```bash
# Allows you to review and edit before committing
git cherry-pick --no-commit a1b2c3d
```

#### Handle conflicts during cherry-pick
```bash
# After resolving conflicts in your editor
git add .
git cherry-pick --continue

# Or abort if you change your mind
git cherry-pick --abort
```

### Real-World Scenario
```bash
# Your team has multiple feature branches
# You need a bug fix from develop but don't want all of develop's changes

$ git log develop --oneline
e4f5g6h Fix: prevent SQL injection in user input
a1b2c3d Add new dashboard feature
z9y8x7w Update dependencies

$ git checkout main
$ git cherry-pick e4f5g6h

# Now main has only the SQL injection fix, not the dashboard feature
$ git log main --oneline
e4f5g6h Fix: prevent SQL injection in user input
d3c2b1a Previous commit on main
```

---

## git revert

### Purpose
Create new commits that undo changes from previous commits, preserving the history. Safe for shared/public branches.

### Basic Syntax
```bash
git revert <commit-hash>
git revert <commit-hash1>..<commit-hash2>
```

### Common Examples

#### Revert a single commit
```bash
git revert a1b2c3d
```
This creates a new commit that undoes all changes from `a1b2c3d`.

#### Revert with a custom message
```bash
git revert -m "Revert: remove broken payment feature" a1b2c3d
```

#### Revert multiple commits
```bash
git revert a1b2c3d..e4f5g6h
```
Creates separate commits for each reverted commit.

#### Revert without automatic commit
```bash
# Allows you to stage multiple reverts before committing
git revert --no-commit a1b2c3d
# Make more changes...
git revert --no-commit e4f5g6h
git commit -m "Revert multiple broken features"
```

#### Handle conflicts during revert
```bash
# Resolve conflicts in your editor
git add .
git revert --continue

# Or abort the revert
git revert --abort
```

### Comparison: git revert vs git reset

```bash
# Initial history
A -> B -> C

# Using git revert (SAFE - creates new commits)
git revert C
# Result: A -> B -> C -> C' (where C' undoes C)
# Changes are visible in history

# Using git reset (DESTRUCTIVE - rewrites history)
git reset --hard B
# Result: A -> B (C is gone, not in history)
# Only use on local branches!
```

### Real-World Scenario
```bash
# A feature was merged to production but is causing issues
$ git log main --oneline
e4f5g6h Merge: payment processing feature
a1b2c3d Update database schema
z9y8x7w Previous stable release

# Safely undo the problematic feature
$ git revert e4f5g6h

# Creates: e4f5g6h -> Revert "payment processing feature"
# The feature code is gone but the revert commit shows what happened
# Everyone can see the history of what was reverted and why
```

---

## git reset

### Purpose
Move the HEAD pointer and modify the staging area or working directory. Use with caution on shared branches.

### Basic Syntax
```bash
git reset [--soft | --mixed | --hard] [<commit>]
```

### Three Reset Modes

#### 1. Soft Reset (--soft)
Moves HEAD back but keeps changes staged.
```bash
git reset --soft HEAD~1
```
Good for amending commits.

#### 2. Mixed Reset (--mixed, default)
Moves HEAD back and unstages changes, but keeps them in working directory.
```bash
git reset HEAD~1
# or explicitly
git reset --mixed HEAD~1
```

#### 3. Hard Reset (--hard)
Moves HEAD back and **discards all changes**. Destructive!
```bash
git reset --hard HEAD~1
```

### Common Examples

#### Undo last commit, keep changes staged
```bash
git reset --soft HEAD~1
# Useful for fixing a commit message or adding more changes
```

#### Undo last commit, keep changes unstaged
```bash
git reset HEAD~1
# Changes remain in working directory but are unstaged
```

#### Discard last 3 commits and all their changes
```bash
git reset --hard HEAD~3
```

#### Reset to a specific commit
```bash
git reset --hard a1b2c3d
# All changes after a1b2c3d are discarded
```

#### Unstage a file (doesn't affect working directory)
```bash
git reset HEAD <filename>
# File remains modified but is no longer staged
```

#### Recover deleted commits using reflog
```bash
# List all operations
git reflog

# Output:
# a1b2c3d HEAD@{0}: reset: moving to HEAD~3
# e4f5g6h HEAD@{1}: commit: Add new feature
# i7j8k9l HEAD@{2}: commit: Fix bug

# Recover the deleted commits
git reset --hard e4f5g6h
```

### Real-World Scenarios

#### Scenario 1: Amend a commit with more changes
```bash
# You committed but want to add more changes to it
$ git log --oneline
a1b2c3d Add authentication module

$ git reset --soft HEAD~1
# Now changes are staged again
$ echo "new feature" >> auth.js
$ git add auth.js
$ git commit -m "Add authentication module with new feature"
```

#### Scenario 2: Accidentally committed to wrong branch
```bash
# You were on main but committed to develop
$ git reset --hard HEAD~1  # Undo the commit on develop
$ git checkout main
$ git cherry-pick <commit-hash>  # Apply to correct branch
```

#### Scenario 3: Clean up before pushing
```bash
# You made several local commits you want to squash
$ git log --oneline
a1b2c3d WIP: fix formatting
b2c3d4e WIP: add validation
c3d4e5f Complete feature implementation

$ git reset --soft b2c3d4e
# All changes since b2c3d4e are staged
$ git commit -m "Implement complete feature"
# Now you have one clean commit instead of three
```

---

## Quick Reference

### Summary Table

| Command | Effect | Safety | Use Case |
|---------|--------|--------|----------|
| `git stash` | Save work temporarily | Very Safe | Context switching, urgent tasks |
| `git cherry-pick <hash>` | Copy commit to current branch | Safe | Selective feature integration |
| `git revert <hash>` | Undo with new commit | Safe for shared branches | Public branch fixes |
| `git reset --soft HEAD~1` | Undo commit, keep staged | Medium | Amending commits |
| `git reset --mixed HEAD~1` | Undo commit, unstage changes | Medium | Reorganizing commits |
| `git reset --hard HEAD~1` | Undo commit, discard changes | DANGEROUS | Local branch cleanup only |

### One-Liners

```bash
# Stash and pop
git stash && git checkout other-branch && git stash pop

# Cherry-pick without committing
git cherry-pick --no-commit a1b2c3d

# Revert last commit
git revert HEAD

# Undo last commit and re-edit
git reset --soft HEAD~1 && git commit --amend

# Discard all local changes
git reset --hard HEAD

# List recent operations
git reflog
```

---

## Best Practices

### ✅ DO:
- Use `git stash` when you need to temporarily save work
- Use `git cherry-pick` for selective commits from other branches
- Use `git revert` on shared/public branches to maintain history
- Use `git reset --soft` to amend commits locally
- Always use `git reflog` if you make a mistake
- Test destructive operations on a test branch first
- Communicate with your team before reverting shared commits

### ❌ DON'T:
- Never use `git reset --hard` on shared branches
- Don't cherry-pick merge commits (use `git cherry-pick -m`)
- Don't revert commits that others depend on without discussion
- Don't use `git reset` if you don't understand what you're doing
- Never assume `git reflog` will save you forever (it has limits)
- Don't mix `git revert` and `git reset` in the same workflow

---

## Troubleshooting

### "I accidentally used reset --hard, can I recover?"
```bash
git reflog                  # Find your commit
git reset --hard <hash>     # Restore it
```

### "Cherry-pick created conflicts, what do I do?"
```bash
# Fix the conflicts in your editor
git add .
git cherry-pick --continue
# Or abort
git cherry-pick --abort
```

### "I reverted the wrong commit"
```bash
git revert HEAD             # Revert the revert!
# Or use reflog to go back
git reflog
git reset --hard <hash>
```

---

## Additional Resources

- [Git Official Documentation](https://git-scm.com/doc)
- [Git Stash Tutorial](https://git-scm.com/book/en/v2/Git-Tools-Stashing-and-Cleaning)
- [Interactive Rebase Guide](https://git-scm.com/book/en/v2/Git-Tools-Rewriting-History)

---

**Last Updated**: August 2026
**Difficulty Level**: Advanced
