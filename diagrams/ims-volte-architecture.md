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
``` 

SIP signalling and media are distinct. The media path may be anchored or routed differently from this simplified drawing.
