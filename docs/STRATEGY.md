# AcadStart Strategy
_Last revised: December 2026, after the [feasibility check](FEASIBILITY_CHECK.md). The November 2026 version followed an independent red-team review ([RED_TEAM_REVIEW.md](RED_TEAM_REVIEW.md)). The changes between them are recorded in [ADR-0002 to ADR-0007](adr/README.md)._

## 1. Positioning
**"Every parent answered in Tamil. Every child accounted for."**

AcadStart is a **Tamil-first communication and safety layer for Tamil Nadu private schools** that:
- **lets teachers and parents talk across languages:** a teacher writes in English and the parent reads and hears Tamil; the parent replies by Tamil voice note and the teacher reads English;
- **reaches parents where they already are:** WhatsApp, SMS or a Tamil voice call, with nothing to install;
- **works with any school ERP,** directly or through the ERP vendor, or serves as the **first system** for schools that have none;
- **never charges parents** and never shows ads;
- is **audited for child data** before any real child's data enters it.

What we deliberately don't claim:
- **"The one app a school needs."** That invites a race against cheap incumbents on feature checklists, which a new entrant loses.
- **"Type once into EMIS."** Not until we have seen a working import on a real private-school login ([ADR-0004](adr/0004-drop-unverified-emis-and-fee-page-claims.md)).
- **"Government-endorsed."** Governments set standards and run open processes; they don't, and shouldn't, favour a single vendor.
- **"AI platform."** AI is a means (Tamil voice, translation, digitisation), never the pitch.

## 2. Why this shape
| Evidence | Strategic consequence |
|---|---|
| No product we found in Tamil Nadu translates parents' Tamil voice notes and teachers' messages both ways. The best Tamil speech models now get about 14–15 % of words wrong on realistic phone audio | Tamil two-way messaging is the headline ([ADR-0003](adr/0003-lead-with-tamil-two-way-messaging.md)) |
| Parents prefer WhatsApp. Push delivery on common phones is poor. A state parent app elsewhere failed at registration | Reach parents on WhatsApp, SMS and voice, with no parent app required ([ADR-0002](adr/0002-parents-on-whatsapp-not-an-app.md)) |
| Event-driven WhatsApp costs about ₹12–20 per student per year; a daily digest about ₹45 | Messages go out only when something happens; a cost meter for each school; Voice Plus as a paid tier with a quota |
| Gate passes are common modules in Indian school software; sibling release, offline checks and restrictions that fail closed are not | Safe Handover is a module for schools that need it, not the headline |
| EMIS shows no bulk import for private schools, and the state already publishes approved fees | Withdraw both hooks. Offer a free first term instead ([ADR-0004](adr/0004-drop-unverified-emis-and-fee-page-claims.md)) |
| Where an ERP already takes attendance, a second system would make teachers mark it twice | One attendance source per school ([ADR-0005](adr/0005-one-attendance-source-per-school.md)) |
| Low-cost ERPs, parent app included, sell for ₹49–200 per student per year | Test the price at three points and a flat price for small schools. Sell through ERP vendors as well as directly ([ADR-0006](adr/0006-sell-direct-and-through-erp-vendors.md)) |
| State parent apps already exist and are free | Complement state channels; compete only on what the state won't build |
| Support and field staff are 60–70 % of operating cost | Annual prepay; operator-run onboarding in 1–3 days; cluster density to cut travel |

## 3. Segment and beachhead
- **Who:** CBSE and Matriculation (State Board) private schools.
  - Direct: 400–2,000 students and mid-fee; schools with no ERP, or whose ERP has no attendance module.
  - Smaller schools are reached through ERP vendors or at a flat price per school.
- **Where:** one cluster first (**Coimbatore + Tiruppur**), then Chennai, Madurai and Tiruchirappalli. Puducherry comes later, through a regional compliance pack.
- **Design partners:**
  - one multi-campus school chain, which pays for audits, SLAs and data-processing agreements;
  - one local ERP vendor.

## 4. Offer and pricing logic
| Tier | Role in the strategy |
|---|---|
| **Free first term** | Acquisition by showing the real product. It also covers onboarding, which every paying school needs anyway |
| **Core** (annual prepay) | The revenue base: the Tamil message line, parent answers, alerts, slips |
| **Safe Handover** (module) | For schools with large primary sections and parent pickup. Our design is stronger than common gate passes |
| **Voice Plus** (add-on, with a quota) | Covers the cost of spoken answers and the phone line |
| **Starter fees** (schools with no fee system) | Makes AcadStart the first system where none exists, without fighting a working ERP |
| **ERP partner** | Reaches schools whose vendor owns the relationship, without a switch |
| **Bus taps** | A second revenue line, priced per bus, only after a field trial proves the data quality |
| **Chains** | Higher value per campus, white-label, SLAs; the path to credibility and scale |

Principles:
- **Schools pay; parents never do.** This complies with Tamil Nadu's fee rules and anchors trust.
- **Price found, then published.** The pilot tests three price points. After that, every school sees the same list.
- **Annual prepay before the session starts,** matching school cash cycles and funding onboarding.
- **Margin over volume.** Messaging and speech AI cost about ₹20–30 per student per year, so the core can't be sold at the lowest test price.
- **Payments revenue is not a business model.** UPI is near-zero margin, so the gateway is a cost-neutral feature.

## 5. Sequence
```mermaid
flowchart LR
  A(["Validate: demo, schools,<br/>ERP vendors, price"]) --> B["Build the minimum<br/>pilot scope"]
  B --> C["Audit and legal review<br/>before real data"]
  C --> D["Run 3–5 schools<br/>perfectly"]
  D --> E["Renew on paid terms<br/>prove margin"]
  E --> F["Density in one cluster<br/>+ one chain + vendors"]
  F --> G["Contribute open Tamil<br/>templates and evaluations"]
  G --> H(["Formal, evaluated<br/>government pilot"])

  classDef sell fill:#E0E7FF,stroke:#4F46E5,color:#1E1B4B
  classDef build fill:#DCFCE7,stroke:#16A34A,color:#052E16
  classDef assure fill:#FEF3C7,stroke:#D97706,color:#451A03
  classDef gov fill:#FDE047,stroke:#A16207,stroke-width:2px,color:#422006
  class A,E,F sell
  class B,D build
  class C assure
  class G,H gov
```

Each step starts only when the gate before it is passed. Steps have no calendar dates ([ADR-0007](adr/0007-gates-by-evidence-not-dates.md)).

## 6. Working with government
**Goal:** be the first platform to meet open, vendor-neutral standards that the department can apply to everyone, not a vendor with a special relationship.

| Stage | What we do | What we never do |
|---|---|---|
| **1. Comply and listen** | <ul><li>Follow the fee rules.</li><li>Treat EMIS as the system of record.</li><li>Act as a DPDP processor.</li><li>Join official startup programmes.</li><li>Attend listening meetings through formal channels.</li></ul> | <ul><li>Ask for endorsement.</li><li>Use intermediaries or "associations" that promise approvals.</li><li>Access state systems without authorisation.</li></ul> |
| **2. Contribute** | <ul><li>Open-source a library of human-written Tamil templates for school messages.</li><li>Publish the method and results of the Tamil speech and translation evaluation.</li><li>Publish aggregate, anonymised pilot outcomes.</li></ul> | Present pilot data as an endorsement |
| **3. Formal pilot** | A written, time-boxed pilot through official startup procurement channels, with a public evaluation | Single-vendor arrangements outside transparent processes |
| **4. Standards** | Help publish minimum criteria, then get certified against them first. The criteria cover: <ul><li>child-data duties;</li><li>handover logging;</li><li>honest reporting of AI accuracy;</li><li>Tamil accessibility.</li></ul> | Lobby for criteria only AcadStart can meet |
| **5. Empanelment** (when cash-positive) | Bid in open processes with the required certifications and track record | Bid before we can deliver |

Alignment notes:
- Align with the **Tamil Nadu State Education Policy** and board requirements (Samacheer Kalvi, CBSE).
- Tamil-first by default.
- Complement state channels (EMIS, TNSED, APPA); never position against them.

## 7. Competitive response and defensibility
Assume any single feature can be copied in 3–6 months, translation included. What compounds:
1. **Measured Tamil quality.** Word error and translation error measured on real, consented school audio and published. A library of well-made Tamil templates.
2. **Cluster density.** Schools in one town recommend what their peers use, and implementation gets cheaper.
3. **Distribution through vendors.** Once an ERP vendor builds us in, switching costs them work.
4. **Standards authorship and audits:** being first to meet published criteria.
5. **Trust brand:** no parent fees, no ads, published sub-processors, honest claims, a clean incident record.

## 8. Gates
The gates and their criteria are in [PLAN.md §3.1](PLAN.md#31-gates-we-stop-pivot-or-continue-on-evidence). There are no calendar dates: a gate is passed on evidence, or the work before it continues ([ADR-0007](adr/0007-gates-by-evidence-not-dates.md)).

**Integrity tripwire (any time):** if a deal requires "facilitation" payments, commissions on parent purchases, or hidden parent fees, we walk away.

## 9. Pivot options (pre-agreed)
1. **Tamil layer for ERPs:** sell only through ERP vendors, licensing voice, translation and templates. The vendor channel tests this from the start ([ADR-0006](adr/0006-sell-direct-and-through-erp-vendors.md)).
2. **Chains-only enterprise product.**
3. **School-transport safety** for bus operators and tracking-device dealers.
4. **Data-entry automation for EMIS** in private and aided schools, only if a working import is confirmed.
