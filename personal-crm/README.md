# Personal CRM — project index

This directory will hold the actual application code once building starts (Phase 0 onward — see `BRAINSTORM.md`). Nothing has been built as backend/deployed code yet; a clickable mock-data prototype exists (see below) to validate direction before any real infrastructure.

## Where things live

**Google Drive** — [`Kylee Personal CRM`](https://drive.google.com/drive/folders/1cVP0BFfaxMc8PeKqXr2fbJHmy1zFBnXs) folder:
- Brainstorm Plan v1–v5 — version history of the architecture thinking (v3 = base doc, v4/v5 = addendums on top of it)
- Reference only (not editable by us): John's original `PersonalCRM` folder — architecture doc, `schema.sql`, `prototype.html`, Claude Skill package that this plan adapts from

**Claude Artifacts** (private, shareable from their own page):
- ["Two Engines, One CRM"](https://claude.ai/code/artifact/68a69b03-e67d-42df-9e5f-b8799a225a65) — visual/diagrammed explainer of the architecture
- ["Compass Prototype"](https://claude.ai/code/artifact/361aec82-a6d8-4444-b861-32dd149e62a8) — clickable mock-data prototype (Due this week / Pipeline / Reach map / Contacts / Profile), no backend yet

**GitHub** — this repo, branch `claude/personal-crm-brainstorm-yjzz6h`:
- `personal-crm/BRAINSTORM.md` — v3 plan, version-controlled alongside code
- `personal-crm/BRAINSTORM-v4-addendum.md` — v4 addendum (expanded prospect-sourcing channels)
- `personal-crm/BRAINSTORM-v5-addendum.md` — v5 addendum (interview outcomes: multi-tenant framing, reach map promoted to v1, referral platform deferred)
- `personal-crm/README.md` — this file
- Application code (schema, frontend, ingestion adapters) will land under `personal-crm/` once Phase 0 starts

## Convention going forward
Planning/brainstorm documents are drafted in Drive first (fast iteration), then mirrored here once stable enough to version alongside code. Actual code only ever lives in GitHub, never Drive.
