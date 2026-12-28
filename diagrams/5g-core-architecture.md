# 5G Standalone (SA) high-level architecture

```mermaid
flowchart LR
    UE[UE] --> RAN[gNB / NG-RAN]
    RAN -->|N2| AMF[AMF]
    RAN -->|N3 user plane| UPF[UPF]
    AMF <--> AUSF[AUSF]
    AMF <--> UDM[UDM]
    AMF <--> SMF[SMF]
    SMF <--> UDM
    SMF <--> PCF[PCF]
    SMF -->|N4 control| UPF
    UPF -->|N6| DN[Data Network]
    NRF[NRF] -. NF discovery .- AMF
    NRF -. NF discovery .- SMF
    NSSF[NSSF] -. Slice selection .- AMF

    classDef equipment fill:#B3D9FF,stroke:#2878B5,color:#123B5D,stroke-width:2px
    classDef ran fill:#A8E6CF,stroke:#239B72,color:#124D39,stroke-width:2px
    classDef control fill:#D8C4F1,stroke:#8051B5,color:#402267,stroke-width:2px
    classDef userplane fill:#8EDBD5,stroke:#168F87,color:#104D49,stroke-width:2px
    classDef network fill:#FFD6A5,stroke:#D88732,color:#70400E,stroke-width:2px
    classDef discovery fill:#FFF0A8,stroke:#C5A323,color:#66500A,stroke-width:2px

    class UE equipment
    class RAN ran
    class AMF,AUSF,UDM,SMF,PCF control
    class UPF userplane
    class DN network
    class NRF,NSSF discovery

    linkStyle default stroke:#66788A,stroke-width:1.8px
``` 

This is a simplified 5GC service/functional view. It omits many network functions, reference points, security functions and deployment options. It represents SA, not NSA.
