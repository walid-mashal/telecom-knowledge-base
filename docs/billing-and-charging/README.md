# Billing and Charging

> Usage records, rating, online charging, vouchers and reconciliation.

[Back to the complete README glossary](../../README.md)


## Topics in this category

- [EVD (Electronic Voucher Distribution)](../../README.md#evd-electronic-voucher-distribution)
- [CDR (Call Detail Record)](../../README.md#cdr-call-detail-record)
- [Rated CDR](../../README.md#rated-cdr)
- [XDR (eXtended Detail Record)](../../README.md#xdr-extended-detail-record)
- [EDR (Event Detail Record)](../../README.md#edr-event-detail-record)
- [Billing Pulse](../../README.md#billing-pulse)
- [VOMS (Voucher Management System)](../../README.md#voms-voucher-management-system)
- [OCS (Online Charging System)](../../README.md#ocs-online-charging-system)
- [Reconciliation Types](../../README.md#reconciliation-types)

## Existing glossary explanations


### EVD (Electronic Voucher Distribution)

EVD is a system for digitally selling mobile airtime, data, and services without physical scratch cards. Retailers use a digital platform (like a POS, app, or web portal) to top up customer accounts in real time. It reduces costs, improves security, and enables real-time tracking of sales and inventory.

Summary: Digital platform for topping up mobile balances. Replaces scratch cards. Enables real-time recharge, security, and tracking.


### CDR (Call Detail Record)

A CDR logs voice call or SMS details such as caller, receiver, duration, time, and call status.
CDR is used for: Billing, call tracking, and analytics.


### Rated CDR

Rated CDR is a type of Call Detail Record (CDR) that has been processed by a rating engine and contains the charges calculated for a specific communication event. Rated CDR contains billing information such as call costs, rates, taxes, and is used for billing and financial purposes.


### XDR (eXtended Detail Record)

An XDR records data and multimedia usage (e.g., internet, video streaming), offering more detail than a CDR.
XDR is used for billing complex services and data analytics.


### EDR (Event Detail Record)

An EDR logs any network events, such as logins, SMS, handovers, or policy changes.
EDR is used for: Network monitoring, security, and service assurance.


### Billing Pulse

Billing Pulse refers to a fixed time unit (e.g., 60 seconds) used to calculate charges for telecom services such as voice calls. Users are billed in increments of this unit, regardless of whether the entire duration is used. 

Example: For a 60-second pulse rate, a 61-second call would be billed as 2 pulses.

Most common billing pulse durations are 1 second, 30 seconds, and 60 seconds.


### VOMS (Voucher Management System)

VOMS is a backend system used by telecom operators to create, manage, distribute, and validate prepaid recharge vouchers.

Key Points:
- Manages top-up PIN codes or electronic vouchers
- Tracks voucher activation and usage
- Integrates with: USSD/SMS systems, Retailer/dealer apps, Charging systems (like IN or OCS)
- Helps prevent fraud and supports audit/logging


### OCS (Online Charging System)

OCS is a real-time billing system used by telecom operators to charge customers instantly as they use services like voice calls, mobile data, SMS, roaming, and value-added services.

Summary: Real-time billing system for charging services as they are used.


### Reconciliation Types

- **VOMS vs IN:** VOMS manages recharges; IN handles real-time charging. Reconciliation ensures recharge data matches between both systems to prevent revenue loss.  
- **EVD vs IN:** EVD manages electronic recharges; IN handles balance deductions. Reconciliation ensures all EVD top-ups reflect accurately in IN to avoid discrepancies.


## Additional charging and revenue-management concepts

### Online and offline charging
- **Online charging:** service authorization and resource reservation are tied to account credit or quota in near real time. The OCS is a common 3GPP architecture element for this model.
- **Offline charging:** usage is recorded for later processing, rating and billing. Charging data records are collected and processed after or during service use without requiring real-time credit authorization for every event.

A single operator may use both models across different services and customer types.

### Mediation and rating
A typical charging-data flow may include:
1. Network/service element generates usage records.
2. Mediation validates, correlates, filters, enriches and converts records.
3. Rating applies tariff and account rules.
4. Billing or charging systems aggregate amounts and produce customer/account outcomes.
5. Revenue assurance reconciles source, mediation, charging and billing totals.

This is a conceptual flow; product architecture and data ownership vary by operator.

### CDR, XDR and EDR
These labels are not universally interchangeable or governed by one universal record schema. CDR commonly refers to call or communication usage records. XDR is often used as a broader vendor/operator term for service or data-session records. EDR often describes event records. Always document the producing network element, schema, event semantics, timestamps, units, identifiers and record lifecycle.

### Reconciliation controls
Reconciliation should define:
- Source and destination systems.
- Business key and matching window.
- Currency, tax and rounding rules.
- Duplicate and late-arriving record handling.
- Rejected, corrected and disputed record workflow.
- Ownership, thresholds and audit evidence.

VOMS/EVD-to-IN or OCS reconciliation should compare transaction-level identifiers and amounts, not only daily totals.


## Related architecture diagrams

- [Ocs Charging Flow](../../diagrams/ocs-charging-flow.md)

## Further reading
- [Standards and references](../../references/README.md)
- [Architecture diagrams index](../../diagrams/README.md)
