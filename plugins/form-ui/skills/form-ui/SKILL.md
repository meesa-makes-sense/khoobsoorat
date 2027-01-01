---
name: form-ui
description: Designs and restyles forms (sign-in, sign-up, checkout, settings, onboarding, any input-heavy screen) so they read clearly and feel responsive. Floating labels that never disappear, thumb-sized targets, a fixed spacing rhythm, motion that keeps people oriented, and a primary button whose text follows the user's progress. Use this skill whenever the user builds, restyles, reviews or polishes a form or form field, login or auth screen, input component, checkout or payment step, or asks about form spacing, field labels, input states, validation messages or submit buttons. Use it even if they only say "make this form nicer" or "fix the login page" without saying "form design".
---

# Form UI

A form is where people hand over something that matters: a password, a payment, their name. Most form problems are small and add up: a label that vanishes once you type, a button too small for a thumb, spacing that groups the wrong things, a submit button that sits silent while a request runs. This skill fixes those with six principles and one spacing rhythm.

## Before you start

1. **Find the project's design system first.** Look for tokens (CSS variables, a Tailwind theme, `tokens.*`), shared form components, and design docs (`DESIGN.md`, a style guide, Storybook). Use the project's tokens for every colour, radius, font and duration. The numbers in this skill are targets to map onto those tokens, not values to hardcode next to them.
2. **Change the existing components, not one screen.** If the project has a shared `Input`/`Field`, extend it (a variant or a new sibling component) so every form can pick it up. If the user wants to try the look first, add it as a variant behind one switch, so it is easy to undo. Say where the switch is.
3. **Keep the flow.** Restyle the steps that exist. Don't split one screen into several steps, add fields, or reorder them unless the user asks. A new flow is a product decision, not a styling one.
4. **When the project's rules conflict with this skill, the project wins.** One example is a design system that fixes controls at 40px. Ask if it matters, and say which rule you followed.

## The six principles

Read [references/principles.md](references/principles.md) for the details, failure modes and code for each one.

1. **Floating labels.** The label sits inside the field and floats to the top edge on focus, once filled, or on browser autofill. It never disappears, unlike a placeholder used as a label. It stays a real `<label for>`.
2. **Touch targets.** Fields are about 56px tall and primary buttons about 48px. Icon buttons inside fields, such as a show-password toggle, get at least a 40px hit area. Small text links keep a tight box for spacing, plus an invisible padded hit area.
3. **Rounded corners.** Fields get a soft radius, between the project's control radius and its card radius (about 12–16px). Nested corners are concentric: inner radius = outer radius − padding.
4. **Spatial continuity.** Things that appear (errors, notices, a switch to another sign-in method) fade and rise a few px into place. They don't pop in. People should always see where a new thing came from.
5. **Active state animation.** Focus, press and loading answer immediately. The focus ring tightens in, the label floats, the button scales down slightly when pressed, and a spinner shows while a request runs. Keep motion short (150–200ms), animate only transform, opacity and colour, and respect `prefers-reduced-motion`.
6. **CTA evolution.** The primary button's text follows progress: "Sign in", then "Signing in" with a spinner, then "Signed in" with a check mark while the next page loads. Don't disable the button to signal "not ready". Let it submit and show what's missing, because a disabled button explains nothing and is skipped by keyboard users.

## Spacing rhythm

Use this vertical rhythm for a form, top to bottom. See [references/spacing.md](references/spacing.md) for the reasoning, how it maps to a 4px scale, and the edge cases (notices, checkboxes, forms without a heading).

| Between | Space |
|---|---|
| Heading and its subtitle | 8px |
| Subtitle and first field | 24px |
| Field label and input (labels above the field only) | 8px |
| One field and the next | 20px |
| Input and its helper or error text | 4px |
| Helper text (or last field) and primary button | 20px |
| Primary button and the alternative sign-in section ("or") | 24px |
| "or" divider and first alternative button | 24px |
| One alternative button and the next | 8px |

Measure gaps between boxes, not between text baselines. A text link with a tall padded box breaks the 4px rhythm: keep its box tight and put the hit area on a pseudo-element. Set the "or" divider at body size in a secondary colour, because a tiny caption next to 48px buttons reads as an afterthought.

## Workflow

1. Read the form and its shared components. Note the current labels, heights, radii, spacing and button states.
2. List what breaks each principle and the rhythm, one line each, with where it lives.
3. Map the targets onto the project's tokens. Ask only if a target conflicts with an explicit project rule.
4. Implement in the shared component layer. Use [references/recipes.md](references/recipes.md) for floating labels in plain CSS, Tailwind, and React with react-hook-form.
5. Check every state: empty, focused, filled, autofilled, error, submitting, success. Check at phone and desktop widths, with keyboard only and with reduced motion. Screenshot it if you can run the app.
6. Report what changed per principle, any deviation from the project's rules, and how to switch it off if it was added as a trial.

## Accessibility floor

None of this may cost accessibility:
- The label stays a real `<label>`.
- Errors are linked with `aria-describedby` and flagged with `aria-invalid`.
- Focus is always visible.
- Text and its background meet 4.5:1 contrast, and the floated label meets it too.
- Mobile inputs use 16px text, so iOS doesn't zoom in.
- Motion collapses under `prefers-reduced-motion`.
