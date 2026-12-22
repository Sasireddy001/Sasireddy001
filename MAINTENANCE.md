# Repository Maintenance Guide

This guide provides commands to keep your GitHub repository clean, organized, and up-to-date.

## Daily/Weekly Maintenance

### Check Status
```bash
cd C:\Users\Sasidhar_Mopuru\Personal_G
git status
```

### Pull Latest Changes
```bash
git pull origin main
```

### Commit and Push Changes
```bash
git add .
git commit -m "Your commit message here"
git push origin main
```

## Monthly/Quarterly Maintenance

### Clean Up Local Branches
```bash
# List all branches
git branch -a

# Delete local branches that have been merged
git branch --merged main | grep -v "^\*" | xargs -r git branch -d

# Delete remote branches that no longer exist
git fetch --prune
```

### Check Repository Size
```bash
# Check total repository size
git count-objects -vH

# Check largest files
git rev-list --objects --all | git cat-file --batch-check='%(objecttype) %(objectname) %(objectsize) %(rest)' | sed -n 's/^blob //p' | sort --numeric-sort --key=2 --reverse | head -n 10
```

### Update Dependencies (if applicable)
```bash
# Check for outdated packages (Python)
pip list --outdated

# Check for outdated packages (Node.js)
npm outdated
```

## Git Hygiene

### View Commit History
```bash
# Last 10 commits
git log --oneline -10

# Detailed history with graph
git log --graph --oneline --all --decorate
```

### Undo Mistakes
```bash
# Undo last commit (keep changes)
git reset --soft HEAD~1

# Discard uncommitted changes to a file
git restore README.md

# Discard all uncommitted changes
git restore .
```

### Rebase and Clean History
```bash
# Interactive rebase for last 5 commits (use with caution)
git rebase -i HEAD~5

# Squash commits (combine multiple commits into one)
git rebase -i HEAD~3
```

## Profile Updates

### When to Update README.md
- New certification earned
- Job role change
- New project completed
- LinkedIn profile updated
- Contact information changed

### Quick Update Commands
```bash
# Edit README
notepad README.md

# Stage, commit, and push
git add README.md
git commit -m "Update profile information"
git push origin main
```

## Security Best Practices

### Rotate GitHub Personal Access Token
```bash
# Generate new token from GitHub Settings
# Update local git config with new token
git remote set-url origin https://NEW_TOKEN@github.com/Sasireddy001/Sasireddy001.git
```

### Check for Sensitive Data
```bash
# Search for potential secrets in repository
git log --all --full-history --source -- "**/*secret*" "**/*password*" "**/*key*"
```

## Backup

### Create Full Backup
```bash
# Clone to backup location
git clone --mirror https://github.com/Sasireddy001/Sasireddy001.git C:\Backup\Sasireddy001-backup
```

### Export Repository as ZIP
```bash
# Archive current state
git archive --format=zip --output=../Sasireddy001-backup-$(date +%Y%m%d).zip main
```

## Useful Aliases (Add to ~/.gitconfig)

```ini
[alias]
    st = status
    co = checkout
    br = branch
    ci = commit
    unstage = reset HEAD --
    last = log -1 HEAD
    visual = log --graph --oneline --all --decorate
```

## Quick Reference

| Task | Command |
|------|---------|
| Check status | `git status` |
| Pull changes | `git pull` |
| Push changes | `git push` |
| View history | `git log --oneline` |
| Create branch | `git branch feature-name` |
| Switch branch | `git checkout branch-name` |
| Merge branch | `git merge branch-name` |

---

**Last Updated:** December 22, 2026
