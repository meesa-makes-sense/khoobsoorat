# form-ui

An agent skill for designing forms that read clearly and feel responsive. Install it once, and Claude (or another agent that reads skills) applies it whenever you build, restyle or review a form: sign-in, sign-up, checkout, settings or onboarding.

## What it teaches

1. **Floating labels.** The label sits inside the field and floats up on focus, once filled, or on autofill. It never disappears.
2. **Touch targets.** 56px fields, 48px buttons, and at least 40px for icon buttons inside fields.
3. **Rounded corners.** A soft field radius, with nested corners that stay concentric.
4. **Spatial continuity.** Errors, notices and swapped forms fade and rise into place, so people never lose their spot.
5. **Active state animation.** Focus, press and loading respond immediately, and reduced motion is respected.
6. **CTA evolution.** The submit button follows progress: "Sign in", then "Signing in", then "Signed in". It is never disabled to mean "incomplete".

It also sets a vertical spacing rhythm for forms (heading 8, intro 24, fields 20, helper text 4, button 20, alternatives 24/24/8). It always maps these targets onto your project's own design tokens instead of hardcoding values.

The six principles are inspired by the form patterns in fintech apps such as Revolut. This project is not affiliated with Revolut.

## Install

```
claude plugin marketplace add meesa-makes-sense/khoobsoorat
claude plugin install form-ui@khoobsoorat
```

Or copy [`skills/form-ui/`](skills/form-ui) into `~/.claude/skills/` (every project) or `<project>/.claude/skills/` (one project).

## Use

There's nothing to call. Ask for form work as you normally would ("restyle the login page", "this checkout form feels cramped"), and the skill loads itself. To force it, mention it by name: "use the form-ui skill on the sign-up form".

If your design system has stricter rules, such as a fixed 40px control height, your project's rules win. The skill says when it deviates.

## Files

```
skills/form-ui/
├── SKILL.md                  principles, spacing table, workflow
└── references/
    ├── principles.md         each principle in depth, with failure modes
    ├── spacing.md            spacing rhythm, structure and edge cases
    └── recipes.md            CSS, Tailwind and React code
```
