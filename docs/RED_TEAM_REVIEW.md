# Red-Team Review: November 2026
_The first blueprint (a feature-rich "one platform for everything", with three AI-heavy signature features) was attacked from seven perspectives. This document records what was found and what changed. Detailed working notes are kept privately._

> **Later revisions.** The December 2026 [feasibility check](FEASIBILITY_CHECK.md) reversed three changes made here:
> - finding 6 (push-first messaging) became WhatsApp for parents ([ADR-0002](adr/0002-parents-on-whatsapp-not-an-app.md));
> - finding 13 and §3 (the free Snap & Sync tier with EMIS exports and a fee-disclosure page) were withdrawn ([ADR-0004](adr/0004-drop-unverified-emis-and-fee-page-claims.md));
> - finding 4's dated gates became evidence-only gates ([ADR-0007](adr/0007-gates-by-evidence-not-dates.md)).
>
> This review is kept as it was written.

## 1. Perspectives
| # | Perspective | Question asked |
|---|---|---|
| 1 | **State officials** | Could the Tamil Nadu government ever be comfortable recommending this to schools? |
| 2 | **Production benchmark** | How does it compare with production school systems, in India and abroad? |
| 3 | **Privacy lawyer, child-rights advocate, hostile journalist** | Where does it break the law, harm children, or make a bad headline? |
| 4 | **Principal engineer / SRE** | Does it survive state-scale load, real devices, real Tamil audio and real costs? |
| 5 | **Demand skeptic** | Is there evidence anyone wants each feature? |
| 6 | **People on the ground** | Owner, principal, teacher, accountant, low-income parent, working parent, driver, gate guard, student, official, separated family |
| 7 | **Strategy devil's advocate** | Is the thesis, business model and timeline sound for a new venture? |

## 2. Key findings
| # | Finding | Severity | Change made |
|---|---|---|---|
| 1 | The original pickup design ignored **court orders and separated families**; live location could endanger children in domestic-violence situations | Critical | Guardian legal-status model; school-set restrictions that fail closed; per-guardian, event-only visibility ([TRUST_AND_SAFETY.md](TRUST_AND_SAFETY.md) §4) |
| 2 | "Verified / handed over" language reads as a **safety guarantee**; wrong records create liability | Critical | Renamed to a *school-day handover record*; every event shows its confirmer; "unconfirmed" is never shown as safe |
| 3 | The gate flow **failed at peak** (≈300 children in 15 minutes) and **without network** | Critical | Offline signed release bundles, sibling batch release, pre-staging, "name on list" lane |
| 4 | Full scope by June 2027 was **unrealistic**; the critical path is company formation, registrations, signed pilots, audit and legal review, not code | Critical | Pilot scope cut to Safe Day + Snap & Sync; dated gates; code freeze before audit |
| 5 | **Bus tracking** relied on device data the product can't reliably access; freshness targets were unrealistic | Critical (for bus scope) | Bus Safety moved to term 2 after a field trial; attendant taps as source of truth; honest freshness targets |
| 6 | **WhatsApp-first** messaging was uneconomic at scale | High | Push-first channel ladder; WhatsApp for exceptions; SMS/IVR for feature phones; per-school cost metering |
| 7 | AI accuracy claims were **unproven** for noisy Tamil voice and handwriting | High | Deterministic, read-only assistant with templated answers; published accuracy evaluation before launch; Wizard-of-Oz demand test |
| 8 | "All data in India" **contradicted** use of cloud AI and WhatsApp | High | India-region, zero-retention AI endpoints; public sub-processor list; WhatsApp optional and disclosed |
| 9 | **APAAR** integration conflicts with July 2026 Supreme Court directions on consent and third-party sharing | High | Removed; never fetched or shared |
| 10 | A platform-issued **transfer record** would collide with the official EMIS Transfer Certificate | High | Removed; EMIS remains the system of record |
| 11 | "NEP" framing doesn't match Tamil Nadu's education policy position | High | Aligned with the Tamil Nadu State Education Policy and board requirements |
| 12 | **Government endorsement** of a single private vendor isn't a realistic or appropriate goal | High | Strategy changed to compliance + open, vendor-neutral standards + formal evaluated pilots ([STRATEGY.md](STRATEGY.md) §6) |
| 13 | Strong demand evidence exists only for **fee transparency** and **reducing teacher data entry** | High | Free Snap & Sync tier (EMIS exports, fee-disclosure page) leads; signature features carry explicit success metrics |
| 14 | State parent apps already exist and are free | High | Complement state channels; focus on what the state won't build |
| 15 | Missing **table stakes**: counter cash/cheque fees, accounting export, MFA/JIT support access, DR targets, incident playbook, accessibility, support desk | High | Added to pilot scope and to the launch checklist ([PRODUCTION_READINESS.md](PRODUCTION_READINESS.md)) |
| 16 | A single database **breaks at a few thousand schools** | Medium | Cell architecture with split notification, realtime and ingest services; tiered targets |
| 17 | Onboarding was scheduled during the **summer vacation**, and go-live clashed with first-term fee collection | Medium | Admin import before vacation; on-site onboarding in early June; no new live fee module for schools that already have one |
| 18 | "Everyone present by default" attendance would create **false records** | Medium | Confirmed attendance only |
| 19 | Grandparents and others **without smartphones** were excluded | Medium | "Name on list" gate lane; SMS/IVR; assisted enrolment |
| 20 | Signature features are **copyable** in months | Medium | Defensibility rests on cluster density, integrations done well, standards authorship and trust |

## 3. What was confirmed as genuinely differentiated
- A **gate release** flow designed for Indian dismissal conditions, with restrictions and offline operation.
- **Tamil-first, voice-friendly, translated** parent–teacher communication over the school's own data.
- **Snap & Sync** with EMIS-ready exports, which addresses a pain teachers feel today.
- **Approved-fee billing and public fee disclosure** aligned with Tamil Nadu's 2026 fee-transparency orders.
- A **privacy-by-design** posture (no parent fees, ads, profiling or facial recognition) that incumbents rarely state.

## 4. Open risks we're carrying
- Demand for Safe Handover and the voice assistant is still a hypothesis. It is tested in the pilot against the adoption gate.
- Legal positions (exemption scope, roles) need counsel's opinion before real data.
- Tamil voice and handwriting accuracy must be measured on real, consented samples.
- Bus data access depends on device vendors.
- Operating cost is dominated by people (support and implementation), not infrastructure.
