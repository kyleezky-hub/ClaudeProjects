# Personal CRM — v4 addendum
Adds to `BRAINSTORM.md` (v3) — doesn't restate it.

Canonical/editable copy: [Google Doc](https://docs.google.com/document/d/1pRQHOVH7mJDIjC7KE9WTzh0Ct4fC48HaEPC3D5zCZWA/edit)

## Visual architecture explainer
Diagrammed walkthrough of the system (sources → data layer → engines → dashboards, the relationship-loop/acquisition-funnel mechanism, and dashboard mockups):
https://claude.ai/code/artifact/68a69b03-e67d-42df-9e5f-b8799a225a65

## Sourcing channels beyond alumni (extends v3 §3)
All write into the same `sourced_via` field so the pipeline dashboard can show which channel converts. None require an AI call to discover someone — token spend stays confined to the on-demand draft-assist step.

- **Referrals** — an existing contact says "talk to X"; logging it (`intro_made`) auto-creates the prospect, pre-warmed. Free, highest quality.
- **Your own content engagement** — people who like/comment/share posts you publish; your own data, not someone else's profile. Warm inbound.
- **Job-board watch → clip the hiring contact** — Tier 1 (Greenhouse/Lever/Ashby public APIs) flags a company hiring; you clip the relevant recruiter via normal browsing.
- **University career center / recruiting info sessions** — company reps already there to meet students.
- **Professional associations & LinkedIn Groups** — browsing a group's member list is normal platform use, not scraping.
- **Meetups & conferences** — Eventbrite/Luma/Meetup listings; quick-add on the spot.
- **Target companies' own team/about pages** — published by the company itself for visibility.
- **Google Alerts / RSS keyword watch** — a public feed you subscribe to, touches no private profile data.

No other change to the v3 architecture (two mechanisms, data model, stack, roadmap, storage index).
