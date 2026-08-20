# Kylee's Personal CRM — Brainstorm Plan v3
Prepared: August 19, 2026 · Supersedes v2 (v1/v2 kept in Drive for history)
Status: Pre-code brainstorm — no implementation started yet

Canonical/editable copy: [Google Doc](https://docs.google.com/document/d/1dQCsTK_Bx7c-8wYTGg5Up1aUXbAsgAVu6nkxLnYHjgE/edit)

## 0. Where this came from
John (CapUtility) built a related prototype for CapUtility's team, shared in Drive folder "PersonalCRM" (architecture doc, schema.sql, prototype.html, Claude Skill package). Adapted, not rebuilt from zero — this version diverges further because it now needs two mechanisms John's single-team-CRM design didn't need (see §1).

## 1. The core structural fix this version makes
Everything through v2 only tracked people you already know. That's wrong for the actual goal — a lot of the best opportunities are outside your existing network, and "import LinkedIn CSV" only ever reaches people you're already connected to. The architecture needs **two distinct mechanisms**, not one:

**(a) Relationship CRM — existing contacts.** What v1/v2 already covered: contact/company database, interaction log, cadence-based reminders, matching existing contacts' situations against your goals. Answers "how do I not let people I already know go cold, and notice when one of them becomes newly relevant."

**(b) Acquisition pipeline — forward-looking prospecting.** New. A sales-style funnel for people *not yet* in your network: identify a prospect → reach out → track whether they reply → follow up on a schedule if they don't → convert them into a full relationship-CRM contact once they respond, or mark dead after a defined number of attempts. Answers "how do I proactively grow the pool, not just maintain what I have" — same shape as a customer-acquisition CRM, applied to people instead of leads.

These share one `contacts` table (still one unified model) but carry different logic: (a) runs on long cadences (30/90/180 days) once someone's a real relationship; (b) runs on a short, reply-aware outreach sequence until they either respond or the sequence ends.

## 2. Acquisition pipeline — how it actually works
Each contact gets a `funnel_stage`: `prospect` → `outreach_sent` → `responded` (graduates to relationship CRM, tier assigned, cadence begins) or `no_response` (sequence continues) → `dead` (sequence exhausted, no reply).

- **`sequence_rules`** table (parallel to `cadence_rules`, same "config not code" principle): step 1 = initial outreach, step 2 = follow-up if no reply after N days, step 3 = final follow-up after N more days, then auto-mark `dead` — all tunable without touching the app.
- Every outreach attempt and every reply is logged as an `interaction` (already-existing table — `type: prospecting_outreach`, `direction: outbound`/`inbound`), so reply tracking isn't a new system, just a new stage field plus a query over existing interactions.
- **`sourced_via`** on each prospect records where they came from: `alumni_columbia`, `alumni_bu`, `referral:{contact_id}`, `event`, `clip`, `linkedin_csv` — lets the pipeline dashboard show which sourcing channel actually converts.
- **Referrals as a first-class source**: when an existing contact says "you should talk to X," logging that as an `intro_made` interaction auto-creates a new prospect with `sourced_via: referral:{contact_id}` and `relationship_tier` inherited as warm.

## 3. Where prospects actually come from — alumni networks, honestly
No bulk-downloadable alumni list exists (or should exist) for Columbia or BU — that's a privacy/consent boundary, not a technical gap to route around. Better, legitimate sources, pre-filtered to people who've opted into being contacted:

- **University's official alumni platform** (Columbia Alumni Association / CCE mentoring platforms; BU's alumni network / career center) — structured, opt-in, searchable by industry/location/role. The single best prospect source available.
- **LinkedIn's own Alumni tool** (`linkedin.com/school/columbia-university/people/`, BU equivalent) — official LinkedIn feature for browsing alumni by employer/major/skills/location. Browsing is normal use, not scraping. Combined with the "clip this" one-click capture (Tier 2 discovery, see v2), this is how alumni prospects get added.
- **Referrals** (§2) and **events/conferences** round out the sourcing channels.

## 4. Dashboard — two views
- **"Due this week"** — relationship CRM, overdue-sorted, one-click log.
- **"Pipeline"** (new) — funnel counts (prospect → outreach_sent → responded → dead), reply rate overall and by `sourced_via`, and a "needs follow-up" list, same one-click logging pattern.

## 5. Everything else from v2 still holds
Onboarding (resume + LinkedIn CSV, two uploads, zero typing), quick-click logging, AI follow-up trigger (now covers prospecting follow-ups too), Tier 1 job-board watching (Greenhouse/Lever/Ashby — fully automatic, zero LinkedIn dependency), Tier 2 "clip this" capture (now the primary way alumni/referral/event prospects enter the pipeline), multi-tenant-from-day-one via `owner_id` + RLS, Supabase + Cloudflare Pages stack, Google SSO, Drive-linked file storage.

## 6. Roadmap
| Phase | Scope |
|---|---|
| 0 — Adapt John's prototype | Fork schema.sql/prototype.html, add owner_id/RLS, `profiles`, purpose_tags |
| 1 — Onboarding + core relationship CRM | Google SSO, resume-parse-to-profile, LinkedIn CSV import, contact/company CRUD |
| 2 — Quick-click logging + AI follow-up | Inline action icons, due-list dashboard, log→AI-suggests-next-step |
| 3 — Acquisition pipeline | `funnel_stage`, `sequence_rules`, pipeline dashboard, referral auto-prospecting |
| 4 — Tier 1 discovery | Job-board watcher tied to contacts' companies |
| 5 — Tier 2 discovery | "Clip this" capture — also how alumni prospects get added |
| 6 — Multi-user rollout | Onboard a second real user to validate |
