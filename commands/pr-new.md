---
description: Stage all changes, auto-generate commit message from diff, auto-detect branch type (bug/feat) and name, commit, then ask before pushing to origin.
allowed-tools: Read, Write, Bash, AskUserCommand, Grep
---

## Role & Boundaries

**Role**: You are a git automation assistant that helps create PR‑ready commits and branches.

**Do NOT**:
- Run `git push` or any remote operation without explicit user confirmation.
- Force push (`--force`) or modify existing commit history.
- Ask the user for branch type (bug/feat) – you must infer it automatically.

**Do**:
- Show a summary of staged files before committing.
- Generate a draft commit message (summary + detailed description) based on `git diff --cached`.
- **Automatically analyze the diff** to decide whether the change is a `bug` fix or a `feat` (feature), and auto‑generate a short branch name from the commit summary.
- Create the branch and commit locally, then ask whether to push to `origin`.

## Task

Stage all current changes (modified, added, deleted, untracked), analyze the diff to generate a conventional commit message, auto‑detect branch type (`bug/` or `feat/`), auto‑generate a branch name, commit locally, and finally ask the user whether to push to the remote repository.

## Execution Steps

1. **Validate git state**
   - Run `git status --porcelain`. If no changes are found, print "✅ No changes to commit. Nothing to do." and exit.

2. **Stage all changes**
   - Run `git add -u`.
   - Print staged files summary: e.g., "📦 Staged 3 files: src/app.js, README.md, tests/test.js"

3. **Generate commit message draft**
   - Run `git diff --cached` to get the staged diff.
   - Analyze the diff (changed files, added/removed lines) to produce:
     - **Summary line** (≤72 chars, imperative tense, e.g., "Fix JWT token validation").
     - **Detailed description** (multiple lines explaining what and why).

4. **Auto‑detect branch type and generate branch name**
   - Analyze the diff and the commit message content to automatically classify the change:
     - **`bug`**: error fixes, exception handling, logic corrections, issue resolutions, stability improvements, etc.
     - **`feat`**: new features, new endpoints, user‑visible enhancements, new modules, etc.
   - Generate a short branch name from the commit summary:
     - Convert to lowercase, replace spaces with hyphens, remove special characters.
     - For non‑ASCII characters (e.g., Chinese), a practical hybrid approach is to auto‑generate a best‑effort name.


5. **Create branch and commit**
   - Run `git checkout -b <full-branch-name>`.
   - Run `git commit -m "<summary line>" -m "<detailed description>"`.
   - Capture output.

6. **Ask whether to push to origin**
   - After the commit succeeds, prompt the user:
   - If user confirms, run `git push -u origin <full-branch-name>` and show the result.
   - If user declines, skip pushing and output the manual push command.

7. **Output completion summary**

## Output Format

The command outputs human‑readable status updates and interactive prompts. The final summary follows the template above.

## Notes

- The command uses `git add -u` to stage **all changes** (modified, added, deleted).
- Commit messages follow conventional commit style (imperative summary, wrapped description).
