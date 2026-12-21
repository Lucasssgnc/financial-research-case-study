# Financial Research and Decision Intelligence

Designed and developed by **Lucas Guinnot Cumplido**

GitHub: [https://github.com/Lucasssgnc](https://github.com/Lucasssgnc) · LinkedIn: [https://www.linkedin.com/in/lucas-guinnot-cumplido-0b4263329/](https://www.linkedin.com/in/lucas-guinnot-cumplido-0b4263329/)

**Language:** [English](README.md) · [Español](README.es.md)

## Open the case study

**[Open the live GitHub Pages case study](https://lucasssgnc.github.io/financial-research-case-study/)**

**Interactive Archify diagrams**

- [Ecosystem architecture](https://lucasssgnc.github.io/financial-research-case-study/diagrams/ecosystem.html)
- [Financial data lifecycle](https://lucasssgnc.github.io/financial-research-case-study/diagrams/data-flow.html)
- [Decision evaluation and risk controls](https://lucasssgnc.github.io/financial-research-case-study/diagrams/decision-controls.html)
- [Trading Agent / Investment Hub integration status](https://lucasssgnc.github.io/financial-research-case-study/diagrams/integration-status.html)

A recruiter-focused, local-first case study of two complementary systems: Trading Agent, a deterministic financial research and simulation engine, and Investment Hub, an authenticated investment-intelligence application. They are presented as two technical modules, **not as one operationally integrated platform**.

## Open locally

Open `index.html` in a modern browser. The page uses local CSS and JavaScript. Each Archify diagram also has a standalone HTML view and SVG/PNG preview in `diagrams/`. No private API connection is needed. The language switch follows the selected language across the corresponding page routes and does not depend on browser storage.

## Technical boundaries

- Trading Agent's supported M1 path uses synthetic fixture input, simulated execution and a deterministic no-AI adapter. Provider acquisition and data-quality capabilities are separate from that replay path.
- Investment Hub includes authenticated data and structured-intelligence boundaries. Its inspected Daily Briefing path maps supplied structured content; it is not evidence of LLM-generated briefing text.
- A Broker Lab publisher/receiver bridge exists in source, but Hub-side receiver work is uncommitted, current V1/V2 contract copies differ, and no active deployment or production connection is verified. Operational integration status: **DISCONNECTED**.
- Test definitions were inspected but not run for this case study. No profitability, autonomous profitable trading, production reliability or live integration is claimed.

## Package contents

- `assets/` — page styling and responsive navigation behavior.
- `diagrams/` — four interactive Archify HTML diagrams and SVG/PNG previews.
- `es/` — complete Spanish page and translated interactive diagrams and SVG previews.
- `ATTRIBUTIONS.md` — diagram/font/mark notice and reuse guidance.

Internal evidence matrices, repository paths, audit reports, hashes and review notes are maintained in a separate private review package.
