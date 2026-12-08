# CLAUDE.md: Front Door (C04)

Context for Claude Code sessions in this repo. This repo is public, and every pod member's Claude session loads this file, so keep it to shared project context: no names and no personal details. Last updated 2026-12-08.

## What this is

- Front Door is one of three Research Pods in Build Cycle C04 of The Upskilling Labs of Greater Washington. The cycle ran Oct 24 to Dec 8, 2026 (Dec 8 is teach-back and ship day).
- Pod question: *What does each of The Labs' stakeholders need OLOS to be, and how does one shared home stay reachable from many places?*
- Method: Kees Dorst's frame creation, in nine steps (archaeology through integration). See README.md.
- OLOS is The Labs' open-source platform. National runs one instance, and Greater Washington runs a regional fork, `wash-TheUpskillingLabs/c04-olos`.
- This repo is the pod's research site, deployed on Vercel at c04-frontdoor.vercel.app.

## Layout

- `research/`: research files, listed on `research/index.html`.
  - `olos-schema/`: ERDs, plus table and column usage
  - `olos-roles/`: the roles diagram and the Mentor Role Check
  - `participant-scope/`: the data dictionary, the strawman scoping record and the form
  - `Participant Analytic Maturity/`: the knowledge-graph pages
  - `Background/`
- `research/read.html?doc=<path>.md` displays any Markdown file under `research/`.
- `Product Map/participant-data-prd.md`: the PRD for participant data across National and Regional OLOS. `participant-data-prd.html` displays it.
- `prototypes/participant-scope/`: a blank column-scoping form for a facilitated National + Regional session.
- `logic-model/` (content in `content.json`) and `docs/PRD.md`: the public logic model page and its PRD.
- `index.html`: the home page. It links Research, Product map and Prototypes.

## Participant-data thread: decisions on record

- The PRD is **Draft, for approval**. No design or build work starts until it is approved.
- Proposed direction:
  - National holds a person's defaults.
  - Each Region owns its activities and participation in its own database, linked to National by a shared ID.
  - A person can belong to several regions.
  - There is one central participation view.
  - Roles are consolidated, and each is set at National or Regional level.
- After approval, the deliverables are:
  - a schema
  - a column map
  - a role catalogue
  - the National↔Region exchange
  - a migration plan
  - demos
  - a **draft** pull request to OLOS. Nothing is merged into OLOS.
- The scoping session is for making decisions, not for discovery. At least one National and one Regional stakeholder, about an hour. It covers the `participants` table only.
- The scoping form starts blank. It has no strawman answers and no flags on orphaned fields, and no prediction is made on purpose, so the room isn't steered. The strawman stays in `research/participant-scope/` so the result can be compared with it afterwards.

## Status (update this when things change)

- Merged: the research, both scoping forms, the Research index and reader, the PRD (draft), the User Maturity Analytics pages, and the Mentor Role Check (Dec 7).
- Not yet done:
  - The scoping session hasn't been held, because the date slipped over the holidays.
  - The session script in `prototypes/participant-scope/README.md` is a `TODO(human)`.
  - "What we learned" in that README is empty.
  - The PRD has no owner, approvers or dates, and all its open questions are TBD.
  - The logic model is still `status: "draft"`, with placeholders and three links marked `confirm`.
  - `research/players.md` doesn't exist.
  - Issues #1 to #9 are open.

## Open questions

- The PRD questions that block design (M0):
  - Q1: what a region can see of a person's National profile
  - Q2: who grants lab lead
  - Q3: what National admins can do in a region
  - Q10: the four stored roles the research doesn't identify. The answer is in the `participant_roles` constraint in the c04-olos migrations.
- From the Mentor Role Check:
  - Resolve D3: a separate `mentors` table, or `participant_roles`. This isn't the unrelated D3 in `next-sprint.md`.
  - Should the signup intent grant the role?
  - Does a Mentor Agreement exist?
  - Link the three signals of interest.
  - Start with a light mentoring log?
  - Get live counts. The live database hasn't been queried.

## Conventions

- **The person does the thinking, and Claude does the clerical work.** Respond to the person's own draft with questions and gaps, and don't rewrite it into Claude's own.
- **Ask before you take a step nobody approved.** If you're unsure, ask.
- **Use roles, never names.** No recordings or transcripts in the repo. Participants are pseudonymized. Prototypes use made-up data.
- **The Markdown file is the only copy anyone edits.** HTML pages display it and don't duplicate it.
- **Pages are self-contained:** data, libraries and fonts are inlined, with no external requests.
- **Before a PR, check pages in headless Chromium at desktop and at 390px width.** Look for script errors, external requests and horizontal scroll.
- **Cite code with commit-pinned links,** and say what was and wasn't checked.
- **PR descriptions** use plain language, with "What this adds", "Checked" and "For reviewers" sections.
- **Work on a `claude/*` branch and merge by PR.**
- **To list a new research item,** add the file to its folder and one `<li>` to `research/index.html`.
