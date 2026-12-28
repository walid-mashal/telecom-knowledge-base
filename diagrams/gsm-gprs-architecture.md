# GSM / GPRS high-level architecture

```mermaid
flowchart LR
    MS[Mobile Station] --> BTS[BTS]
    BTS --> BSC[BSC]
    BSC --> MSC[MSC / VLR]
    MSC --> GMSC[GMSC]
    GMSC --> PSTN[PSTN / Other PLMN]
    MSC <--> HLR[HLR / AuC]
    BSC --> SGSN[SGSN]
    SGSN <--> HLR
    SGSN --> GGSN[GGSN]
    GGSN --> PDN[External Packet Data Network]

    classDef access fill:#B3D9FF,stroke:#2878B5,color:#123B5D,stroke-width:2px
    classDef control fill:#D8C4F1,stroke:#8051B5,color:#402267,stroke-width:2px
    classDef packet fill:#8EDBD5,stroke:#168F87,color:#104D49,stroke-width:2px
    classDef external fill:#FFD6A5,stroke:#D88732,color:#70400E,stroke-width:2px

    class MS,BTS,BSC access
    class MSC,GMSC,HLR control
    class SGSN,GGSN packet
    class PSTN,PDN external

    linkStyle default stroke:#66788A,stroke-width:1.8px
``` 

This is a simplified logical view. Actual interfaces, packet/circuit paths and interworking depend on the GSM/GPRS release and operator deployment.
