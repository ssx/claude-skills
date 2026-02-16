# Git Commit and Push

Automatically stage all changes, create a detailed commit message, and push to the remote repository.

## Instructions

1. Run `git status` to see all changed files
2. Run `git diff` to understand what was changed
3. Stage all relevant changes with `git add` (exclude temporary/generated files if appropriate)
4. Create a detailed commit message that:
   - Uses Conventional Commits format (https://www.conventionalcommits.org)
   - Subject line: `<type>(<scope>): <description>` (50 chars or less)
   - Types: feat, fix, docs, style, refactor, perf, test, chore, ci, build
   - Scope is optional but recommended (e.g., `feat(api):`, `fix(ui):`)
   - Body explains WHAT changed and WHY
5. Commit and push without asking for confirmation

Do NOT ask for user confirmation at any step. Execute the full git add, commit, and push workflow autonomously.
