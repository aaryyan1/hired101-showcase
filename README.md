<p align="center"><img src="logo.svg" alt="Hired101 logo" width="112" /></p>

# Hired101: job hunt autopilot

> **Showcase only.** This repository presents Hired101, a project I designed and built.
> The source code is private and is **not** included here. See [LICENSE](LICENSE): all rights reserved.

Hired101 is a local web app that runs the whole job hunt from one place. It finds the jobs you have a real chance
of getting, tailors your resume to each role without changing its design, fills application forms in a real Chrome
window, emails the closest HR contact, and tracks every reply.

![Mission control dashboard](screenshots/01-mission-control-dashboard.jpg)

---

## What it does

| Area | How it works |
|---|---|
| **Job discovery** | Pulls roles from official Greenhouse, Lever and Ashby board APIs (40+ seeded companies, more discovered automatically), public LinkedIn and Naukri listings, and remote boards. Duplicates are merged across sources. |
| **Hire-chance score** | Ranks every job by your realistic odds. It weighs skills overlap, title fit, years required against your experience, seniority, freshness, location and work mode, applicant count, and company type. An optional AI deep score adds a second opinion. |
| **Company intel** | AI research with web search covers startup vs. MNC, size, valuation and stage, rating, pros and cons, and an estimated package. Results are cached for 30 days. |
| **Resume tailoring** | Rewrites each line of a PDF resume **in place**, keeping the same position, font, size and colour. It shows a before/after diff and the ATS keyword score before → after. Nothing is invented. |
| **Assisted apply** | Playwright opens a real Chrome profile and fills the form: rules first, AI for the rest. It uploads the resume and cover letter. It pauses on unknown questions with a suggested answer, and you always press Submit. |
| **HR outreach** | Finds the closest recruiter or hiring manager and drafts a short, personal email. Every email waits for your approval, and sending stays inside Gmail-safe limits: daily cap, working hours, random gaps. |
| **Tracker** | Records company, role, job code, resume version and email thread for every application. Status updates automatically from your inbox: applied → assessment → interview → offer or rejected. |
| **Extras** | Follow-up drafts after 7 days, interview-prep sheets, reply rate per resume version (A/B), a ghost-job flag, and multiple profiles. |

## Screenshots

*The screenshots use a demo profile with fictional companies and data.*

### Jobs ranked by real chance of getting hired
![Ranked job matches](screenshots/02-ranked-job-matches.jpg)

### Hire-chance breakdown, skills match and company research
![Hire-chance breakdown](screenshots/03-hire-chance-breakdown.jpg)

### Apply queue: tailored resumes with ATS score before → after
![Apply queue](screenshots/04-apply-queue-tailored-resumes.jpg)

### Application tracker, updated from Gmail replies
![Application tracker](screenshots/05-application-tracker.jpg)

### HR outreach with approval and Gmail safety limits
![HR outreach](screenshots/06-hr-outreach.jpg)

## Tech stack

**Backend:** Python, FastAPI, SQLite (SQLModel), PyMuPDF for in-place PDF editing, Playwright for browser automation,
Gmail API (OAuth), Gemini / Claude for AI, background task queue, local encryption of secrets.

**Frontend:** React, TypeScript, Vite, Tailwind CSS v4, Motion.

**Design principles:** Hired101 runs locally and keeps your data on your machine. It never uses your own accounts for
scraping, and it never submits an application or sends an email without your say-so.

## Website

Home page and privacy policy: https://aaryyan1.github.io/hired101-showcase/

---

© 2026 Aaryyan Bahl. All rights reserved. No part of this project may be copied, used, modified or distributed
without written permission.
