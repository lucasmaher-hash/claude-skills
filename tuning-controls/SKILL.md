---
name: tuning-controls
description: Build temporary visual adjustment panels for Lucas whenever he asks for Regler, sliders, a tuner, or controls to fine-tune sizes, spacing, colors, materials or animation values. Apply these defaults when creating or revising such tuning controls; ordinary end-user app sliders are outside this scope.
---

# Tuning controls

Use this skill whenever building or revising Lucas's temporary adjustment controls. Follow his explicit changes to these defaults. Do not add a panel just because a page could be tuned.

## Panel placement and movement

- Start **fixed at the bottom right** of the viewport, with a small gutter and device safe-area clearance. Keep it above the content it controls, while respecting existing menus and dialogs.
- The panel must be **freely draggable** to another position. Make the title bar and unused panel surface grabbable; show a grab/grabbing cursor. Do not start panel movement from sliders, number fields, color pickers or buttons.
- Use Pointer Events with pointer capture so mouse, pen and touch movement remain attached to the grab point. Preserve the initial pointer offset. Track the active pointer ID in window-level `pointermove`, `pointerup` and `pointercancel` handlers as well as `lostpointercapture` cleanup, so a fast mouse movement that leaves the header before capture takes effect still drags and saves correctly. Apply `touch-action: none` to the drag surface, not the entire page or the form controls.
- Keep the panel header reachable: constrain movement to viewport bounds and re-clamp after resizing or orientation changes. Size the panel to fit narrow screens and scroll its contents when needed.
- Persist its position within the current project's tuner state when practical. If there is no saved position, use bottom right. Do not permanently replace the default with an off-screen saved coordinate.

## Collapse is mandatory

- Provide a clearly labelled collapse/expand button in the header. Collapse hides the controls while keeping the draggable title bar and expand button visible.
- Immediately collapse the expanded panel when the user clicks or taps outside it. Preserve the header position and allow the outside interaction to proceed normally.
- Keep the panel's position when collapsing or expanding. Respect viewport bounds when the expanded body needs more space.
- Use a real keyboard-operable button with `aria-expanded` and `aria-controls`. Give each field a visible label and retain native keyboard slider behavior.

## Generous ranges

Lucas explicitly wants a **wider range than the implementer initially thinks necessary**. Narrow ranges have repeatedly stopped him from reaching the desired look.

- Choose a normal starting value independently of the exploration bounds. Do not center a tiny range around the current setting.
- For multiplicative visual adjustments, consider roughly **0.25×–4× the current value** as a starting range, and widen further when the property permits. This is an example, not a cap. Darkness or effect intensity may need **0–400% or more**; genuine bounded quantities such as opacity still stay within their valid domain.
- Allow zero/off when meaningful and negative values when the property supports them, such as offsets, rotation or tracking. Do not allow invalid dimensions or other values the underlying feature cannot use.
- Pair sliders with an editable numeric value and visible unit so Lucas can enter a valid value beyond the initial slider bounds. Expand the slider bounds to include it rather than silently clamping it to the old range. Use sensible fine steps near the working values.
- Keep visually independent properties independent: changing paper tint should not change ink darkness; changing width should not change an unrelated gap. If Lucas asks for one control, use one slider plus its exact-value field, not a collection of sliders. For opacity, expose 0–100% and bind it to opacity on the requested elements and states, not to lightness or a color picker. Show any intentional coupling in the label.

## Settings and handoff

- Apply changes live to the intended element. Keep originals intact; use reversible presentation settings for image/material tuning where possible.
- Save the values locally under a project/component-specific key, validate restored values, and provide Reset. Keep panel position/collapse state separate from the actual appearance settings.
- Display the current settings in a selectable/copyable structured block, including units and exact color values. This lets Lucas send the chosen values back without estimating slider positions.
- Treat these as temporary authoring controls. Make their availability explicit, such as a local preview URL or query parameter, and leave them out of the public build unless Lucas explicitly asks for them there. If the lab is opened as standalone HTML, support and test `file:` separately from the loopback URL; a hostname check alone silently hides the panel when the same file is opened directly. Keep tuner clicks and keystrokes out of the page’s global playback shortcuts.
- When Lucas approves values and asks to remove the controls, save the exact confirmed values as defaults and leave unconfirmed properties alone. Preserve effective tint, color and opacity calculations. Remove the temporary panel, scripts, style hooks and build injection. Verify computed values in a clean browser profile and check that the previous tuner entry point no longer shows the panel.

## Check before handing over

Verify the meaningful behaviors: default bottom-right position; dragging from the grab surface on desktop and touch; controls do not drag the panel; collapsed panel can be moved and reopened; resize/orientation does not strand it off screen; wide ranges and numeric input work; exported settings and Reset are accurate. Describe source-only checks honestly if a rendered interaction check is unavailable.

## Contextual presets and default markers

- Always include named presets appropriate to the current context (for example slow/editorial, balanced and expressive for motion). Presets must apply real, coherent settings and update every field and exported value. Keep a separate Reset to the original defaults.
- Every slider must show a visible dot on its track at the original/default value, independent of the current thumb. Label that marker accessibly and explain its meaning. Recalculate the marker position when numeric entry expands the range. Presets and restored values must never move the original-default dot.
- **Default dot is a way back, not only a marker (Lucas, 08.12.2026).** Draw it on the track itself, not below it, large enough to see at a glance (about 8 px/pt) and in a contrasting color that stays visible behind the filled track and next to the thumb. Make returning to the default one gesture per slider: tapping the dot (with a generous hit area) or double-tapping the slider sets that slider exactly to its default. While dragging, snap to the default when the thumb comes within a small distance of it (with a light haptic in native apps). The rule covers web and native (SwiftUI/UIKit) panels alike; a tiny dot under the slider does not satisfy it.
