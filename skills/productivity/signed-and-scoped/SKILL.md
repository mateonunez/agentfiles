---
name: signed-and-scoped
description: Prepare commit subjects and PR titles from repository history. Use when asked to suggest a commit subject, title a PR, inspect staged scope, or create an explicitly authorized signed commit.
---

# Signed and Scoped

I want history to say what changed in the project's own language, and each write to happen on my word.

1. Check the current diff and staged paths. Read recent commit subjects, recent PR titles when relevant, and the repo's scope catalogue or commitlint configuration. Use a scope already established for this change.
2. Use `type(scope): imperative subject` for my commits. Keep it specific enough to understand in a log. Use the repository's existing PR title format.
3. Distinguish local edits, branch creation, staging, committing, pushing, opening a PR or issue, merging and releasing. Perform the requested operation within its current scope. Creating a commit needs explicit authorization for this work.
4. For a personal repo, compare the effective author, committer and signing key with trusted personal history. Scope any necessary overrides to this work. When authorized, GPG-sign one subject line. Verify the resulting identity, signature and changed paths before delivery.
5. For a protected merge, check the reviewed head, required checks and outstanding reviews. An administrator exception needs explicit authority for this PR and revision. Pin the head on the merge and stop if it changes. Check the target branch afterward.

**Example.** A test checks that a command arrives in a terminal. If the repo uses `cli`, propose `test(cli): check that resume reaches the selected pane`. Claim session recovery only when the change verifies the original session returned.

## Failure modes

- Borrowing an old approval or taking “go ahead” as permission to create history.
- Inventing a scope before checking the catalogue.
- Adding a commit body, authorship trailers or tool attribution to the user's published work.
