---
id: switch
name: Switch
version: 0.1.3
format: 2
lifecycle: active
tier: core
composition: basic
category: forms
status:
  requirements: in_progress
  design_specs: in_progress
  implementation: not_started
  docs_guidance: in_progress
figma: https://www.figma.com/design/zXsTBz7D3EBgLKnAzLB05S/CRD-DS-workflow-starter--Copy-?node-id=2042-598
docs_site:
related_crds:
  dependency: []
  precedent: []
last_updated: 2026-12-19
---

# CRD: Switch

---

# 1 · Requirements

## Purpose

Turns one setting on or off, and the change applies straight away, with no Save step.

## Scope

**In scope:** one on/off setting that applies straight away, including one saved to a server.

**Out of scope:**

* Choices submitted with a form, and lists of options to tick: Checkbox.
* Picking one option from several: Radio (planned).
* Triggering an action: Button.
* Turning a toolbar mode on or off, such as bold: Toggle button (planned).

## Anatomy

* **Track**: the bar the thumb moves along. Its fill shows the value.
* **Thumb**: the round handle, at one end of the track.
* **Thumb icon**: the mark on the thumb: a tick when on, a spinner while loading. None when off.
* **Label**: the text naming the setting.

## Functional requirements

* F1: Switch has two values, off and on. There is no mixed value.
* F2: Activating the track or the label toggles the value.
* F3: Switch reports the new value as soon as it's toggled, with no separate submit.
* F4: The thumb sits at the start of the track when off and at the end when on.
* F5: Outside loading, the thumb icon is a tick when on, and there is none when off.
* F6: The consumer can't hide or swap the thumb icon.
* F7: The label is always visible.
* F8: The label sits before the track.
* F9: A long label wraps onto more lines, and the track lines up with the label's first line.
* F10: Switch has one size.

## States

* S1: Every state exists for both off and on.
* S2: Default: at rest.
* S3: Hover: the pointer is over the track or the label.
* S4: Pressed: the track or the label is being activated.
* S5: Focus: the focus indicator surrounds the track, not the label.
* S6: Disabled: Switch can't be toggled.
* S7: Loading: the consumer is saving the new value.
* S8: While loading, the thumb icon is a spinner, whether off or on.

## Behaviour

* B1: On activation, the thumb moves to its new position before any save finishes.
* B2: While loading, activating Switch doesn't change the value.
* B3: On toggle, the thumb slides along the track. The track fill and thumb icon change during the slide.
* B4: Under reduced motion, the thumb jumps to its end position, and the track fill and thumb icon change at once.
* B5: Under reduced motion, the thumb icon keeps spinning while loading.

## Content

Switch owns no copy. The label's text is the consumer's.

## Accessibility

* A1: Switch is exposed with `role="switch"` and `aria-checked` set to `true` when on and `false` when off.
* A2: The thumb icon is decorative and hidden from assistive technology. The value comes from `aria-checked`.
* A3: Entering or leaving loading never moves focus.
* A4: Switch announces nothing when a save fails. The consumer's error message, in a live region the consumer owns, carries the failure.
* A5: While loading, Switch stays in the Tab order.
* A6: When disabled, Switch is not in the Tab order.

## Integration

**Composition rules:** none.

**Children:** none. The thumb icon uses icons from the Icons page.

**Used in:** nothing yet.

## Ruled out

* Mixed value: Switch is binary. Mixed belongs to Checkbox.
* Error axis: a switch applies straight away, so there's nothing to validate.
* Size axis: no evidence yet that a second size is needed.
* Read-only state: no need identified.
* Description part: supporting text belongs to whatever surrounds the switch.
* Link in the label: a link inside a control that applies straight away is easy to mis-tap.
* Cross on the off thumb: the solid thumb already marks off, and a mark on grey adds clutter.
* Optional thumb icon: optional icons mix on one page.
* Label after the track: people should read the setting before reaching it.
* Label on either side, as a prop: it mixes alignments in one list.
* Hidden label: Switch must name itself, not rely on its surroundings.
* Holding the thumb still until the save succeeds: it feels sluggish, and the click looks ignored.
* Switch setting its own value back after a failed save: it doesn't run the save, so the consumer owns the value.
* Dragging the thumb: clicking or tapping is enough, and drag adds release and cancel cases.
* Disabled Switch in the Tab order: a stop that does nothing.
* No motion: people lose the cue that the switch reacted.
* Fading the thumb under reduced motion: still motion, and more to build than a jump.
* Reusing the clock icon for loading: it reads as scheduled, not saving.
* The concept's larger label and wider label gap: they break with Checkbox.
* Stopping the spinner under reduced motion: a still spinner looks frozen, and it's the only sign of a save in progress.

## Open questions

| Question | Owner | By | Status |
|---|---|---|---|

## Notes

---

# 2 · Design specifications

## Properties in Figma

| Property | Type | Default | Options | Description |
|---|---|---|---|---|
| value | Variant | off | off, on | |
| state | Variant | default | default, hover, pressed, focus, disabled, loading | |
| Label | Text | Switch label | | |

## Design decisions

* 2026-12-19: Solid off thumb, no icon (F5): it stands out on the off track in Light and Dark, and tick versus no tick still gives a shape cue.
* 2026-12-19: Off-thumb colours are Component tokens, like the on thumb's: a control carries too many states for Semantic.
* 2026-12-04: Label before the track (F8): switches line up at the end of settings rows.
* 2026-12-04: Long labels wrap, with the track on the first line (F9): truncating would hide part of the setting's name.
* 2026-12-04: Loading swaps the thumb icon for a spinner (S8): the status shows where the value does, with no extra part.
* 2026-12-04: Category `forms`, not `actions`: Switch collects a value, and sits beside Checkbox in the library.
* 2026-12-04: Loading stays focusable (A5): focus isn't lost mid-save.
* 2026-12-04: Loading uses a new library spinner icon (S8): other components can reuse it.
* 2026-12-04: Label text and its gap to the track match Checkbox: form controls read as one family.

---

# 3 · Implementation

## Implementation decisions

## Dev notes & deviations

---

# 4 · Documentation guidance

## Usage

**When to use:** to turn one setting on or off where the change should apply straight away.

**When not to use:**

* The choice waits for a form's Save or Submit: use Checkbox.
* Picking one of several options: use Radio (planned).
* Starting an action: use Button.
* Turning a toolbar mode on or off, such as bold: use Toggle button (planned).

**Patterns:**

* Settings lists: labels at the start, switches lined up at the end (F8).

**Content:**

* Name the setting, such as "Wi-Fi", not the action, such as "Turn on Wi-Fi".

## Gotchas

* A failed save doesn't send Switch back on its own. Set the value back, end loading, and show your own error message, such as a toast (A4).
* When the save succeeds, end loading and keep the new value.
