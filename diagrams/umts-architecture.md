# UMTS high-level architecture

```mermaid
flowchart LR
    UE[UE] --> NB[Node B]
    NB --> RNC[RNC]
    RNC --> MSC[MSC Server / CS domain]
    RNC --> SGSN[SGSN / PS domain]
    MSC --> PSTN[PSTN / Other networks]
    SGSN --> GGSN[GGSN]
    GGSN --> DN[External Packet Data Network]
    HLR[HLR / AuC] <--> MSC
    HLR <--> SGSN
``` 

Simplified architecture; some releases and deployments use additional nodes and interfaces.
