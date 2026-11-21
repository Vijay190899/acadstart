# CLAUDE.md — working notes for AI-assisted development

Read README.md and docs/ first: they are the product, strategy and trust source of truth.

## Status
DESIGN PHASE. Do not start building until the founder explicitly says so.

## Pilot scope (June 2027, 3–5 schools)
- [ ] Snap & Sync: operator-run digitisation, EMIS-format exports, public fee-disclosure page
- [ ] Safe Handover at the gate: restrictions (fail-closed), offline signed bundle, sibling batch release
- [ ] Confirmed attendance + absence alerts (no default-present)
- [ ] Digital diary + permission slips
- [ ] Translated messaging (push-first channel ladder) + voice-note transcription
- [ ] Parent assistant beta: 4 read-only questions, templated answers
- [ ] Starter ERP fees (no-ERP schools only): approved heads, counter cash/cheque/DD, UPI, Tally/CSV export
Later: Voice Plus, marks + report card, Bus Safety (term 2, after field trial), chains.

## Non-negotiable rules
- Synthetic data only until VAPT + legal review are complete. Never commit real student, parent or staff data.
- Schools pay; parents are never charged. No ads, no data sales, no profiling of children, no facial recognition, no model training on school data.
- Every table carries institution_id; enforce with PostgreSQL FORCE RLS + non-owner role; cross-tenant tests in CI.
- Guardians have a legal status; restrictions are set by school admins only and fail closed (incl. offline).
- Handover events always record method + confirmer; "unconfirmed" is never displayed as safe.
- AI is read-only and deterministic for money and safety; high-stakes messages use human-written, pre-translated templates; AI calls go through the AI gateway (India-region, zero retention, quotas).
- Never integrate APAAR; never collect Aadhaar; never scrape or write to state systems; official TCs stay with EMIS.
- Messaging is push-first; WhatsApp for exceptions/replies; SMS/IVR fallback; meter cost per school.
- UI strings via i18n (ta, en) from day one; WCAG 2.1 AA.
- Align with the Tamil Nadu State Education Policy (do not use NEP framing).
- Commits and PRs: no AI co-author or attribution lines.
- Mermaid diagrams must render: avoid reserved ids (e.g. Class, end, edge) and validate before pushing.

## Decisions log
Record architecture decisions in docs/adr/NNNN-title.md.
