# Feasibility check: December 2026
_The November 2026 red-team review rewrote the plan. A month later, five independent research passes checked whether the claims the rewritten plan depends on actually hold. Each pass was asked to verify or refute specific claims, with sources. This document records what was found. The changes that followed were accepted on 30 December 2026 as [ADR-0002 to ADR-0007](adr/README.md)._

## 1. Verdict
| Question | Answer |
|---|---|
| Can it be built? | Yes. Every component is standard engineering. Tamil speech and translation are now accurate and cheap enough to use. |
| Can real child data be processed lawfully? | Yes, once two things are done: an independent security audit (about 5–7 weeks including fixes) and a legal review. India's data-protection duties (DPDP) apply from about 13 May 2027, so the pilot is designed to comply from its first day. |
| Will schools buy it as written? | Doubtful. The two claims with the strongest evidence did not survive checking for private schools. The paid core competes with modules already bundled into low-cost school software. |
| Is there a stronger product inside the plan? | Yes: Tamil two-way messaging, voice-first, reaching parents on the channel they already use. This is now the plan. |

## 2. Claims checked
| Claim | Finding | Effect |
|---|---|---|
| EMIS-ready exports let private-school staff "type once" | No evidence that TN EMIS accepts bulk imports, and no vendor API. Daily student attendance in EMIS is required of government and aided schools; private schools mark only RTE-quota students. Fee structures go to the Fee Committee's portal. | Claim withdrawn until a working import is seen ([ADR-0004](adr/0004-drop-unverified-emis-and-fee-page-claims.md)) |
| A free fee-disclosure page is a useful hook | Schools must already show approved fees on their notice board and website. The rule dates from June 2026 and is grounded in the TN Private Schools Rules 2023, r.17(3). The state publishes school-wise approved fees. | Dropped as the lead magnet ([ADR-0004](adr/0004-drop-unverified-emis-and-fee-page-claims.md)) |
| Parents will use a parent app (adoption gate ≥ 50% weekly active) | Half of parents in a large 2024 survey prefer WhatsApp. Vendor reports put average Android push delivery in India at around 38%. A state parent app elsewhere failed because schools didn't register parents. No independent data on retention of school apps. | Reach parents on WhatsApp, SMS and voice ([ADR-0002](adr/0002-parents-on-whatsapp-not-an-app.md)) |
| WhatsApp is too expensive for routine messages | A utility message costs about ₹0.17 including fees and GST (Meta's India rates from October 2026). A daily digest would cost about ₹45 per student per year; event-only messaging costs about ₹12–20. | Affordable if event-driven ([ADR-0002](adr/0002-parents-on-whatsapp-not-an-app.md)) |
| Tamil speech recognition is unproven (25–40% word error expected) | On a published April 2026 benchmark of spontaneous, code-mixed speech from low-end phones, the best Tamil models reach about 14–15% word error, at about ₹0.49 per minute with India-region processing. Some well-known global models exceed 60% on the same test. | Voice is feasible now, and the choice of provider matters ([ADR-0003](adr/0003-lead-with-tamil-two-way-messaging.md)) |
| Gate pickup verification is differentiated | Gate passes (OTP, QR, photo, RFID) are common modules in Indian school software. No product we found offers sibling release, offline checks or fail-closed court-order restrictions. Children were released to impostors at TN schools in 2026, but in government schools, and the official response targeted school vehicles. | Keep Safe Handover as a module, not the headline ([ADR-0003](adr/0003-lead-with-tamil-two-way-messaging.md)) |
| Tamil voice-note transcription plus translation is new in TN | No product found that offers it in Tamil Nadu. | Becomes the headline ([ADR-0003](adr/0003-lead-with-tamil-two-way-messaging.md)) |
| Handwritten Tamil OCR is unproven | One independent 2026 benchmark found leading vision models read handwritten Tamil pages almost perfectly; others failed or returned nothing. There's no evidence for registers in particular. | Operator-run digitisation stays, with dual sign-off on names, dates of birth and guardians |
| India-region, zero-retention AI is available | India-only routing for current frontier models is available on at least one major cloud (2026), and an Indian speech provider offers India residency with zero retention on request. Bhashini has no published commercial terms. | AI gateway design confirmed; Bhashini can't be the only provider |
| A layer "next to any ERP" adds no work | Where the ERP already takes attendance, absence alerts would make teachers mark it twice. | One attendance source per school ([ADR-0005](adr/0005-one-attendance-source-per-school.md)) |
| Logs kept for 180 days satisfy the rules | CERT-In requires 180 days; the DPDP Rules 2025 require one year. | Retention raised to one year ([TRUST_AND_SAFETY.md](TRUST_AND_SAFETY.md) §9) |
| Indicative price ₹80–120 per student per year | Low-cost school software, including a parent app, often sells for ₹49–200 per student per year. | Test willingness to pay at three price points, and per-school pricing for small schools, at the pilot gate ([ADR-0006](adr/0006-sell-direct-and-through-erp-vendors.md)) |

## 3. What held up
- **The trust model:**
  - guardian legal status
  - restrictions that fail closed
  - "unconfirmed" never shown as safe
  - no parent fees, ads or Aadhaar
  - no APAAR integration
  - the school as data fiduciary and AcadStart as processor
- **The read-only, templated parent assistant,** which fits both DPDP and WhatsApp's 2026 policy on AI chatbots.
- **The Safe Handover redesign:** restrictions, offline signed bundle, sibling release.
- **Permission slips with signed/pending tracking,** which we found nowhere else in India.
- **The gates, and the rule of no real child data before a security audit and legal review.** The gates no longer carry calendar dates ([ADR-0007](adr/0007-gates-by-evidence-not-dates.md)).

## 4. What this check doesn't show
- **What happens inside an EMIS login.** Absence of evidence isn't proof. A private-school clerk will be observed using EMIS before any claim is restored.
- **Willingness to pay.** No survey of school owners' budgets exists. It is measured at the pilot gate.
- **Parent behaviour in our segment.** Channel and reply-rate figures are national or vendor-reported. The pilot measures them per school.
- **Translation quality on real school messages.** Benchmarks cover general text. A human evaluation of real messages comes before launch.
