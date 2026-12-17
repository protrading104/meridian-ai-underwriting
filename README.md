# Meridian — AI Underwriting & Risk Desk

A real-time insurance **underwriting dashboard** that scores policy applications, prices premiums step-by-step, and shows the portfolio at a glance. Built as a self-contained front-end demo for a fictional insurer ("Meridian Insurance").

## What it does

- 📥 **Underwriting queue** — live policy applications (Auto / Home / Health / Term Life), each scored and priced in real time.
- 🧮 **Step-by-step pricing** — transparent premium calculation per applicant: base rate → sum insured → age factor → health factor → prior-claims factor → computed risk score → monthly premium.
- 🟢 **Decisioning** — Approved / Referred / Declined with a risk-score bar.
- 📊 **Portfolio analytics** — gross written premium, loss ratio, premium by product, risk distribution, premiums vs. claims, net margin.

## Stack

- **HTML / CSS / JavaScript** (single file, no build step)
- **Chart.js** (KPI sparklines, bar / doughnut / line charts)
- Deterministic risk-scoring & premium-pricing logic in vanilla JS

## Demo

| | |
|---|---|
| ![Underwriting desk](screenshots/01-underwriting-desk.png) | ![Portfolio analytics](screenshots/02-portfolio-charts.png) |

🖥️ **Run it:** open [`dashboard/meridian-underwriting.html`](dashboard/meridian-underwriting.html) in any browser.

### ▶️ Video walkthrough

<video src="https://github.com/protrading104/meridian-ai-underwriting/raw/main/media/demo.mp4" controls muted width="100%"></video>

_(If the player doesn't load, [open the video here](media/demo.mp4).)_

---
_Portfolio demo. "Meridian Insurance" is fictional; all figures are sample data._
