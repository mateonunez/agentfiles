---
name: review-a-repository
description: Assess an open source project from first use through maintenance. Use when reviewing a repository’s README and onboarding, mapping a portfolio or weighing upkeep, handoff and archival. Route a bounded patch to review-the-diff.
---

# Review a Repository

Can a stranger get one useful result, tell whether it worked and find help when it fails?

## One repository

1. Establish the owner, audience, default branch and revision. Read local instructions. Distinguish the published release, current source and any local edits. Respect the project's language, visual system, license and credit.
2. Follow the first link or command from the README in an isolated environment when safe. Check prerequisites, what gets written or sent, the expected result and one likely failure. Never run untrusted setup merely to complete an audit. Name the first point you could only inspect.
3. Match claims to the current source, tests and release. Look for useful alt text, readable examples, public-safe fixtures, a supported version, a route for reporting problems privately and a way to contribute. Prioritize a specific blocker over extra badges or boilerplate.
4. Return the first broken promise, a reproducible observation and the smallest change that would resolve it. If edits are requested, exercise that same path again. Check the rendered entry point with and without its media. A profile link should land on the promised example, including its heading or anchor.

**Example.** A README advertises a skill added only in a local checkout. Give the local path and a verifiable result there. Keep the published install example on a skill that exists upstream.

For ongoing work, interrupt a safe example and follow the documented return path. Check which choices a user must repeat and whether a second attempt can overwrite their work. For a one-off library call, a small consumer example usually suffices.

When contributing upstream, check the maintainer's stated direction first. For a migration, use the existing discussion to map what remains and suggest independently reviewable changes. A closed proposal may still document a useful reproduction. Verify what landed before crediting a fix.

## A portfolio

- State owner, visibility, time and exclusions. Page through the inventory and reconcile totals. Keep forks, archives, profile repositories and active originals distinct. Use default-branch history and releases. A push to another branch can make old code look recent.
- Separate issues from pull requests. Check actual package ownership, consumers, links, deployments, unresolved reports and maintenance commitments. Date download windows and allow for automation. Treat missing data as unknown.
- For forks, inspect the parent and all branch tips, open contributions, tags and downstream references before proposing retirement. Record absent parents, diverged history or limited visibility as unresolved. A commit ahead may already have landed by squash.
- For each item give a proposed action, evidence, uncertainty and next check. Options include keep, improve, hand off, investigate retirement or leave archived. Age and star count alone settle none of them.

**Example.** An old plugin still sees package traffic and has open reports. Verify compatibility and document a migration path before considering retirement. A fork that is behind upstream on its default branch may still carry a patch elsewhere.

Keep a census read-only. Before any separately requested lifecycle change, verify the exact target and current state, preserve unique work, identify affected users and document recovery limits. Archiving, package deprecation, transfer and deletion each need their own scope. Recheck the resulting state after an authorized change.
