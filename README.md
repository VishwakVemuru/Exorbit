# 🪐 Exorbit

A browser-based orbital mechanics simulator with real physics. Visualise satellite trajectories, orbital transfers, and gravitational dynamics — all running in real time in the browser.

**Live demo → [exorbit-beta.vercel.app](https://exorbit-beta.vercel.app/)**

---

## Features

- **Real orbital physics** — trajectories computed using Newtonian gravitational mechanics
- **Live visualisation** — watch orbits trace out in real time
- **Interactive controls** — adjust orbital parameters and see the effect immediately
- **Gravitational dynamics** — accurate simulation of bodies under gravitational influence
- Fully browser-based — no install, no server, just open and run
- Responsive design — works on desktop and mobile

---

## Physics Behind It

Exorbit uses Newtonian mechanics to simulate motion under gravity:

| Concept | Formula |
|---|---|
| Gravitational force | `F = G · m1 · m2 / r²` |
| Orbital velocity | `v = √(GM / r)` |
| Escape velocity | `ve = √(2GM / r)` |
| Orbital period | `T = 2π · √(a³ / GM)` |

Numerical integration is used to evolve position and velocity over time, giving realistic trajectory behaviour including elliptical orbits and gravitational curves.

---

## Tech Stack

- HTML5 Canvas (for rendering)
- CSS3
- Vanilla JavaScript
- Custom physics engine — no external libraries

---

## Getting Started

```bash
git clone https://github.com/your-username/exorbit
cd exorbit
open index.html
```

Or visit the live deployment at [exorbit-beta.vercel.app](https://exorbit-beta.vercel.app/)

---

## Deployment

Deployed on **Vercel** as a static site.

1. Fork this repo
2. Go to [vercel.com](https://vercel.com) → New Project
3. Import the repo → Deploy

---

## Roadmap

- [ ] Multi-body simulation
- [ ] Hohmann transfer visualiser
- [ ] Real planet/moon data presets
- [ ] Export orbital data as CSV

---

## About

Built by **Vishwak Vemuru** — part of an ongoing interest in aerospace engineering and space mechanics.  
Exorbit started as a way to visually understand the orbital physics that governs real satellite missions.
