# pitch-ops · interactive prospecting playground

Single-page interactive dashboard for outbound consulting prospecting. Pick a bank, drill into operational bottlenecks via radial bubbles, and brainstorm solutions live.

**Live demo:** _add your Vercel URL once deployed_

## Features

- **8 banks** of realistic mock data (BKS, Oberbank, VP Bank, Hypo NOE, Hypo Tirol, HASPA, Lunar, Knab)
- **Radial bubble explorer** — center bubble = bank, ring 1 = problem categories, ring 2 = specific bottlenecks
- **Mouse-wheel zoom** anchored to cursor · click-and-drag pan · click bubbles to focus
- **Side panel** with evidence, solution sketch, expected impact, proof points, auto-drafted cold-email hook
- **Brainstorm tools** — checklist of ideas per bottleneck, sticky-note board (4 colors), persistent in browser localStorage
- **Filter & search**, severity heatmap, shuffle button to randomize mock data live

## Stack

Single self-contained HTML file. Vanilla JS + SVG. No build step. No external dependencies. No fetch — all data inlined.

## How to run

Open `index.html` in any modern browser. That's it.

## Deploy

This is a static site. Drop into:

- **Vercel:** Import Git Repository → select this repo → deploy. No build settings needed.
- **Netlify:** Drag the folder onto netlify.com/drop, or connect via Git.
- **GitHub Pages:** Settings → Pages → Source: main branch → /(root).

## License

Proprietary — by Samee Shaukat (independent agentic-AI consultant).
