# dhruvisms

This repository holds the Markdown source for a collection of short essays and aphorisms.

Read [CONTRIBUTING.md](CONTRIBUTING.md) before your first commit in a session.
Reviewers use [REVIEW.md](REVIEW.md).

## Commands

- Check the change with `git diff --check origin/main...HEAD` and review edited Markdown links and rendering.
- Before pushing, check the proposed PR with `bun scripts/pr-check.ts`. The contributor guide shows the arguments.

## Hard rules

- Work from a Paperclip task and read the governing spec first. Start with The linked Paperclip task.
- Change `main` through a pull request. Agents may edit `.github/workflows/` through a pull request.
- Keep secrets and personal data out of git. Use the repo’s existing secret configuration.
- Use the repository’s release path. Deployment belongs to the operator or its release automation.
- Preserve the author’s wording unless the task calls for editing it.
