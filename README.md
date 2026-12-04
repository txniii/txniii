<p align="center"><img src="f1-hero.png" alt="Marco Antonio Bautista, Electrical and Computer Engineer building toward Formula 1" width="100%"></p>

<p align="center">
  <a href="mailto:mabautista358@gmail.com"><img src="https://img.shields.io/badge/Status-Open%20to%20Work-00C853?style=flat-square" alt="Open to work"></a>
  <img src="https://img.shields.io/badge/B.S.%20ECE-NJIT%20%2726-0d1117?style=flat-square" alt="B.S. ECE, NJIT 2026">
  <img src="https://img.shields.io/badge/Location-New%20Brunswick%2C%20NJ-0d1117?style=flat-square" alt="New Brunswick, New Jersey">
  <img src="https://img.shields.io/badge/Focus-Embedded%20%2F%20Motorsport-FF1801?style=flat-square" alt="Embedded and motorsport engineering">
  <img src="https://img.shields.io/badge/Repos-21-0d1117?style=flat-square" alt="21 public repositories">
</p>

<p align="center">
  <a href="#projects">01&nbsp;Projects</a> &nbsp;·&nbsp;
  <a href="#career-telemetry">02&nbsp;Telemetry</a> &nbsp;·&nbsp;
  <a href="#garage">03&nbsp;Garage</a> &nbsp;·&nbsp;
  <a href="#experience">04&nbsp;Experience</a> &nbsp;·&nbsp;
  <a href="#why-formula-1">05&nbsp;Why&nbsp;F1</a> &nbsp;·&nbsp;
  <a href="#contact">06&nbsp;Contact</a>
</p>

> I'm Marco Antonio Bautista — an Electrical and Computer Engineer from New Brunswick, NJ, NJIT B.S. ECE, May 2026. I build the tools I wish I had on the pit wall: telemetry, timing, and data systems that turn raw sensor and session data into a decision.
>
> The through-line is simple. Hardware that has to work in the real world — ESP32, sensors, motors, PCBs — and software that makes what it measures readable in seconds. That is what I want to do in Formula 1.

**How to read this profile:** tap a project card and it opens the repo — or jumps to its briefing below. Every briefing expands. The garage is the full stack, with how often I actually reach for each tool.

---

### Timing tower — right now

| POS | | | GAP |
| --- | --- | --- | --- |
| **P1** | **Marco Antonio Bautista** | **BAU · NJIT ECE '26** | — |
| | Location | New Brunswick, NJ — open to central NJ, NYC, and remote | |
| | Degree | B.S. Electrical & Computer Engineering, NJIT, May 2026 | |
| | Core | Embedded systems · C/C++ · Python · ESP32 · PCB design · data acquisition | |
| | Goal | Formula 1 — motorsport engineering, telemetry, and race systems | |
| | Status | **Open to work** — first full-time engineering role | |
| | Contact | [mabautista358@gmail.com](mailto:mabautista358@gmail.com) · [linkedin.com/in/txniiii](https://www.linkedin.com/in/txniiii) | |

---

<a id="career-telemetry"></a>
## Career telemetry

<p align="center"><img src="f1-journey.png" alt="Career telemetry: high school, NJIT, B.S. ECE, Formula 1" width="100%"></p>

| Sector | Lap | What happened |
| --- | --- | --- |
| **S1** | High School — New Brunswick HS | Diploma. Started watching racing at 4, with *Cars* — it never left. |
| **S2** | NJIT — Electrical & Computer Engineering | B.S. ECE. Embedded systems, digital logic, CAD, programming. Peer Mentor, SHPE Community Outreach Director. Prototyping class: hand and power tools, wood cutting, 3D printing, laser cutting, soldering, foil press, wiring, Arduino, ESP32, CAD. |
| **S3** | May 2026 — Graduated | B.S. ECE, NJIT. Smart-Auger and F1 Planner shipped. First full-time job hunt begins. |
| **S/F** | Formula 1 | The destination. Not a poster on the wall — the engineering target every project here is pointed at. |

---

<a id="projects"></a>
## Projects — tap a card to open it

### Row 1 — the F1 systems

<p align="center">
<a href="#telemetry-logger"><img src="f1-card-1.png" alt="P1 Telemetry Logger" width="32%"></a>
<a href="#smart-auger-feeder"><img src="f1-card-2.png" alt="P2 Smart-Auger Feeder" width="32%"></a>
<a href="https://github.com/txniii/f1-planner"><img src="f1-card-3.png" alt="P3 F1 Planner" width="32%"></a>
</p>

### Row 2 — the pit wall, built out

<p align="center">
<a href="https://github.com/txniii/Race-Engineer-Dashboard"><img src="f1-card-4.png" alt="P4 Race Engineer Dashboard" width="32%"></a>
<a href="https://github.com/txniii/openpit"><img src="f1-card-5.png" alt="P5 Open Pit Wall" width="32%"></a>
<a href="https://github.com/txniii/Personal-Portfolio-Website"><img src="f1-card-6.png" alt="P6 Personal Portfolio" width="32%"></a>
</p>

> Tyre key, like the real thing: **S** = soft, fastest over one lap. **M** = medium, the balanced stint. **H** = hard, built to last. The letter on each card is the compound I would put that project on.

---

## Engineering briefings — tap to expand

<a id="race-engineer-dashboard"></a>
<details open>
<summary><b>P4 · Race Engineer Dashboard — the live pit wall</b> · Python · Streamlit · OpenF1 API</summary>

<br>

A Formula 1 race-engineer dashboard. Pick a Grand Prix weekend and a session, and it reads like a pit wall: lap pace by driver, weather, race control messages, driver telemetry, track trace, stint summaries, and team radio.

**What it does**
- Grand Prix weekend and session selector
- Lap pace chart by driver, fastest-lap summary, and session overview cards
- Driver drilldown: sector summary, telemetry traces, track map
- Position / interval history, stint table, race control feed
- Weather trend panel, auto-refresh for active sessions, optional team radio playback

**Why Streamlit:** it ships a polished analytics dashboard faster than Flask for a first version, deploys cleanly on Streamlit Community Cloud, and can still move to Render later.

**Run it:** `pip install -r requirements.txt` → `streamlit run app.py`

**Next:** tyre-compound strategy overlays, teammate delta comparisons, yellow-flag / safety-car / rain alerts, historical session comparison, lap-analysis CSV export.

🔗 [github.com/txniii/Race-Engineer-Dashboard](https://github.com/txniii/Race-Engineer-Dashboard)
</details>

<a id="open-pit-wall"></a>
<details>
<summary><b>P5 · Open Pit Wall — replay F1 timing as if it were live</b> · Python 3.11+ · FastF1 · WebSocket</summary>

<br>

A Python system for replaying previously recorded F1 timing and telemetry as a simulated live WebSocket broadcast — so dashboards, overlays, and visualisations can be tested against a realistic motorsport feed without live telemetry access.

**What it does**
- Interactive terminal flow: pick a season, weekend, and session
- FastF1-powered download pipeline and cached replay files
- Local WebSocket broadcaster with channel subscriptions: telemetry, leaderboard, race control, weather, lap updates
- Replay controls: play, pause, fast-forward, rewind, restart, speed — `play` · `pause` · `ff` · `rw` · `restart` · `speed <value>`

**How it is used**
```bash
open-pit-wall
open-pit-wall replay --data-file /path/to/session.json --speed 1.0 --autoplay
```

**Example included:** `examples/driver-telemetry-trace` — subscribe to one driver's telemetry channel and print speed, throttle, brake, and gear per frame (`python3 main.py --driver VER`).

**Data:** stored outside the repo by default — `~/.config/open-pit-wall` (macOS/Linux) or `%APPDATA%\open-pit-wall` (Windows). Override with `OPEN_PIT_WALL_HOME`.

🔗 [github.com/txniii/openpit](https://github.com/txniii/openpit)
</details>

<a id="f1-planner"></a>
<details>
<summary><b>P3 · F1 Planner — plan and explore the season</b> · Python · Docker · C++ · PHP · CSS · Render</summary>

<br>

A Formula 1 web app to plan, visualise, and interact with season data — built with a motorsport look and feel, and the project that taught me how much of race engineering is data preparation, not just display.

**Numbers, from the build**
- **20+ seasons** of data covered
- **Manual data prep down ~80%**
- **Repeat page loads up ~40%**

**Stack:** Python, Docker, C++, PHP, CSS — deployed on Render.

🔗 [github.com/txniii/f1-planner](https://github.com/txniii/f1-planner)
</details>

<a id="smart-auger-feeder"></a>
<details>
<summary><b>P2 · Smart-Auger Feeder — multi-pet identification and dispensing</b> · Python · C/C++ · MATLAB · ESP32</summary>

<br>

An automated pet feeder that identifies multiple pets and dispenses the right portion through an auger mechanism. A closed-loop system: sensor fusion, load-cell / sensor reading, auger motor control — with real reliability constraints, not a demo on a bench.

**Numbers, from the build**
- **Dispensing errors down ~70%**
- **500+ feeding events logged**
- **Tuning time: hours → under 10 minutes**

**Stack:** ESP32 in C/C++, Python, MATLAB. Sensors, PCB design, instrumentation, controls.

*Repo: not public — built as an NJIT project. Code walkthrough on request.*
</details>

<a id="telemetry-logger"></a>
<details>
<summary><b>P1 · Telemetry Logger — real-time vehicle data acquisition</b> · C/C++ · Sensors · PCB</summary>

<br>

A vehicle data logger that captures real-time sensor data — speed, acceleration, temperature, and more — with custom firmware, structured for post-session analysis the way motorsport teams do it.

**What it is for:** the same question every F1 team asks after a session — what did the car actually do, lap by lap, and what do we change next?

**Stack:** C/C++, embedded systems, data acquisition, sensors, PCB design.

*Status: in build — no public repo yet. The logger is the next lap after the Race Engineer Dashboard and Open Pit Wall.*
</details>

<a id="personal-portfolio"></a>
<details>
<summary><b>P6 · Personal Portfolio — React + Gemini F1 hub</b> · React 19 · TypeScript · Gemini 2.5 Flash</summary>

<br>

Not a static resume. A digital twin of what I can build — full-stack engineering, AI integration, and complex system visualisation in one place.

**Inside**
- **Neural Interface (J.A.R.V.I.S.):** Gemini 2.5 Flash agent, context-aware on my resume and F1 technical regulations, with function calling for live standings, driver comparison, and project filtering — plus a local heuristic fallback if the API drops.
- **F1 Telemetry Hub:** HTML5 Canvas aero visualiser, Monte Carlo-style strategy engine (tyre degradation vs. pit delta), React pit-stop simulator modelled on real mechanic light systems.
- **Reality Distortion UI:** Apple-inspired glassmorphism, micro-interactions, bento grids — information density built for fast scanning.
- **Mission Log:** debriefs from SHPE and ALPFA, and upcoming objectives as digital tickets.

🔗 [github.com/txniii/Personal-Portfolio-Website](https://github.com/txniii/Personal-Portfolio-Website)
</details>

---

<a id="garage"></a>
## Open the garage — the stack

<p align="center"><img src="f1-garage.png" alt="Technical skills: power unit rev lights and setup sheet" width="100%"></p>

In the image, the rev lights are how often I reach for a tool — not a self-rated score. The tables below are the same stack, in text, so it is searchable.

### Power unit — core

| Tool | Where I use it |
| --- | --- |
| **C / C++** | ESP32 firmware, Smart-Auger motor and sensor control, telemetry logger |
| **Python** | Data, FastF1, Streamlit dashboards, Open Pit Wall, automation |
| **MATLAB** | Smart-Auger tuning and analysis, signal processing |
| **Embedded systems** | ESP32, Arduino, sensors, instrumentation, PCB design, soldering |
| **Data acquisition** | Sensor reading, logging 500+ feeding events, lap and session data |

### Setup sheet — CAD, simulation, software, electrical

| Group | Tools |
| --- | --- |
| **CAD & sim** | Fusion 360 · SolidWorks · CATIA · AutoCAD · ANSYS · NUMECA · Simulink |
| **Software** | JavaScript · SQL · PHP · HTML / CSS · Linux · Git / GitHub · Docker · Render |
| **Electrical** | Instrumentation · Industrial controls · Signal processing · Circuit design · 3D printing · Power systems |

### Hands-on — from the NJIT prototyping class

Hand and power tools, wood cutting, 3D printing, laser cutting, soldering, foil press, wiring, Arduino, ESP32, CAD. Real bench work, not just coursework on paper.

---

<a id="experience"></a>
## Experience — the race so far

| Role | Org | Dates | What I did |
| --- | --- | --- | --- |
| **Technical Project Manager Intern** | JT Kiett & Associates, New York, NY | Jun–Aug 2025 | 20+ podcast episodes, 95% on-time production. Wix SEO, Mailchimp coordination time −30%, 3 sizzle reels. |
| **Peer Mentor** | NJIT | Aug 2025–May 2026 | 45+ students in embedded systems, digital logic, CAD, and programming. Course completion +60%, exam performance +25%. |
| **Financial Literacy & Entrepreneurship Associate** | Creative Financial Investments LLC (Remote) | Feb–May 2026 | 15+ student / family groups. Assessment scores ~+25%. |

### Leadership

**Community Outreach Director — NJIT SHPE, May 2025–May 2026**
- Membership **+90%, to 180+**
- **10+ outreach programs reaching 1,000+ people**
- Mentorship network: **120+ sessions**, mentee internship placement **+35%**

### Certifications

AT&T Technology Academy · IBM Accelerating Deep Learning with GPUs · Cisco Computer Hardware Basics · Cisco Networking Essentials · IBM Prompt Engineering for Everyone · Google Data Analytics (in progress)

---

## GitHub, live

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=txniii&show_icons=true&theme=dark&hide_border=true&bg_color=0d1117&title_color=ff1801&icon_color=ff1801&text_color=ffffff" alt="Marco's GitHub stats" width="49%">
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=txniii&layout=compact&theme=dark&hide_border=true&bg_color=0d1117&title_color=ff1801&text_color=ffffff" alt="Most used languages" width="49%">
</p>

<p align="center">
  <img src="https://github-readme-streak-stats.herokuapp.com/?user=txniii&theme=dark&hide_border=true&background=0d1117&ring=ff1801&fire=ff1801&currStreakLabel=ffffff" alt="GitHub contribution streak" width="100%">
</p>

---

## Next lap — what I'm building now

- **FastF1 Telemetry Dashboard** — the fastest win for the resume this week: real session telemetry, sector analysis, and driver comparison, built on the Open Pit Wall feed.
- **Telemetry Logger, to a public repo** — firmware, PCB, and post-session analysis, so P1 stops being a card and becomes code you can read.
- **Open Pit Wall extensions** — tyre strategy overlays and teammate deltas, the same features queued for the Race Engineer Dashboard.

No vapourware here: if it says *in build*, it is in build. If it has a repo, the card opens it.

---

<a id="why-formula-1"></a>
<details>
<summary><b>Why Formula 1?</b></summary>

<br>

It started when I was 4 years old, watching *Cars*. It grew into a passion for real racing and for the engineering behind every tenth of a second: the aerodynamics, the telemetry, the tyre strategy, the relentless iteration.

Formula 1 is the pinnacle of applied engineering, and there is nowhere else I want to be.

</details>

<p align="center"><img src="f1-radio.png" alt="Team radio: I'm not waiting for permission to pursue this dream." width="100%"></p>

---

<a id="contact"></a>
<p align="center"><a href="mailto:mabautista358@gmail.com"><img src="f1-flag.png" alt="Green flag: seeking opportunities in motorsport engineering. Get in touch." width="100%"></a></p>

<p align="center">
<a href="https://www.linkedin.com/in/txniiii"><img src="f1-linkedin.png" height="48" alt="LinkedIn"></a>
<a href="mailto:mabautista358@gmail.com"><img src="f1-email.png" height="48" alt="Email"></a>
<a href="https://github.com/txniii"><img src="f1-github.png" height="48" alt="GitHub"></a>
</p>

<p align="center"><i>To finish first, first you must finish. But to make it to the grid, you have to dare to start.</i></p>
