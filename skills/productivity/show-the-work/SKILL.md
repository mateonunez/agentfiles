---
name: show-the-work
description: Explain a product, result or change with visual evidence. Use when asked for a video recap, demo, diagram, annotated screenshot, walkthrough or a report that needs visible evidence.
---

# Show the Work

I want to understand what happens before reading the verification details.

1. Identify the audience and what they need to see to decide. Pick the medium accordingly. Use real screen capture for interaction, a diagram for control flow, and a chart for comparable measurements. Use captions and short explanatory copy to carry the story.
2. Build a storyboard around one action or question per scene. Show the starting state, the trigger, the resulting state and the relevant alternative or failure. For a PR recap, read the request, diff and actual behavior before recording.
3. Label synthetic data and prototype behavior visibly. Exclude private content, credentials and unrelated screens. Keep axes, units, window and source visible on measurement charts. Use assets from the product or approved originals.
4. Watch the final render or open the actual artifact. Check text at the target size, captions, timing, labels and playback. Provide the artifact, one sentence of outcome and any boundary that affects interpretation.

**Example.** For a 90-second feature recap, show the action in the app, diagram what happens behind it, then show the result and one error recovery. The separate test receipt can carry the full matrix.

For a PR visual, use the project's current UI or an approved artifact as the reference for type, color and spacing. Feature one behavior per visual and reserve accent color for the state that matters. Use a real capture for UI behavior or a labeled excerpt for observed terminal or test output. Check legibility at the size reviewers will see.

**Example.** [Pitwall's recovery report](https://github.com/mateonunez/pitwall/pull/42/artifacts/2) uses the product's near-black surface, sans headings, fine dividers and amber status accent. Monospace is reserved for output from the synthetic fixture. The three rows show the state before exit, the saved session and the resumed terminal.

For evidence destined for a GitHub pull request, follow the GitHub PR Artifacts steps in `review-the-diff` for commit association, publication and readback.

For a repository landing page, keep the first useful result in selectable text. Give meaningful images an accessible description and decorative ones empty alt text. Follow relative links from the rendered page, including a narrow view with media unavailable. Date a launch film when its numbers diverge from the live catalog.

## Failure modes

- Turning a change log into slides or a video of bullet lists.
- Showing a mock render as proof a build or device passed.
- Giving a screenshot or count without the conditions needed to understand it.
