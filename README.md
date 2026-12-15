<div align="center">

# ChronoTask

### Every task, in its hour.

**Task management for teams that finish together.**<br>
One timed queue for the sprint, a calm My Day for each person — planned by time, owned by people, finished in the open.

<br>

[![License: MIT](https://img.shields.io/badge/License-MIT-1b1b1b?style=flat-square)](LICENSE)
[![HTML5](https://img.shields.io/badge/HTML5-semantic-f7f5f2?style=flat-square&color=8c877d)](#)
[![CSS3](https://img.shields.io/badge/CSS3-no%20framework-f7f5f2?style=flat-square&color=8c877d)](#)
[![JavaScript](https://img.shields.io/badge/JavaScript-vanilla-f7f5f2?style=flat-square&color=8c877d)](#)
[![Motion](https://img.shields.io/badge/Motion-transform%20%2B%20opacity%20only-1b1b1b?style=flat-square)](#animation-system)
[![Reduced motion](https://img.shields.io/badge/Reduced%20motion-supported-008000?style=flat-square)](#animation-system)

<br>

<img src="assets/preview.svg" alt="ChronoTask landing page preview" width="900">

<br>

[**Live page**](https://whoelse150.github.io/chronotask-landing/) · [**Features**](#features) · [**Animation system**](docs/animation-design-system.md) · [**Run locally**](#run-locally)

</div>

---

## Features

| Feature | What it does |
| --- | --- |
| **Live team board** | Today / In progress / Done columns with owners, due times and progress bars that fill on load |
| **Focus timer** | A ticking 25:00 ring in the hero — deep work protected, not meetings |
| **Single-active feature list** | One item open at a time; the indicator bar travels with your click |
| **Assistant prompt** | A typewriter cycling real planning prompts — click **Plan it** for feedback |
| **Word-by-word manifesto** | Reveals in reading order, opacity only, second sentence landing in soft grey |
| **Marquee with pause** | PLAN · FOCUS · SHIP · REVIEW · DONE on a 35s loop with Pause/Play |
| **Counting stats** | Numbers tick up once when they scroll into view, then rest |
| **Reduced motion** | Every animation respects prefers-reduced-motion — end states stay visible |

## Animation system

Quiet motion: **transform + opacity only**, strong ease-out entrances, measured system curve for reveals. Full tokens and rules in [docs/animation-design-system.md](docs/animation-design-system.md).

| Token | Value | Used for |
| --- | --- | --- |
| --ease-out | cubic-bezier(0.23, 1, 0.32, 1) | Entrances, hover, press |
| --ease-system | cubic-bezier(0.77, 0, 0.175, 1) | Scroll reveals, board moves · 666ms |
| hover | opacity .25s ease | Nav links, buttons |
| press | scale(.97) · 120ms | Button feedback |
| lift | translateY(-2px) · 250ms | Linked cards, fine pointers only |
| marquee | translateX · 35s linear infinite | Constant motion, pausable |
| progress | scaleX · 666ms, origin left | Never animate width |

## Design tokens

| Token | Value | Role |
| --- | --- | --- |
| --ground | #F7F5F2 | Warm paper page ground |
| --ink | #1B1B1B | Headlines, nav, primary buttons |
| --soft | #8C877D | Secondary text, captions |
| --faint | #BBBAB3 | Muted marks, inactive dots |
| --line | #D2D2D2 | 1px hairlines and card borders |
| --dark | #141414 | Footer, dark cards |

Type: **Inter Tight** (display/body, weight 400, tight tracking) · **JetBrains Mono** (labels, nav, buttons). Radius: 6px controls · 8px cards · 14px nav · 50px pills.

## Run locally

No build step, no dependencies — one HTML file.

    # just open it
    open index.html

    # or serve it
    python3 -m http.server 8000
    # then visit http://localhost:8000

## Repository structure

    .
    ├── index.html                        # the live landing page (HTML + CSS + JS, single file)
    ├── assets/
    │   └── preview.svg                   # README preview artwork
    ├── docs/
    │   └── animation-design-system.md    # motion tokens, rules, vocabulary
    ├── .github/workflows/static.yml      # GitHub Pages deployment
    └── LICENSE

## Notes

- Stats and the testimonial on the page are **example figures**, labelled as such in the page itself — swap in real metrics before launch.
- Task names and people are placeholders for the ChronoTask product UI (Sprint 24 board, My Day, Focus Studio).
- Design language extracted from a measured taste canvas: warm paper ground, near-black tight type, colour only where it earns its place.

<div align="center"><sub>ChronoTask — every task, in its hour.</sub></div>