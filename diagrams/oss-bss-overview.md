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
``` 

This is a conceptual grouping, not a mandatory vendor architecture. OSS/BSS boundaries differ across operators.
