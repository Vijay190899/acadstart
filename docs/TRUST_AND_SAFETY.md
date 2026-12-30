# Trust & Safety Design
_Status: design. This describes what AcadStart will enforce before any real child's data is processed. It is not legal advice; the legal positions below are to be confirmed by counsel before the pilot._

## 1. Commitments
1. **Parents are never charged** by AcadStart, directly or bundled into school fees.
2. **No advertising, no data sales, no profiling of children, no facial recognition.**
3. **No training of AI models on school data**, by us or our vendors (contractual).
4. **Honest claims:** AcadStart *assists* school staff. It doesn't guarantee safety and doesn't replace the school's procedures or duty of care.
5. **Synthetic data only** until an independent security audit and a legal review are complete.

## 2. Roles under the DPDP Act 2023 and Rules 2025
| Party | Role | Responsibilities |
|---|---|---|
| School | **Data fiduciary** | Decides purposes; collects consent; appoints a grievance contact; notifies breaches to the Board and parents (with our support) |
| AcadStart | **Data processor** | Processes only on the school's documented instructions under a data-processing agreement; security; breach assistance; deletion on exit |
| Sub-processors | Processors to AcadStart | Listed publicly (cloud, messaging, AI, payments, SMS); bound by equivalent terms |

The role split will be confirmed by counsel. Where AcadStart itself would decide purposes (e.g., AI quality evaluation), we will either obtain the school's documented instruction or not do it.

## 3. Purpose register (excerpt)
| Data | Purpose | Lawful basis (to be confirmed) | Retention (default) |
|---|---|---|---|
| Student and guardian identity | Running school communication and handover | School's educational and child-safety purposes; parental consent where required | Duration of enrolment + school policy |
| Handover events | Recording school-day handovers | Child safety during the school day | Detail 90 days, then aggregated (justified in writing) |
| Approved pickup adults | Releasing children to the right adult | Child safety; **the adult's own acknowledgement** | Until removed + 30 days |
| Pickup-adult photos (optional) | Staff visual check | Consent of the adult | Deleted on removal; never used for face matching |
| Voice notes | Transcription and translation | Guardian consent | Audio deleted ≤ 24 h after transcription |
| Register images (onboarding) | Digitising records the school already holds | School's instruction | Deleted ≤ 7 days |
| WhatsApp messages and metadata | Delivering school messages and parents' replies | School's instruction; disclosed to guardians at enrolment | Thread text per school policy; audio deleted ≤ 24 h after transcription |
| Fee records | Billing within approved fee heads | School's legal obligations | Per accounting law |

**Not collected:** Aadhaar, biometrics, caste or religion (unless the school is legally required and explicitly instructs it), health data (off by default), continuous location of children.

## 4. Guardians, custody and restrictions
Real families are complicated, so the data model reflects that.
- **Guardian legal status:** natural, court-appointed or informal, **verified by the school** at admission. Rights (view the day record, authorise pickups, receive messages) are set per guardian.
- **Restrictions:** court orders and safety flags are entered **only by school administrators**. They can't be overridden at the gate, and they **fail closed**, including in offline gate mode.
- **Per-guardian visibility:** for separated families or safety-flagged children, the school can limit what each guardian sees (event-only, no location detail).
- **Conflicting instructions** (e.g., two guardians disagree) freeze pickup changes until the school resolves them.
- **Change alerts:** every change to a child's pickup list notifies all guardians who are entitled to know.

## 5. Safe Handover safeguards
| Risk | Safeguard |
|---|---|
| Child released to a barred person | School-set restriction, fail-closed, checked before any release |
| Lost card or forwarded PIN | School-issued pickup cards are numbered and revocable; one-time PINs are tied to one named adult and one day, and used once; staff check visually every time |
| No network at the gate | Signed daily release bundle on the gate device; restrictions included; events queued and synced |
| Peak crowd | Sibling batch release, class-wise pre-staging, "name on list" lane for adults without smartphones |
| False reassurance | Every record shows who confirmed it and how; "unconfirmed" is shown as such; nothing is green by default |
| False alarms | Tiered alerts; school-defined escalation; written SOPs and staff training |
| Disputes | Append-only audit log; legal-hold retention when the school requests it |

## 6. AI rules
1. **Read-only.** The assistant can't change fees, pickups, slips or records.
2. **Verified facts only.** Answers come from the school's records via four supported questions, templated and timestamped.
3. **Humans handle the rest:** complaints, safety, custody, health and anything unclear go to the school office as a ticket.
4. **High-stakes messages** (fees, safety, holds) use human-written, pre-translated templates.
5. **India-region processing** with zero data retention where providers support it; a public sub-processor list; providers swappable (including Bhashini and self-hosted models).
6. **Measured before claimed:** a published accuracy report on real, consented Tamil voice and register samples before launch; prompt-injection testing.
7. **Adult voices only:** the voice assistant is for guardians, not children.

## 7. Consent people can understand
- Plain-language notices in **Tamil and English**, with an audio version.
- **Assisted enrolment** at school for low-literacy guardians, with recorded audio consent.
- **The channel is the guardian's choice:** WhatsApp by default, disclosed as a sub-processor, or SMS and voice calls instead.
- **Per-purpose choices**, default off for anything optional (voice-note transcription is asked once, in Tamil, the first time a guardian sends one; photos).
- OTP is used for login, **not** as proof of guardianship; guardianship is verified by the school.

## 8. State systems
- **EMIS:** the EMIS ID is kept as an external identifier. Exports only for templates confirmed with a real school. Never scrape or write to state systems. We make no claim that AcadStart reduces EMIS data entry until we have seen it work ([ADR-0004](adr/0004-drop-unverified-emis-and-fee-page-claims.md)). Official Transfer Certificates are issued only through EMIS.
- **APAAR:** not integrated. Following the Supreme Court's July 2026 directions on consent and third-party sharing, AcadStart never fetches or shares APAAR data.
- **Aadhaar:** never requested or stored.

## 9. Security baseline
- Phishing-resistant MFA for all AcadStart staff; MFA for school admins.
- **Just-in-time, tenant-scoped support access**, visible to the school in its audit log.
- PostgreSQL FORCE RLS, a non-owner app role, cross-tenant tests in CI.
- KMS envelope encryption; per-school keys for sensitive fields.
- Device-bound sessions; app integrity checks; OTP rate limits and SIM-swap signals.
- Append-only audit log; security logs retained in India for 1 year (DPDP Rules 2025, r.6; CERT-In requires at least 180 days).
- Independent VAPT by a CERT-In-empanelled auditor before real data, then annually.

## 10. Incidents
- One playbook covering **CERT-In reporting within 6 hours**, DPDP breach notification duties (school as fiduciary, AcadStart assisting) and parent communication in Tamil and English.
- Quarterly drills; a named incident lead; a public status page.

## 11. Accessibility and inclusion
- WCAG 2.1 AA / GIGW-aligned design and an independent audit.
- Tamil screen-reader support; large-text mode.
- SMS and IVR fallbacks for feature phones; shared-phone mode for families with several guardians on one device.
- Dialect and code-mixed ("Tanglish") evaluation for voice features.

## 12. Open questions for counsel (before pilot)
1. Scope of the DPDP child-safety and educational exemptions for a vendor-operated handover record.
2. Confirmation of the fiduciary/processor split for AI features.
3. Handling of pickup-adult data and photos.
4. Liability allocation, insurance (cyber, E&O) and school contract terms.
5. Cross-border processing rules once the relevant DPDP provisions take effect, in particular for WhatsApp, whose transport is not limited to India ([ADR-0002](adr/0002-parents-on-whatsapp-not-an-app.md)).
6. Whether guardians' consent to WhatsApp as a channel needs to be separate from consent to the school's other processing.
