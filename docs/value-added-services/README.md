# Value-Added Services

> VAS, eSIM, CPaaS and connectivity services.

[Back to the complete README glossary](../../README.md)


## Topics in this category

- [Embedded SIM (eSIM)](../../README.md#embedded-sim-esim)
- [Very Small Aperture Terminal (VSAT)](../../README.md#very-small-aperture-terminal-vsat)

## Existing glossary explanations


### Embedded SIM (eSIM)

An eSIM service commonly uses an embedded UICC (eUICC) that can securely store one or more operator profiles. Remote SIM provisioning allows a profile to be downloaded and managed without physically replacing a SIM card. The eUICC hardware, profile, device user interface and operator provisioning platform are distinct parts of the solution.

| eSIM Pros | eSIM Cons |
|----------|-----------|
| Remote activation (no physical SIM) | Limited support on older devices |
| Easy operator switching (QR-based) | Requires operator backend upgrades |
| Multiple profiles per device | Operator-dependent switching policies |
| Dual SIM without extra hardware | Less physical user control |
| More secure (non-removable) | Low user awareness in some markets |


### Very Small Aperture Terminal (VSAT)

A Very Small Aperture Terminal (VSAT) is a two-way satellite ground station with a small dish antenna (typically 0.75 to 2.4 meters) 
used for data, voice, and video communication. It connects remote, isolated locations to a central hub via geostationary satellites, 
bypassing the need for traditional terrestrial infrastructure like cables or fiber. Widely used for ATMs, maritime, mining, and 
rural internet, VSAT enables reliable, rapid-deployment communication in areas where ground networks are unavailable or unreliable.


## Additional service platforms and digital connectivity

### VAS platform examples
Value-added services may include voicemail, missed-call alerts, ringback tones, USSD services, content services, mobile financial services and enterprise messaging. A VAS platform typically integrates with subscriber data, service control, charging, messaging and customer-care systems. Service eligibility and charging rules should be explicit.

### CPaaS
Communications Platform as a Service exposes communications capabilities through APIs and SDKs. Typical capabilities include SMS, voice, verification and messaging. Integration design should address authentication, consent, sender identity, delivery status, retries, rate limits, data protection and regional regulatory requirements.

### eSIM consumer remote provisioning
The GSMA consumer remote-SIM-provisioning architecture includes device-side functions and subscription-management systems. Terms commonly encountered include eUICC, Local Profile Assistant (LPA), SM-DP+ and (where used) SM-DS. The exact supported workflow depends on device, operator and specification version.


## Further reading
- [Standards and references](../../references/README.md)
- [Architecture diagrams index](../../diagrams/README.md)
