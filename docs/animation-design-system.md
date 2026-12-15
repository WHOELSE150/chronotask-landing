# Animation Design System

Quiet motion, alive product. Extracted from the measured brand.ai motion and built for ChronoTask.

## Principles

- **Transform + opacity only.** Width, height, top and margin animations trigger layout — they are never used (one sanctioned exception: the accordion, which has no transform equivalent).
- **Ease-out on entrances, never ease-in.** UI starts slow = sluggish. Strong custom curves, never the weak built-ins.
- **No transition: all.** Name the exact properties.
- **Nothing appears from nothing.** Entrances start from opacity 0 + a 12px rise, never scale(0).
- **Reduced motion is gentler, not zero.** Movement is removed, opacity stays, end states are always visible.
- **Hover motion is gated.** Lift/hover transforms only under hover-capable, fine-pointer devices.

## Tokens

| Token | Value | Used for |
| --- | --- | --- |
| --ease-out | cubic-bezier(0.23, 1, 0.32, 1) | Entrances, hover, press |
| --ease-system | cubic-bezier(0.77, 0, 0.175, 1) | Scroll reveals, board moves · 666ms |
| hover | opacity .25s ease | Nav links, buttons (measured from source) |
| press | scale(.97) · 120ms ease-out | Button feedback on click |
| lift | translateY(-2px) · 250ms ease-out | Linked cards only, fine pointers |
| marquee | translateX · 35s linear infinite | Constant motion — always pausable |
| caret blink | opacity · 1.5s ease infinite | Typing and live indicators |
| progress | scaleX · 666ms system curve, origin left | Never animate width |
| stagger | 60ms between hero elements | Hero entrance only |
| reduced motion | opacity only, end state visible | No movement, nothing hidden |

## Moments in this page

| Moment | Motion | Purpose |
| --- | --- | --- |
| Hero entrance | Rise 12px + fade, 700ms ease-out, 60ms stagger | Delight (first-time tier) |
| Manifesto | Word-by-word **stagger**, opacity only, 30ms apart | Reading guidance — text reveals in reading order |
| Scroll reveals | Opacity + 8px rise, 666ms system curve | Prevents jarring change |
| Progress bars | scaleX from left, 666ms | State indication |
| Feature list | Single-active: bar draws (scaleY), panel opens, text fades 120ms later | Spatial consistency — indicator follows selection |
| Marquee | Continuous translateX loop with Pause button | Ambient aliveness, user-controlled |
| Typewriter prompt | Character typing with blinking caret | Explanation of the assistant |
| Focus timer / clock | 1s text updates, tabular numbers | Live state, cheap paint only |
| Counters | Count up once on entry, rAF, ease-out | Feedback without layout cost |

## Vocabulary

- **Stagger** — elements animate one after another with a small delay, creating a cascade (manifesto words, hero entrance).
- **Layout animation** — an element animates to its new spot instead of snapping (the feature-list indicator travelling between rows).
- **Press feedback** — a subtle scale-down on click so the control feels physical.
- **Marquee** — content scrolling continuously in a loop (the PLAN · FOCUS · SHIP band).
- **Typewriter** — text appearing character by character (assistant prompt).
- **Number ticker** — digits counting to a value with tabular numbers so nothing shifts.

## Performance rules

- CSS transitions/keyframes run on the compositor; JS only toggles classes and updates text once per second.
- No will-change sprinkling — layers are promoted only where motion is already running.
- Long loops (>5s) always ship a pause control.
- Verify on a mid-range device recording, not by feel on a fast machine.
