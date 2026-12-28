# Simplified online charging flow

```mermaid
sequenceDiagram
    participant UE as User / Device
    participant SE as Service Element
    participant OCS as Online Charging System
    participant CRM as Customer / Account System
    UE->>SE: Request service
    SE->>OCS: Credit-control / quota request
    OCS->>CRM: Retrieve account/subscription data (logical)
    CRM-->>OCS: Eligibility and account data
    OCS-->>SE: Grant / deny quota or units
    SE-->>UE: Provide service subject to granted units
    SE->>OCS: Update usage / request more units
    OCS-->>SE: Continue, re-authorize or terminate
``` 

The exact protocol and message sequence depend on the service and charging interface (for example, Diameter-based interfaces).
