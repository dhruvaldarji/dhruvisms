# Repository rules

## Before you open a PR

- **Commit, branch, and PR metadata.** Use a Conventional Commit such as `docs(content): document merge checks` with a `Refs: AET-3675` footer. Check with `git log origin/main..HEAD --format=%B`. Use `<type>/AET-<n>-<slug>`, a title of `<type>(<scope>): <summary> (AET-<n>)`, and an exact standalone `Refs: AET-<n>` body line. Types are `feat`, `fix`, `chore`, `docs`, `spec`, and `test`. A passing example is `docs/AET-3675-document-merge-checks`, `docs(content): document merge checks (AET-3675)`, and `Refs: AET-3675`. Check locally with `git branch --show-current` and compare the proposed title and body to this example.
- **Documentation checks.** Run `git diff --check origin/main...HEAD` and review Markdown links and rendering in the PR preview. A passing change has no whitespace errors and all edited links resolve.
- **Review threads.** Reply to each review thread with the fix commit, linked follow-up, or reason for rejection. Resolve the threads and batch fixes into one push. Check the PR conversation for zero unresolved threads and use `gh pr checks` to confirm CI results.
