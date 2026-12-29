# Core Network

> Circuit/packet cores, EPC, 5G Core, IMS and subscriber/service functions.

[Back to the complete README glossary](../../README.md)


## Topics in this category

- [IMSI (International Mobile Subscriber Identity)](../../README.md#imsi-international-mobile-subscriber-identity)
- [EIR (Equipment Identity Register)](../../README.md#eir-equipment-identity-register)
- [CAMEL Service Levels (Phases)](../../README.md#camel-service-levels-phases)
- [IN (Intelligent Network)](../../README.md#in-intelligent-network)
- [PDP (Packet Data Protocol) Context](../../README.md#pdp-packet-data-protocol-context)
- [SGSN (Serving GPRS Support Node)](../../README.md#sgsn-serving-gprs-support-node)
- [GGSN (Gateway GPRS Support Node)](../../README.md#ggsn-gateway-gprs-support-node)
- [SGW (Serving Gateway)](../../README.md#sgw-serving-gateway)
- [PGW (Packet Gateway)](../../README.md#pgw-packet-gateway)
- [VLR (Visitor Location Register)](../../README.md#vlr-visitor-location-register)
- [MSC (Mobile Switching Center)](../../README.md#msc-mobile-switching-center)
- [Gateway Mobile Switching Center (GMSC)](../../README.md#gateway-mobile-switching-center-gmsc)
- [PCRF (Policy and Charging Rules Function)](../../README.md#pcrf-policy-and-charging-rules-function)
- [Service Data Point (SDP)](../../README.md#service-data-point-sdp)
- [HLR (Home Location Register)](../../README.md#hlr-home-location-register)
- [IMS (IP Multimedia Subsystem)](../../README.md#ims-ip-multimedia-subsystem)
- [HSS (Home Subscriber Server)](../../README.md#hss-home-subscriber-server)
- [Key Differences between HLR and HSS](../../README.md#key-differences-between-hlr-and-hss)

## Existing glossary explanations


### IMSI (International Mobile Subscriber Identity)

IMSI is a unique number stored on your SIM card that mobile networks use to identify and authenticate you.

**Example IMSI:** `412807412*****`  

- MCC (Mobile Country Code): 412 (Afghanistan)  
- MNC (Mobile Network Code): 80 (Afghan Telecom)  
- MSIN (Mobile Subscriber Identification Number): 7412***** (Example Subscriber ID, not real)


### EIR (Equipment Identity Register)

EIR is a database in mobile networks that stores lists of mobile device IMEIs. It helps MNOs identify and control devices by classifying them into three lists:

- White List: Allowed devices
- Black List: Blocked (e.g., stolen) devices
- Grey List: Suspicious devices (monitored but allowed)

EIR checks the device's IMEI during network registration (attach/location update) and, depending on operator policy, during call setup to ensure the handset is authorized to use the network.

EIR helps prevent the use of stolen, faulty, or unauthorized devices on the network.


### CAMEL Service Levels (Phases)

CAMEL (Customized Applications for Mobile networks Enhanced Logic) is a 3GPP framework that allows an operator's home network to control and provide services to subscribers even when they are roaming on another network. CAMEL uses standardized signalling (CAP) between network elements, including the gsmSSF in the serving network and the gsmSCF service-control function.

CAMEL capabilities were introduced and extended through successive phases:

- **Phase 1:** Introduced basic mobile-originated and mobile-terminated call control and monitoring.
- **Phase 2:** Added USSD support, announcements, in-band user interaction, and real-time charging control (such as call duration limits and Advice of Charge).
- **Phase 3:** Added service control for GPRS/packet data sessions, mobile-originated SMS, and enhanced mobility management.
- **Phase 4:** Extended the framework with mobile-terminated SMS control, advanced call-party handling, and IMS (IP Multimedia Subsystem) interworking.

The exact services available depend on the phase supported by the home and visited networks and on the operator's implementation. A network supporting a later phase is designed to maintain interworking with applicable earlier-phase capabilities.


### IN (Intelligent Network)

A telecom architecture enabling advanced value-added services like call forwarding, toll-free numbers, voicemail, and IVR. It supports dynamic call routing, prepaid billing, and service customization by separating service logic from core infrastructure, simplifying updates and new service deployment.

Summary: Telecom architecture enabling services like call forwarding, toll-free numbers, and IVR.


### PDP (Packet Data Protocol) Context

A Packet Data Protocol (PDP) context is the logical data session established between a mobile device and a packet data network in 2G/3G packet-switched systems. It contains session information such as the subscriber identity, assigned IP address, access point name (APN), quality-of-service parameters, and packet-routing information.

The PDP context allows the network to maintain the subscriber's packet-data connection while data is exchanged. In LTE, the corresponding concept is an EPS bearer rather than a PDP context.


### SGSN (Serving GPRS Support Node)

Manages delivery of data packets to/from mobile devices. Tracks location and manages mobility.


### GGSN (Gateway GPRS Support Node)

Interface between mobile network and external networks (like the internet). Manages IP allocation and data routing.


### SGW (Serving Gateway)

Routes user data between eNodeB and PGW. Handles mobility, QoS, and anchoring traffic in LTE.


### PGW (Packet Gateway)

Connects LTE subscribers to external packet data networks and supports functions such as IP address allocation, policy enforcement and charging-related measurements. In 5G, the UPF performs important user-plane roles, but it is not simply a renamed PGW: the 5G Core separates session control (SMF) from user-plane forwarding (UPF).

### 3G vs 4G Core Comparison

- **3G:**  
  - SGSN ≈ Mobility, routing  
  - GGSN ≈ Internet gateway  
- **4G:**  
  - SGW ≈ SGSN  
  - PGW ≈ GGSN


### VLR (Visitor Location Register)

VLR is a temporary database in mobile networks that stores subscriber information when a user is roaming. It works with the MSC to track the user's location, authenticate them, and help route calls and messages. The VLR gets data from the HLR and deletes it when the user leaves the area.


### MSC (Mobile Switching Center)

MSC is a key component in 2G/3G mobile networks that manages call switching, mobility, SMS routing, and subscriber authentication. It connects mobile users to other networks (like landlines or the internet).

- Call Switching: Connecting voice calls between users or networks.
- Mobility: Manages the user's location as they move across different cell areas and ensures seamless service continuity through handover between base stations.
- SMS Routing: Delivering text messages to the correct destination.


### Gateway Mobile Switching Center (GMSC)

A GMSC acts as the gateway to other networks, handling call routing between the home network and external ones like the Public Switched Telephone Network (PSTN), other mobile networks, or Voice over Internet Protocol (VoIP) networks.


### PCRF (Policy and Charging Rules Function)

PCRF manages real-time policy control and charging decisions. It defines how data is prioritized, billed, and accessed based on user profiles and service types. It works closely with the PGW and subscriber database to enforce network rules. PCRF is a core component in LTE networks.

Summary: Manages real-time data usage policies and charging in LTE networks.


### Service Data Point (SDP)

A Service Data Point (SDP) is a platform or database that stores and provides subscriber, service, and account information to telecommunications service-control systems. It may hold data such as service eligibility, balances, account status, and service-specific attributes, depending on the operator's architecture.

In intelligent-network and value-added-service environments, service logic queries the SDP to obtain the information needed to make service decisions. The precise functions assigned to an SDP vary by vendor and network design.


### HLR (Home Location Register)

The HLR is a central subscriber database in GSM/UMTS circuit-switched and packet-switched architectures. It holds subscription and service data and maintains information used to route services toward the subscriber's serving network. Authentication data may be managed with an associated AuC. In LTE, the HSS provides related subscriber functions.

Summary: Central database for subscriber info, location, and service access.


### IMS (IP Multimedia Subsystem)

The IP Multimedia Subsystem (IMS) is a standardized, IP-based architecture used by telecommunications operators to deliver multimedia services such as voice, video, and messaging over packet networks. It uses SIP (Session Initiation Protocol) for session control and includes functions such as the P-CSCF, I-CSCF, S-CSCF, and subscriber data functions.

IMS supports services across different access technologies and is a key architectural foundation for services such as Voice over LTE (VoLTE). The HSS provides subscriber and service data used by IMS.


### HSS (Home Subscriber Server)

The HSS is a subscriber database used in LTE/EPC and IMS architectures. It stores subscription and authentication-related data and supports mobility and service authorization. In the 5G Core, UDM (with related authentication functions such as AUSF) provides the corresponding 5GC subscriber-management architecture; HSS should not be described as the generic central database of all 5G networks.


### Key Differences between HLR and HSS

- HLR is primarily associated with GSM/UMTS subscriber architecture.
- HSS is used in LTE/EPC and IMS architectures and commonly interfaces using Diameter.
- 5G Core introduces UDM and AUSF functions; HSS is not simply the 5G subscriber database.
- Exact deployment and interworking arrangements vary by operator and migration architecture.


## Additional core-network architecture

### 2G/3G packet core
In GPRS/UMTS packet-switched architecture, the SGSN manages packet-domain mobility and session-related functions for the serving area, while the GGSN provides connectivity toward external packet data networks. A PDP context describes a packet-data session and its associated parameters. Exact interfaces and procedures differ between GPRS and UMTS releases.

### LTE Evolved Packet Core (EPC)
The EPC is the packet core associated with LTE. Main functions include:
- **MME:** control-plane mobility management, authentication coordination and bearer control.
- **Serving Gateway (SGW):** user-plane anchor and forwarding between eNodeB and PGW.
- **Packet Data Network Gateway (PGW):** connectivity to external packet data networks, IP address allocation and policy/charging enforcement points.
- **HSS:** subscriber and authentication-related data.
- **PCRF:** policy and charging control decisions.

The MME is control plane; SGW and PGW provide user-plane functions. The EPC uses EPS bearers rather than the 2G/3G PDP-context model.

### 5G Core (5GC)
The 5GC uses service-based architecture for many control-plane interactions and separates control-plane functions from user-plane forwarding.

| Function | High-level responsibility |
|---|---|
| AMF | Registration, connection and mobility management |
| SMF | PDU-session management and UPF control |
| UPF | User-plane packet forwarding and traffic handling |
| UDM | Subscriber data and subscription management |
| AUSF | Authentication services |
| PCF | Policy control |
| NRF | Network-function registration and discovery |
| NSSF | Network-slice selection support |
| NEF | Controlled exposure of network capabilities |
| AF | Application influence on network policy/session behaviour |

The 5GC uses PDU sessions. UPF is not a one-to-one renaming of PGW; functions are decomposed and allocated according to the 5GC architecture and deployment.

### IMS roles
- **P-CSCF:** first SIP contact point for the UE in the IMS signalling path.
- **I-CSCF:** entry point into the home IMS network; can query subscriber data to select an S-CSCF.
- **S-CSCF:** performs session control and service-triggering functions.
- **HSS:** provides IMS subscriber data in LTE-era IMS architectures.
- **Application Server (AS):** hosts or invokes service logic.

SIP is used for session signalling; media is commonly carried separately using RTP/RTCP or other negotiated media transports.


## Related architecture diagrams

- [Gsm Gprs Architecture](../../diagrams/gsm-gprs-architecture.md)
- [Lte Epc Architecture](../../diagrams/lte-epc-architecture.md)
- [5G Core Architecture](../../diagrams/5g-core-architecture.md)
- [Ims Volte Architecture](../../diagrams/ims-volte-architecture.md)

## Further reading
- [Standards and references](../../references/README.md)
- [Architecture diagrams index](../../diagrams/README.md)
