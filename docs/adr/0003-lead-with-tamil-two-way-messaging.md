# ADR-0003: Lead with Tamil two-way messaging; Safe Handover becomes a module

- **Status:** Accepted
- **Date:** 2026-12-30

## Context
The November plan made Safe Handover the emotional headline of the paid "Safe Day" tier. The December 2026 feasibility check found:
- **Gate passes are common.** Gate passes and authorised-pickup checks (OTP, QR, photo, RFID) are modules in many Indian school ERPs. The redesign details are not offered anywhere we looked: sibling release, offline verification and court-order restrictions that fail closed.
- **Incidents are real but elsewhere.** Children were released to impostors at Tamil Nadu schools in 2026, but in government schools. After incidents, the state ordered measures for vehicles, not gates.
- **Tamil voice and translation is new.** We found no vendor in Tamil Nadu that transcribes parents' Tamil voice notes and translates both ways between Tamil and English.
- **Speech recognition is now good enough.** On realistic low-end-phone, code-mixed speech, the best Tamil models reach about 14–15% word error (published benchmark, April 2026), at about ₹0.49 per minute with India-region processing. That beats the ≤ 30% target this plan set.

## Decision
- **The headline becomes "every parent answered in Tamil":**
  - Teachers write in English and parents read and hear Tamil.
  - Parents reply by Tamil voice or text and teachers read English, with the original one tap away.
  - The four read-only questions (attendance today, fee due, circulars, slip status) are answered from the school's records.
- **Safe Handover stays in the pilot as a module** for schools with large primary sections and parent pickup. Its design is unchanged: restrictions, offline signed bundle, sibling release.
- **Pilot metrics:**
  - parent reply rate against the school's current WhatsApp group
  - office phone calls per day
  - teacher minutes per parent message
  - word error and translation error on a consented Tamil test set, published

## Consequences
- The paid core is the part that is both new in Tamil Nadu and used daily by teachers and parents.
- High-stakes messages (fees, safety, holds) still use human-written, pre-translated templates.
- Competitors can add translation within months. The durable advantage is measured quality on real Tamil audio, well-made Tamil templates, and density in one cluster, not the feature itself.
