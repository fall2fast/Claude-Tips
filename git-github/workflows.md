# Git & GitHub Workflow

My personal reference for common Git operations and GitHub workflows.

## Daily Workflow

### The Basic Cycle
```bash
# 1. Check what's changed
git status

# 2. Stage your changes
git add .                  # stage all changes
git add filename.md        # stage specific file

# 3. Commit with a message
git commit -m "Add prompting tips file"

# 4. Push to GitHub
git push
```

## In VS Code (Even Easier!)

1. **Source Control panel** (left sidebar, branch icon)
2. See your changed files listed
3. Click **+** next to files (or + next to "Changes" for all)
4. Type commit message in text box
5. Click **✓ Commit**
6. Click **Sync Changes** or **Push**

## Common Commands

### Getting Started
```bash
# Clone a repository
git clone https://github.com/username/repo-name.git

# Create a new repository locally
git init
```

### Checking Status
```bash
# See what's changed
git status

# See commit history
git log --oneline
```

### Saving Work
```bash
# Stage specific files
git add file1.md file2.md

# Stage all changes
git add .

# Commit staged changes
git commit -m "Descriptive message here"

# Push to GitHub
git push
```

### Undoing Things
```bash
# Unstage a file (but keep changes)
git reset filename.md

# Discard changes to a file (careful!)
git checkout -- filename.md

# Undo last commit (keep changes)
git reset --soft HEAD~1
```

## Good Commit Messages

### Format
```
Short summary (50 chars or less)

More detailed explanation if needed. Explain what and why,
not how. Wrap at 72 characters.
```

### Examples
✅ Good:
- "Add Python tips for list comprehensions"
- "Fix typo in Git workflow guide"
- "Update README with new folder structure"

❌ Avoid:
- "Update"
- "Fix stuff"
- "asdfgh"

## Branches (For Later)

When I'm ready to learn about branches:
```bash
# Create new branch
git branch feature-name

# Switch to branch
git checkout feature-name

# Create and switch in one command
git checkout -b feature-name

# Merge branch into main
git checkout main
git merge feature-name
```

## Troubleshooting

### "Nothing to commit"
- You haven't made any changes, or
- You forgot to save your files

### "Permission denied"
- GitHub authentication issue
- Check VS Code is logged into GitHub

### "Merge conflict"
- Two different changes to the same line
- Edit the file, choose which version to keep
- Stage and commit the resolved file

## Tips I've Learned

- Commit often (better to have many small commits)
- Write clear commit messages (future me will thank me)
- Pull before you push if working from multiple places
- Don't commit sensitive info (passwords, API keys)

## Resources

- [GitHub's Git Cheat Sheet](https://education.github.com/git-cheat-sheet-education.pdf)
- VS Code has built-in Git support (easiest for beginners!)

---

*Updated as I learn more Git workflows*
