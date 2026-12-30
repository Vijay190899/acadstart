# Production Readiness
_What "government-grade" means for AcadStart, how the design compares with production school systems, and the checklist that gates any real school._

## 1. Capability benchmark (qualitative)
| Capability | Typical Indian school ERP | International school information systems | Dismissal / transport apps | State apps (TN) | **AcadStart (design)** |
|---|---|---|---|---|---|
| Admissions, marks, report cards, timetable, HR | ✅ broad | ✅ deep | ❌ | partial | Starter ERP only for no-ERP schools; otherwise **works alongside the school's ERP** |
| Fees with counter cash/cheque + online, accounting export | ✅ | ✅ | ❌ | ❌ | ✅ Starter ERP (approved heads only) |
| Reaches parents with nothing to install (WhatsApp, SMS, voice) | WhatsApp reminders common | email + app | app | app + WhatsApp | ✅ core |
| Gate release with restrictions, offline, sibling batch | gate passes common; restrictions and offline rare | rare | ✅ (car-line style) | ❌ | ✅ module |
| School-day handover record with confirmer provenance | ❌ | ❌ | partial | ❌ | ✅ with the module |
| Two-way Tamil ⇄ English messaging with voice-note transcription | not found in TN | ❌ | ❌ | Tamil UI | ✅ core |
| SMS/IVR for feature phones | some SMS | some | ❌ | SMS | ✅ |
| Independent security certifications | varies | common (ISO 27001 / SOC 2) | varies | govt audits | planned (see §3) |
| Published uptime SLAs | rare | common | varies | n/a | planned (§2) |

**Where AcadStart is deliberately behind:** breadth of ERP modules. The strategy is to sit next to the school's ERP rather than replace it, with a Starter ERP only where nothing exists.

## 2. Service levels (pilot targets)
| Area | Target |
|---|---|
| Availability | 99.5% monthly; **99.9% during 06:30–09:30 and 14:30–17:30** |
| Recovery | Point-in-time recovery; **RPO ≤ 15 min, RTO ≤ 4 h**; cross-region backup; quarterly restore drill |
| Support | Tamil + English desk covering 07:00–09:30 and 14:00–17:30 on school days; P1 response ≤ 15 min |
| Releases | Feature flags, staged rollout, forced-update path, safe migrations, no releases on peak days (fee due, results, first week of term) |
| Status | Public status page per cell |

## 3. Launch checklist (gates real child data)
### Security & privacy
- [ ] Phishing-resistant MFA for all AcadStart staff; MFA for school admins; no shared accounts
- [ ] Just-in-time, tenant-scoped support access, visible to schools
- [ ] FORCE RLS + cross-tenant tests in CI; KMS envelope encryption
- [ ] Independent VAPT (CERT-In-empanelled) on web, API and Android; criticals closed; retest passed
- [ ] Incident playbook: CERT-In 6-hour reporting, DPDP breach duties, Tamil/English parent notices; India log retention of 1 year (DPDP Rules 2025, r.6; CERT-In minimum 180 days)
- [ ] Data-processing agreement per school; public sub-processor list; purpose register; retention schedule
- [ ] Tamil/English privacy notices and consent flows (incl. audio); grievance contact
- [ ] AI vendor agreements: India-region, zero retention, no training; prompt-injection tests
- [ ] ISO 27001-aligned control set documented (certification to follow)

### Reliability
- [ ] Backups with PITR; restore drill passed; DR copy in a second region
- [ ] Load tests: 7:30 am arrivals, 3:30 pm dismissal, fee-due day, results day
- [ ] Offline modes tested: attendance, gate release, counter receipts, with conflict resolution
- [ ] Synthetic probes (fake gate scan, fake message) every minute; on-call rota

### Product table stakes (pilot scope)
- [ ] Guardian legal-status model, restrictions, per-guardian visibility
- [ ] Gate release online/offline, sibling batch, "name on list" lane, pickup cards and one-time PINs (module schools)
- [ ] Confirmed attendance (no default-present) from the school's one attendance source, and absence alerts
- [ ] Slips and diary with signed/pending board
- [ ] Translated two-way messaging with human-written templates for high-stakes messages
- [ ] Published Tamil speech and translation evaluation on consented school messages
- [ ] Starter ERP fees: approved heads, counter cash/cheque/DD, UPI, receipts, refunds, Tally/CSV export
- [ ] Full data export for the school at any time

### Operations & inclusion
- [ ] Onboarding playbook (1–3 days), named school champion, teacher training ≤ 1 hour, gate training ≤ 30 min
- [ ] Tamil support desk staffed for peak windows
- [ ] WCAG 2.1 AA / GIGW-aligned audit; native Tamil QA
- [ ] Staff app store listing cleared
- [ ] WhatsApp Business verification and a number for each pilot school; every template approved as utility; DLT SMS templates registered
- [ ] Per-school cost meter with alert thresholds tested
- [ ] Terms of service with clear safety disclaimers; cyber and E&O insurance
- [ ] Crash-free sessions ≥ 99.5%

## 4. Scaling plan
| Stage | Schools | Architecture | People (indicative) |
|---|---|---|---|
| Pilot | 3–5 | 1 cell, single region + DR copy | Founder, 1–2 engineers, 1 implementation lead |
| Cluster | 25–100 | 1 cell; split services hardened | + support desk, 2–3 implementation staff |
| Region | 1,000+ | Multiple cells, global router, per-cell DR | Support and field staff become the largest cost line |

## 5. Lessons applied from incidents elsewhere
- **Support portals are the weakest link:** a major 2024 school-data breach abroad began with a compromised support credential without MFA. Hence JIT support access, phishing-resistant MFA and school-visible audit logs.
- **Safety systems create liability when they overclaim:** hence provenance on every handover event and no "safe by default" states.
- **State data drives are legally sensitive:** a 2026 High Court ruling in Tamil Nadu quashed an order to collect sensitive student data without adequate purpose and safeguards. Hence minimal collection and purpose registers.
