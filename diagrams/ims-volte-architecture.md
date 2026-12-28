# IMS / VoLTE simplified architecture

```mermaid
flowchart LR
    UE[VoLTE UE] --> LTE[LTE / EPC]
    LTE --> P[P-CSCF]
    P --> I[I-CSCF]
    I --> S[S-CSCF]
    S <--> HSS[HSS]
    S <--> AS[IMS Application Server]
    S --> PEER[Other IMS / PSTN interworking]
    UE -. RTP media .- PEER

    classDef access fill:#B3D9FF,stroke:#2878B5,color:#123B5D,stroke-width:2px
    classDef ims fill:#D8C4F1,stroke:#8051B5,color:#402267,stroke-width:2px
    classDef database fill:#A8E6CF,stroke:#239B72,color:#124D39,stroke-width:2px
    classDef external fill:#FFD6A5,stroke:#D88732,color:#70400E,stroke-width:2px

    class UE,LTE access
    class P,I,S ims
    class HSS,AS database
    class PEER external

    linkStyle default stroke:#66788A,stroke-width:1.8px
``` 

SIP signalling and media are distinct. The media path may be anchored or routed differently from this simplified drawing.
