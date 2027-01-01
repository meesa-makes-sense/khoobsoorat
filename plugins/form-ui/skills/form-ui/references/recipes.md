# Recipes

Code to adapt, not to paste blindly. Swap every colour, radius and duration for the project's tokens.

## Contents
1. Floating label: plain CSS
2. Floating label: Tailwind v4 + React (works with react-hook-form `register`)
3. Password field with a 40px toggle
4. Evolving submit button (React)
5. Enter animation for errors and swapped content

---

## 1. Floating label: plain CSS

```html
<div class="ff">
  <input class="ff-input" id="email" type="email" placeholder=" " autocomplete="username" />
  <label class="ff-label" for="email">Email</label>
</div>
<p class="ff-error" id="email-error" hidden>Enter an email like name@example.com</p>
```

```css
.ff { position: relative; }
.ff-input {
  height: 56px; width: 100%;
  padding: 22px 16px 6px;
  font-size: 16px;                         /* 16px stops iOS zooming */
  border: 1px solid var(--input-border);
  border-radius: var(--radius-field, 14px);
  background: var(--surface);
  outline: 2px solid transparent; outline-offset: 4px;
  transition: border-color .2s, outline-color .2s, outline-offset .2s;
}
.ff-input::placeholder { color: transparent; }
.ff-input:focus { border-color: var(--focus); outline-color: var(--focus); outline-offset: 1px; }
.ff-input[aria-invalid="true"] { border-color: var(--danger); }

.ff-label {
  position: absolute; left: 16px; top: 50%;
  transform: translateY(-50%); transform-origin: left;
  color: var(--text-secondary); font-size: 16px;
  pointer-events: none;
  transition: transform .2s, color .2s;
}
.ff-input:focus + .ff-label,
.ff-input:not(:placeholder-shown) + .ff-label,
.ff-input:autofill + .ff-label {
  transform: translateY(calc(-50% - 11px)) scale(.75);
}
.ff-input[aria-invalid="true"] + .ff-label { color: var(--danger); }

@media (prefers-reduced-motion: reduce) {
  .ff-input, .ff-label { transition-duration: .01ms; }
}
```

The label must come after the input in the markup, because the `+` selector only looks forward. That's also why the label is placed visually with `position: absolute`.

## 2. Floating label: Tailwind v4 + React

```tsx
const FIELD =
  "peer h-14 w-full rounded-[14px] border border-input bg-surface px-4 pt-5.5 pb-1.5 text-base " +
  "placeholder:text-transparent outline-2 outline-offset-4 outline-transparent " +
  "transition-[border-color,outline-color,outline-offset] duration-200 " +
  "focus:border-ring focus:outline-offset-1 focus:outline-ring aria-invalid:border-destructive";

const LABEL =
  "pointer-events-none absolute top-1/2 left-4 origin-left -translate-y-1/2 text-base text-muted-foreground " +
  "transition-[translate,scale,color] duration-200 peer-aria-invalid:text-destructive " +
  // Tailwind needs literal class names, so the floated state is written out for each trigger:
  "peer-focus:-translate-y-[calc(50%+11px)] peer-focus:scale-75 " +
  "peer-[:not(:placeholder-shown)]:-translate-y-[calc(50%+11px)] peer-[:not(:placeholder-shown)]:scale-75 " +
  "peer-autofill:-translate-y-[calc(50%+11px)] peer-autofill:scale-75";

export function FloatingInput({ label, error, trailing, id, className, ...props }:
  Omit<React.ComponentProps<"input">, "placeholder"> & { label: string; error?: string; trailing?: React.ReactNode }) {
  const auto = React.useId();
  const inputId = id ?? auto;
  const errorId = `${inputId}-error`;
  return (
    <div className="flex flex-col gap-1">
      <div className="relative">
        <input id={inputId} placeholder=" " aria-invalid={error ? true : undefined}
          aria-describedby={error ? errorId : undefined}
          className={cn(FIELD, trailing && "pr-14", className)} {...props} />
        <label htmlFor={inputId} className={LABEL}>{label}</label>
        {trailing}
      </div>
      {error && <p id={errorId} className={cn("px-4 text-sm font-medium text-destructive", ENTER)}>{error}</p>}
    </div>
  );
}
```

React 19 passes `ref` as a normal prop, so `{...register("email")}` works as is. On React 18, wrap the component in `forwardRef`.

## 3. Password field with a 40px toggle

```tsx
export function FloatingPasswordInput(props: Omit<Parameters<typeof FloatingInput>[0], "type" | "trailing">) {
  const [visible, setVisible] = React.useState(false);
  return (
    <FloatingInput {...props} type={visible ? "text" : "password"} trailing={
      <button type="button" onClick={() => setVisible(v => !v)}
        aria-label={visible ? "Hide password" : "Show password"} aria-pressed={visible}
        className="absolute top-1/2 right-2 grid size-10 -translate-y-1/2 place-items-center rounded-md
                   text-muted-foreground transition-colors hover:bg-muted focus-visible:outline-2">
        {visible ? <EyeClosedIcon className="size-4" /> : <EyeOpenIcon className="size-4" />}
      </button>
    } />
  );
}
```

## 4. Evolving submit button (React)

```tsx
type Stage = "idle" | "submitting" | "done" | "redirecting";

function SubmitCta({ stage, idle, busy, done }: { stage: Stage; idle: string; busy: string; done: string }) {
  const loading = stage === "submitting" || stage === "redirecting";
  return (
    <Button type="submit" size="lg" aria-busy={loading || undefined}
      disabled={loading} // stops double submits while running; never used for "form incomplete"
      className={cn("w-full transition-[background-color,scale] active:scale-[0.97]",
                    stage === "done" && "pointer-events-none")}>
      {stage === "done" ? <><CheckIcon aria-hidden /> {done}</> : loading ? <><Spinner /> {busy}</> : idle}
    </Button>
  );
}
// <SubmitCta stage={stage} idle="Sign in" busy="Signing in" done="Signed in" />
```

Set `stage` from the real request: "submitting" while it runs, "done" when the server accepts and you navigate, and "redirecting" when the next step is another screen. Don't fake progress with timers.

## 5. Enter animation for errors and swapped content

Tailwind v4:

```ts
export const ENTER =
  "transition-[opacity,translate] duration-200 starting:opacity-0 starting:translate-y-1";
```

Plain CSS:

```css
.enter { transition: opacity .2s, translate .2s; }
@starting-style { .enter { opacity: 0; translate: 0 4px; } }
```

`@starting-style` runs when an element is first rendered. For content that swaps (password form, then SSO form), render each as its own element or give it a `key`, so it remounts and animates. Where `@starting-style` isn't supported, the content simply appears, which is a safe fallback.
