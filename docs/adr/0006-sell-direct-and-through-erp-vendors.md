# ADR-0006: Sell direct and through local ERP vendors; test the price

- **Status:** Accepted
- **Date:** 2026-12-30

## Context
- **Price:** the November plan priced the paid tier at ₹80–120 per student per year. Low-cost school software, parent app included, often sells for ₹49–200 per student per year. To a school owner, an add-on at that price competes with their whole ERP.
- **Who owns the school relationship:** in schools that already have an ERP, the vendor controls the data, the attendance screen and the parents' existing app. [ADR-0005](0005-one-attendance-source-per-school.md) makes an ERP integration one of the ways a school can take part.
- **What schools buy:** small schools (under about 400 students) budget per school, not per student.

## Decision
- **Two channels, tested side by side:**
  - **Direct:** schools with no ERP, or whose ERP has no attendance module.
  - **Through ERP vendors:** offer local ERP vendors the Tamil message line as a white-label or API add-on, priced per student, so their schools get it without changing systems.
  - Talk to at least two local vendors alongside the first direct school conversations.
- **Price discovery, not a price list:**
  - Test the core at **₹60, ₹90 and ₹120 per student per year** with different schools.
  - Test a **flat price per school** for schools under about 400 students.
  - Publish the price list once the pilot sets it. Every school then sees the same list.
- **Margin check:** messaging and speech AI cost about ₹20–30 per student per year ([ADR-0002](0002-parents-on-whatsapp-not-an-app.md)). At ₹60 that leaves too little for support. The lowest price point measures demand; it isn't a commitment to sell at that price.

## Consequences
- The validation stage ends with evidence on price and channel, not only on interest.
- **If vendors convert faster than schools,** the product becomes the Tamil layer for ERPs, the first pivot in [STRATEGY.md](../STRATEGY.md) §9, without a rebuild. The trust rules stay the same in both channels: AcadStart remains the processor, schools the fiduciary.
- **Risk:** a vendor may copy the feature after seeing it. Mitigations: show the product, not the evaluation sets or template library; sign an NDA before integration work.
