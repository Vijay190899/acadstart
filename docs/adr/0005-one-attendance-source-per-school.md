# ADR-0005: One attendance source of truth per school

- **Status:** Accepted
- **Date:** 2026-12-30

## Context
AcadStart works "alongside any ERP" and sends absence alerts only from confirmed attendance. Where a school's ERP already takes attendance, that would mean teachers mark it twice, which contradicts the promise to cut duplicate entry. No document said which system is the source of truth.

## Decision
Each pilot school has exactly one attendance source:
- **Schools without an ERP:** AcadStart.
- **Schools whose ERP takes attendance, option 1:** AcadStart replaces the ERP's attendance screen and exports a daily file the ERP can import.
- **Schools whose ERP takes attendance, option 2:** an ERP integration (API or white-label partnership with the ERP vendor).
- **Otherwise,** the school isn't a pilot for absence alerts.

The choice is recorded in the school's onboarding record.

## Consequences
- No teacher marks attendance twice.
- It sharpens pilot selection: schools with no ERP, or with an ERP vendor willing to integrate.
- It opens a second sales channel: offering the Tamil messaging layer through local ERP vendors ([ADR-0006](0006-sell-direct-and-through-erp-vendors.md)).
