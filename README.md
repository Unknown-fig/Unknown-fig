### Hi, I'm Utsab

I build software for public systems and for the browser. Most of my work lands in two places: **civic and public-sector tooling** — procurement, food supply chains, cyber-safety — and **browser-native systems**, where the whole thing runs client-side with no backend to hide behind.

Based in Noida, India. Currently studying the parts I skipped: simulation, graphics pipelines and lower-level performance.

`TypeScript` · `Python` · `React` · `Three.js` · `Node` · `Vite` · `WebGL` · `Playwright`

---

## Featured work

**[AnnaSetu](https://github.com/Unknown-fig/AnnaSetu)** · [live demo](https://annasetu-psi-woad.vercel.app/godown)
An integrated PDS supply chain portal under the National Food Security Act. Automates statutory FIFO warehouse allocation, synchronises e-PoS dealer receipts and reconciles stock against allocation, so a godown's dispatch order is derived from the rules rather than from a spreadsheet.
`JavaScript` · `FIFO allocation engine` · full-stack

**[MahaProcure](https://github.com/Unknown-fig/MahaProcure)** · [live demo](https://maha-procure-taupe.vercel.app/)
A regulatory sandbox and statutory procurement platform that lets municipal corporations pilot and legally procure unproven deep-tech from DPIIT-recognised startups without the usual tender deadlock. The hard part was not the UI: it was encoding procurement law as a workflow that a clerk can follow.
`JavaScript` · `workflow design` · `govtech`

**[CyberShield](https://github.com/Unknown-fig/CyberShield)**
An AI cyber-safety suite for India, shipping as a Manifest V3 Chrome extension. Detects UPI fraud, extortion, job scams and phishing with deterministic regex rules first, then Gemini reasoning on top, and generates court-admissible evidence dossiers under Bharatiya Sakshya Adhiniyam 2023 §63 with SHA-256 hashing.
`React` · `Chrome MV3` · `Gemini` · `bilingual EN/HI`

**[TRAMAC](https://github.com/Unknown-fig/TRAMAC)** · [play in browser](https://unknown-fig.github.io/TRAMAC/)
A browser racing game: twelve licensed GLB car bodies, a paint and tune studio, five original spline-built circuits and a lap clock. Three.js + Vite, fully static. Fixed 120 Hz physics with an accumulator, so handling is frame-rate independent, and a generic adapter that makes twelve unrelated GLB exports behave as one rig.
`Three.js` · `WebGL` · `custom physics` · `MIT`

**[Stockie](https://github.com/Unknown-fig/Stockie)**
A free, no-signup NSE market-structure terminal: scans every NSE-listed stock, scores the shape of each move 0–100, draws the order block behind it and prints three long and three short ideas with entry, stop and targets. After the close it grades every published pick in a paper ledger, and the whole terminal runs locally on Node with no dependencies to install.
`Node.js` · `market structure` · `paper trading` · `no-signup`

**[SpatialLens 3D](https://github.com/Unknown-fig/Spatial-Storyteller)**
Turns any image into an interactive 2.5D displacement scene with live computer-vision telemetry. Florence-2 and Depth Anything v2 run locally in a web worker through transformers.js, on WebGPU with a WASM fallback — no backend, and fully offline after first load.
`React` · `TypeScript` · `transformers.js` · `WebGPU`

**[MCX-BullionSpread](https://github.com/Unknown-fig/MCX-BullionSpread)** · [live demo](https://bullionspread.vercel.app/)
Relative-value and statistical arbitrage intelligence for MCX gold futures: 1 g 999-purity normalisation across contract sizes, dynamic Z-score spread modelling and liquidity safety rails.
`Python` · `quant research` · `data engineering`

**[SongBuddy](https://github.com/Unknown-fig/SongBuddy)** · [live demo](https://songbuddy-swart.vercel.app/)
A streaming-first audio client that buffers in memory from YouTube Music's CDN, with synchronised karaoke lyrics and a companion extractor CLI.
`Python` · `MIT`

---

## Smaller builds

| Project | What it does |
| --- | --- |
| [AeroWeather](https://unknown-fig.github.io/AeroWeather/) | Weather app with layered sky visuals and radar, on Open-Meteo. No framework, no build step. |
| [AirCanvas](https://github.com/Unknown-fig/AirCanvas) | Next.js 3D drawing canvas driven by hand gestures, with depth sensing and particle trails. |
| [Gas-Leak-Detection-IoT-Dashboard](https://github.com/Unknown-fig/Gas-Leak-Detection-IoT-Dashboard) | Arduino telemetry to live dashboard through a Python bridge, with sensor alerting. |
| [Attendance PWA](https://github.com/Unknown-fig/Attendance--pwa) | Offline-ready attendance tracking as an installable PWA. |
| [Expense-Personal-Ledger](https://unknown-fig.github.io/Expense-Personal-Ledger/) | Local-first expense tracker, plain HTML/CSS/JS. |
| [Delhi-Metro-fare-route-CLI](https://github.com/Unknown-fig/Delhi-Metro-fare-route-CLI) | Metro routing and fare calculation over a station graph with Dijkstra. |
| [ipl-cricket-stats-cli](https://github.com/Unknown-fig/ipl-cricket-stats-cli) | IPL statistics in the terminal. |
| [Habit tracker CLI](https://github.com/Unknown-fig/Habit-workout-streak-tracker-CLI-file-based-) | Workout logging with streaks and a text calendar, backed by JSON/CSV. |

---

## How I work

- **Ship the loop, cut the pipeline.** Every project here scopes deliberately to what can be finished and verified, and says what was left out.
- **Tests that actually run.** Physics suites in plain Node, headless browser flows that drive the real UI, and a production build check that asserts the dev hooks are gone.
- **No server where a server is not needed.** `localStorage`, static builds and client-side inference wherever the problem allows it.

## Elsewhere

[Portfolio](https://unknown-fig.github.io/) · [GitHub](https://github.com/Unknown-fig)
