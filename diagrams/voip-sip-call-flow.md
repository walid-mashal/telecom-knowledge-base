# Simplified SIP call setup

```mermaid
sequenceDiagram
    participant A as Caller UA
    participant P as SIP Proxy
    participant B as Callee UA
    A->>P: INVITE (session description)
    P->>B: INVITE
    B-->>P: 100 Trying
    B-->>P: 180 Ringing
    P-->>A: 180 Ringing
    B-->>P: 200 OK
    P-->>A: 200 OK
    A->>B: ACK (via proxy as configured)
    Note over A,B: RTP media flows according to negotiated session description
    A->>P: BYE
    P->>B: BYE
    B-->>P: 200 OK
    P-->>A: 200 OK
``` 

Illustrative SIP transaction sequence only. Authentication challenges, provisional responses, routing, early media, forking and SBC behaviour are omitted.
