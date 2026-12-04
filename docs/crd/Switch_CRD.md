---
id: switch
name: Switch
version: 0.1.0
format: 2
lifecycle: backlog
tier: core
composition: basic
category: forms
status:
  requirements: in_progress
  design_specs: not_started
  implementation: not_started
  docs_guidance: in_progress
figma:
docs_site:
related_crds:
  dependency: []
  precedent: []
last_updated: 2026-12-04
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

## Anatomy

* **Track**: the bar the thumb moves along. Its fill shows the value.
* **Thumb**: the round handle, at one end of the track.
* **Thumb icon**: the mark on the thumb, a tick when on and a cross when off.
* **Label**: the text naming the setting.

## Functional requirements

* F1: Switch has two values, off and on. There is no mixed value.
* F2: Activating the track or the label toggles the value.
* F3: The new value applies when it's toggled, with no separate submit.
* F4: The thumb sits at the start of the track when off and at the end when on.
* F5: The thumb icon is a tick when on and a cross when off.
* F6: The consumer can't hide or swap the thumb icon.
* F7: The label is always visible.
* F8: The label sits before the track.
* [open] F9: A long label wraps onto more lines, and the track lines up with the label's first line.
* F10: Switch has one size.

## States

* S1: Every state exists for both off and on.
* S2: Default: at rest.
* S3: Hover: the pointer is over the track or the label.
* S4: Pressed: the track or the label is being activated.
* S5: Focus: the focus ring surrounds the track.
* S6: Disabled: Switch can't be toggled.
* S7: Loading: the consumer is saving the new value.
* [review] S8: Loading looks different from every other state, whether off or on.

## Behaviour

* B1: On activation, the thumb moves to its new position before any save finishes.
* B2: While loading, activating Switch doesn't change the value.
* B3: When the save succeeds, Switch leaves loading and keeps the new value.
* B4: When the save fails, Switch goes back to its previous value and leaves loading.
* B5: On toggle, the thumb slides along the track. The track fill and thumb icon change during the slide.
* B6: Under reduced motion, the thumb jumps to its end position, and the track fill and thumb icon change at once.

## Content

Switch owns no copy. The label's text is the consumer's.

## Accessibility

* A1: Switch is exposed with `role="switch"` and `aria-checked` set to `true` when on and `false` when off.
* A2: The thumb icon is decorative and hidden from assistive technology. The value comes from `aria-checked`.
* A3: Entering or leaving loading, including a failed save sending Switch back, never moves focus. The person can still move focus away themselves.
* A4: Switch announces nothing when a save fails. The consumer's error message, in a live region the consumer owns, carries the failure.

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
* Thumb icon only when on, or optional: off would rely on colour and position, and optional icons mix on one page.
* Label after the track: people should read the setting before reaching it.
* Label on either side, as a prop: it mixes alignments in one list.
* Hidden label: Switch must name itself, not rely on its surroundings.
* Holding the thumb still until the save succeeds: it feels sluggish, and the click looks ignored.
* No motion: people lose the cue that the switch reacted.
* Fading the thumb under reduced motion: still motion, and more to build than a jump.

## Open questions

| Question | Owner | By | Status |
|---|---|---|---|
| What does loading look like, given the thumb already carries an icon? | Designer | Before the Switch states are designed | Open |
| Do the thumb and thumb icon reuse the `control` Component tokens, or does Switch need its own? `control` ink is described as a checkbox's tick and dash today | Designer | Before binding tokens in Figma | Open |

## Notes

---

# 2 · Design specifications

## Properties in Figma

| Property | Type | Default | Options | Description |
|---|---|---|---|---|

## Design decisions

* 2026-12-04: Thumb icon always shown (F5, F6): it gives on and off a shape cue, not just colour.
* 2026-12-04: Label before the track (F8), unlike Checkbox: switches line up at the end of settings rows.
* 2026-12-04: The thumb moves on activation and goes back if the save fails (B1, B4): it feels instant.
* 2026-12-04: Category `forms`, not `actions`: Switch collects a value, and sits beside Checkbox in the library.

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

**Patterns:**

* Settings lists: labels at the start, switches lined up at the end.

**Content:**

## Gotchas

* A failed save sends Switch back to its old value without saying why. Show your own error message, such as a toast (B4, A4).

---
