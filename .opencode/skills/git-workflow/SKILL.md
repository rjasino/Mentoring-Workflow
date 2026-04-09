# Git Workflow Skill

## Description
Manage code changes efficiently using version control, following team standards for branching, commits, and merging.

## Principles
1. **Traceability**: Every change should be linked to a task or issue.
2. **Clean History**: Use rebasing and squashing where appropriate to keep the main branch history readable.
3. **Atomic Commits**: Each commit should do one thing and do it completely.
4. **Collision Avoidance**: Sync frequently to avoid large merge conflicts.

## Standard Workflow
1. **Pull**: Ensure local `main` is up to date.
2. **Branch**: Create a descriptive feature branch (e.g., `feat/add-user-auth`).
3. **Commit**: Make small, logical commits with clear messages.
4. **Push**: Upload your branch to the remote repository.
5. **PR/MR**: Create a Pull Request for review.
6. **Merge**: Once approved and tests pass, merge into the main branch.

## Branching Strategy
- **main/master**: Production-ready code.
- **develop**: Pre-production integration branch (optional).
- **feat/* or feature/***: New features.
- **fix/* or bugfix/***: Bug fixes.
- **chore/* or refactor/***: Non-functional changes.

## Best Practices
- **Commit Messages**: Use the Imperative mood ("Add feature" not "Added feature").
- **Never Push to Main Directly**: Always use PRs for review and CI validation.
- **Squash on Merge**: Combine small commits into a single cohesive unit for the main history.
- **Cleanup**: Delete branches after they have been merged.
