# Mateo Nunez’s Agent Skills

I keep these skills for the moments when I need an agent to show its work. Show me the interaction. Tell me which revision passed. Leave me one check I can pick up later.

Each skill is a Markdown playbook for Codex or Claude Code. Start with one that fits the work in front of you.

[Try one](#try-one) · [Browse all 18 skills](#reference) · [Watch the launch film](#launch-film) · [Releases](https://github.com/mateonunez/skills/releases)

## Try one

```sh
npx skills add mateonunez/skills --skill review-the-diff -a codex -a claude-code
```

Open a new agent session in the checkout you want reviewed. Give it a task and the PR number or revision.

> Use `review-the-diff` on this PR. Follow the changed paths to their callers. If a capture or test result would help me decide, draft a short artifact with the observed result, the revision and the next check.

Use [`show-the-work`](./skills/productivity/show-the-work/SKILL.md) when a visual would help. Take the type, color and spacing from the project or an approved reference. Publish evidence to an existing PR when authorized, then check the artifact and its associated commit.

## What this looks like

| I want to know… | Skill | Example |
| --- | --- | --- |
| Did the same session come back after the host died? | `review-the-diff` and `show-the-work` | [Pitwall’s PR artifact](https://github.com/mateonunez/pitwall/pull/42/artifacts/2) shows the terminal before exit, the saved session and the resumed terminal. It names the synthetic fixture and the physical device check still to run. |
| Did a model change improve the answers or just finish sooner? | `compare-like-for-like` | [Qwentum’s paired results](https://github.com/mateonunez/qwentum#did-the-model-fix-a-mistake-or-finally-finish) compare the same questions and show which answers became correct, wrong or unfinished. |
| What did the Mac preview actually ship? | `prove-the-release` | [Still’s preview release](https://github.com/mateonunez/still/releases/tag/v0.1.0-preview.2) gives the build, checksum and known limits. |

## Install and update

- List available skills with `npx skills add mateonunez/skills --list`.
- Omit `--skill` to choose from the catalog. Add `-g` to install for your user account.
- Update an installed skill with `npx skills update review-the-diff`. Open a new agent session to load the updated instructions. [CLI reference](https://github.com/vercel-labs/skills/blob/main/docs/commands.md)
- Invoke the two [personal setup skills](#my-setup) by name in Codex or Claude Code.

<details>
<summary>Link a local checkout</summary>

Run `./scripts/list-skills.sh` to inspect the catalog. Use `./scripts/link-skills.sh "$HOME/.agents/skills"` for Codex or `./scripts/link-skills.sh` for Claude Code. The linker reports conflicts before creating links.

</details>

## Reference

### Build and verify

- [`from-brief-to-build`](./skills/engineering/from-brief-to-build/SKILL.md) — Take a feature from its brief to the real path people will use.
- [`find-the-fault`](./skills/engineering/find-the-fault/SKILL.md) — Reproduce the failure, find the cause and verify the same path.
- [`review-the-diff`](./skills/engineering/review-the-diff/SKILL.md) — Trace the diff to its callers and decide which evidence belongs in a PR artifact.
- [`prove-the-release`](./skills/engineering/prove-the-release/SKILL.md) — Tie release claims to the source, artifact, channel and runtime you checked.
- [`compare-like-for-like`](./skills/engineering/compare-like-for-like/SKILL.md) — Compare quality, time and cost under the same conditions.
- [`command-line-craft`](./skills/engineering/command-line-craft/SKILL.md) — Make commands predictable for operators, scripts and agents.
- [`typescript-house-style`](./skills/engineering/typescript-house-style/SKILL.md) — Follow the TypeScript conventions an opted-in repo actually uses.

### Work with agents

- [`signed-and-scoped`](./skills/productivity/signed-and-scoped/SKILL.md) — Use the repository's language and sign explicitly authorized commits.
- [`ready-to-resume`](./skills/productivity/ready-to-resume/SKILL.md) — Leave a verified checkpoint and one actionable next step.
- [`work-the-lane`](./skills/productivity/work-the-lane/SKILL.md) — Coordinate agents through the exact lane, checkout and receipt.
- [`show-the-work`](./skills/productivity/show-the-work/SKILL.md) — Show observed behavior with a capture, diagram or chart styled for the project.
- [`distill-what-worked`](./skills/productivity/distill-what-worked/SKILL.md) — Put each verified lesson where it will change the next run.

### Design and interaction

- [`prototype-to-decide`](./skills/misc/prototype-to-decide/SKILL.md) — Make a product decision visible or playable before building it.
- [`review-the-interface`](./skills/misc/review-the-interface/SKILL.md) — Walk the real task and keep the interface recognizably part of the product.
- [`keyboard-first`](./skills/misc/keyboard-first/SKILL.md) — Verify real accessibility behavior with the platform's controls.
- [`motion-with-purpose`](./skills/misc/motion-with-purpose/SKILL.md) — Use motion to communicate and keep a useful static path.

### My setup

- [`colemak-by-default`](./skills/personal/colemak-by-default/SKILL.md) — Use my real editor and terminal key bindings.
- [`clean-sweep`](./skills/personal/clean-sweep/SKILL.md) — Reclaim space while protecting active work and local data.

## Upgrading from earlier skill names

Install the new names you want and review the old copies in your agent's skill directory. Existing local copies and links need separate cleanup. The table also maps names used by older repo instructions and ADRs.

| Earlier name | Current skill |
| --- | --- |
| `feature-flow`, `grill-me-mateo`, `grill-with-docs` | `from-brief-to-build` |
| `code-review` | `review-the-diff` |
| `conventional-commits-scoped` | `signed-and-scoped` |
| `prototyping` | `prototype-to-decide` |
| `a11y-default-review` | `keyboard-first` |
| `write-a-skill` | `distill-what-worked` |
| `colemak-pair-programming` | `colemak-by-default` |
| `disk-sweep` | `clean-sweep` |
| `result-not-throw`, `entity-normalization`, `vertical-slices`, `node-native-tests`, `single-tool-per-job`, `types-first-guards`, `fastify-plugin-shape` | `typescript-house-style` |

## Launch film

![Agent Skills film cover. The review-the-interface skill is paired with the After Hours listening-room preview.](preview/skills-cover.png)

[Watch the 32-second film (MP4 with sound)](preview/skills-launch.mp4?raw=true) · [See the silent animated preview (GIF)](preview/skills-preview.gif)

The [editable HyperFrames composition](preview/index.html) names each skill, gives an example request, and shows what the result looks like:

- [Review the Interface](skills/misc/review-the-interface/SKILL.md) turns an ordinary track list into a listening room with a working keyboard-controlled player.
- [Motion with Purpose](skills/misc/motion-with-purpose/SKILL.md) makes a rail route and its landscape respond together when someone selects a stop.
- [Prove the Release](skills/engineering/prove-the-release/SKILL.md) rejects a local lookalike and verifies the actual [v1.0.0 download](https://github.com/mateonunez/skills/releases/tag/v1.0.0) against the published SHA-256.

[Creative references and footage notes](preview/references.md).

## License

[MIT](LICENSE) · [Mateo Nunez](https://mateonunez.co)
