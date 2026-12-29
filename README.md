# zuzah-sprint-sept-30-2027
Sprint plan for 09-2026

# Next sprint handoff (written Dec 29, 2026)

Read this first in a new chat for the next sprint.

## Context
- Engineer: Murtaza Hasni (Fitch Ratings, PF team, Toronto). Lead: VR.
- Finished sprint: PFDAS-15299 / PFDAS-15301, Copilot instructions in 8 PF repos, registry check, shared skills in Fitch-Ratings/PF-AI.
- Full working guide: Claude Docs "PFDAS-15299 guide: ship the ticket, learn as you go".

## Setup already done (Mac)
- Repos under ~/Development/fitch_ratings/ (Airflow, Python, React, VBA, AI/PF-AI, COPILOT_HOME).
- pyenv Python 3.12.16, nvm Node 20, gh CLI logged in (SSH), Copilot CLI.
- ~/.copilot/skills/repo-instructions and repo-skills are symlinks into PF-AI/skills. Keep PF-AI on main; git pull to update.
- Agent shells don't load pyenv/nvm: give Copilot absolute interpreter paths; skill now finds Node via ~/.nvm.

## Next sprint tickets (created by vr 24)
- PFDAS-15360, PFDAS-15361, PFDAS-15362, PFDAS-15363. Paste their titles and descriptions into the new chat.

## Open threads from Vladimir (Teams, Dec 23-24)
- He asked Murtaza to pick a preferred AI initiative. Options: Climate codebase analysis and docs; MCP for SQL changes and Oracle; AI analysis of Airflow logs in S3; AI PR reviews; AI board for PF agents; skill marketplace on MCP for PF devs; AI SDLC for PF devs (lcycle-like, PF-specific). Check whether the 4 tickets supersede this.
- Dev AI adoption ideas he raised: TDD / spec-driven instructions, React skill using Chrome DevTools MCP + Lighthouse metrics, goose CLI, "Ralph loop".
- Skill marketplace / MCP server serving versioned skills: future direction, not committed.
- From next month: PF analyst AI dashboard POC with aks, vr, bas (business-facing, separate).
- GenAI API key is POC-only; no complex workloads on it.
- PF-AI default branch is still a feature branch until an admin switches it to main.
- figpf-pf-api: github-best-practices skill kept and registered pending vr (option: move to PF-AI as shared).

## Working rules that held up
- Dockerfile is the source of truth. Never set up tokens or Artifactory credentials. Copilot permission option 1 only.
- Back conventions with evidence (grep counts); never guess owners.
- Skills edited only in PF-AI via branch + PR.

