# ADR-0004: Drop the unverified EMIS claim and the fee-page lead magnet

- **Status:** Accepted
- **Date:** 2026-12-30

## Context
The free "Snap & Sync" tier promised two things.

**1. "EMIS-ready exports, so staff type once."** The December 2026 feasibility check found:
- no evidence that TN EMIS accepts bulk imports, and no vendor API;
- daily student attendance in EMIS is required of government and aided schools; private schools mark only RTE-quota students;
- fee structures go to the Fee Committee's portal, not to EMIS.

**2. A free public fee-disclosure page.**
- Since June 2026, schools must already display approved fees on their notice board and website (Directorate circular; TN Private Schools Rules 2023, r.17(3), confirmed by the Madras High Court in July 2026).
- The state already publishes school-wise approved fees.

## Decision
- **Stop using "type once into EMIS" in any pitch or document** until a working import is seen on a real private-school EMIS login. Keep the EMIS ID as an external identifier. Offer EMIS-format exports only for fields whose template is confirmed.
- **Drop the fee-disclosure page as the lead magnet.** At most, offer a helper that links to the state's published fees and formats the school's website copy.
- **Replace the free tier with a free first term:** onboarding digitisation (operator-run) plus capped messaging.

## Consequences
- What the product says matches what we can verify, which is the core of a trust-first strategy.
- The acquisition hook shows the real product rather than a compliance artefact the state already provides.
- If an EMIS import is later confirmed, a new ADR can restore the claim with evidence.
