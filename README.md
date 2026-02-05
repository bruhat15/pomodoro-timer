# Pomodoro Timer

A minimal, professional Pomodoro focus timer for deep work. Single-file web app—no frameworks, no sign-up.

![Pomodoro Timer](https://img.shields.io/badge/vanilla-HTML%20%7C%20CSS%20%7C%20JS-efefef?style=flat-square)

## Features

- **Flexible duration** — Choose 15, 25, or 45 minute sessions
- **Progress bar** — Visual countdown that shrinks as time elapses
- **Sound alert** — Soft notification when the timer reaches zero (HTML audio + Web Audio fallback)
- **No sign-up** — Use locally in your browser; no account required
- **Accessible** — ARIA labels, focus states, and keyboard-friendly controls
- **Mobile-friendly** — Responsive layout and touch-friendly buttons

## How to use

1. Open `index.html` in a modern browser (or host it on any static server).
2. Select a session duration (15, 25, or 45 minutes).
3. Click **Start** to begin the countdown.
4. Use **Pause** to stop and **Reset** to restore the full duration.
5. When time is up, you’ll see “Time’s up!” and hear a short alert.

## Tech stack

- **HTML5** — Semantic structure and `<audio>` for the alarm
- **CSS3** — Variables, transitions, keyframe animations, responsive layout
- **Vanilla JavaScript** — `setInterval`-based timer, single state object, no libraries

## Project structure

```
pomodoro-timer/
├── index.html   # Single file: markup, styles, and script
└── README.md    # This file
```

## License

MIT (or your preferred license).
