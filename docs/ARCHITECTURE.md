# Architecture

_Target design for the pilot and for scale. Nothing is built yet. Revised in December 2026 to the accepted decisions:_
- _parents reached on WhatsApp, SMS and voice ([ADR-0002](adr/0002-parents-on-whatsapp-not-an-app.md));_
- _Tamil two-way messaging as the core ([ADR-0003](adr/0003-lead-with-tamil-two-way-messaging.md));_
- _no EMIS or fee-page claims ([ADR-0004](adr/0004-drop-unverified-emis-and-fee-page-claims.md));_
- _one attendance source per school ([ADR-0005](adr/0005-one-attendance-source-per-school.md))._

## 1. Users and the conditions they work in

**Primary segment:** CBSE and Matriculation (State Board) private schools with 400–2,000 students, starting in one cluster (Coimbatore and Tiruppur). Design partners: one multi-campus chain and one local ERP vendor.

| Role | What they get | Designed for |
|---|---|---|
| 🏫 **Owner / Principal** | Parent reply rate, office query load, slip status, handover exceptions, messaging cost against budget | Desktop + phone, weekly view |
| 👩‍🏫 **Teacher** | Translated two-way messages (reads English, parents get Tamil), diary notes, attendance where AcadStart is the school's source | 2 GB Android, intermittent network, < 1 hour training |
| 🧾 **Office / Accounts** | Starter ERP fees with counter cash/cheque, receipts, Tally/CSV export | Desktop, existing accounting habits |
| 👨‍👩‍👧 **Parent / Guardian** | Messages in Tamil or English on WhatsApp, text or voice; replies by voice note; slips signed in the chat; alerts when something happens; pickup list via the school office or a WhatsApp flow | Shared phones, low literacy, **nothing to install**; SMS and Tamil voice calls for phones without WhatsApp |
| 🛂 **Gate staff** | Fast release lanes, sibling batch release, offline verification | Crowds, rain, no network, 30-minute training |
| 🚌 **Bus attendant** (after field trial) | One-tap boarded/dropped per child | Cheap phone, two shifts |

## 2. Feature map

```mermaid
mindmap
  root((AcadStart))
    Free first term
      Operator-run onboarding
      Capped messaging
    Core
      Tamil message line
      Parent answers · read-only
      Absence and late alerts
      Digital diary and slips
    Modules and add-ons
      Safe Handover at the gate
      Voice Plus
      Starter fees for no-ERP schools
      ERP partner · white-label
      Bus taps · after field trial
      Chains
    Trust by design
      No parent fees
      Court-order and safety flags
      India-region processing
      Audits before real data
```

## 3. System architecture


### 3.1 Layered view
```mermaid
flowchart TB
  subgraph CL["Clients"]
    direction TB
    MA(["📱 Staff app<br/>Teacher · Gate · Attendant"])
    WA(["🖥️ Web admin<br/>Owner · Office · Principal"])
    PAR(["💬 Parents on WhatsApp<br/>nothing to install"])
    LITE(["☎️ SMS · IVR<br/>feature phones"])
  end

  subgraph ED["Edge"]
    direction TB
    GW["🔐 API gateway<br/>MFA · device-bound sessions · tenant routing"]
    RT["⚡ Realtime gateway<br/>WebSocket + cached poll"]
    WH["🔔 Webhooks<br/>WhatsApp inbound · payments"]
    ING["📡 Event ingest<br/>taps · device feeds"]
  end

  subgraph CORE["Core · modular monolith per cell"]
    direction TB
    ID["🪪 Identity + guardians<br/>legal status · restrictions"]
    ACA["📚 Attendance + diary"]
    HND["🛡️ Safe Handover<br/>passes · releases · exceptions"]
    FEE["🧾 Starter fees"]
    MSG["💬 Tamil message line<br/>threads · translation · templates"]
    SYNC["🔄 Onboarding<br/>imports · ERP attendance sync"]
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
    WBA{{"WhatsApp Business API<br/>one number per school"}}
    PUSH{{"SMS · IVR · staff push"}}
    PGW{{"Payment gateway"}}
    AIX{{"STT · MT · LLM · OCR<br/>India-region / Bhashini"}}
    ERPX{{"School ERP<br/>attendance file or API"}}
  end

  CL ==>|"HTTPS"| ED
  ED ==> CORE
  CORE ==> SVC
  CORE ==> DATA
  SVC -.->|"metered"| EXT
  CORE -.->|"sync"| EXT

  classDef client fill:#E0E7FF,stroke:#4F46E5,stroke-width:1.5px,color:#1E1B4B
  classDef edg fill:#CFFAFE,stroke:#0891B2,stroke-width:1.5px,color:#083344
  classDef core fill:#DCFCE7,stroke:#16A34A,stroke-width:1.5px,color:#052E16
  classDef svc fill:#FCE7F3,stroke:#DB2777,stroke-width:1.5px,color:#500724
  classDef data fill:#FEF3C7,stroke:#D97706,stroke-width:1.5px,color:#451A03
  classDef ext fill:#F1F5F9,stroke:#64748B,stroke-width:1.5px,color:#0F172A
  classDef sig fill:#FDE047,stroke:#A16207,stroke-width:3px,color:#422006
  class MA,WA,PAR,LITE client
  class GW,RT,WH,ING edg
  class ID,ACA,FEE,SYNC core
  class NOTIF,AIG svc
  class PG,TS,AUD,KMS data
  class PUSH,WBA,PGW,AIX,ERPX ext
  class MSG,HND sig
  style CL fill:#6366F10F,stroke:#6366F1,stroke-dasharray:5 5
  style ED fill:#0891B20F,stroke:#0891B2,stroke-dasharray:5 5
  style CORE fill:#16A34A0F,stroke:#16A34A,stroke-dasharray:5 5
  style SVC fill:#DB27770F,stroke:#DB2777,stroke-dasharray:5 5
  style DATA fill:#D977060F,stroke:#D97706,stroke-dasharray:5 5
  style EXT fill:#64748B0F,stroke:#64748B,stroke-dasharray:5 5
```
<sub>🟨 Yellow = signature capabilities. Thick arrows = request flow; dotted = outbound, metered integrations.</sub>

### 3.2 Scaling with cells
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
- **Parents on WhatsApp, driven by events:** one business number per school; SMS for phones without WhatsApp; Tamil IVR for critical messages; app push only for staff (see 5.4 and [ADR-0002](adr/0002-parents-on-whatsapp-not-an-app.md)).
- **AI behind one gateway:** India-region endpoints with zero data retention, per-school quotas, caching, an offline evaluation set of real Tamil audio and registers, and swappable providers, including a Bhashini adapter and self-hosted options.
- **Offline-first where it matters:** attendance and the gate keep working without network and reconcile later.

## 4. Data model


### 4.1 Guardians, handover and consent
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
    string channel "WhatsApp / Tamil audio / assisted"
    bool granted
    datetime at
  }
```

### 4.2 Fees, onboarding and messaging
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
  }
  PAYMENT {
    uuid id
    string mode "UPI / card / cash / cheque / DD"
    string receipt_no
    string recorded_by
  }
  SYNC_JOB {
    uuid id
    string kind "Snap import / Excel import / ERP attendance sync / Tally export"
    string status "review / committed"
    int fields_dual_signed
    datetime image_delete_by "≤ 7 days"
  }
  MESSAGE {
    uuid id
    string original_lang "ta / en"
    string translated_text
    bool auto_translated
    string channel "WhatsApp / SMS / IVR"
    string kind "utility template / service reply"
    int cost_paise
    datetime audio_delete_by "≤ 24 h"
  }
```

## 5. How each feature works


### 5.1 Onboarding (operator-run digitisation)
```mermaid
flowchart LR
  A(["📄 Paper register<br/>or Excel"]) --> B["Captured in-app by<br/>AcadStart onboarding staff"]
  B --> C["OCR + roster matching"]
  C --> D{"High-risk field?<br/>name · DOB · guardian"}
  D -->|"yes"| E["Dual sign-off<br/>school + operator"]
  D -->|"no"| F["Single review"]
  E & F --> G[("Committed + audit")]
  G --> H["📇 Guardian contacts<br/>channel per guardian"]
  G --> I["🔗 EMIS ID kept as<br/>external identifier"]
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
- **Operator-run, not teacher self-service:** trained AcadStart staff digitise during onboarding. This keeps errors contained and gets a school live in 1–3 days. It is the work behind the free first term.
- **Collects only what the school already lawfully holds.** No new sensitive fields; caste, religion and health are off by default.
- **The channel is recorded for each guardian:** WhatsApp, SMS or voice call, confirmed with the guardian at enrolment.
- **No EMIS claim:** the EMIS ID is stored so records can be matched. EMIS-format exports are offered only for templates confirmed on a real private-school login ([ADR-0004](adr/0004-drop-unverified-emis-and-fee-page-claims.md)). AcadStart never scrapes or writes to state systems.

### 5.2 Safe Handover at the gate
Designed for the real dismissal: ~300 children in 15 minutes, two gates, rain, a weak network.

```mermaid
sequenceDiagram
  autonumber
  actor PA as 👨‍👩‍👧 Guardian
  participant APP as 💬 WhatsApp / SMS
  participant SRV as 🛡️ Handover service
  participant GA as 🛂 Gate device
  actor AD as 🧑 Collecting adult
  rect rgba(22, 163, 74, 0.08)
  Note over PA,GA: Before dismissal (pre-staging)
  PA->>APP: Ask for a one-time pass for a named adult
  APP->>SRV: Office approves · adult acknowledges · PIN issued
  SRV->>GA: Push signed release bundle for today · restrictions included
  end
  rect rgba(8, 145, 178, 0.08)
  Note over GA,AD: At the gate (works offline)
  AD->>GA: School-issued pickup card, one-time PIN, or name on list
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
- **Credentials without a parent app:**
  - Regular adults carry a **school-issued pickup card**, numbered and revocable, checked against the signed bundle.
  - A **one-time pass** is a PIN sent on WhatsApp for one named adult and one day, used once.
  - Either way, staff check visually, so a card or a forwarded PIN alone isn't enough.
  - Changes to the approved list go through the school office (or a WhatsApp form the office confirms). Every change alerts all entitled guardians.

### 5.3 The school-day handover record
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
  Present --> Dropped : bus drop tap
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
- **One attendance source per school:** AcadStart, or the school's ERP through a daily file or an API, recorded at onboarding. Teachers never mark attendance twice ([ADR-0005](adr/0005-one-attendance-source-per-school.md)).
- **Per-guardian visibility:** separated families and safety-flagged children get event-only views with no location detail, controlled by the school.
- **It is an aid to staff, not a guarantee.** Written procedures, staff training and the school's duty of care remain the safety system.

### 5.4 Messaging: WhatsApp, driven by events
```mermaid
flowchart LR
  EVT(["Something happened<br/>for a guardian"]) --> T{"Guardian's channel"}
  T -->|"WhatsApp"| W["💬 Utility template<br/>absence · slip · new message"]
  W -->|"parent replies"| W2["💬 Service window<br/>two-way thread · 24 h"]
  T -->|"no WhatsApp"| S["✉️ SMS · DLT"]
  W -->|"undelivered<br/>critical only"| S
  S -->|"feature phone<br/>critical only"| V["☎️ IVR call in Tamil"]
  W & W2 & S & V --> M[("💰 Cost meter<br/>per school budget")]

  classDef cheap fill:#DCFCE7,stroke:#16A34A,color:#052E16
  classDef mid fill:#FEF3C7,stroke:#D97706,color:#451A03
  classDef dear fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D
  classDef meter fill:#E0E7FF,stroke:#4F46E5,color:#1E1B4B
  class W2 cheap
  class W,S mid
  class V dear
  class M,EVT,T meter
```
- **Messages go out only when something happens:** an absence or late arrival, a slip or circular that needs action, a child held or released to someone other than the receiving guardian, or a new teacher message. There's no daily digest by default; a school can opt in to a weekly summary.
- **Each school has its own business number,** so one quality flag can't silence every school. Each number also gets WhatsApp's free monthly allowance of service messages.
- **Translated two-way messaging:**
  - A teacher writes in English and the parent reads Tamil.
  - A parent replies by Tamil voice note and the teacher reads English text with the original transcript.
  - Translations are labelled automatic, and the original is one tap away.
  - A teacher's free-form message arrives as a short utility notification. The parent's reply opens the two-way window.
- **High-stakes messages** (fees, safety, holds) use **human-written, pre-translated templates**, never free-form machine translation.
- **Template wording is reviewed against WhatsApp's categories,** because a utility template reclassified as marketing costs about 7.5 times as much.
- **WhatsApp is disclosed as a sub-processor.** Any guardian can choose SMS and voice calls instead.
- **Budget:** about ₹20–30 per student per year for messaging and speech AI together. The cost meter alerts the school and AcadStart at thresholds.

### 5.5 Parent assistant: deterministic by design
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
  CH-->>P: Reply on WhatsApp as text (+ voice in Voice Plus)
  end
```
- **No advice and no improvisation:** answers come from verified records through templates, with a timestamp. Anything outside the four supported questions goes to a human.
- **Measured before claimed:** a test set of real, noisy Tamil voice notes and a published accuracy report come before Voice Plus launches. A Wizard-of-Oz pilot (staff answering behind the interface) validates demand first.
- **No action by voice:** the assistant can read, but it can't change anything (fees, pickups, slips).

### 5.6 Digital diary and permission slips
Circulars, diary notes and event consent go out on WhatsApp (or SMS/IVR), only when the school sends one. The guardian signs with one tap (or an assisted, recorded Tamil audio consent), and the school sees a live "signed / pending" board with automatic reminders. Optional payments linked to slips are handled only where the school's approved fee rules allow, separately from tuition.

### 5.7 Starter ERP fees (schools with no fee system)
- **Approved heads only:** invoices may only use heads from the locked, approved fee structure, matching Tamil Nadu's private-school fee rules.
- **Counter + online:** cash, cheque and DD recorded at the counter with numbered receipts, plus UPI/card via a licensed gateway that settles straight to the school.
- **Accounts-friendly:** Tally/CSV export, concessions, refunds and reversals with an audit trail.
- **Dignity:** fee status is never shown to teachers or students; no "defaulter" lists in class.
- **Never a first-week-of-term experiment:** schools that already have a fee system keep it. A new fee module never goes live during the year's first fee collection.

### 5.8 Bus taps (after a field trial)
- **Taps are the source of truth:** the bus attendant taps boarded/dropped for each child, offline-capable, and these feed the handover record.
- **Location is optional and honest:** where a tracking-device vendor provides an API, AcadStart shows positions with a data-quality score per bus. Otherwise there's no live map. Freshness targets reflect real device latency (20–60 s), not marketing.
- **Field trial first:** about 20 buses, several device vendors and several phone brands, before any commitment to schools.

## 6. Tech stack

| Layer | Choice | Why |
|---|---|---|
| Staff app | **Flutter**, one app with role views (teacher, gate, attendant) | 2 GB Android performance; offline SQLite; camera and QR |
| Web admin | **Next.js + TypeScript** | Data-heavy admin screens |
| Backend | **Python (FastAPI)** modular monolith per cell + split notification, realtime and ingest services | Fast iteration with failure isolation where it matters |
| Database | **PostgreSQL** with FORCE RLS, PITR, monthly partitions | Integrity and tenant isolation in the database |
| Event & audit stores | **TimescaleDB or ClickHouse** (events, 90-day hot), append-only audit store (12+ months) | Keeps high-volume events off the core database |
| Realtime | **Redis** pub/sub + WebSockets with a cached-poll fallback | Peak-time resilience |
| Messaging | **WhatsApp Business (Cloud) API**, one number per school, via a BSP; **SMS (DLT)** and Tamil **IVR** fallbacks; **FCM** push for staff only | Parents are already on WhatsApp; reach to feature phones; cost per school |
| AI | **AI gateway**: India-region STT, MT and LLM endpoints with zero retention; **Bhashini** adapter; self-hostable Indic models (e.g., AI4Bharat) | Data location, cost control, provider independence |
| Security | KMS envelope encryption, phishing-resistant staff MFA, JIT access, Play Integrity, SIEM | The bar for children's data |
| Payments | Licensed Indian payment gateway; direct settlement to schools | AcadStart never holds funds |
| Infra | Containers on India-region cloud, IaC, GitHub Actions, feature flags, staged rollout | Repeatable, reversible releases |

## 7. Non-functional targets

| Metric | Pilot (≤ 100 schools) | Scale (1,000–5,000 schools) |
|---|---|---|
| Availability | 99.5% overall · **99.9% in 06:30–09:30 and 14:30–17:30** | same, per cell |
| Recovery | RPO ≤ 15 min · RTO ≤ 4 h | RPO ≤ 5 min · RTO ≤ 1 h |
| API latency (p95) | ≤ 300 ms | ≤ 400 ms read · ≤ 800 ms write at peak |
| Gate release (per child, online or offline) | ≤ 10 s, siblings together | same |
| Release confirmation to guardian | p95 ≤ 30 s online; queued offline | p95 ≤ 60 s |
| "Needs attention" alert | p95 ≤ 90 s | p95 ≤ 120 s |
| Inbound parent messages (webhooks) | 50/s sustained, 3× burst at dismissal | per cell, queued |
| Assistant reply (text / voice) | p95 ≤ 8 s / ≤ 15 s | same |
| Tamil voice-note transcription | word error measured and published; ≤ 20% target on school audio | ≤ 15% after tuning |
| Messaging + speech AI cost | ≤ ₹30 per student per year, metered per school | same |
| Onboarding digitisation | ≥ 90% of rows need no edit after roster match; high-risk fields dual-signed | measured per school |
| Onboarding | 1 day with clean Excel; 1–3 days with paper digitisation | assisted |
| Devices | Staff: Android 8+, 2 GB RAM, app ≤ 30 MB. Parents: any phone with WhatsApp, SMS or voice | same |
| Crash-free sessions | ≥ 99.5% | ≥ 99.8% |

## 8. Planned repository layout

```
acadstart/
├── apps/
│   ├── mobile/            # Flutter staff app: teacher · gate · attendant
│   ├── admin-web/         # Next.js: owner · office · principal
│   └── demo/              # clickable demo
├── services/
│   ├── core/              # FastAPI modular monolith (identity, guardians, attendance,
│   │                      #   diary, messages, handover, fees, onboarding)
│   ├── notifications/     # outbox · WhatsApp/SMS/IVR · per-school cost meter
│   ├── realtime/          # WebSocket + cached poll
│   ├── ingest/            # taps · device-vendor adapters
│   └── ai-gateway/        # STT · MT · LLM · OCR adapters, quotas, eval harness
├── templates/             # open library of human-written Tamil school-message templates
├── eval/                  # Tamil audio and register test sets (consented / synthetic)
├── infra/                 # IaC, cells, CI/CD, runbooks
└── docs/                  # strategy, trust & safety, readiness, red-team review, ADRs
```
