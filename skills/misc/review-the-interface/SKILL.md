---
name: review-the-interface
description: Build or review product UI against its primary task and existing design language. Use when refining a screen, checking a redesign, judging a render, or reviewing UX or visual polish.
---

# Review the Interface

I want the screen to feel like it belongs to the product and make the next action obvious.

1. Walk the current task. Read nearby screens, components, tokens and approved references. Identify the one decision a reference can settle. Inspect that reference when useful and reuse the product's visual vocabulary and native behavior.
2. Establish hierarchy with placement, type, spacing and real copy. After a cut, read the surviving action in isolation. Can someone predict what opens and why? Put a specialized action beside the example that explains it. Reserve interruptions for decisions that need them.
3. Render the real implementation at the affected size and representative sizes or devices. Compare an approved target at matching dimensions after assets load. Do the primary task and one recovery path with the relevant input. Exercise the meaningful loading, empty, error and permission states.
4. Report the screen, environment, state and observation. Fix the highest-impact problems within scope and rerun the affected path. Use the platform's conventions for focus, motion and navigation.

**Example.** A banner looks seamless in the source yet shows a stripe on the dark page. Inspect the final composite in each theme, including any part extending past its parent. For a solid background, compare pixels across the full seam against nearby page pixels. Repeat at the width that exposed it.

Check what the surrounding surface covers. A host may crop a social image, mask an avatar or place playback controls over a lock screen. Overlay the observed bounds at the target size. Keep the focal point visible and check text contrast against the real background. A crop simulation establishes geometry only.

## Failure modes

- Smuggling a redesign into visual polish.
- Judging a screen from source or a still image when the task requires interaction.
- Adding cards, badges, effects or prominent copy that compete with the user's action.

Inspired by [UI Taste](https://www.skills.sh/site/uizze.sh/ui-taste) and [Uizze's rendered UI checklist](https://uizze.com/coding-agent-ui-checklist).
