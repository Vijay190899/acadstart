# ADR-0001: Record decisions as ADRs

- **Status:** Accepted
- **Date:** 2026-12-30

## Context
The plan has already changed twice: once after the November 2026 red-team review, and again after the December 2026 feasibility check. Without a written record, readers can't tell which claims still stand or why a design looks the way it does.

## Decision
Each decision that changes the product, the architecture, a claim made to schools, or a gate goes into `docs/adr/NNNN-title.md`, with status *Proposed*, *Accepted*, *Superseded* or *Rejected*. The README and docs link to the ADR, not to chat history.

## Consequences
- Reviewers can trace every claim in the README to evidence or to a decision.
- A *Proposed* ADR can sit in the repository without the README pretending it is decided.
