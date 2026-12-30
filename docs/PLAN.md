# Plan

_The offer, pilot scope, stages and gates, and the open-ended list of scale-up features. Revised in December 2026 after the [feasibility check](FEASIBILITY_CHECK.md). The plan has no calendar deadlines: each stage starts when the gate before it is passed ([ADR-0007](adr/0007-gates-by-evidence-not-dates.md)). The reasons behind the shape of the plan are in [STRATEGY.md](STRATEGY.md)._

## 1. Offer

| Tier | What's included | Price* |
|---|---|---|
| 🆓 **Free first term** | AcadStart staff digitise registers and guardian contacts, then the school uses the core for one term with a cap on messages | Free for one term, then annual |
| 💬 **Core** | **Tamil message line:** two-way Tamil ⇄ English translation of text and voice notes. **Parent answers** to four read-only questions. **Absence and late alerts** from the school's one attendance source. **Diary and permission slips** with a signed/pending board. Parents use WhatsApp, SMS or Tamil voice calls and install nothing | To be tested: ₹60, ₹90 or ₹120 per student per year, or a flat price per school for schools under about 400 students ([ADR-0006](adr/0006-sell-direct-and-through-erp-vendors.md)) |
| 🛡️ **Safe Handover** (module) | Gate release to approved adults: one-time passes with a PIN, court-order restrictions that fail closed even offline, sibling release, and a "name on list" lane for adults without smartphones | Priced after the pilot measures use |
| 🗣️ **Voice Plus** | Spoken answers in Tamil and a Tamil phone line for the parent assistant, with a fair-use quota | Add-on; indicative +₹30–50 per student per year |
| 🧾 **Starter fees** | For schools with no fee system: approved fee heads, counter cash, cheque and DD, UPI to the school's own merchant account, receipts, Tally/CSV export | Included with Core |
| 🔌 **ERP partner** | The Tamil message line as a white-label or API add-on for local ERP vendors | Per student, sold through the vendor |
| 🚌 **Bus taps** | Bus attendants tap "boarded" and "dropped"; exception alerts; tracking-device feeds where available | Per bus per month, after a field trial |
| 🏢 **Chains** | Multi-campus dashboard, SSO, SLA, data-processing agreement, audit reports | Per campus |

<sub>*Prices are set by the pilot. Once set, they are published, because transparent pricing is part of the trust model. Parents are never charged.</sub>

## 2. Pilot scope and what comes later

The pilot runs with **3–5 schools** and starts at the beginning of a term, after the readiness gate. The scope is kept small enough to run **perfectly**.

| Capability | Pilot | After the pilot | Later | Not planned |
|---|:---:|:---:|:---:|:---:|
| Onboarding: operator-run digitisation, sign-off from both school and operator on names, dates of birth and guardians | ✅ | | | |
| Tamil message line: translated two-way messaging, voice-note transcription | ✅ | | | |
| Parents on WhatsApp (one number per school), SMS, and Tamil voice calls for critical messages | ✅ | | | |
| Parent answers: 4 read-only questions, templated (a staff-operated test comes first) | ✅ beta | Voice Plus | | |
| Absence and late alerts from the school's one attendance source | ✅ | | | |
| Diary and permission slips | ✅ | | | |
| Safe Handover module, in schools with large primary sections and parent pickup | ✅ module | | | |
| Starter fees (only for schools with no fee system) | ✅ | | | |
| Integration with an ERP vendor's attendance (white-label or API) | ✅ if a vendor signs | | | |
| Marks and term report card (Starter ERP) | | ✅ | | |
| Bus taps, then tracking-device feeds | | ✅ field trial | ✅ | |
| Optional parent app | | | ✅ if parents ask | |
| Chain features | | | ✅ | |
| Verifiable certificates (events, achievements) | | | ✅ with department input | |
| EMIS-format exports | | | Only for templates confirmed on a real private-school login | |
| "Type once into EMIS" claim | | | | ❌ until a working import is seen ([ADR-0004](adr/0004-drop-unverified-emis-and-fee-page-claims.md)) |
| Public fee-disclosure page | | | | ❌ The state already publishes approved fees |
| Platform-issued transfer records | | | | ❌ Official TCs stay with EMIS |
| APAAR integration | | | | ❌ Restricted by Supreme Court order (July 2026); never fetched or shared |
| Aadhaar, facial recognition, ads, data sales | | | | ❌ Never |
| Parent-paid add-ons, a marketplace in the pilot | | | | ❌ |

## 3. Stages

```mermaid
flowchart LR
  S0(["0 · Validate"]) -->|"pilot gate"| S1["1 · Build"]
  S1 --> S2["2 · Assure"]
  S2 -->|"readiness gate"| S3["3 · Pilot"]
  S3 -->|"adoption gate"| S4["4 · Renew"]
  S4 -->|"renewal gate"| S5(["5 · Cluster"])
  S5 -->|"cluster gate"| NX(["Next region"])

  classDef sell fill:#E0E7FF,stroke:#4F46E5,color:#1E1B4B
  classDef build fill:#DCFCE7,stroke:#16A34A,color:#052E16
  classDef assure fill:#FEF3C7,stroke:#D97706,color:#451A03
  class S0,S4,S5,NX sell
  class S1,S3 build
  class S2 assure
```

| Stage | Work | Effort (indicative) |
|---|---|---|
| **0 · Validate** | <ul><li>Clickable demo: an English message read as Tamil, a Tamil voice note read as English.</li><li>Conversations with schools.</li><li>Talks with at least two local ERP vendors.</li><li>Price tested at three points.</li><li>Ground checks: a clerk using EMIS, who takes attendance, the channels parents use.</li><li>Company formation and the agreements between founders.</li></ul> | Demo about 3 weeks; selling runs alongside |
| **1 · Build** | <ul><li>Pilot scope on synthetic data.</li><li>Registrations that run during the build: WhatsApp business verification for each school's number, DLT templates for SMS, a payment gateway, store listing for the staff app. Some take up to a month.</li></ul> | About 8–10 weeks to code freeze |
| **2 · Assure** | <ul><li>Security audit (VAPT) by a CERT-In-empanelled auditor, with fixes and a retest.</li><li>Legal review under DPDP.</li><li>Published evaluation of Tamil speech and translation on consented school messages.</li><li>Admin data imported before the summer vacation if the pilot starts in June.</li></ul> | Audit about 5–7 weeks; legal review about 6 weeks, in parallel |
| **3 · Pilot** | <ul><li>On-site onboarding of 1–3 days per school.</li><li>Go-live at the start of a term.</li><li>Measure and improve for one term.</li></ul> | One term |
| **4 · Renew** | Paid renewals; build a pipeline of schools, directly and through vendors | One selling season |
| **5 · Cluster** | Coimbatore and Tiruppur, plus one school chain | — |

### 3.1 Gates (we stop, pivot or continue on evidence)
| Gate | Continue if | Otherwise |
|---|---|---|
| Pilot | <ul><li>≥ 5 schools sign pilot agreements, ≥ 3 of them with payment.</li><li>Most schools accept one of the three price points.</li><li>At least one ERP vendor gives a clear yes or no.</li></ul> | Rethink the wedge, or lead with the vendor channel |
| Readiness | <ul><li>Code frozen.</li><li>Security audit passed.</li><li>Legal review complete.</li><li>Tamil evaluation published.</li></ul> | **No real child data.** The pilot moves to a later term |
| Adoption (end of the first term) | <ul><li>≥ 50 % of parents reply to or act on a message each week.</li><li>The reply rate beats the school's current WhatsApp group.</li><li>Office phone calls fall.</li><li>≤ 3 support tickets per school per week.</li><li>Zero privacy incidents.</li><li>Where Safe Handover runs, handovers are logged on ≥ 80 % of school days.</li></ul> | A fix sprint, or a narrower scope |
| Renewal | <ul><li>≥ 3 pilots renew on paid terms.</li><li>≥ 25 qualified schools in the pipeline, direct or through vendors.</li></ul> | Narrow the segment (chains, mid-fee CBSE) |
| Cluster | <ul><li>≥ 25 paying schools.</li><li>Gross margin ≥ 50 %.</li></ul> | License the Tamil layer to ERP vendors |

### 3.2 Working with government
We don't seek endorsement of a single vendor. Instead, in order:
1. **Comply and listen:** fee rules, DPDP processor duties, and EMIS as the system of record. Formal channels only.
2. **Contribute neutral tools:** an open library of human-written, pre-translated Tamil templates for school messages, and the method and results of our Tamil speech and translation evaluation, for every vendor and the department to use.
3. **Earn a formal pilot:** a time-boxed, publicly evaluated pilot through official startup programmes, once paid traction exists.
4. **Help write the standard:** minimum criteria for school platforms, then meet them first. The criteria cover child-data duties, handover logging, honest reporting of AI accuracy, and Tamil accessibility.

See [STRATEGY.md](STRATEGY.md).

## 4. Scale-up features (open-ended)

> This list is **intentionally open-ended**. Pilot feedback sets the priorities, not this order. Every item must pass the same trust and production bar. Have an idea? Open an issue with the `feature-idea` label.

**Safety & transport**
- [ ] Bus taps with tracking-device integrations and data-quality scores for each bus
- [ ] RFID/NFC cards as an extra way to tap at the gate and on the bus (no biometrics)
- [ ] SOS/panic-button events from tracking devices
- [ ] Visitor management
- [ ] A channel for children to report safely to the counsellor or POCSO committee, **only with a trained, documented school process**

**Teaching & learning**
- [ ] Marks entry and term report cards (Samacheer Kalvi and CBSE formats)
- [ ] Holistic progress records aligned with the **Tamil Nadu State Education Policy** and board requirements
- [ ] Teacher Copilot: drafts of lesson plans, worksheets and remarks, approved by the teacher
- [ ] Learning nudges for parents in Tamil (what the child is learning, plus a 5-minute activity at home)
- [ ] Non-shaming nudges about frequent absence, followed up by the teacher
- [ ] Timetable generation and substitution management

**Office & operations**
- [ ] Fee AutoPay (UPI mandates) and sibling accounts, opt-in only
- [ ] Admissions enquiries and applications
- [ ] Staff attendance, leave and payroll (via payroll-provider integrations)
- [ ] Library, inventory and assets
- [ ] Dashboards and SSO for multi-campus chains

**Records & interoperability**
- [ ] Verifiable event and achievement certificates (QR-checkable), developed with department input
- [ ] EMIS interoperability, if and when official access is offered
- [ ] DigiLocker as an issuer or requester, subject to approval
- [ ] Open API and webhooks for ERP vendors, on a published data standard

**Parents & community**
- [ ] An optional parent app for families who want one
- [ ] School-supplies marketplace:
  - the parent chooses freely, from local vendors, at transparent prices;
  - kept fully separate from fees;
  - never tied to the school's revenue.
- [ ] More languages (Hindi, Malayalam, Telugu, Kannada, …)
- [ ] _…your idea here_
