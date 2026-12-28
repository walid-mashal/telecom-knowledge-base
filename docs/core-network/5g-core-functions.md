# 5G Core network functions

[Back to Core Network](README.md) · [Back to root glossary](../../README.md)

The 5G Core (5GC) is a service-based core architecture. This table is a learning-level summary; consult 3GPP TS 23.501 and related specifications for normative definitions and procedures.

| Network function | Main responsibility |
|---|---|
| AMF | Registration, connection and mobility management |
| SMF | PDU-session lifecycle and control of selected UPFs |
| UPF | User-plane packet forwarding, traffic handling and QoS enforcement |
| UDM | Subscriber data and subscription management |
| AUSF | Authentication services |
| PCF | Policy decisions |
| NRF | Network-function registration and discovery |
| NSSF | Network-slice selection support |
| NEF | Controlled exposure of network capabilities |
| AF | Application influence on policy/session behaviour |
| UDR | Structured storage of subscription, policy and application data |

## Important distinctions
- AMF is not a direct replacement for every MME function in a one-to-one mapping.
- SMF and UPF divide session-control and user-plane responsibilities.
- UDM/AUSF provide 5GC subscriber and authentication functions; do not label HSS as the generic 5GC subscriber database.
- A PDU session is the 5GC connectivity construct; EPS bearers belong to EPC.
- Network slicing is an end-to-end capability involving more than simply assigning a separate APN.

See [the 5G SA architecture diagram](../../diagrams/5g-core-architecture.md).

## Primary reference
3GPP TS 23.501, *System architecture for the 5G System (5GS)*: https://www.3gpp.org/dynareport/23501.htm
