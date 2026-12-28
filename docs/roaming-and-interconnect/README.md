# Roaming and Interconnect

> Roaming roles, TAP/RAP, interconnect records and international gateways.

[Back to the complete README glossary](../../README.md)


## Topics in this category

- [IGW (International Gateway)](../../README.md#igw-international-gateway)
- [Interconnect DRs (Detailed Records)](../../README.md#interconnect-drs-detailed-records)
- [Inbound Roamer (Inroamer)](../../README.md#inbound-roamer-inroamer)
- [Outbound Roamer (Outroamer)](../../README.md#outbound-roamer-outroamer)
- [MSRN (Mobile Station Roaming Number)](../../README.md#msrn-mobile-station-roaming-number)
- [TAP (Transferred Account Procedure) Files](../../README.md#tap-transferred-account-procedure-files)
- [RAP (Returned Account Procedure) Files](../../README.md#rap-returned-account-procedure-files)
- [SIM boxing](../../README.md#sim-boxing)

## Existing glossary explanations


### IGW (International Gateway)

IGW is an exchange/switch that connects a local operator’s network to international carriers for voice, SMS, and data traffic.


### Interconnect DRs (Detailed Records)

Interconnect DRs are records generated for calls, messages, or data sessions that occur between different operator networks. They track usage details like duration, time, type of service, and destination to facilitate billing and revenue sharing between operators.

Key Points:

- Used for settlement and inter-operator charges.
- Ensure accuracy for costing and revenue assurance.
- Include fields like originating/terminating operator, timestamps, and usage metrics.

Summary: Usage records for inter-operator communication. Used for billing, reconciliation, and revenue assurance.


### Inbound Roamer (Inroamer)

An inbound roamer refers to a foreign subscriber who accesses and uses services on a local network while visiting from another country or operator.
In other words, the subscriber’s home network is abroad, but they temporarily connect to the local operator’s network through international roaming agreements.

**Example:** A Vodafone (Germany) subscriber utilizing network services on Airtel (India) while in India.


### Outbound Roamer (Outroamer)

An outbound roamer refers to a local subscriber who accesses and uses services on a foreign network while traveling outside their home country.
In this case, the subscriber’s home network is local, but they temporarily connect to a foreign operator’s network through roaming partnerships.

**Example:** An Airtel (India) subscriber utilizing network services on Vodafone (Germany) while in Germany.


### MSRN (Mobile Station Roaming Number)

MSRN is a temporary telephone number assigned to a mobile station which roams into another numbering area (usually another country).


### TAP (Transferred Account Procedure) Files

TAP files are standardized data files used between mobile operators for international roaming billing.
When you use your phone abroad, your visited network records your usage (calls, SMS, data). This data is packaged into a TAP file and sent to your home network for billing and settlement.


### RAP (Returned Account Procedure) Files

RAP files are used to dispute or correct TAP files. If the home network detects an error in a TAP file (e.g., wrong duration, duplicated record), it creates a RAP file and sends it back to the visited network.


### SIM boxing

SIM boxing is a telecom fraud that uses VoIP and SIM boxes to reroute international calls as local ones.
International calls are carried over the internet to a local SIM box, which uses local SIM cards to terminate them as normal mobile calls.
This bypasses legal international gateways and termination fees, causing major revenue losses for telecom operators.
It also enables other frauds such as caller ID spoofing and phishing.

Example:

A person in the UK dials a phone number that looks like a local Afghanistan number (but is actually owned by a VoIP provider).
The call is routed via the telecom network to the VoIP provider, then sent over the internet to a SIM box in Afghanistan.
The SIM box uses a local Afghan SIM card to place the call to the receiver.
The receiver sees a local number, unaware that the call originated from the UK.


## Additional roaming and interconnect concepts

### Roaming lifecycle
A roaming service depends on bilateral or multilateral agreements, network capability, subscriber eligibility, steering/policy arrangements, authentication, service routing, charging and settlement. A subscriber's visited-network experience can differ by service and technology.

### TAP, RAP and NRTRDE
TAP is used to exchange standardized roaming usage and charging information between operators. RAP supports return/dispute handling for TAP records. NRTRDE provides near-real-time roaming data exchange for fraud-risk monitoring; it is not a replacement for the normal settlement process. File formats, release versions, validation and commercial rules are governed by applicable GSMA specifications and agreements.

### Interconnect records and settlement
Interconnect records support verification and settlement of traffic exchanged between operators. Reconciliation may compare originating and terminating records, traffic direction, time windows, call duration, destination, rates, taxes and contractual rounding rules. Record matching rules must be agreed by both parties.

### Signalling and media interconnect
Voice interconnect may use legacy TDM/SS7, IP-based SIP, or a transition architecture. An SBC can provide signalling/media border functions, topology hiding, security policy and interoperability. The exact role depends on the network design and interconnect agreement.


## Related architecture diagrams

- [Roaming Tap Flow](../../diagrams/roaming-tap-flow.md)

## Further reading
- [Standards and references](../../references/README.md)
- [Architecture diagrams index](../../diagrams/README.md)
