# CLAUDE.md — working notes for AI-assisted development

Read README.md and docs/ first: they are the product, strategy and trust source of truth.

## Status
DESIGN PHASE. Do not start building until the founder explicitly says so.
Decisions are in docs/adr/ (0002–0007 accepted Dec 2026, after docs/FEASIBILITY_CHECK.md). The plan has no calendar deadlines: stages start when the previous gate is passed (ADR-0007).

## Pilot scope (3–5 schools, starting at the beginning of a term)
- [ ] Tamil message line (the core): two-way Tamil ⇄ English translation of text and voice notes; parents on WhatsApp, SMS, Tamil IVR
- [ ] Parent assistant beta: 4 read-only questions, templated answers
- [ ] Confirmed attendance + absence/late alerts from the school's one attendance source (AcadStart, or the ERP via file/API)
- [ ] Digital diary + permission slips (signed in WhatsApp or by recorded Tamil audio consent)
- [ ] Onboarding: operator-run digitisation with dual sign-off (free first term)
- [ ] Safe Handover module: restrictions (fail-closed), offline signed bundle, sibling batch release, pickup cards, one-time PINs
- [ ] Starter fees (no-ERP schools only): approved heads, counter cash/cheque/DD, UPI, Tally/CSV export
Later: Voice Plus, marks + report card, ERP-vendor white-label, bus taps (after a field trial), chains, optional parent app.

## Non-negotiable rules
- Synthetic data only until VAPT + legal review are complete. Never commit real student, parent or staff data.
- Schools pay; parents are never charged. No ads, no data sales, no profiling of children, no facial recognition, no model training on school data.
- Every table carries institution_id; enforce with PostgreSQL FORCE RLS + non-owner role; cross-tenant tests in CI.
- Guardians have a legal status; restrictions are set by school admins only and fail closed (incl. offline).
- Handover events always record method + confirmer; "unconfirmed" is never displayed as safe.
- AI is read-only and deterministic for money and safety; high-stakes messages use human-written, pre-translated templates; AI calls go through the AI gateway (India-region, zero retention, quotas).
- Never integrate APAAR; never collect Aadhaar; never scrape or write to state systems; official TCs stay with EMIS.
- Parents install nothing: WhatsApp (event-driven, one number per school), SMS fallback, Tamil IVR for critical messages; no daily digest by default; meter cost per school. The app is for staff only.
- Never claim EMIS integration or "type once" until a working import is seen (ADR-0004). No fee-disclosure page.
- UI strings via i18n (ta, en) from day one; WCAG 2.1 AA.
- Align with the Tamil Nadu State Education Policy (do not use NEP framing).
- Commits and PRs: no AI co-author or attribution lines.
- Mermaid diagrams must render: avoid reserved ids (e.g. Class, end, edge) and validate before pushing.

## Decisions log
Record architecture decisions in docs/adr/NNNN-title.md.
