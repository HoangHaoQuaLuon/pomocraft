<div align="center">

# 🍅 PomoCraft

**A beautiful, distraction-free Pomodoro timer — single HTML file, zero dependencies.**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![HTML](https://img.shields.io/badge/Built%20with-HTML%2FCSS%2FJS-orange)](index.html)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

<br/>

> Stay in the zone. One tomato at a time. 🍅

<br/>

![PomoCraft Screenshot](https://raw.githubusercontent.com/YOUR_USERNAME/pomocraft/main/screenshot.png)

</div>

---

## ✨ Features

- 🎯 **Focus / Short Break / Long Break** modes with smooth transitions
- ⏱️ **Animated circular progress ring** — see time fly (or crawl)
- 📋 **Task list** — add tasks and tick them off as you go
- 📊 **Live stats** — pomodoros done, focus minutes, tasks completed, streak
- 🔔 **Web Audio beeps & chimes** — satisfying sounds with zero audio files
- ⚙️ **Fully configurable** — customize all durations, auto-start, long-break interval
- ⌨️ **Keyboard shortcuts** — `Space` play/pause · `R` reset · `S` skip
- 🌙 **Dark luxury UI** — no eye strain during long sessions
- 📱 **Responsive** — works on desktop and mobile
- 🚫 **Zero dependencies** — one HTML file, no npm, no build step

---

## 🚀 Quick Start

### Option 1 — Just open it (no install needed)

```bash
git clone https://github.com/YOUR_USERNAME/pomocraft.git
cd pomocraft
open index.html      # macOS
start index.html     # Windows
xdg-open index.html  # Linux
```

### Option 2 — Use it directly online

👉 **[Live Demo on GitHub Pages](https://YOUR_USERNAME.github.io/pomocraft)**

---

## 🎯 How It Works

PomoCraft uses the **Pomodoro Technique** developed by Francesco Cirillo:

1. 🍅 Work focused for **25 minutes** (one "Pomodoro")
2. ☕ Take a **5-minute short break**
3. 🔁 Repeat 4 times
4. 🛌 Take a **15-minute long break**
5. Repeat the cycle

This rhythmic pattern helps maintain **deep focus** while preventing mental fatigue.

---

## ⌨️ Keyboard Shortcuts

| Key       | Action          |
|-----------|-----------------|
| `Space`   | Play / Pause    |
| `R`       | Reset timer     |
| `S`       | Skip to next    |

---

## ⚙️ Settings

Click the ⚙️ icon to customize:

| Setting           | Default | Description                          |
|-------------------|---------|--------------------------------------|
| Focus duration    | 25 min  | Length of a focus session            |
| Short break       | 5 min   | Short break between sessions         |
| Long break        | 15 min  | Long break after N sessions          |
| Long break after  | 4       | Sessions before a long break         |
| Auto-start breaks | Off     | Automatically start breaks           |
| Auto-start focus  | Off     | Automatically start next focus block |

---

## 🛠️ Customization

Because it's a single HTML file, tweaking it is trivial. Open `index.html` and look for the `:root` CSS block near the top:

```css
:root {
  --bg:      #0b0e14;   /* Background */
  --accent:  #f59e0b;   /* Primary accent (ring, buttons) */
  --accent3: #22d3ee;   /* Break mode accent */
  --green:   #4ade80;   /* Long break accent */
  /* ... */
}
```

Change any color or duration to make it yours.

---

## 🤝 Contributing

Contributions are welcome! Ideas for features:

- [ ] Browser notifications
- [ ] Local storage for stats persistence
- [ ] Export stats as CSV
- [ ] Custom background sounds (rain, lo-fi, etc.)
- [ ] Themes (light mode, high contrast)
- [ ] PWA / installable app

**To contribute:**

```bash
git fork https://github.com/YOUR_USERNAME/pomocraft
# make your changes to index.html
git commit -m "feat: your feature"
git push
# open a Pull Request
```

---

## 📄 License

MIT © [YOUR_NAME](https://github.com/YOUR_USERNAME) — do whatever you want with it.

---

<div align="center">

Made with ☕ and too many pomodoros.<br/>
If this helped you focus, consider giving it a ⭐

</div>
