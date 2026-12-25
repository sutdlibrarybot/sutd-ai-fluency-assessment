# SUTD AI Fluency Assessment — Working Interactive Assessment

A standalone, clickable **SUTD AI Fluency Assessment**: anyone can take it anonymously (no login), choose General / external or one of five SUTD groups, give a pre-test self-estimate, complete six role-tailored practical tasks, and receive a private three-chapter report.

**Live site:** https://sutdlibrarybot.github.io/sutd-ai-fluency-assessment/

## About

- Single static page (`index.html`) with no backend or build step.
- **Working deterministic assessment.** Scoring is rule-based in the browser (`window.SUTD_FLUENCY_SCORER`). No AI API key is needed yet.
- Six tracks (Student — UG, Student — PG, Faculty, Research staff, Admin staff, General / external), each with six tasks covering all 6 dimensions and 14 criteria.
- The scorer returns the per-criterion JSON shape in the grading backend spec, so it can later be swapped for an approved AI grader such as Azure OpenAI / Microsoft Foundry without changing the report, PDF, Gaps or Top 20 views.
- A `D5 < 4` responsible-use result shows a gentle amber **Safety first** recommendation. It is never a penalty or lockout.
- Personal results and Top 20 opt-in (off by default) are stored only in the visitor's browser (`localStorage`).
- Cohort baselines on the Gaps dashboard and the Top 20 boards are **simulated pilot data** until real database storage is connected. Groups with fewer than 10 responses are hidden.
- **Save PDF** exports the three-chapter report as 4 A4 pages in the light Forest theme.

## Run locally

Open `index.html` in any modern web browser.
