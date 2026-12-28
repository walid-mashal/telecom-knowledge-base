# LTE / EPC high-level architecture

```mermaid
flowchart LR
    UE[UE] --> ENB[eNodeB]
    ENB -->|S1-MME| MME[MME]
    ENB -->|S1-U| SGW[Serving Gateway]
    MME <--> HSS[HSS]
    MME --> SGW
    SGW --> PGW[PDN Gateway]
    PGW <--> PCRF[PCRF]
    PGW --> DN[Internet / IMS / Enterprise DN]

    classDef access fill:#B3D9FF,stroke:#2878B5,color:#123B5D,stroke-width:2px
    classDef control fill:#D8C4F1,stroke:#8051B5,color:#402267,stroke-width:2px
    classDef gateway fill:#8EDBD5,stroke:#168F87,color:#104D49,stroke-width:2px
    classDef external fill:#FFD6A5,stroke:#D88732,color:#70400E,stroke-width:2px

    class UE,ENB access
    class MME,HSS,PCRF control
    class SGW,PGW gateway
    class DN external

    linkStyle default stroke:#66788A,stroke-width:1.8px
``` 

Control-plane and user-plane paths are shown separately. Interfaces and optional nodes are omitted for readability.
