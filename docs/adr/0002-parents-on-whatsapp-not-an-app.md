# ADR-0002: Reach parents on WhatsApp, SMS and voice; no parent app required

- **Status:** Accepted
- **Date:** 2026-12-30
- **Supersedes:** the push-first channel ladder of the November 2026 plan

## Context
The adoption gate requires at least 50% of parents to be active weekly. The November plan delivered routine messages by parent-app push, with WhatsApp kept for exceptions, because the red team assumed two WhatsApp messages per parent per day.

The December 2026 feasibility check found:
- **Parents prefer WhatsApp:** half of the parents in a 2024 survey of more than 3,000 said WhatsApp is their preferred channel, and the state already uses WhatsApp for parents.
- **Push often fails:** delivery reports from vendors put average FCM push delivery in India at about 38%, and lowest on the phone brands most common in Tamil Nadu.
- **A state precedent failed on registration:** in Kerala, schools didn't register parents' phones in a state app even under a directive.
- **No independent retention data:** we found no independent figure for how many parents keep using a school's parent app.
- **The cost assumption was wrong:** WhatsApp is costly only when used for daily digests. Event-driven use is cheap, at about ₹0.17 per utility message all-in (Meta India rate card, from 1 October 2026).

## Decision
- **Parents need no app.** They receive and reply on WhatsApp. SMS covers phones without WhatsApp; IVR in Tamil covers critical messages to feature phones. A parent app is optional.
- **Staff use the native app:** teacher, gate, bus attendant and office.
- **Messages are event-driven:**
  - exceptions (absent or late, hold at gate, released to an adult other than the receiving guardian)
  - slips and circulars that need action
  - notifications of a new teacher message

  A daily digest is off by default; a weekly summary is opt-in per school.
- **Each school gets its own business number,** so one quality flag can't silence every school, and each number gets Meta's 1,000 free service messages a month.
- **Budget:** the per-school cost meter enforces about ₹20–30 per student per year for messaging plus speech AI.

## Consequences
- The adoption gate is measured on the channel parents already use. No parent-app onboarding drive is needed at go-live.
- Parent voice notes arrive where parents already record them, which is what [ADR-0003](0003-lead-with-tamil-two-way-messaging.md) needs.
- **Risks:**
  - Meta may reclassify templates as marketing, at about 7.5 times the price.
  - A number may be suspended.
  - We depend on one platform.

  Mitigations: review every template wording, keep numbers per school, keep the SMS/IVR ladder, and alert on cost-meter thresholds.
- **Consent:** WhatsApp is disclosed as a sub-processor. A parent who declines WhatsApp gets SMS/IVR.
- **Data location:** message content passes through Meta's infrastructure, which is not limited to India. "Data in India" therefore applies to AcadStart's storage and AI processing, not to the WhatsApp transport. Counsel confirms the cross-border position before real data ([TRUST_AND_SAFETY.md](../TRUST_AND_SAFETY.md) §12).
