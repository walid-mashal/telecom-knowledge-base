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
``` 

TAP/RAP and NRTRDE serve different purposes. The flow is conceptual; actual file exchange and dispute handling follow the applicable GSMA release and bilateral agreements.
