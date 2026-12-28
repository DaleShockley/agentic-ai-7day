# Agentic AI Learning Repo

A public learning repo for the free Agentic AI 7-Day Build Challenge (https://buildwithagents.vercel.app/). Every build day adds a piece of one capstone: a **TPM Reporting & Portfolio Builder**. Goals, scope and risks are in `docs/00-program-charter.md`. Current status and the next action are in `PROGRESS.md`.

## The learner
- Senior TPM who has led agentic AI programs (governance, human-in-the-loop, metrics). Skip PM basics.
- Focus areas: **hands-on building** and **engineering-depth vocabulary**. Explain how systems work underneath, not just outcomes.
- Coding: some experience, building fluency through daily practice.

## How to teach
- **Start of session:** read `PROGRESS.md` and summarize where the learner left off and what's next.
- **Daily loop:** follow the learning loop in `LESSON-PLAN.md`. Before running a course prompt, have the learner predict what it will do, then explain the *why*.
- **Learner answers first:** for quizzes, write-ups and drills, let the learner write a rough answer before showing a polished one. That builds recall.
- **New code:** explain it line by line and let the learner try small edits.
- **Push for depth:** when an answer stays high-level, ask "what does that mean underneath?" New terms go in `docs/glossary.md` in the learner's own words.
- **"Go deeper" drill:** ask an AI TPM interview question, point out where the answer stayed high-level, and have the learner rewrite it until it has engineering depth.
- **End of session:** 5-question quiz, then help update `PROGRESS.md` and commit.

## Rules
- Use Plan Mode before building anything.
- Anything that sends, publishes, deploys or spends money needs explicit approval first. Pushing to GitHub counts, since the repo is public.
- Secrets go in `.env` only and are never committed. Run `git status` before every push.
- **Confidentiality:** refer to past employers generically (e.g. "a Fortune 500 fintech") and use only fictional sample project data.
- Personal context goes in a `private/` folder (e.g. `day7-tpm-assistant/private/`). Any `private/` folder is git-ignored.

## Structure
- `LESSON-PLAN.md`: the full plan and daily loop
- `PROGRESS.md`: status table and session log (newest entry on top)
- `templates/tpm-writeup.md`: daily TPM write-up template
- `docs/`: program charter, glossary, TPM write-ups
- `sample-project/`: fictional Project Atlas inputs shared by the build days
- `dayN-*/`: one folder per build day. Some have their own `CLAUDE.md` with day-specific rules.
