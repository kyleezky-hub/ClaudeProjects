# Personal CRM — v5 addendum
Adds to `BRAINSTORM.md` (v3) and the v4 addendum — source: two raw brainstorm files (CRM_Brainstorm_1, CRM_Brainstorm_1.5) plus a live interview.

Canonical/editable copy: [Google Doc](https://docs.google.com/document/d/1DSvL_QUDU3aZDk_KPeFr7G6pspMa5DJ-8G-LckKjZ_A/edit)

## Interview outcomes
1. **V1 scope confirmed**: single real user (Kylee), signup/access layer still built multi-tenant from the start (owner_id + RLS, per v3 §7) — framed as "my own experience and goals are the first training case" before opening to others. No architecture change, just confirms the framing.
2. **Referral/network-cell platform** (users who succeed refer others in-app, eventual paid exclusive membership): deferred to a v3+ vision, not designed into the data model now.
3. **Geographic mapping**: promoted to a v1 screen. Design: contacts get a geocoded location (cached, not recomputed per view); home-base lives on `profile`; the view color-codes contacts by distance band (same city / regional-drivable / flight-required). The clickable prototype approximates this as concentric distance rings rather than a literal map (sandboxed preview can't load map tiles); the real deployed app uses a live map (Leaflet + OpenStreetMap, free, no API key).
4. **Working style**: build-and-show, not teach-as-you-go.

## Logged for later, not actioned
- Multi-scenario generalization (podcast guest booking, freelance sales KPI tracking) — the tag-array design already makes this additive later.
- Competitive positioning vs. existing personal CRMs / LinkedIn — worth a pass once the prototype is real.
- No new LinkedIn auto-capture mechanism found in the raw notes beyond what's already documented (bounded by ToS, v2 §5 / v3 §3).

## Prototype
A clickable mock-data prototype now exists: ["Compass Prototype"](https://claude.ai/code/artifact/361aec82-a6d8-4444-b861-32dd149e62a8) — Due this week, Pipeline, Reach map, Contacts, Profile. No backend; data resets on reload.
