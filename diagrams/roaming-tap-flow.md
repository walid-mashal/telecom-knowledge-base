# Simplified roaming data and settlement flow

```mermaid
flowchart TD
    VPLMN[Visited PLMN] --> USAGE[Usage records]
    USAGE --> VALIDATE[Validation and TAP processing]
    VALIDATE --> TAP[TAP file]
    TAP --> HPLMN[Home PLMN]
    HPLMN --> RATE[Rating and billing]
    HPLMN --> RECON[Settlement reconciliation]
    VALIDATE --> NRTRDE[NRTRDE records for near-real-time risk monitoring]
    HPLMN --> RAP[RAP / dispute and return process]
    RAP --> VPLMN

    classDef visited fill:#B3D9FF,stroke:#2878B5,color:#123B5D,stroke-width:2px
    classDef processing fill:#D8C4F1,stroke:#8051B5,color:#402267,stroke-width:2px
    classDef records fill:#A8E6CF,stroke:#239B72,color:#124D39,stroke-width:2px
    classDef home fill:#FFD6A5,stroke:#D88732,color:#70400E,stroke-width:2px

    class VPLMN visited
    class VALIDATE processing
    class USAGE,TAP,NRTRDE records
    class HPLMN,RATE,RECON,RAP home

    linkStyle default stroke:#66788A,stroke-width:1.8px
``` 

TAP/RAP and NRTRDE serve different purposes. The flow is conceptual; actual file exchange and dispute handling follow the applicable GSMA release and bilateral agreements.
