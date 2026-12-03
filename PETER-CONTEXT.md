# Context for continuing Peter's job search

Read this before helping Peter. It summarizes a long working session (16 Nov to 3 Dec 2026) so any Claude session can pick up where it left off. Last updated 3 Dec 2026.

## Who and what

- Peter A. Odejobi (he/him), Senior Frontend Engineer, 5+ years (React, Next.js, TypeScript), banking and fintech: First Bank (Senior, Aug 2025 to now) and Consistent Trust Microfinance Bank (Intermediate Jun 2023 to Aug 2025, Junior May 2021 to Jun 2023). National Diploma in Engineering, Yaba College of Technology (2022).
- Goal: Canadian permanent residence through an employer-driven pathway. He wants ONLY jobs he is eligible for:
  - RCIP (Rural Community Immigration Pilot, permanent program from 1 Jan 2027): job in a participating community, at an employer that community has designated.
  - AIP (Atlantic Immigration Program): employer designated by NB, NS, PEI or NL. As of late Nov 2026 only Newfoundland and Labrador accepts software candidates living abroad.
  - Alberta Accelerated Tech Pathway: job in Alberta at an eligible tech employer; needs an Express Entry profile. Over its 2026 allocation, so expect 2027.
  - Saskatchewan Tech Talent Pathway: job in Saskatchewan; employer needs an SINP Employer Position Assessment.
- Not done yet: language test (IELTS/CELPIP), Educational Credential Assessment, Express Entry profile.

## Facts confirmed by Peter (use freely)

- Next.js used at First Bank.
- Ran A/B testing programs at both banks with Firebase Remote Config and Firebase Analytics; a winning test delivered a 30% increase. The metric behind the 30% is still unknown: ask before naming it.
- Has used WordPress. Builds with AI agents (Claude Code); he built this job-search agent with Claude Code.
- All other figures come from his résumé (35% Core Web Vitals improvement, Storybook component library with 20% faster delivery, 25% faster builds, 25% engagement lift across 10K+ users, 80+ PRs reviewed, 20% fewer defects). Profile files in `profile/` still mark them unverified.
- Do not put his city on the résumé contact line.

## Standing rules

1. Cover letters and application emails: never list his skills or restate the résumé. Open with one fresh, genuine angle specific to that employer, so the reader pauses and wants to talk to him. Use only true facts; never invent experience.
2. Every application prepared or sent goes into the tracker sheet (below): "Preparing application" when drafted, "Applied" with a follow-up date about a week later once he says it is sent. Check for an existing row first.
3. Never send anything to an employer. Peter sends applications himself.
4. Strict eligibility: do not pad job lists with near-misses.

## Where things are

- Tracker: Google Sheet "Canada Job Applications Tracker", https://docs.google.com/spreadsheets/d/1zdtyoQWlUCOdd64BnH_sKFqM4dhE3tirHUagDGUFdMk/edit (in peterodejobi9@gmail.com's Drive). Tabs: Applications (columns A to R; R is a formula, never write it), Board (stage selector), Pipeline (counts), Lists (stages and programs).
- Daily search: cloud scheduled task "RCIP & AIP daily job search", https://claude.ai/code/routines/trig_01VmeV1W59MeWeMouExubHDi, daily 10:32 Africa/Lagos. It follows the runbook `rcip-daily-cloud-runbook.md` in his Google Drive, emails a digest to peterodejobi9@gmail.com, saves application drafts in Gmail (never sends to employers), and since 3 Dec logs new jobs to the tracker as "Found".
- An older Mac version of the search (`automation/rcip-daily/`, run from `~/.rcip-jobs`) is paused; its schedule file sits in `~/.rcip-jobs/paused/`.
- Jobber application: tailored résumé and cover letter in `~/Documents/Generate Resumes/Jobber/` (Senior Front-End Developer, Web Experimentation, Edmonton). Status: Preparing application; waiting on the 30% metric.
- This repo: https://github.com/Rinwaoluwa/job-logger (private), branch `rcip-aip-daily-search`. `AGENTS.md` explains the app; `profile/` is his knowledge base.

## Open items

- The metric behind the 30% A/B result, and which bank it was at.
- Whether to apply to: Jobber Senior Software Engineer and Intermediate Software Engineer (Edmonton), Clio Front-End Infrastructure (Calgary, strong match), 7shifts (Saskatoon, stretch), Showpass and Seequent (Calgary, stretches).
- He asked about accounts on job sites; he must create them himself. Priority: Job Bank, CareerBeacon, SaskJobs, WorkBC, Glassdoor.
- Offer outstanding: a general-purpose résumé and profile summary for job sites.
