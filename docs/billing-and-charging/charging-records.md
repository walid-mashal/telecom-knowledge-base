# Telecom usage records and charging

[Back to Billing and Charging](README.md) · [Root glossary](../../README.md)

## Record lifecycle
```mermaid
flowchart LR
  NE[Network / Service Element] --> RAW[Raw usage record]
  RAW --> MED[Mediation]
  MED --> VALID[Validation / enrichment]
  VALID --> RATE[Rating / charging]
  RATE --> BILL[Billing / account posting]
  BILL --> RA[Revenue assurance and reconciliation]
```
This is a conceptual model. Some systems perform online charging in parallel, and some operators use separate mediation, rating and billing platforms.

| Term | Common use | Important caution |
|---|---|---|
| CDR | Call or communication usage record | Field set varies by producer and service |
| XDR | Extended or service/data usage record | Not one universal standardized schema |
| EDR | Event detail record | Meaning is often product/operator-specific |
| Rated CDR | CDR enriched with rating/charge outcome | Rating rules, currency and tax treatment must be defined |

Document the producing node, schema version, unique record key, event time and timezone, units, charging party, service type, rating status, duplicate policy, late-arrival policy, correction history and retention policy.

## Online vs offline charging
Online charging can grant service units or quota based on account status and charging policy before or during service use. Offline charging collects usage for later processing. The same operator can use both methods.

## Reconciliation controls
Define matching keys, tolerances, rounding, tax/currency treatment, duplicates, missing records, late files, rejected records, disputes, evidence and ownership. Daily aggregate totals alone may hide offsetting errors.
