# Form spacing rhythm

| Between | Space | 4px scale | Tailwind |
|---|---|---|---|
| Heading and subtitle | 8px | 2 | `gap-2` |
| Subtitle and first field | 24px | 6 | `mb-6` on the heading block |
| Field label and input (labels above only) | 8px | 2 | `gap-2` in the field |
| Field and next field | 20px | 5 | `gap-5` on the field stack |
| Input and helper or error text | 4px | 1 | `gap-1` in the field |
| Helper text or last field and primary button | 20px | 5 | `mt-5` on the button |
| Primary button and "or" section | 24px | 6 | `mt-6` on the section |
| "or" divider and first alternative | 24px | 6 | `gap-6` in the section |
| Alternative and next alternative | 8px | 2 | `gap-2` |

## Why these numbers

Spacing groups things. The space inside a group must be clearly smaller than the space between groups, so nobody needs lines to see what belongs together.
- **4 and 8:** parts of one thing, such as a label with its input, an input with its error, or a heading with its subtitle.
- **20:** separate fields of one task.
- **24:** separate sections: the intro, the fields, the alternative sign-in methods.

## Build it as structure, not one-off margins

Use stacks with `gap` for repeated gaps, and a single margin where one section meets another:

```
form (flex column)
├── fields stack (gap 20)
│   ├── field (gap 4: input, helper)
│   ├── field (gap 4: input, helper, "Forgot password?")
│   └── checkbox row            ← counts as a field: 20 above
├── primary button (margin-top 20)
└── alternatives section (margin-top 24, gap 24)
    ├── "or" divider
    └── buttons stack (gap 8)
```

## Edge cases

- **Notice or alert above the fields** (such as "Your session ended"): subtitle to notice 24, notice to first field 20.
- **No heading:** the first field starts at the container's padding.
- **Checkbox rows** ("Keep me signed in") sit in the field stack, 20 from the neighbours.
- **Helper text that is a link:** keep its box tight, so the 4px is real, and extend the hit area with `::after`.
- **Footer line under the form** ("New here? Create an account"): 24 above.
- **Multi-column fields** (first and last name side by side): use the same 20 between columns and between rows. On phones, stack them at 20.
- **Measuring:** measure from box edge to box edge in the rendered page (the browser's inspector), not between text baselines. Line-height inflates text boxes, so check text-heavy pairs by eye.

## The "or" divider

Set the "or" label at the body text size in a secondary text colour, with hairline rules either side and 16px between the word and each rule. A 12px caption between 48px buttons looks accidental.
