# 🪢 Neon Unravel

**Tangle puzzler — steer snaking light-strands out of packed grids.**

[![Get it on Google Play](https://img.shields.io/badge/Google%20Play-Neon%20Unravel-414141?style=for-the-badge&logo=google-play&logoColor=white)](https://play.google.com/store/apps/details?id=com.refaz.neonunravel)

> Currently in **closed testing** on Google Play. The link above opens the listing;
> you need to be on the tester list to install.

---

### 🎮 About The Game

A board packed edge to edge with glowing, snaking light-strands. Each one has a head, a colour, and a matching port somewhere on the rim. Grab a head, drag it, and the whole body follows it through the grid like a snake — free-form, any direction, wherever there's room.

The catch is that there usually *isn't* room. Strands lie across each other's only routes. Extract one and the cells it vacates become the corridor another one needs. The puzzle isn't dexterity — it's working out the order, and sometimes shuffling a strand aside without pulling it out at all.

By the later levels the board sits at under 13% empty space, most strands can't move at all when you start, and there is often exactly one correct move available at any moment.

---

### 🕹️ Features

- **Snake-follow movement** — drag the head anywhere; the body trails behind it through open cells, bending freely around corners
- **Ice blocks with countdowns** — a frozen strand is undraggable until N *others* have escaped; the counter ticks down as you extract them, then shatters
- **Rock walls, crates and colour gates** — corridor-pinching obstacles and gates that only let a matching colour through
- **Jigsaw-shaped boards** — irregular outlines with alcoves and one-cell corridors, not plain rectangles
- **Repositioning puzzles** — some levels can't be solved by extraction order alone; you must move a strand out of the way without exiting it
- **Chain bonuses, star ratings and coins** — stars are graded against the solver's optimal solution length, so every level has a mastery target
- **Rewarded-ad hints and time extensions**
- **60 FPS Canvas rendering**, single self-contained HTML file, zero external dependencies

---

### 🧪 Engineering Notes

The interesting problem here isn't rendering — it's **guaranteeing every generated level is both solvable and actually hard**.

**Solvability by construction.** Levels are built backwards. Starting from an empty board, strands are placed in reverse of their intended escape order, each grown out of its own port through cells that are free at the time of placement. Replaying that in reverse is a provably valid solution. An entirely independent A\* solver — which never sees the construction record — then re-derives a solution from scratch and replays it move-for-move to confirm it.

**Difficulty by measurement.** Solvable isn't the same as interesting. A separate analysis pass scores each candidate level on branching factor, free-space ratio, how many strands are blocked at the start, whether repositioning is required, and how many distinct valid orderings exist. Levels that score below the target band for their level number are **thrown away and regenerated**. Difficulty is measured, not guessed.

**Verified across the progression:**

| Level | Score | Label | Free space | Strands | Blocked at start |
|------:|------:|:------|-----------:|--------:|-----------------:|
| 1 | 20 | Easy | 55.3% | 5 | 1 / 5 |
| 20 | 65 | Hard | 19.6% | 7 | 4 / 7 |
| 50 | 69 | Hard | 15.1% | 10 | 6 / 10 |
| 75 | 85 | Very Hard | 12.9% | 12 | 8 / 12 |

**178 automated tests** across three suites — headless engine, browser gameplay, and a real-device suite performing genuine CDP touch drags, asserting rendered screen brightness, and checking every touch target against mobile ergonomic minimums on three phone aspect ratios.

---

### 💻 Tech Stack

- **Vanilla JavaScript (ES6+)** — pure engine, zero frameworks
- **HTML5 Canvas 2D API** — all rendering and UI drawn on one canvas
- **WebAudio API** — fully synthesized sound effects
- **Kotlin / Android WebView** — native wrapper for Google Play
- **Google Play Billing + AdMob** — remove-ads IAP and rewarded video
- **GitHub Actions** — CI building signed release AABs

---

### 📱 Google Play

https://play.google.com/store/apps/details?id=com.refaz.neonunravel

Currently in closed testing on Google Play.

---

**Creator:** Zafer Yorganci
