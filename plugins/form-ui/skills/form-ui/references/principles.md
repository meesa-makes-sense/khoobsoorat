# The six principles in detail

## Contents
1. Floating labels
2. Touch targets
3. Rounded corners
4. Spatial continuity
5. Active state animation
6. CTA evolution

---

## 1. Floating labels

**Why.** A placeholder-as-label vanishes the moment someone types. Then they can't check what the field wanted, and autofilled fields become unlabelled. A label above the field always works, but costs a line per field. A floating label keeps the label in view and takes no extra height.

**How it behaves.**
- **Resting:** the field is empty and not focused. The label sits vertically centred, at input text size, in a secondary text colour.
- **Floated:** the field is focused, filled or autofilled. The label moves to the top edge at about 75% scale. The value sits below it.
- **Error:** the label and border switch to the error colour, and the message appears under the field.

**Detecting "filled" without JavaScript.** Give the input `placeholder=" "` (a single space) and hide placeholder text. Then `:not(:placeholder-shown)` means the field has a value, which also covers uncontrolled inputs such as react-hook-form's `register`. Also float on `:autofill`, because some browsers fill a field before any interaction.

**Geometry for a 56px field.**
- Input padding: about 22px top and 6px bottom, so the value sits low.
- Floated label: shift it up about 11px from centre and scale it to 0.75 from the left edge (`transform-origin: left`). Animate `transform` (or `translate`/`scale`), never `top` or `font-size`.

**Fails when:**
- the label is a `<span>` or `<div>` with no `for`;
- the label overlaps a trailing icon (pad the input on the right);
- the floated label's colour fails 4.5:1 contrast;
- the label is long enough to wrap (shorten it, and put the explanation in helper text).

## 2. Touch targets

**Why.** Forms get filled one-handed, on the move. A target that is easy with a mouse fails with a thumb, and a mis-tap on "Pay" is expensive.

**Targets.**
- Fields: about 56px tall.
- Primary and secondary buttons: about 48px.
- Icon buttons inside a field (show password, clear, calendar): at least a 40×40px hit area, even if the icon is 16px.
- Checkboxes and radios: make the whole row (control, label, hint) one `<label>`, so the click target is the full row.
- Text links ("Forgot password?"): keep the visible box tight so spacing stays exact. Extend the hit area with an absolutely positioned `::after` (for example `inset: -10px -8px`) on a `position: relative` link.

Keep at least 8px between separate targets, so a fat-finger hit doesn't land on the neighbour.

## 3. Rounded corners

**Why.** Soft corners draw the eye inward to the value and make long or high-stakes forms feel less severe. Corners are structure, not decoration: one consistent radius per element type.

**Rules.**
- Field radius sits between the project's small control radius and its card radius, usually 12–16px. Don't use a pill for multi-line or tall fields.
- Buttons follow the project's button shape. If buttons are pills, fields stay rounded rectangles, not pills.
- Nested corners are concentric: inner radius = outer radius − border − padding. Never let the inner radius drop below half the outer one.

## 4. Spatial continuity

**Why.** When something appears without motion, people lose their place: they reread the screen to find what changed. A short fade and rise shows where the new thing came from, and the screen reads as one continuous place.

**Apply to:**
- error messages under fields;
- notices and alerts at the top of a form;
- switching between alternative forms in the same card (password and single sign-on, sign in and sign up);
- inline expansions such as "add another address".

**How.**
- Fade from 0 to 1 opacity and rise 4px over about 200ms.
- In modern CSS, use `@starting-style` (Tailwind: `starting:opacity-0 starting:translate-y-1` with `transition-[opacity,translate]`), so elements animate on mount without JavaScript.
- For content swapped by state, remount it with a key so the entrance runs again.

**Don't.**
- Don't animate page loads or every field on entry, because an entrance that replays on each visit holds people back.
- Don't animate height, top or margin, because they stutter.
- Don't add a multi-step wizard to "create continuity" (that changes the flow).

## 5. Active state animation

**Why.** People need proof the interface heard them, within a frame or two. Silence after a tap makes them tap again, and double submits follow.

**States.**
- **Focus:** the border goes to the focus colour, and a 2px outline tightens from about 4px offset to 1px. Animate `outline-offset` and `outline-color`, which are cheap to paint. The ring must stay visible with no motion at all.
- **Hover:** a slightly stronger border.
- **Press:** buttons scale to about 0.97. Transition the `scale`/`transform` property; a plain `transition-colors` makes the scale snap.
- **Loading:** a spinner in the button with `aria-busy`. Keep the button's width stable so the layout doesn't jump.
- **Reduced motion:** collapse durations to near zero. States still change, they just don't travel.

Use one easing curve and two durations (fast ~150ms for feedback, base ~200ms for entrances) across the form.

## 6. CTA evolution

**Why.** A primary button that says the same thing before, during and after an action leaves people guessing. Text that follows progress removes choice anxiety and shows the path.

**Patterns.**

| Moment | Button |
|---|---|
| Ready | "Sign in" |
| Request running | spinner + "Signing in" |
| Accepted, next page loading | check mark + "Signed in" (and no more clicks) |
| Redirecting to another step | keep the spinner until navigation; don't flash back to "Sign in" |
| Handing off to a third party (SSO, payment) | "Continue", then "Opening your sign-in page" |

**Rules.**
- Don't disable the button to mean "form incomplete". Let it submit, then focus the first invalid field and show its error. A disabled button gives no reason, fails contrast and drops out of the tab order.
- After success, block repeat clicks (`pointer-events: none` or ignore while pending) without greying the button out.
- Status text changes are announced when the button has focus. For longer waits, add a polite live region.
- Keep labels short and parallel ("Sign in", "Signing in", "Signed in"). No exclamation marks.
