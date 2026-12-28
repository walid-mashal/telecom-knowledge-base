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
``` 

This is a simplified logical view. Actual interfaces, packet/circuit paths and interworking depend on the GSM/GPRS release and operator deployment.
