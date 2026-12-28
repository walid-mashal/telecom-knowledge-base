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
``` 

Control-plane and user-plane paths are shown separately. Interfaces and optional nodes are omitted for readability.
