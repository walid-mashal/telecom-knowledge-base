# Business and Network Operations

> OSS/BSS, CRM, NOC, operational KPIs and service management.

[Back to the complete README glossary](../../README.md)


## Topics in this category

- [NOC (Network Operation Center)](../../README.md#noc-network-operation-center)
- [CRM (Customer Relationship Management)](../../README.md#crm-customer-relationship-management)

## Existing glossary explanations


### NOC (Network Operation Center)

A Network Operations Center (NOC) is a team and/or facility responsible for monitoring network health, responding to incidents, coordinating restoration and tracking operational performance. The preferred expansion is Network Operations Center.


### CRM (Customer Relationship Management)

CRM helps operators manage customer interactions, track data, and improve services. It handles sales, marketing, support, and billing, enabling personalized offers, support tracking, and better customer satisfaction. CRM systems also integrate with billing to monitor usage and charges.

Summary: Tracks customer interactions, billing, and support. Improves retention and satisfaction.


## Additional OSS/BSS and operations concepts

### OSS and BSS
**OSS (Operations Support Systems)** support network/service operations, including inventory, provisioning, fault, performance, configuration and service assurance.
**BSS (Business Support Systems)** support customer and commercial processes, including CRM, product catalogue, order management, charging, billing, payments and revenue assurance.
The boundary is not universal: modern operators integrate OSS/BSS capabilities through APIs and shared data platforms.

### NOC, SOC and service assurance
- **NOC:** network availability, performance, incident response and restoration coordination.
- **SOC:** security monitoring, threat detection and security incident response.
- **Service assurance:** monitoring whether delivered services meet technical and customer-experience objectives.

A NOC and SOC may coordinate, but they have different primary responsibilities.

### Operational KPIs
| KPI | Meaning |
|---|---|
| Availability | Proportion of time a service/system is available under a defined measurement rule |
| MTTR | Mean time to repair/restore, with the exact start/end definitions documented |
| MTBF | Mean time between failures for a defined system/population |
| Accessibility | Ability to successfully access or establish a service |
| Retainability | Ability to maintain a service once established |
| Throughput | Data transferred per unit time |
| Latency | Time taken for data to traverse a defined path |
| Packet loss | Proportion of packets not successfully delivered |

KPIs require precise scope, sampling interval, exclusions, numerator/denominator and measurement point. Avoid comparing values unless the definitions match.

### ITIL-style incident and problem practices
Incident management restores service; problem management investigates underlying causes and prevents recurrence; change management controls risk when modifying production systems. Operators may use different process frameworks and terminology.


## Related architecture diagrams

- [Oss Bss Overview](../../diagrams/oss-bss-overview.md)

## Further reading
- [Standards and references](../../references/README.md)
- [Architecture diagrams index](../../diagrams/README.md)
