<div align="center">

# AcadStart

### Every child accounted for. Every parent answered in Tamil.

A **safety-and-communication layer for Tamil Nadu schools** that works **alongside any school ERP, or as the first system** for schools that have none. It is built to a government-grade bar for child data, accessibility and compliance.

![Status](https://img.shields.io/badge/status-design%20%E2%80%A2%20red--teamed-orange)
![Region](https://img.shields.io/badge/launch-Tamil%20Nadu-blue)
![Languages](https://img.shields.io/badge/languages-Tamil%20%7C%20English-green)
![Parent fees](https://img.shields.io/badge/parent%20fees-none-brightgreen)
![Ads](https://img.shields.io/badge/ads-never-brightgreen)

</div>

> **Status:** 📐 Design phase. The blueprint was independently red-teamed in November 2026 from seven perspectives: government, production benchmark, legal and child rights, engineering at scale, demand evidence, stakeholders on the ground, and strategy. The plan was rewritten accordingly. **Nothing is being built yet.** See [docs/RED_TEAM_REVIEW.md](docs/RED_TEAM_REVIEW.md).
> **Working name:** "AcadStart" is a placeholder.

---

## Table of contents
1. [The problem](#1-the-problem)
2. [What AcadStart is, and isn't](#2-what-acadstart-is-and-isnt)
3. [Offer](#3-offer)
4. [Who it's for](#4-who-its-for)
5. [Feature map](#5-feature-map)
6. [Pilot scope and what comes later](#6-pilot-scope-and-what-comes-later)
7. [System architecture](#7-system-architecture)
8. [Data model](#8-data-model)
9. [How each feature works](#9-how-each-feature-works)
10. [Trust, safety & compliance](#10-trust-safety--compliance)
11. [Production-grade bar](#11-production-grade-bar)
12. [Roadmap](#12-roadmap)
13. [Scale-up features (open-ended)](#13-scale-up-features-open-ended)
14. [Tech stack](#14-tech-stack)
15. [Non-functional targets](#15-non-functional-targets)
16. [Planned repository layout](#16-planned-repository-layout)
17. [Glossary](#17-glossary)
18. [Documents, contributing & license](#18-documents-contributing--license)

---

## 1. The problem
Private schools in Tamil Nadu run on a mix of an ERP (or none), paper registers, the paper diary and many one-way WhatsApp groups. Three pains show up consistently:

| Pain | Evidence | Who feels it |
|---|---|---|
| **Fee transparency** | State orders in 2026 require private schools to publicly display approved fees; parents' groups actively campaign on fees | Owners, parents |
| **Typing the same data twice** | Teachers have protested the data-entry burden of state systems; private schools also upload data to EMIS | Teachers, office staff |
| **Parent communication** | Many parents read Tamil slowly and prefer voice notes; school messages are mostly English broadcasts | Parents, teachers |
| **Dismissal and handover** (hypothesis, to be tested) | Children are often released on verbal trust at crowded gates | Owners, parents, gate staff |

## 2. What AcadStart is, and isn't
| AcadStart **is** | AcadStart **is not** |
|---|---|
| A layer that **works with the school's existing ERP**, or a starter system for schools with none | "The one app a school needs". It doesn't try to out-feature full ERPs on day one |
| **School-paid**, with **no charges to parents**, ever | A platform that adds app fees, convenience fees or tie-ups to parents' bills |
| A **school-day handover record** that helps staff release children to the right adult | A "where is your child" tracker, or a guarantee of safety |
| **Tamil-first**, voice-friendly communication with human escalation | An AI that gives advice to parents or decides anything on its own |
| **Feeding EMIS** (exports in state formats) so staff type once | A rival to state systems (EMIS, TNSED, APPA). Official TCs stay with EMIS |
| Built to comply with, and help publish, **open, vendor-neutral standards** | Seeking government "endorsement" for a single vendor |

## 3. Offer
| Tier | What's included | Indicative price* |
|---|---|---|
| 🆓 **Snap & Sync** | Assisted digitisation of paper registers (operator-run), EMIS-ready exports, **auto-generated public fee-disclosure page** | Free |
| 🛡️ **Safe Day** (core) | Safe Handover at the gate, arrival/absence alerts, digital diary and permission slips, Tamil ⇄ English translated messaging (incl. voice-note transcription), parent app | ₹80–120 per student per year, annual |
| 🗣️ **Voice Plus** | Tamil/English voice assistant for parents with a fair-use quota | +₹30–50 per student per year |
| 🧾 **Starter ERP** (schools with no ERP) | Approved-fee billing, counter cash/cheque + UPI, receipts, Tally/CSV export; basic marks and term report card | Included with Safe Day for no-ERP schools |
| 🚌 **Bus Safety** (from term 2, 2027) | Boarding/drop taps by bus attendants, exception alerts, integration with tracking-device vendors where available | Per bus per month |
| 🏢 **Chains** | Multi-campus dashboard, SSO, SLA, data-processing agreement, audit reports | Per campus |

<sub>*Indicative, to be validated with pilot schools. Published openly because transparent pricing is part of the trust model. Parents are never charged.</sub>

## 4. Who it's for
**Primary segment:** CBSE and Matriculation (State Board) private schools with 400–2,000 students, starting in one cluster (Coimbatore and Tiruppur), plus one multi-campus chain as a design partner.

| Role | What they get | Designed for |
|---|---|---|
| 🏫 **Owner / Principal** | Fee-disclosure page, handover exceptions, slip status, parent query load, EMIS-ready data | Desktop + phone, weekly view |
| 👩‍🏫 **Teacher** | Attendance that also feeds EMIS exports, diary notes, translated two-way messages | 2 GB Android, intermittent network, < 1 hour training |
| 🧾 **Office / Accounts** | Starter ERP fees with counter cash/cheque, receipts, Tally/CSV export | Desktop, existing accounting habits |
| 👨‍👩‍👧 **Parent / Guardian** | Day summary, slips, messages in Tamil or English, text or voice, pickup list management | Shared phones, low literacy, **SMS/IVR fallback** for feature phones |
| 🛂 **Gate staff** | Fast release lanes, sibling batch release, offline verification | Crowds, rain, no network, 30-minute training |
| 🚌 **Bus attendant** (term 2+) | One-tap boarded/dropped per child | Cheap phone, two shifts |

## 5. Feature map
```mermaid
mindmap
  root((AcadStart))
    Snap and Sync · free
      Assisted digitisation
      EMIS-ready exports
      Public fee-disclosure page
    Safe Day · core
      Safe Handover at the gate
      Arrival and absence alerts
      Digital diary and slips
      Translated messaging
      School-day handover record
    Add-ons
      Voice Plus assistant
      Starter ERP for no-ERP schools
      Bus Safety · term 2
      Chains
    Trust by design
      No parent fees
      Court-order and safety flags
      India-region processing
      Audits before real data
```

## 6. Pilot scope and what comes later
The pilot targets **3–5 schools for the June 2027 academic year**, and only if pilot agreements are signed by mid-February 2027. Everything below is designed to be small enough to run **perfectly**.

| Capability | Pilot (Jun 2027) | Term 2 (Oct 2027) | Later | Removed / not planned |
|---|:---:|:---:|:---:|:---:|
| Snap & Sync: assisted digitisation, EMIS exports, fee-disclosure page | ✅ | | | |
| Safe Handover at the gate (online + offline, sibling release) | ✅ | | | |
| Arrival/absence alerts (confirmed attendance only) | ✅ | | | |
| Digital diary and permission slips | ✅ | | | |
| Translated teacher ⇄ parent messaging + voice-note transcription | ✅ | | | |
| Parent assistant: 4 read-only questions, templated answers | ✅ (beta) | Voice Plus | | |
| Starter ERP fees (no-ERP schools only) | ✅ | | | |
| Marks + term report card (Starter ERP) | | ✅ | | |
| Bus Safety: attendant taps, then device-vendor feeds | | ✅ field trial | ✅ | |
| Chain/enterprise features | | | ✅ | |
| Verifiable certificates (events, achievements) | | | ✅ (post-2027, with department input) | |
| Platform-issued transfer records | | | | ❌ Official TCs stay with EMIS |
| APAAR integration | | | | ❌ Restricted by Supreme Court order (Jul 2026); never fetched or shared |
| Aadhaar, facial recognition, ads, data sales | | | | ❌ Never |
| Parent-paid add-ons, marketplace in pilot | | | | ❌ |

## 7. System architecture

### 7.1 Layered view
```mermaid
flowchart TB
  subgraph CL["Clients"]
    direction TB
    MA(["📱 Mobile app<br/>Parent · Teacher · Gate · Attendant"])
    WA(["🖥️ Web admin<br/>Owner · Office · Principal"])
    PUB(["🌐 Public pages<br/>Fee disclosure"])
    LITE(["☎️ SMS · IVR<br/>feature phones"])
  end

  subgraph ED["Edge"]
    direction TB
    GW["🔐 API gateway<br/>MFA · device-bound sessions · tenant routing"]
    RT["⚡ Realtime gateway<br/>WebSocket + cached poll"]
    WH["🔔 Webhooks<br/>WhatsApp · payments"]
    ING["📡 Event ingest<br/>taps · device feeds"]
  end

  subgraph CORE["Core · modular monolith per cell"]
    direction TB
    ID["🪪 Identity + guardians<br/>legal status · restrictions"]
    ACA["📚 Attendance + diary"]
    HND["🛡️ Safe Handover<br/>passes · releases · exceptions"]
    FEE["🧾 Fees + disclosure"]
    SYNC["🔄 Snap and Sync<br/>imports · EMIS exports"]
  end

  subgraph SVC["Split services"]
    direction TB
    NOTIF["📣 Notification service<br/>outbox · channel ladder · cost meter"]
    AIG["🧠 AI gateway<br/>India-region · quotas · eval"]
  end

  subgraph DATA["Data · per cell"]
    direction TB
    PG[("🐘 PostgreSQL<br/>FORCE RLS · PITR")]
    TS[("📈 Event store<br/>partitioned · 90-day")]
    AUD[("🧾 Audit log<br/>append-only")]
    KMS[("🔑 KMS<br/>envelope keys")]
  end

  subgraph EXT["External"]
    direction TB
    PUSH{{"Push · SMS · IVR"}}
    WBA{{"WhatsApp Business API"}}
    PGW{{"Payment gateway"}}
    AIX{{"STT · MT · LLM · OCR<br/>India-region / Bhashini"}}
    EMIS{{"EMIS file formats"}}
  end

  CL ==>|"HTTPS"| ED
  ED ==> CORE
  CORE ==> SVC
  CORE ==> DATA
  SVC -.->|"metered"| EXT
  CORE -.->|"exports"| EXT

  classDef client fill:#E0E7FF,stroke:#4F46E5,stroke-width:1.5px,color:#1E1B4B
  classDef edg fill:#CFFAFE,stroke:#0891B2,stroke-width:1.5px,color:#083344
  classDef core fill:#DCFCE7,stroke:#16A34A,stroke-width:1.5px,color:#052E16
  classDef svc fill:#FCE7F3,stroke:#DB2777,stroke-width:1.5px,color:#500724
  classDef data fill:#FEF3C7,stroke:#D97706,stroke-width:1.5px,color:#451A03
  classDef ext fill:#F1F5F9,stroke:#64748B,stroke-width:1.5px,color:#0F172A
  classDef sig fill:#FDE047,stroke:#A16207,stroke-width:3px,color:#422006
  class MA,WA,PUB,LITE client
  class GW,RT,WH,ING edg
  class ID,ACA,FEE core
  class NOTIF,AIG svc
  class PG,TS,AUD,KMS data
  class PUSH,WBA,PGW,AIX,EMIS ext
  class HND,SYNC sig
  style CL fill:#6366F10F,stroke:#6366F1,stroke-dasharray:5 5
  style ED fill:#0891B20F,stroke:#0891B2,stroke-dasharray:5 5
  style CORE fill:#16A34A0F,stroke:#16A34A,stroke-dasharray:5 5
  style SVC fill:#DB27770F,stroke:#DB2777,stroke-dasharray:5 5
  style DATA fill:#D977060F,stroke:#D97706,stroke-dasharray:5 5
  style EXT fill:#64748B0F,stroke:#64748B,stroke-dasharray:5 5
```
<sub>🟨 Yellow = signature capabilities. Thick arrows = request flow; dotted = outbound, metered integrations.</sub>

### 7.2 Scaling with cells
```mermaid
flowchart LR
  U(["Users"]) --> R["🌐 Global router<br/>+ identity directory"]
  R --> C1
  R --> C2
  R --> C3
  subgraph C1["Cell 1 · up to ~1,000 schools"]
    direction TB
    A1["App replicas"] --> P1[("Postgres primary<br/>+ replica")]
    A1 --> E1[("Event + audit stores")]
  end
  subgraph C2["Cell 2"]
    direction TB
    A2["App replicas"] --> P2[("Postgres primary<br/>+ replica")]
    A2 --> E2[("Event + audit stores")]
  end
  subgraph C3["Cell n"]
    direction TB
    A3["App replicas"] --> P3[("Postgres primary<br/>+ replica")]
    A3 --> E3[("Event + audit stores")]
  end
  P1 -.->|"cross-region backup"| DR[("🛟 DR copy<br/>RPO ≤ 5–15 min")]
  P2 -.-> DR
  P3 -.-> DR

  classDef app fill:#DCFCE7,stroke:#16A34A,color:#052E16
  classDef store fill:#FEF3C7,stroke:#D97706,color:#451A03
  classDef rtr fill:#CFFAFE,stroke:#0891B2,color:#083344
  class A1,A2,A3 app
  class P1,P2,P3,E1,E2,E3,DR store
  class R,U rtr
  style C1 fill:#16A34A0F,stroke:#16A34A,stroke-dasharray:5 5
  style C2 fill:#16A34A0F,stroke:#16A34A,stroke-dasharray:5 5
  style C3 fill:#16A34A0F,stroke:#16A34A,stroke-dasharray:5 5
```

**Design choices (revised after review)**
- **Cells, not one big database.** Each cell serves up to ~1,000 schools with its own Postgres, event and audit stores, and a cross-region backup. A failure stays inside one cell.
- **Three services split out from day one:** notifications (outbox pattern, per-channel rate limits, per-school cost metering), the realtime gateway, and event ingest. Everything else stays a modular monolith.
- **Tenant isolation enforced in the database:** `FORCE ROW LEVEL SECURITY`, a non-owner application role, and automated cross-tenant tests in CI.
- **Push-first messaging:** app push by default, WhatsApp for exceptions and replies, SMS/IVR for feature phones (see 9.4).
- **AI behind one gateway:** India-region endpoints with zero data retention, per-school quotas, caching, an offline evaluation set of real Tamil audio and registers, and swappable providers, including a Bhashini adapter and self-hosted options.
- **Offline-first where it matters:** attendance and the gate keep working without network and reconcile later.

## 8. Data model

### 8.1 Guardians, handover and consent
```mermaid
erDiagram
  STUDENT ||--o{ GUARDIANSHIP : "has"
  GUARDIAN ||--o{ GUARDIANSHIP : "holds"
  STUDENT ||--o{ RESTRICTION : "protected by"
  STUDENT ||--o{ PICKUP_AUTHORISATION : "may be collected by"
  GUARDIAN ||--o{ PICKUP_AUTHORISATION : "grants"
  STUDENT ||--o{ HANDOVER_EVENT : "school-day record"
  STAFF ||--o{ HANDOVER_EVENT : "confirms"
  GUARDIAN ||--o{ CONSENT_RECORD : "gives"
  NOTICE ||--o{ ACKNOWLEDGEMENT : "collects"
  GUARDIAN ||--o{ ACKNOWLEDGEMENT : "signs"

  GUARDIANSHIP {
    uuid id
    string legal_status "natural / court-appointed / informal"
    bool verified_by_school
    bool can_view_day_record
    bool can_authorise_pickup
  }
  RESTRICTION {
    uuid id
    string kind "court order / safety flag"
    string restricted_person
    string set_by "school admin only"
    bool fail_closed
  }
  PICKUP_AUTHORISATION {
    uuid id
    string adult_name
    string relation
    bool adult_acknowledged
    bool one_time
    datetime valid_until
  }
  HANDOVER_EVENT {
    uuid id
    string type "arrived / present / released / boarded / dropped"
    string method "gate scan / teacher / attendant tap"
    string confirmer
    string state "confirmed / unconfirmed / exception"
    datetime at
  }
  CONSENT_RECORD {
    uuid id
    string purpose
    string channel "app / Tamil audio / assisted"
    bool granted
    datetime at
  }
```

### 8.2 Fees, sync and messaging
```mermaid
erDiagram
  INSTITUTION ||--o{ FEE_STRUCTURE : "approved (versioned)"
  FEE_STRUCTURE ||--o{ FEE_HEAD : "lists"
  ENROLMENT ||--o{ INVOICE : "billed"
  INVOICE ||--o{ PAYMENT : "settled by"
  INSTITUTION ||--o{ SYNC_JOB : "imports / exports"
  GUARDIAN ||--o{ MESSAGE : "sends / receives"

  FEE_STRUCTURE {
    uuid id
    string approval_ref "fee committee order"
    bool locked
    bool publicly_disclosed
  }
  PAYMENT {
    uuid id
    string mode "UPI / card / cash / cheque / DD"
    string receipt_no
    string recorded_by
  }
  SYNC_JOB {
    uuid id
    string kind "Snap import / Excel import / EMIS export / Tally export"
    string status "review / committed"
    int fields_dual_signed
    datetime image_delete_by "≤ 7 days"
  }
  MESSAGE {
    uuid id
    string original_lang "ta / en"
    string translated_text
    bool auto_translated
    string channel "push / WhatsApp / SMS / IVR"
    datetime audio_delete_by "≤ 24 h"
  }
```

## 9. How each feature works

### 9.1 Snap & Sync (free tier)
```mermaid
flowchart LR
  A(["📄 Paper register<br/>or Excel"]) --> B["Captured in-app by<br/>AcadStart onboarding staff"]
  B --> C["OCR + roster matching"]
  C --> D{"High-risk field?<br/>name · DOB · guardian"}
  D -->|"yes"| E["Dual sign-off<br/>school + operator"]
  D -->|"no"| F["Single review"]
  E & F --> G[("Committed + audit")]
  G --> H["📤 EMIS-format export"]
  G --> I["🌐 Fee-disclosure page"]
  B -.-> J["🗑️ Images deleted<br/>within 7 days"]

  classDef step fill:#E0E7FF,stroke:#4F46E5,color:#1E1B4B
  classDef ai fill:#FCE7F3,stroke:#DB2777,color:#500724
  classDef ok fill:#DCFCE7,stroke:#16A34A,color:#052E16
  classDef warn fill:#FEF3C7,stroke:#D97706,color:#451A03
  class A,B,J step
  class C ai
  class D,E warn
  class F,G,H,I ok
```
- **Operator-run, not teacher self-service:** trained AcadStart staff digitise during onboarding, which keeps errors contained and gets a school live in 1–3 days.
- **Collects only what the school already lawfully holds.** No new sensitive fields; caste, religion and health are off by default.
- **EMIS-ready exports** are validated against real templates with a real school, so staff stop typing the same data twice. AcadStart never scrapes or writes to state systems.
- **Fee-disclosure page:** generated from the school's approved fee structure. It's free for every school, because transparency shouldn't be a paid feature.

### 9.2 Safe Handover at the gate
Designed for the real dismissal: ~300 children in 15 minutes, two gates, rain, a weak network.

```mermaid
sequenceDiagram
  autonumber
  actor PA as 👨‍👩‍👧 Guardian
  participant APP as 📱 Parent app / SMS
  participant SRV as 🛡️ Handover service
  participant GA as 🛂 Gate device
  actor AD as 🧑 Collecting adult
  rect rgba(22, 163, 74, 0.08)
  Note over PA,GA: Before dismissal (pre-staging)
  PA->>APP: Manage approved adults · one-time pass with PIN
  APP->>SRV: Store (adult must acknowledge their own entry)
  SRV->>GA: Push signed release bundle for today · restrictions included
  end
  rect rgba(8, 145, 178, 0.08)
  Note over GA,AD: At the gate (works offline)
  AD->>GA: Short-lived QR, pass PIN, or name on list
  GA->>GA: Verify locally against signed bundle
  alt Restriction on this child
    GA-->>AD: ⛔ Hold · call office (fail-closed)
  else Approved adult
    GA-->>AD: ✅ Staff visual check · release siblings together
    GA->>SRV: Release event (queued if offline)
    SRV-->>APP: "Released to Amma at Gate 2 · confirmed by staff"
  else Unknown adult
    GA-->>AD: Hold · office calls the guardian
  end
  end
```
- **Restrictions first:** court orders and safety flags are set **only by school admins**, can't be overridden at the gate, and fail closed even offline.
- **Throughput:** sibling batch release, class-wise pre-staging before the bell, and a "name on list" lane for grandparents without smartphones keep each handover to a few seconds.
- **Adults consent too:** a person added as an approved adult acknowledges it themselves. Photos are optional, never used for face matching, and deleted when removed from the list.
- **QR safety:** short-lived, device-bound codes plus a staff visual check, so a screenshot alone isn't enough. Guardians are alerted whenever the pickup list changes.

### 9.3 The school-day handover record
An **event-only** record of handovers the school actually observed. There's no continuous tracking, and nothing ever turns green just because no exception was raised.

```mermaid
stateDiagram-v2
  direction LR
  state "❔ Not yet seen" as Unseen
  state "🚪 Arrived · gate or teacher" as Arrived
  state "📚 Present · teacher confirmed" as Present
  state "🤝 Released · staff confirmed" as Released
  state "🚌 Dropped · attendant confirmed" as Dropped
  state "⚠️ Needs attention" as Attention

  [*] --> Unseen
  Unseen --> Arrived : gate scan or teacher mark
  Arrived --> Present : attendance confirmed
  Present --> Released : gate release
  Present --> Dropped : bus drop tap (term 2)
  Released --> [*]
  Dropped --> [*]
  Unseen --> Attention : not seen by first period
  Present --> Attention : hold at gate
  Arrived --> Attention : left before release

  classDef ok fill:#DCFCE7,stroke:#16A34A,color:#052E16
  classDef neutral fill:#F1F5F9,stroke:#64748B,color:#0F172A
  classDef move fill:#CFFAFE,stroke:#0891B2,color:#083344
  classDef alert fill:#FEE2E2,stroke:#DC2626,stroke-width:2px,color:#7F1D1D
  class Unseen neutral
  class Arrived,Dropped move
  class Present,Released ok
  class Attention alert
```
- **Every entry shows who confirmed it and how.** Unconfirmed is shown as unconfirmed, never as safe.
- **Attendance is confirmed, not assumed:** no "everyone present by default" shortcut.
- **Per-guardian visibility:** separated families and safety-flagged children get event-only views with no location detail, controlled by the school.
- **It is an aid to staff, not a guarantee.** Written procedures, staff training and the school's duty of care remain the safety system.

### 9.4 Messaging: push-first channel ladder
```mermaid
flowchart LR
  EVT(["Message to a guardian"]) --> T{"Type"}
  T -->|"routine<br/>diary · slips"| P["📱 App push"]
  T -->|"exception<br/>absence · hold"| W["💬 WhatsApp utility"]
  T -->|"reply in open window"| W2["💬 WhatsApp service"]
  P -->|"not delivered<br/>in 15 min"| S["✉️ SMS · DLT"]
  W -->|"no WhatsApp"| S
  S -->|"feature phone<br/>critical only"| V["☎️ IVR call in Tamil"]
  P & W & W2 & S & V --> M[("💰 Cost meter<br/>per school cap")]

  classDef cheap fill:#DCFCE7,stroke:#16A34A,color:#052E16
  classDef mid fill:#FEF3C7,stroke:#D97706,color:#451A03
  classDef dear fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D
  classDef meter fill:#E0E7FF,stroke:#4F46E5,color:#1E1B4B
  class P cheap
  class W,W2,S mid
  class V dear
  class M,EVT,T meter
```
- **Translated two-way messaging:** a teacher writes in English and the parent reads Tamil; a parent replies by Tamil voice note and the teacher reads English text with the original transcript. Translations are labelled automatic, and the original is one tap away.
- **High-stakes messages** (fees, safety, holds) use **human-written, pre-translated templates**, never free-form machine translation.
- **WhatsApp is disclosed and optional.** Parents can choose app, SMS or IVR only.

### 9.5 Parent assistant: deterministic by design
```mermaid
sequenceDiagram
  autonumber
  actor P as 👨‍👩‍👧 Parent
  participant CH as 💬 Channel
  participant AIG as 🧠 AI gateway
  participant T as 🔧 Read-only tools
  participant SCH as 🏫 School office
  rect rgba(219, 39, 119, 0.08)
  P->>CH: Voice note or text in Tamil
  CH->>AIG: Transcribe (India-region) · detect intent
  alt One of four supported questions
    AIG->>T: attendance_today · fee_due · circulars · slip_status
    T-->>AIG: Verified record + timestamp
    AIG-->>CH: Templated answer in Tamil · "as of 09:10"
  else Anything else · complaint · safety · custody
    AIG->>SCH: Create ticket · no AI answer
    AIG-->>CH: "Forwarded to the school office"
  end
  CH-->>P: Reply as text (+ voice in Voice Plus)
  end
```
- **No advice and no improvisation:** answers come from verified records through templates, with a timestamp. Anything outside the four supported questions goes to a human.
- **Measured before claimed:** a test set of real, noisy Tamil voice notes and a published accuracy report come before Voice Plus launches. A Wizard-of-Oz pilot (staff answering behind the interface) validates demand first.
- **No action by voice:** the assistant can read, but it can't change anything (fees, pickups, slips).

### 9.6 Digital diary and permission slips
Circulars, diary notes and event consent go out by push (or SMS/IVR). The guardian signs with one tap (or an assisted, recorded Tamil audio consent), and the school sees a live "signed / pending" board with automatic reminders. Optional payments linked to slips are handled only where the school's approved fee rules allow, separately from tuition.

### 9.7 Starter ERP fees (schools with no fee system)
- **Approved heads only:** invoices may only use heads from the locked, approved fee structure, matching Tamil Nadu's private-school fee rules.
- **Counter + online:** cash, cheque and DD recorded at the counter with numbered receipts, plus UPI/card via a licensed gateway that settles straight to the school.
- **Accounts-friendly:** Tally/CSV export, concessions, refunds and reversals with an audit trail.
- **Dignity:** fee status is never shown to teachers or students; no "defaulter" lists in class.
- **Never a first-week-of-June experiment:** schools that already have a fee system keep it, and AcadStart only reads and reconciles during term 1.

### 9.8 Bus Safety (from term 2, 2027)
- **Taps are the source of truth:** the bus attendant taps boarded/dropped for each child, offline-capable, and these feed the handover record.
- **Location is optional and honest:** where a tracking-device vendor provides an API, AcadStart shows positions with a data-quality score per bus. Otherwise there's no live map. Freshness targets reflect real device latency (20–60 s), not marketing.
- **Field trial first:** about 20 buses, several device vendors and several phone brands, before any commitment to schools.

## 10. Trust, safety & compliance
The short version. The full design is in [docs/TRUST_AND_SAFETY.md](docs/TRUST_AND_SAFETY.md).

| Principle | How it's enforced |
|---|---|
| **No parent fees, no ads, no data sales, no model training on school data** | Written into contracts; no ad SDKs in apps; AI vendors contractually barred from training |
| **Children's data under the DPDP Act 2023 and Rules 2025** | School = data fiduciary; AcadStart = processor under a data-processing agreement; purpose register per data element; retention schedule; core duties met before the ~May 2027 compliance date |
| **Separated families and safety risks** | Guardian legal-status model; school-set restrictions that fail closed; per-guardian visibility; event-only records |
| **Honest claims** | "Assists staff", not "guarantees safety"; every record shows its confirmer; unconfirmed is never shown as safe |
| **Data location** | Primary data stored in India; AI processed in India-region endpoints with zero retention where available; a **public sub-processor list** names every third party (e.g., WhatsApp) |
| **State systems** | EMIS-format exports only; no scraping; official TCs stay with EMIS; APAAR never fetched or shared; Aadhaar never collected |
| **Consent people can understand** | Tamil audio consent, assisted enrolment, per-purpose choices, defaults off |
| **Accessibility** | WCAG 2.1 AA / GIGW-aligned, Tamil screen-reader support, SMS/IVR for feature phones |
| **Independent assurance before real data** | CERT-In-empanelled security audit, lawyer's opinion on DPDP scope and roles, and an incident playbook covering CERT-In's 6-hour reporting. **Synthetic data only until then.** |

## 11. Production-grade bar
AcadStart is benchmarked against production school systems (international and Indian). The full checklist and capability comparison are in [docs/PRODUCTION_READINESS.md](docs/PRODUCTION_READINESS.md). Highlights that gate the pilot:
- **Security:** phishing-resistant MFA for all staff, just-in-time and school-visible support access (the root cause of a major 2024 school-data breach abroad), forced RLS with cross-tenant tests, KMS envelope encryption, device-bound sessions.
- **Reliability:** point-in-time recovery, **RPO ≤ 15 min / RTO ≤ 4 h** for the pilot, restore drills, **99.9% in 06:30–09:30 and 14:30–17:30**, status page.
- **Operations:** a Tamil support desk covering the morning and dismissal windows, an onboarding playbook, a named school champion, training under one hour.
- **Exit and portability:** full data export at any time, contractually guaranteed.

## 12. Roadmap
```mermaid
gantt
  title AcadStart · design to first paying cluster (indicative)
  dateFormat YYYY-MM-DD
  axisFormat %b %Y
  section Foundations
  Company formation and agreements          :f1, 2026-12-01, 31d
  Registrations · banking · messaging · payments · stores :f2, 2027-01-01, 75d
  section Validate and sell
  Clickable demo                             :v1, 2026-12-01, 21d
  School demos and pilot agreements          :crit, v2, 2026-12-10, 67d
  Pilot gate · signed agreements             :milestone, 2027-02-15, 0d
  section Build pilot scope
  Safe Day core · gate · alerts · slips      :b1, 2027-02-01, 45d
  Messaging · Snap and Sync · exports · disclosure page :b2, 2027-02-15, 44d
  Code freeze                                :milestone, 2027-04-01, 0d
  section Assure
  Legal review · DPDP · contracts            :a1, 2027-03-01, 45d
  Security audit and fixes                   :crit, a2, 2027-04-01, 40d
  Admin data import before vacation          :a3, 2027-04-12, 14d
  section Pilot
  On-site onboarding                         :p1, 2027-06-01, 12d
  Go-live                                    :milestone, 2027-06-14, 0d
  Measure and improve                        :p2, 2027-06-14, 78d
  section Expand
  Voice Plus beta                            :e1, 2027-07-15, 45d
  Bus Safety field trial                     :e2, 2027-09-01, 60d
  Starter ERP marks and report card          :e3, 2027-09-01, 75d
  Open standard v0.1 · EMIS exchange and fee disclosure :e4, 2027-05-01, 45d
  Peak selling season · first cluster       :e5, 2027-12-01, 120d
  Formal pilot proposal via startup channels :e6, 2028-04-01, 60d
```

### Gates (we stop, pivot or continue on evidence)
| Gate | When | Continue if |
|---|---|---|
| Pilot gate | 15 Feb 2027 | ≥ 5 schools sign pilot agreements, ≥ 3 with payment; median willingness to pay supports the Safe Day price |
| Readiness gate | 1 Apr – late May 2027 | Code frozen; security audit passed; legal review complete. **Otherwise no real child data in June** |
| Adoption gate | 31 Aug 2027 | ≥ 50% of parents active weekly; handovers logged on ≥ 80% of school days; ≤ 3 support tickets per school per week; zero privacy incidents |
| Renewal gate | 30 Nov 2027 | ≥ 3 pilots renew on paid terms; ≥ 25 qualified schools in the pipeline |
| Cluster gate | 31 Mar 2028 | ≥ 25 paying schools; gross margin ≥ 50% |

### Working with government
We don't seek endorsement of a single vendor. Instead, in order:
1. **Comply and listen:** fee disclosure, EMIS formats, DPDP processor duties; formal channels only.
2. **Contribute neutral tools:** open-source the EMIS data-exchange format and the fee-disclosure generator for every vendor and the department to use.
3. **Earn a formal pilot:** a time-boxed, publicly evaluated pilot through official startup programmes, once paid traction exists.
4. **Help write the standard:** minimum criteria for school platforms (EMIS exchange, fee disclosure, child-data duties, handover logging). Then meet them first.

See [docs/STRATEGY.md](docs/STRATEGY.md).

## 13. Scale-up features (open-ended)
> This list is **intentionally open-ended**. Pilot feedback sets the priorities, not this order. Every item must pass the same trust and production bar. Have an idea? Open an issue with the `feature-idea` label.

**Safety & transport**
- [ ] Bus Safety with device-vendor integrations and per-bus data-quality scores
- [ ] RFID/NFC cards as an additional gate and bus tap method (no biometrics)
- [ ] SOS/panic-button event integration from tracking devices
- [ ] Visitor management and gate passes
- [ ] Safe-reporting channel to the counsellor or POCSO committee, **only with a trained, documented school process**

**Teaching & learning**
- [ ] Marks entry and term report cards (Samacheer Kalvi and CBSE formats)
- [ ] Holistic progress records aligned with the **Tamil Nadu State Education Policy** and board requirements
- [ ] Teacher Copilot: lesson-plan, worksheet and remark drafts (teacher approves)
- [ ] Parent learning nudges in Tamil (what the child is learning + a 5-minute home activity)
- [ ] Attendance nudges for frequent absence, non-shaming, with teacher follow-up
- [ ] Timetable generation and substitution management

**Office & operations**
- [ ] Fee AutoPay (UPI mandates) and sibling accounts, opt-in only
- [ ] Admissions enquiries and applications
- [ ] Staff attendance, leave and payroll (via payroll-provider integrations)
- [ ] Library, inventory and assets
- [ ] Multi-campus chain dashboards and SSO

**Records & interoperability**
- [ ] Verifiable event and achievement certificates (QR-checkable), developed with department input
- [ ] Deeper EMIS interoperability, if and when official access is offered
- [ ] DigiLocker as an issuer or requester, subject to approval
- [ ] Open API and webhooks on a published data standard

**Parents & community**
- [ ] School-supplies marketplace: parent's free choice, local vendors, transparent pricing, fully separate from fees, never tied to the school's revenue
- [ ] More languages (Hindi, Malayalam, Telugu, Kannada, …)
- [ ] _…your idea here_

## 14. Tech stack
| Layer | Choice | Why |
|---|---|---|
| Mobile | **Flutter**, one app with role views (parent, teacher, gate, attendant) | 2 GB Android performance; offline SQLite; camera and QR |
| Web admin | **Next.js + TypeScript** | Data-heavy admin screens |
| Backend | **Python (FastAPI)** modular monolith per cell + split notification, realtime and ingest services | Fast iteration with failure isolation where it matters |
| Database | **PostgreSQL** with FORCE RLS, PITR, monthly partitions | Integrity and tenant isolation in the database |
| Event & audit stores | **TimescaleDB or ClickHouse** (events, 90-day hot), append-only audit store (12+ months) | Keeps high-volume events off the core database |
| Realtime | **Redis** pub/sub + WebSockets with a cached-poll fallback | Peak-time resilience |
| Messaging | **Push (FCM/APNs)** first, **WhatsApp Business API** for exceptions, **SMS (DLT)** and **IVR** fallbacks | Cost control and reach to feature phones |
| AI | **AI gateway**: India-region STT, MT and LLM endpoints with zero retention; **Bhashini** adapter; self-hostable Indic models (e.g., AI4Bharat) | Data location, cost control, provider independence |
| Security | KMS envelope encryption, phishing-resistant staff MFA, JIT access, Play Integrity, SIEM | The bar for children's data |
| Payments | Licensed Indian payment gateway; direct settlement to schools | AcadStart never holds funds |
| Infra | Containers on India-region cloud, IaC, GitHub Actions, feature flags, staged rollout | Repeatable, reversible releases |

## 15. Non-functional targets
| Metric | Pilot (≤ 100 schools) | Scale (1,000–5,000 schools) |
|---|---|---|
| Availability | 99.5% overall · **99.9% in 06:30–09:30 and 14:30–17:30** | same, per cell |
| Recovery | RPO ≤ 15 min · RTO ≤ 4 h | RPO ≤ 5 min · RTO ≤ 1 h |
| API latency (p95) | ≤ 300 ms | ≤ 400 ms read · ≤ 800 ms write at peak |
| Gate release (per child, online or offline) | ≤ 10 s, siblings together | same |
| Release confirmation to guardian | p95 ≤ 30 s online; queued offline | p95 ≤ 60 s |
| "Needs attention" alert | p95 ≤ 90 s | p95 ≤ 120 s |
| Concurrent parent sessions | 10,000 (load-tested at 3×) | 300,000+ with cached polling |
| Assistant reply (text / voice) | p95 ≤ 8 s / ≤ 15 s | same |
| Tamil voice-note transcription | word error measured and published; ≤ 30% target | ≤ 25% after tuning |
| Snap & Sync | ≥ 90% of rows need no edit after roster match; high-risk fields dual-signed | measured per school |
| Onboarding | 1 day with clean Excel; 1–3 days with paper digitisation | assisted |
| Devices | Android 8+, 2 GB RAM; app ≤ 30 MB; SMS/IVR fallback | same |
| Crash-free sessions | ≥ 99.5% | ≥ 99.8% |

## 16. Planned repository layout
```
acadstart/
├── apps/
│   ├── mobile/            # Flutter: parent · teacher · gate · attendant
│   ├── admin-web/         # Next.js: owner · office · principal
│   └── demo/              # clickable demo
├── services/
│   ├── core/              # FastAPI modular monolith (identity, guardians, attendance,
│   │                      #   diary, handover, fees, sync)
│   ├── notifications/     # outbox · channel ladder · cost meter
│   ├── realtime/          # WebSocket + cached poll
│   ├── ingest/            # taps · device-vendor adapters
│   └── ai-gateway/        # STT · MT · LLM · OCR adapters, quotas, eval harness
├── standards/             # open EMIS-exchange format + fee-disclosure generator
├── eval/                  # Tamil audio and register test sets (consented / synthetic)
├── infra/                 # IaC, cells, CI/CD, runbooks
└── docs/                  # strategy, trust & safety, readiness, red-team review, ADRs
```

## 17. Glossary
| Term | Meaning |
|---|---|
| **EMIS** | Tamil Nadu's Educational Management Information System, the state's system of record for students and schools (incl. official Transfer Certificates) |
| **TNSED / APPA** | State apps for schools and parent–teacher communication. AcadStart complements, never competes with, state channels |
| **DPDP Act** | Digital Personal Data Protection Act 2023 and Rules 2025, India's data-protection law, with specific duties for children's data |
| **Data fiduciary / processor** | The school decides why data is processed (fiduciary); AcadStart processes it on the school's behalf (processor) |
| **APAAR** | A national student ID; consent must be optional. AcadStart doesn't integrate with it |
| **AIS-140** | Indian standard for vehicle tracking devices in public transport |
| **CERT-In** | India's computer emergency response team; incidents must be reported within 6 hours |
| **VAPT** | Vulnerability assessment and penetration testing, an independent security audit |
| **RPO / RTO** | Maximum data loss / maximum time to restore after a failure |
| **Bhashini** | Government of India's language-technology platform for Indian languages |
| **Fee committee** | Tamil Nadu body that fixes or approves private-school fees |

## 18. Documents, contributing & license
| Document | What's in it |
|---|---|
| [docs/STRATEGY.md](docs/STRATEGY.md) | Positioning, segment, wedge, pricing logic, sequencing, government engagement path, gates |
| [docs/TRUST_AND_SAFETY.md](docs/TRUST_AND_SAFETY.md) | Child-safety design, guardians and restrictions, AI rules, data map, consent, retention, incident response |
| [docs/PRODUCTION_READINESS.md](docs/PRODUCTION_READINESS.md) | Capability benchmark vs production systems, launch checklist |
| [docs/RED_TEAM_REVIEW.md](docs/RED_TEAM_REVIEW.md) | How the plan was attacked, what was found, and what changed |

The project is in its design phase and not yet open for code contributions. Feedback is welcome via **Issues** (`feature-idea`, `question`).

**License:** not yet chosen. Until a license is added, all rights are reserved by the author. The planned open standards (EMIS exchange format, fee-disclosure generator) will be released under an open license.

---
<div align="center"><sub>Maintained by <a href="https://github.com/Vijay190899">@Vijay190899</a></sub></div>
