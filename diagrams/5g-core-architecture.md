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
``` 

This is a simplified 5GC service/functional view. It omits many network functions, reference points, security functions and deployment options. It represents SA, not NSA.
