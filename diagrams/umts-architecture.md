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

    classDef access fill:#B3D9FF,stroke:#2878B5,color:#123B5D,stroke-width:2px
    classDef control fill:#D8C4F1,stroke:#8051B5,color:#402267,stroke-width:2px
    classDef packet fill:#8EDBD5,stroke:#168F87,color:#104D49,stroke-width:2px
    classDef external fill:#FFD6A5,stroke:#D88732,color:#70400E,stroke-width:2px

    class UE,NB,RNC access
    class MSC,HLR control
    class SGSN,GGSN packet
    class PSTN,DN external

    linkStyle default stroke:#66788A,stroke-width:1.8px
``` 

Simplified architecture; some releases and deployments use additional nodes and interfaces.
