<p align="center">
  <img src="assets/banner.svg" alt="AcadStart: a Tamil-first safety and communication layer for Tamil Nadu schools. A teacher writes in English and the parent reads Tamil; a parent replies by Tamil voice note and the teacher reads English." width="100%">
</p>

<p align="center">
  <img alt="Status: design, feasibility-checked" src="https://img.shields.io/badge/status-design%20·%20feasibility--checked-F08A34">
  <img alt="Stage 0 of 5: validation" src="https://img.shields.io/badge/stage-0%20of%205%20·%20validation-11504A">
  <img alt="Launch: Tamil Nadu" src="https://img.shields.io/badge/launch-Tamil%20Nadu-555">
  <img alt="Languages: Tamil, English" src="https://img.shields.io/badge/languages-TA%20·%20EN-555">
  <img alt="Parents: WhatsApp, SMS, voice" src="https://img.shields.io/badge/parents-WhatsApp%20·%20SMS%20·%20voice-555">
  <img alt="Parent fees: none" src="https://img.shields.io/badge/parent%20fees-none-2E7D5B">
  <img alt="Licence: not yet chosen" src="https://img.shields.io/badge/licence-not%20yet%20chosen-lightgrey">
  <a href="https://github.com/Vijay190899/acadstart/commits/main"><img alt="Last commit" src="https://img.shields.io/github/last-commit/Vijay190899/acadstart"></a>
</p>

<p align="center">
  <b>English</b> · <a href="#tamil-summary">தமிழ் சுருக்கம்</a>
</p>

**AcadStart** is a Tamil-first communication and safety layer for private schools in Tamil Nadu. A teacher writes in English and every parent reads and hears it in Tamil on WhatsApp. The parent replies with a Tamil voice note and the teacher reads English. Absences, permission slips and, where a school wants it, the release of young children at the gate are recorded together with who confirmed them. Schools pay; parents never do.

> [!NOTE]
> **Design phase. Nothing is built yet.**
>
> **How the plan was tested:**
> - **November 2026:** red-teamed from seven perspectives ([review](docs/RED_TEAM_REVIEW.md)).
> - **December 2026:** five independent research passes checked the claims it depends on, against sources ([feasibility check](docs/FEASIBILITY_CHECK.md)).
>
> **What changed:**
> - **Two claims didn't survive and are withdrawn.** One was that "EMIS-ready exports" save private-school staff from typing data twice. The other was that a free fee-disclosure page would attract schools.
> - **Two things turned out stronger than assumed.** The best Tamil speech recognition now reaches about 14–15 % word error on a published benchmark of real phone audio. And no product we found in Tamil Nadu translates voice notes between parents and teachers.
>
> **What happens next:**
> - The changes that followed are accepted and recorded in [ADR-0002 to ADR-0007](docs/adr/README.md).
> - The roadmap has no calendar deadlines. Each stage starts when the gate before it is passed.
> - No real child's data enters the system before an independent security audit and a legal review.
>
> "AcadStart" is a working name.

<a id="tamil-summary"></a>
## சுருக்கம்

AcadStart என்பது தமிழ்நாட்டுத் தனியார் பள்ளிகளுக்கான, தமிழை முதன்மையாகக் கொண்ட தகவல்தொடர்பு மற்றும் பாதுகாப்புக் கருவி. ஆசிரியர் ஆங்கிலத்தில் எழுதுவதைப் பெற்றோர் வாட்ஸ்அப்பில் தமிழில் படிக்கலாம், கேட்கலாம். பெற்றோர் தமிழில் குரல் செய்தி அனுப்பினால், ஆசிரியர் அதை ஆங்கிலத்தில் படிக்கலாம். வருகைப் பதிவு, அனுமதிச் சீட்டுகள், பள்ளி வாயிலில் குழந்தைகளை ஒப்படைத்தல் ஆகியவை, யார் உறுதி செய்தார் என்ற விவரத்துடன் பதிவாகும். கட்டணத்தைப் பள்ளியே செலுத்தும்; பெற்றோரிடம் எந்தக் கட்டணமும் வசூலிக்கப்படாது. விளம்பரங்கள் இல்லை; ஆதார் எண் கேட்கப்படாது. தற்போது இது வடிவமைப்பு நிலையில் உள்ளது; இதுவரை எதுவும் உருவாக்கப்படவில்லை. சுயாதீனப் பாதுகாப்புத் தணிக்கையும் சட்ட ஆய்வும் முடியும் வரை உண்மையான மாணவர் தரவு பயன்படுத்தப்படாது.

## Why

- **Parents and teachers don't share a written language.** School messages are mostly English broadcasts. Many parents read Tamil slowly and would rather send a voice note, so the office answers the same questions by phone all day.
- **Tamil voice is the missing piece.** Gate passes, RFID absence alerts and WhatsApp fee reminders are common modules in Indian school software. We found no product in Tamil Nadu that transcribes a parent's Tamil voice note and translates the conversation in both directions ([feasibility check](docs/FEASIBILITY_CHECK.md)).
- **This has only just become possible.** A benchmark published in April 2026 tested spontaneous, code-mixed speech recorded on low-end phones. The best Tamil models get about 14–15 % of words wrong, and cost about ₹0.49 per minute with processing in India. Several well-known global models exceed 60 % on the same audio.
- **Parents are on WhatsApp, not in school apps.** In a 2024 survey of more than 3,000 parents, half preferred WhatsApp. Push notifications are unreliable on the phones most families use. AcadStart asks parents to install nothing ([ADR-0002](docs/adr/0002-parents-on-whatsapp-not-an-app.md)).
- **Children's data deserves a higher bar than the market sets.** That means:
  - guardians recorded with their legal status;
  - court-order restrictions that fail closed;
  - "unconfirmed" never shown as safe;
  - no ads, no Aadhaar, no facial recognition;
  - an independent audit before any real child's data is used.

## What it contains

Pilot scope for 3–5 schools. Everything is designed; nothing is built.

| Part | What it does | Status |
|---|---|---|
| **Tamil message line** | The teacher writes in English or Tamil, and the parent reads and hears Tamil on WhatsApp. The parent replies by voice or text, and the teacher reads English with the original one tap away. Messages about fees, safety or a child being held use human-written, pre-translated templates. | The core ([ADR-0003](docs/adr/0003-lead-with-tamil-two-way-messaging.md)); accuracy to be measured and published before launch |
| **Parent answers** | Four read-only questions answered from the school's records, with a timestamp: attendance today, fee due, circulars, slip status. Anything else goes to the office as a ticket. | Designed; a staff-operated (Wizard-of-Oz) test comes first |
| **Day alerts** | Absence and late alerts, sent only from attendance a teacher has confirmed. Each school has one attendance source. | Designed ([ADR-0005](docs/adr/0005-one-attendance-source-per-school.md)) |
| **Diary and slips** | Circulars and permission slips, signed with one tap on WhatsApp or by recorded Tamil audio consent, with a live signed/pending board and reminders. | Designed |
| **Safe Handover** (module) | Releases children at the gate to approved adults. Includes school-issued pickup cards, one-time PINs sent on WhatsApp, court-order restrictions that fail closed even offline, sibling release, and a "name on list" lane for adults without smartphones. | Designed; red-teamed for 300 children in 15 minutes in the rain |
| **Onboarding** | AcadStart staff digitise paper registers and guardian contacts. Names, dates of birth and guardians need sign-off from both the school and the operator. Images are deleted within 7 days. | Designed; free with the first term ([ADR-0004](docs/adr/0004-drop-unverified-emis-and-fee-page-claims.md)) |
| **Starter fees** | Only for schools with no fee system. Covers approved fee heads, counter cash, cheque and DD, and UPI into the school's own merchant account, with Tally/CSV export. | Designed |
| **ERP partner** | The Tamil message line as a white-label or API add-on, sold through local ERP vendors, for schools whose ERP already takes attendance | Being tested alongside direct sales ([ADR-0006](docs/adr/0006-sell-direct-and-through-erp-vendors.md)) |
| **Bus taps** | The bus attendant taps "boarded" and "dropped" for each child. Needs no GPS. | After the pilot, following a field trial |

## How it works

```mermaid
flowchart LR
    subgraph School["School · staff app and web"]
        T[Teacher]
        O[Office]
        G[Gate staff<br/>signed offline list]
    end
    subgraph Core["AcadStart · India region"]
        R[(School records<br/>isolated per school)]
        AI[AI gateway<br/>speech · translation · templates]
        N[Message router<br/>cost meter per school]
    end
    subgraph Parents["Parents · nothing to install"]
        W[WhatsApp]
        S[SMS · Tamil IVR]
    end
    T -->|English message| AI
    AI -->|Tamil text + voice| N
    W -->|Tamil voice note or text| AI
    AI -->|English text + original| T
    O --> R
    G -->|release events| R
    R -->|alerts · slips| N
    AI -.->|read-only| R
    N --> W
    N -.->|no WhatsApp| S
```

- **Every message goes out because something happened:** an absence, a slip to sign, a child released to someone other than the guardian receiving the message, or a new message from the teacher. There is no daily digest by default.
- **A teacher's free-form message arrives as a short notification;** the parent's reply opens the conversation.
- **Each school has its own WhatsApp number and a cost meter.** The expected cost is about ₹20–30 per student per year for messaging and speech AI together.
- **Parents without WhatsApp get SMS,** and critical messages reach feature phones as a Tamil voice call.
- **The assistant only reads.** It can't change a fee, a pickup or a slip.

Details: [architecture](docs/ARCHITECTURE.md) · [plan and scope](docs/PLAN.md) · [trust and safety](docs/TRUST_AND_SAFETY.md) · [production readiness](docs/PRODUCTION_READINESS.md)

## Roadmap

| Stage | Goal | Gate to pass | Status |
|---|---|---|---|
| 0 · Validation | <ul><li>Clickable demo.</li><li>Conversations with schools and with two local ERP vendors.</li><li>Price tested at ₹60, ₹90 and ₹120 per student.</li><li>Checks on the ground: EMIS in use, who takes attendance, the channels parents use.</li></ul> | ≥ 5 signed pilot agreements, ≥ 3 with money; a price most schools accept | 🔄 desk research and feasibility check done; decisions accepted |
| 1 · Build | Pilot scope above, on synthetic data | Code freeze | ⚪ |
| 2 · Assure | Security audit by a CERT-In-empanelled auditor; legal review under DPDP; published Tamil speech and translation evaluation | All three passed. Until then, no real child data | ⚪ |
| 3 · Pilot | 3–5 schools for one term, starting at the beginning of a term | <ul><li>≥ 50 % of parents reply to or act on a message weekly.</li><li>Office calls fall.</li><li>≤ 3 tickets per school per week.</li><li>Zero privacy incidents.</li></ul> | ⚪ |
| 4 · Renew | Paid renewals; pipeline, direct and through vendors | ≥ 3 paid renewals; ≥ 25 qualified schools | ⚪ |
| 5 · Cluster | Coimbatore and Tiruppur, plus one school chain | ≥ 25 paying schools; gross margin ≥ 50 % | ⚪ |

The roadmap has no calendar dates: each stage starts when the gate before it is passed, and each gate decides whether to stop, pivot or continue ([ADR-0007](docs/adr/0007-gates-by-evidence-not-dates.md)). The options, the reasons and the government engagement path are in [STRATEGY](docs/STRATEGY.md). The full scope, effort estimates and the open-ended list of scale-up features are in [PLAN](docs/PLAN.md).

## Evidence so far

There are no results yet: nothing is built. What exists is a check of the plan's assumptions against public sources, dated December 2026 ([feasibility check](docs/FEASIBILITY_CHECK.md)).

| Assumption | Finding | Consequence |
|---|---|---|
| EMIS-ready exports save private schools from typing data twice | No evidence that EMIS accepts bulk imports. Private schools record daily attendance in EMIS only for RTE-quota students. | Claim withdrawn until a working import is seen ([ADR-0004](docs/adr/0004-drop-unverified-emis-and-fee-page-claims.md)) |
| A free fee-disclosure page attracts schools | Schools must already post approved fees (TN Private Schools Rules 2023, r.17(3)), and the state publishes them school by school. | Dropped as the lead magnet |
| Parents will use a parent app | Parents prefer WhatsApp, and push delivery on common phones is poor. | Parents reached on WhatsApp, SMS and voice ([ADR-0002](docs/adr/0002-parents-on-whatsapp-not-an-app.md)) |
| WhatsApp is too costly | About ₹0.17 per utility message all-in. Event-driven messaging costs about ₹12–20 per student per year; a daily digest would cost about ₹45. | Affordable if driven by events |
| Tamil speech recognition is unproven | About 14–15 % word error for the best models on realistic phone audio (April 2026 benchmark) | Voice is in the pilot; the provider is chosen by our own evaluation |
| A gate pass is differentiating | Gate passes are common modules elsewhere. Sibling release, offline checks and fail-closed restrictions are not. | Safe Handover becomes a module ([ADR-0003](docs/adr/0003-lead-with-tamil-two-way-messaging.md)) |

**What this does not show:**

- **What happens inside an EMIS login.** Absence of evidence is not proof. A private-school clerk will be observed using EMIS before the claim is reconsidered.
- **Willingness to pay.** No survey of school owners' budgets exists. Low-cost school software, parent app included, often sells for ₹49–200 per student per year, so the price is tested at three points before the pilot gate ([ADR-0006](docs/adr/0006-sell-direct-and-through-erp-vendors.md)).
- **How parents in this segment behave.** The channel and reply figures are national or vendor-reported. The pilot measures them school by school.
- **Translation quality on real school messages.** Public benchmarks cover general text, so Tamil-speaking teachers will evaluate real messages before launch.

## Trust and safety

- **School as fiduciary, AcadStart as processor.** The school is the data fiduciary under the DPDP Act 2023 and Rules 2025. AcadStart processes data under a data-processing agreement and publishes a list of its sub-processors, WhatsApp included.
- **Guardians and restrictions:**
  - each guardian is recorded with a legal status;
  - restrictions are set only by school admins and fail closed, including offline;
  - what each guardian can see is set per guardian.
- **Honest records:** every event shows who confirmed it and how; "unconfirmed" is never shown as safe.
- **Data in India:** stored in India, AI processed in India-region endpoints with zero retention, logs kept for one year.
- **Never:**
  - Aadhaar or APAAR;
  - facial recognition, ads, data sales;
  - training models on school data;
  - charging parents.

Full design: [TRUST_AND_SAFETY](docs/TRUST_AND_SAFETY.md).

## Documentation

| Document | Contents |
|---|---|
| [STRATEGY](docs/STRATEGY.md) | Positioning, segment, pricing logic, sequence, government engagement, gates, pivots |
| [PLAN](docs/PLAN.md) | Offer, pilot scope, stages and gates, effort, scale-up list |
| [ARCHITECTURE](docs/ARCHITECTURE.md) | Users, system design, cells, data model, feature flows, tech stack, non-functional targets |
| [TRUST_AND_SAFETY](docs/TRUST_AND_SAFETY.md) | Roles under DPDP, purpose register, guardians and restrictions, AI rules, consent, security, incidents |
| [PRODUCTION_READINESS](docs/PRODUCTION_READINESS.md) | Benchmark against production systems, service levels, launch checklist |
| [RED_TEAM_REVIEW](docs/RED_TEAM_REVIEW.md) · [FEASIBILITY_CHECK](docs/FEASIBILITY_CHECK.md) | How the plan was attacked (Nov 2026) and checked against sources (Dec 2026) |
| [ADRs](docs/adr/README.md) | Every decision, with status |
| [GLOSSARY](docs/GLOSSARY.md) | EMIS, DPDP, BSP, WER and other terms |

## Repository layout

```text
acadstart/
├── docs/                 # strategy, plan, architecture, trust and safety, readiness,
│   │                     #   red-team review, feasibility check, glossary
│   └── adr/              # decision records
├── assets/               # banner and figures
└── CLAUDE.md             # rules for AI-assisted development
```

The planned code layout (Flutter staff app, Next.js admin, FastAPI core, notification and AI-gateway services, open standards, evaluation sets, infrastructure) is in [ARCHITECTURE §8](docs/ARCHITECTURE.md#8-planned-repository-layout).

## Development

There is no code yet, and building starts only when the founders decide. When it does, the rules in [CLAUDE.md](CLAUDE.md) apply from the first commit:

- **Data:** synthetic data only until the security audit and legal review pass.
- **Isolation:** every table carries the school's ID, enforced by PostgreSQL `FORCE ROW LEVEL SECURITY` with cross-tenant tests in CI.
- **Language and access:** Tamil and English strings through i18n from day one; WCAG 2.1 AA.
- **AI:** every AI call goes through the AI gateway.

## Data and legal

- **No real data in the repository, ever.** It contains no real student, parent or staff data. Names in examples (such as Meena) are invented.
- **Not legal advice.** Statements about the DPDP Act, CERT-In directions and Tamil Nadu rules describe how the design intends to comply. Counsel reviews them before the pilot.
- **Sources.** Figures come from the sources cited in the [feasibility check](docs/FEASIBILITY_CHECK.md); figures from vendors are marked as such.

## Licence

Not yet chosen. Until a licence is added, all rights are reserved by the author. The planned library of Tamil templates for school messages and the method for evaluating Tamil speech and translation will be released under an open licence.

<p align="center"><sub>Maintained by <a href="https://github.com/Vijay190899">@Vijay190899</a></sub></p>
