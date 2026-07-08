# Math Arena 🧮

A **browser-based mental math trainer** for consulting (MBB-style case interviews) and quantitative-trading interview prep, with adaptive difficulty and timed drills.

> Personal project, browser prototype. Demonstrates algorithmic task generation and adaptive-difficulty design — a prototype, not a finished product.

## What this demonstrates
- **Algorithmic task generation** — 40+ pattern-specific generators across 9 categories (arithmetic, multiplication shortcuts, percentages, growth, multi-step reasoning).
- **Adaptive difficulty** — Smart Mode remembers per-pattern performance and adjusts difficulty accordingly.
- **Timed drills** — configurable seconds-per-question, mobile-style keypad, instant feedback, and worked-solution tips.
- **Zero-backend static app** — pure HTML/CSS/JS, no build step, no framework, local-only storage via browser `localStorage`.

## Tech stack
`HTML` · `CSS` · `JavaScript` (no framework, no build step)

## How it works
1. Pick a preset (Easy / Medium / Hard / Smart) or customize categories, difficulty, and timer.
2. Answer timed prompts via a mobile-style keypad; get instant feedback and an optional worked-solution tip.
3. Review session history and stats — Smart Mode adapts difficulty per pattern over time.

## Run locally
Open `index.html` directly in a browser, or:
```bash
git clone https://github.com/snowwhiteman42/math-arena.git
cd math-arena
npm start
```

## Notes
Personal learning project / prototype exploring adaptive-difficulty design and algorithmic task generation for interview-prep training. A native mobile version (React Native/Expo) is in progress separately. Not intended for production deployment.

## License
[MIT](LICENSE)
