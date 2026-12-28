# OSS / BSS conceptual overview

```mermaid
flowchart TB
    CUSTOMER[Customer / Enterprise]
    subgraph BSS[Business Support Systems]
      CRM[CRM]
      ORDER[Order Management]
      CATALOG[Product Catalogue]
      CHARGE[Charging / Billing]
      RA[Revenue Assurance]
    end
    subgraph OSS[Operations Support Systems]
      INV[Inventory]
      PROV[Provisioning]
      FM[Fault Management]
      PM[Performance Management]
      ASSURE[Service Assurance]
    end
    NETWORK[Network and Service Platforms]
    CUSTOMER --> CRM
    CRM --> ORDER
    CATALOG --> ORDER
    ORDER --> PROV
    PROV --> NETWORK
    NETWORK --> FM
    NETWORK --> PM
    FM --> ASSURE
    PM --> ASSURE
    NETWORK --> CHARGE
    CHARGE --> RA

    classDef customer fill:#B3D9FF,stroke:#2878B5,color:#123B5D,stroke-width:2px
    classDef bss fill:#D8C4F1,stroke:#8051B5,color:#402267,stroke-width:2px
    classDef oss fill:#A8E6CF,stroke:#239B72,color:#124D39,stroke-width:2px
    classDef network fill:#FFD6A5,stroke:#D88732,color:#70400E,stroke-width:2px

    class CUSTOMER customer
    class CRM,ORDER,CATALOG,CHARGE,RA bss
    class INV,PROV,FM,PM,ASSURE oss
    class NETWORK network

    linkStyle default stroke:#66788A,stroke-width:1.8px
``` 

This is a conceptual grouping, not a mandatory vendor architecture. OSS/BSS boundaries differ across operators.
