---
name: commit
description: Create a signed git commit with automatic semver tagging following STYLE.md conventions
---

# /commit — Create a Git Commit

Stage changes, create a commit following STYLE.md conventions, and tag with a semver version.

## Instructions

The user wants to create a git commit. Follow the commit message format from `~/.gemini/STYLE.md` exactly.

### Commit Message Format

```text
<type>[!]: <subject>
```

**Single line only.** No body, no footer. Lowercase, imperative mood, no trailing period. Append `!` after the type for breaking changes.

**Types:** `feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `chore`, `ci`, `revert`

### Process

1. Gather current state:

```bash
git status -s
```

```bash
git diff --cached --stat
```

```bash
git log --oneline --decorate -5
```

2. Review the output to understand the changes
3. If nothing is staged, stage the relevant files (prefer explicit filenames over `git add .`)
4. Draft a commit message:
   - Choose the correct type based on the nature of the change
   - Write a concise subject in imperative mood (e.g., "add X", "fix Y", "remove Z")
   - Append `!` after the type if the change is breaking (e.g., `feat!: remove legacy API`)
   - Keep the entire message under 72 characters
5. Create the commit:

```bash
git commit -S -m "<type>[!]: <subject>"
```

6. Show the result with `git log --oneline -1`
7. Determine the version bump from the commit message:
   - Type has `!` suffix → **MAJOR** (reset minor and patch to 0)
   - Type is `feat` → **MINOR** (reset patch to 0)
   - All other types → **PATCH**
8. Read the latest tag (default `v0.0.0`):

```bash
git describe --tags --abbrev=0 2>/dev/null || echo "v0.0.0"
```

9. Increment the appropriate version component
10. Create a signed, annotated tag:

```bash
git tag -s -a vX.Y.Z -m "<type>[!]: <subject>"
```

11. Show the tagged result: `git log --oneline -1 --decorate`

### Arguments

The user may provide:
- A commit message directly (use it as-is if it follows the format)
- A description of changes (derive the proper commit message)
- `--amend` — amend the previous commit instead of creating a new one
- `--no-tag` — skip version tagging for this commit
- No arguments — analyze staged/unstaged changes and draft the message

### Rules

- **Never** add a message body (second paragraph)
- **Never** use a period at the end of the subject
- **Never** commit `.env`, `*.key`, `*.pem`, or other secrets
- Prefer staging specific files over `git add -A`
- If pre-commit hooks fail, fix the issue and create a **new** commit (do not amend)
