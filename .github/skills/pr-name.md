# Git Pull Request Name Skill

## Goal

This skill generates a clear pull request title and description from the change context, using Conventional Commits-style clarity and structure.

## Scope

Use this skill to create PR titles and descriptions for feature work, bug fixes, documentation updates, refactors, and maintenance changes.

## Process

1. Read the change summary and identify the main purpose of the PR.
2. Determine the best Conventional Commit-style title for the PR.
3. Create a concise PR title with an imperative verb and a short summary.
4. Build a structured PR description with summary, what changed, why it changed, and how to test.
5. Generate a timestamped markdown file under `github/PR` with the title and description.
6. Prefer clarity for reviewers and avoid including implementation details in the title.

## Rules

- Generate PR titles that are short, descriptive, and actionable.
- Use Conventional Commit intent when appropriate (`feat`, `fix`, `docs`, `refactor`, `chore`, etc.).
- Keep the PR description focused on the change, motivation, and validation steps.
- Do not include raw code or long diffs in the title.
- When possible, use a title and description that could be copy-pasted directly into GitHub/GitLab PR UI.

## Output Format

- PR title format:
  - `<type>(<scope>): <short summary>` when Conventional Commit style fits.
  - Otherwise use a short imperative title like `Add user signup validation`.
  - Keep titles under 72 characters when possible.

- PR description structure:
  1. Summary: one to two sentences explaining the change.
  2. What changed: key additions, updates, or removals.
  3. Why it changed: motivation or problem solved.
  4. How to test: manual or automated verification steps.

- Save the generated title and description inside a timestamped markdown file in `github/PR`, e.g. `.github/PR/2026-05-28_14-30-00.md`.
- If the change is minor, the description may be shorter, but still include motivation and testing.

## Example

### Git commands

```bash
git diff
git add src/app.py
git commit -m "feat(app): add health check endpoint"
git push origin feature/add-health-check
```

### PR description

Title:

`feat(app): add health check endpoint`

Body:

- Summary: add a health check endpoint to validate the service.
- What changed: Adds the `/health` route, unit tests, and minimal documentation.
- Why it changed: Enables monitoring and automatic verification of the service.
- How to test: Run `pytest` and access `GET /health` locally.
