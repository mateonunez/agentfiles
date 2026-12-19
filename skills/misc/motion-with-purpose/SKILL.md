---
name: motion-with-purpose
description: Choose and verify motion that helps explain a product or its state. Use when adding animation, scroll storytelling, 3D product reveals, transitions or motion fallbacks.
---

# Motion with Purpose

I use motion to show relationships, progress or a change the user should understand.

1. Decide what motion communicates. Pick the smallest medium: a native or CSS transition for feedback, a short recording for a fixed sequence, or interactive 3D when the viewer needs to control the view or follow stages.
2. Start with readable still states and the actual content. Make scroll-linked motion reversible. Keep controls and information available independently of the canvas. Give loading, reduced motion and unsupported renderers a useful still or text path.
3. Reuse assets and reserve layout space. Load expensive assets near use, idle when the scene stops changing and measure an actual device for smoothness and performance. Preserve platform navigation with touch and keyboard.
4. Test first render, change of direction, resize, reduced motion and the fallback. Exercise the final path on the intended device or report the remaining check.

**Example.** An animated logo is also a home link. Test it at navigation size from a different page. Moving over it can reveal a detail. Clicking, tapping or pressing Enter must navigate immediately, even midway through the effect. Let it settle, try it again and verify the link with motion reduced. If a static icon shares the drawing, compare the export with the resting pose.

## Failure modes

- Running continuous animation after its information is already visible.
- Putting essential text or actions inside an inaccessible canvas.
- Using an emulated narrow viewport to certify physical-device smoothness.
