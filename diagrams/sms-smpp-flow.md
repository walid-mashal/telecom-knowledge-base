# Simplified SMS / SMPP integration

```mermaid
sequenceDiagram
    participant App as Enterprise Application
    participant GW as SMS Gateway
    participant SMSC as SMSC
    participant Network as Mobile Network
    participant MS as Recipient Device
    App->>GW: SMPP submit_sm
    GW->>SMSC: Submit message
    SMSC->>Network: Route SMS
    Network->>MS: Deliver SMS
    MS-->>Network: Delivery result (where supported)
    Network-->>SMSC: Delivery status
    SMSC-->>GW: Delivery receipt
    GW-->>App: SMPP deliver_sm / status callback
``` 

The actual route and delivery-receipt behaviour vary by topology, interworking and provider implementation.
