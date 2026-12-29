# Telecom Knowledge Base

> A practical, structured reference to telecommunications terminology, network architecture, services, charging, roaming and operations.

This repository is designed as a readable reference for telecom newcomers, engineers, operations teams, billing/roaming professionals and anyone learning how mobile and fixed communication systems fit together.

**The complete glossary is readable on this page.** The `docs/` directory adds deeper explanations, comparisons and workflows; `diagrams/` contains SVG diagrams.

Please ⭐ the repository if it is useful. Corrections and carefully sourced contributions are welcome; see [CONTRIBUTING.md](CONTRIBUTING.md).

## Contents

1. [Telecom Fundamentals](#1-telecom-fundamentals) — [Detailed guide](docs/fundamentals/README.md)
2. [Radio Access Network](#2-radio-access-network) — [Detailed guide](docs/radio-access-network/README.md)

3. [Core Network](#3-core-network) — [Detailed guide](docs/core-network/README.md)
4. [Voice and Messaging](#4-voice-and-messaging) — [Detailed guide](docs/voice-and-messaging/README.md)
5. [Billing and Charging](#5-billing-and-charging) — [Detailed guide](docs/billing-and-charging/README.md)
6. [Roaming and Interconnect](#6-roaming-and-interconnect) — [Detailed guide](docs/roaming-and-interconnect/README.md)
7. [Value-Added Services](#7-value-added-services) — [Detailed guide](docs/value-added-services/README.md)
8. [Business and Network Operations](#8-business-and-network-operations) — [Detailed guide](docs/business-and-operations/README.md)
9. [Architecture diagrams](diagrams/README.md)
10. [Standards and references](references/README.md)
11. [Contribution guidelines](CONTRIBUTING.md)

## How to use this knowledge base

1. Read the definitions below directly on the repository homepage.

2. Follow a category's **Detailed guide** link for expanded architecture, workflows and additional concepts.

3. Open [the diagrams index](diagrams/README.md) for editable diagrams.

4. Treat vendor-specific labels and implementation details as deployment-dependent unless a standard explicitly defines them.


---

## 1. Telecom Fundamentals

*Operator models, subscriber identities, SIMs, numbering and commercial terminology.*  
[Open the detailed telecom fundamentals guide](docs/fundamentals/README.md)


### MNO (Mobile Network Operator)

A Mobile Network Operator (MNO) is a company that provides wireless communication services to users. It owns or controls the infrastructure (e.g., cell towers) and offers services like voice calls, SMS, and mobile internet.  

Operator brands, ownership and licences can change over time. If adding country-specific examples, verify the current operator name and status against the national regulator or the operator's official website, and include a date for the check.


### Voucher Card (VC)

A prepaid card used to top up mobile account balances for services such as calls, data, and text messages. Common in prepaid mobile plans.


### Electronic Voucher (EV)

A digital code used to pay for services like airtime or data. Delivered via SMS, USSD, or apps. Replaces physical scratch cards.


### Postpaid Virtual Card

A digital payment card issued by a mobile operator for postpaid users. Charges are added to the monthly phone bill.


### ICCID (Integrated Circuit Card Identifier)

An ICCID (Integrated Circuit Card Identifier) is the unique serial number assigned to a physical SIM card or an eSIM profile. It is commonly 19 or 20 digits, although the defined length can vary. The ICCID identifies the SIM/UICC itself and is used for SIM inventory, activation, provisioning, and lifecycle management.

The ICCID is different from the IMSI: the ICCID identifies the SIM card or profile, while the IMSI identifies the mobile subscription used by the network.


### SIM (Subscriber Identity Module)

A SIM (more precisely, a UICC containing a SIM/USIM application) securely stores subscription-related credentials and data used for network authentication. The IMSI/SUPI identifies a subscription in the relevant generation of network; authentication keys are protected within the card/profile. Some SIMs can store limited contacts or messages, but modern phones usually store these on the device or in cloud services.


### MS (Mobile Station)

In GSM terminology, the Mobile Station (MS) consists of the Mobile Equipment (ME) and the SIM. In later 3GPP terminology, User Equipment (UE) is commonly used.


### MSISDN (Mobile Station International Subscriber Directory Number)

A unique phone number assigned to a mobile subscriber in international E.164 format.  
**Illustrative format:** `+93 [national significant number]`  
- Country Code (CC): `+93` → Afghanistan  
- The remaining digits follow Afghanistan's current national numbering plan.  
- Do not assume a mobile prefix identifies the current serving operator: number portability and numbering-plan changes can affect routing and assignment.


### On-Net

Communication between subscribers served by the same operator network. Whether an on-net call is free or discounted depends on the operator's current tariff and offer conditions.


### Off-Net

Communication between subscribers served by different operator networks. Off-net pricing depends on the applicable tariff, interconnect arrangements and customer plan; it is not necessarily more expensive in every offer.


### Number Normalization

Number normalization is the process of converting phone numbers into a standard, consistent format so that they can be processed correctly by telecom systems, regardless of how they were originally entered or dialed.

- **A Number:** Formats caller’s number (e.g., add country code).  
- **B Number:** Formats receiver’s number.

**Example:**  
- Raw A Number: `00937012*****` → Normalized: `+937012*****`  
- Raw B Number: `07012*****` → Normalized: `+937012*****`


### Denomination

Refers to the value of a prepaid recharge or service bundle. It represents fixed amounts like 50, 100, or 500 AFN used for mobile top-ups, data, SMS, or voice packs. Denominations are commonly used in scratch cards, digital recharges, and mobile apps.

Summary: Fixed recharge values like 50, 100, or 500 AFN used for mobile top-ups.


### MSI (Mobile Subscriber Identity)

Mobile Subscriber Identity (MSI) is a general term for an identifier used to distinguish a mobile subscriber within a mobile network. In GSM and related 3GPP systems, the standardized permanent subscriber identity is the IMSI (International Mobile Subscriber Identity), which is stored on the SIM/USIM and includes the Mobile Country Code (MCC), Mobile Network Code (MNC), and Mobile Subscriber Identification Number (MSIN).

The abbreviation MSI is not used consistently across all specifications and vendors. When referring to a specific GSM/UMTS subscriber identity, IMSI is the precise standardized term.


### Country Code vs Mobile Country Code

The Country Code (like +93 or 0093) is used for making international phone calls to a specific country. For example, when dialing a number in Afghanistan from another country, you'd start with +93.
The Mobile Country Code (MCC) is used internally by mobile networks to identify the country of a mobile subscriber. For Afghanistan, the MCC is 412. It's part of the IMSI (International Mobile Subscriber Identity) stored on the SIM card and used by the network during registration and authentication.

- **Country Code:** Used for dialing (e.g., +93 for Afghanistan, +1 for the United States, +91 for India).  
- **MCC (Mobile Country Code):** Used by networks to identify country (e.g., 412 for Afghanistan, 310 for United States, 404 for India).


### MNC (Mobile Network Code)

A two or three-digit code that uniquely identifies a mobile network operator within a specific country. It is used in combination with MCC to distinguish between different carriers operating in the same country.

An MNC must always be interpreted together with its MCC. The same numeric MNC value can be assigned in multiple countries, so an MNC by itself is not globally unique. Operator assignments can change; consult the current national numbering authority or authoritative allocation data before publishing country/operator examples.


### MSIN (Mobile Subscriber Identification Number)

A unique number assigned to each mobile subscriber by their mobile network operator. It identifies the individual user within that operator’s network. The format and length may vary between operators but typically consists of 9–10 digits.

MSIN length and allocation are defined within the applicable IMSI numbering plan. Use synthetic, clearly labelled examples in documentation; never publish real subscriber identifiers.


### MEI (Mobile Equipment Identity)

Mobile Equipment Identity (MEI) is a generic equipment-identity concept/field used in mobile-network procedures. Depending on the procedure and system, equipment identity information can include an IMEI or IMEISV (IMEI Software Version). MEI identifies equipment, not the subscriber subscription.

MEI identifies the equipment, not the subscriber or SIM. It is therefore different from IMSI, which identifies the mobile subscription.


### IMEI (International Mobile Equipment Identity)

The IMEI is an equipment identifier normally represented as 15 digits (including the check digit). Networks may use it for equipment-identity checks and device control. An EIR can store equipment-status information; an IMEI is not a subscriber identity and does not, by itself, provide consumer location tracking.


### MNP (Mobile Number Portability)

Mobile number portability enables mobile phone users to retain a mobile telephone number when changing the mobile network operator.


### Churn Rate

The percentage of customers who stop using the service within a given period.


### Enterprise Business Unit (EBU)

The Enterprise Business Unit (EBU) is a division within a telecom company that serves enterprise and business clients, focusing on B2B revenue through voice, data, and ICT solutions tailored for organizations and government entities.


### Consumer Business Unit (CBU)

The Consumer Business Unit (CBU) is the division of a telecom company that focuses on retail customers (individual subscribers) who use mobile phones, home internet, and other personal communication services.


### SDR (Special Drawing Rights)

Special Drawing Rights (SDRs) are an international reserve asset created by the International Monetary Fund (IMF), not a currency. Some telecom regulations, licences or commercial agreements may express fees or settlement amounts in SDRs; this is jurisdiction- and contract-dependent, not a universal telecom billing practice. The SDR valuation is based on a basket of five currencies and its exchange value changes over time. Avoid hard-coding a USD conversion.


### Mobile Terminal (MT)

A Mobile Terminal (MT) is a user equipment in a mobile telecommunications system, such as a mobile phone, smartphone, 
or any device capable of wireless communication. Its primary function is to transmit and receive signals over a wireless 
access network.


[More telecom fundamentals concepts and diagrams](docs/fundamentals/README.md)


---

## 2. Radio Access Network

*GSM through 5G radio technologies, access nodes and radio control.*  
[Open the detailed radio access network guide](docs/radio-access-network/README.md)


### 2G Networks

2G was the first digital generation of mobile networks, replacing analog systems. It introduced GSM, enabled encrypted voice calls, and brought text messaging to users. It also improved call quality, used radio spectrum (the range of frequencies used for wireless communication) more efficiently, and laid the foundation for 3G, 4G, and 5G Networks.


### 2.5G Networks / GPRS (General Packet Radio Service)

GPRS, also called 2.5G, is a mobile data standard built on 2G networks. It enabled packet-based data transfers at speeds around 56 to 114 Kbps. GPRS is a packet-switched enhancement to GSM (2G). UMTS/3G networks use their own packet-core architecture, although interworking and shared services are possible. GPRS enabled early mobile data services such as:

- MMS (picture messaging)  
- Web browsing  
- Email  
- Basic apps (e.g., weather, news)

![GPRS (2.5G)](diagrams/gsm-gprs-architecture.svg)

### 3G Networks / UMTS (Universal Mobile Telecommunications System)

UMTS, known as 3G, brought faster internet and improved voice quality. It enabled:

- Better web browsing  
- Video calling  
- Music/video streaming  
- Support for more advanced mobile apps (e.g., Facebook, YouTube)  

Speeds were typically up to 384 Kbps, and up to 42 Mbps with later upgrades (like HSPA+).

![UMTS (3G)](diagrams/umts-architecture.svg)

### 4G Networks / LTE (Long-Term Evolution)

LTE is the 3GPP radio-access technology used in 4G mobile broadband deployments. In everyday usage it is commonly called 4G; the formal ITU IMT-Advanced requirements distinguish LTE-Advanced from early LTE releases. It delivers high-speed internet to smartphones, tablets, and other mobile devices.

LTE supports:

- HD video streaming  
- Online gaming  
- Smooth app usage  
- VoIP (e.g., WhatsApp, FaceTime)  

Typical speeds can reach 100+ Mbps, with some versions offering even more. LTE powers modern smartphone use including Netflix, cloud apps, social media, and more.

![LTE EPC (4G)](diagrams/lte-epc-architecture.svg)

### 5G Networks

5G is the fifth generation of mobile network technology. Its capabilities depend on spectrum, deployment, device, load and radio conditions. Peak-rate and latency figures are scenario-specific targets, not guarantees of typical user experience. Deployments may use Non-Standalone (NSA) architecture anchored in LTE/EPC or Standalone (SA) architecture using the 5G Core.

5G benefits applications that require high reliability and speed, such as:

- Self-driving cars  
- Advanced cloud gaming  
- Live-streaming media  
- Smart cities and IoT


### RAT (Radio Access Technology)

RAT is the technology used for wireless communication between a device and a network. It defines how data and voice are transmitted over the air. Common RATs include 2G, 3G, 4G, and 5G. Modern networks often support multiple RATs simultaneously (multi-RAT), allowing devices to switch or hand over between technologies based on coverage and network conditions.


### HSPA+ (Evolved High-Speed Packet Access)

HSPA+ is an enhanced 3G (3.5G/3.75G) mobile broadband technology that offers faster data speeds (up to 42 Mbps download, 11.5 Mbps upload) and lower latency compared to standard 3G.

HSPA+ is backward compatible with older UMTS/3G networks and was widely used before LTE/4G became common.


### Base Station

A base station is a fixed communication location that enables wireless communication between a network and mobile devices. It sends and receives radio signals to/from mobile phones or other wireless devices. It consists of antennas, transceivers, power supplies, and baseband units.

Examples: Cell towers in mobile phone networks (e.g., 4G, 5G).


### Base Station Controller (BSC)

A Base Station Controller (BSC) is a key component of the 2G GSM radio access network. It controls one or more Base Transceiver Stations (BTSs) within a geographic area and manages radio resources, channel allocation, and handovers between cells under its control. The BSC also provides the connection between the BTSs and the mobile switching/core network.


### BTS (Base Transceiver Station)

BTS is a key component in 2G mobile telecom networks, responsible for handling wireless communication between mobile devices and the network. 

It transmits and receives signals within a specific area (cell) and manages multiple calls or data sessions. BTS connects mobile devices to the broader telecom infrastructure, enabling communication.

Summary: Handles wireless communication between devices and the network.


### Node B

Node B is the 3G counterpart of the BTS in 2G networks. It manages radio communication with mobile devices, transmitting and receiving signals within a cell. 

Unlike BTS, Node B connects to an RNC (Radio Network Controller) and supports higher data rates and advanced 3G services like mobile internet and video calls.


### eNodeB

eNodeB (Evolved Node B) is the 4G LTE equivalent of Node B (3G) and BTS (2G). eNodeB is the 4G base station that replaces both Node B and its controller (RNC), enabling high-speed LTE communication with simpler, faster architecture.


### gNodeB

A gNodeB (Next Generation Node B) is a 5G NR base station that provides radio access to user equipment. In Standalone (SA) deployments, it connects to the 5G Core. In Non-Standalone (NSA) deployments, it works with an LTE eNodeB and the EPC under the applicable dual-connectivity architecture.


### RNC (Radio Network Controller)

RNC manages multiple 3G Node Bs, controlling radio resources, handovers between cells, performs load balancing, and mobility. It connects Node Bs to the core network and ensures smooth communication in 3G networks.


### CDMA (Code Division Multiple Access)

CDMA is a wireless communication technology used in mobile networks. It allows multiple users to share the same frequency channel by assigning each call a unique code. This makes communication more efficient and secure compared to older technologies like GSM. CDMA was widely used in 2G and 3G networks, especially in North America and some parts of Asia, before LTE and 5G became dominant.

Summary: Wireless tech allowing multiple users on one frequency via unique codes.


### GSM (Global System for Mobile Communications)

GSM is a standard for mobile networks that enables voice and data communication. It uses digital cellular technology with SIM cards for authentication and operates on multiple frequency bands. GSM supports features like SMS, international roaming, and secure encryption for calls.

Summary: Mobile network standard using SIM cards, supporting SMS, roaming, and encryption.


[More radio access network concepts and diagrams](docs/radio-access-network/README.md)


---

## 3. Core Network

*Circuit/packet cores, EPC, 5G Core, IMS and subscriber/service functions.*  
[Open the detailed core network guide](docs/core-network/README.md)


### IMSI (International Mobile Subscriber Identity)

IMSI is a unique number stored on your SIM card that mobile networks use to identify and authenticate you.

**Illustrative structure:** `MCC + MNC + MSIN`  
- MCC: identifies the country or numbering jurisdiction.
- MNC: identifies a mobile network within the MCC.
- MSIN: identifies the subscription within that operator's numbering space.

The total IMSI length and the MNC's two- or three-digit length depend on the assigned numbering plan. Avoid publishing real subscriber IMSIs.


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

![5G Core](diagrams/5g-core-architecture.svg)

[More core network concepts and diagrams](docs/core-network/README.md)


---

## 4. Voice and Messaging

*SMS, messaging gateways, SIP, VoIP, VoLTE, PSTN and enterprise voice.*  
[Open the detailed voice and messaging guide](docs/voice-and-messaging/README.md)


### Short Message Service (SMS)

SMS stands for Short Message Service, the standard text messaging service used in mobile networks. Each SMS can carry up to 160 characters (using GSM 7-bit encoding) or fewer characters if using other encodings like UCS-2 (for non-Latin scripts).


### SMPP (Short Message Peer-to-Peer)

Short Message Peer-to-Peer (SMPP) is a protocol used to exchange SMS messages and related information between external applications and SMS service centers or SMS gateways. It is commonly used by messaging providers, enterprises, and application platforms to submit outbound messages, receive inbound messages, and obtain delivery status reports.

SMPP is an application-to-network messaging interface; it is not the same thing as SMS itself or the SMSC that stores and forwards messages.

![SMS and SMPP](diagrams/sms-smpp-flow.svg)

### Short Message Service Center (SMSC)

SMSC is a vital network component that stores, forwards, and redirects all SMS (Short Message Service) messages between mobile phones and the network. It acts as a central hub, ensuring messages reach their intended recipients, even if they are not immediately available.


### Multimedia Messaging Service Center (MMSC)

A Multimedia Messaging Service Center (MMSC) is the network component responsible for handling Multimedia Messaging Service (MMS) messages. It receives, stores, processes, and forwards messages that may contain text, images, audio, or video. The MMSC works with mobile networks and messaging gateways to deliver multimedia messages to recipients, including when immediate delivery is not possible.


### Multimedia Messaging Service (MMS)

MMS is an extension of SMS that allows sending multimedia content such as pictures, audio, video clips, and longer text.


### Value Added Services (VAS)

Non-core telecom services like mobile internet, entertainment (TV, games), financial services, and custom features like voicemail or ringback tones. These services enhance the basic offering and provide additional revenue for telecom operators. 

Summary: Non-core services like internet, games, financial services, voicemail, ringback tones.


### Short Code

A short code is a 3–6 digit number used for SMS/MMS services by businesses and organizations. It is commonly used for marketing, authentication (OTP), alerts, and customer support.

Short codes can be dedicated, shared, vanity, or random and are widely used for promotions, notifications, and emergency services.

Summary: A 3–6 digit number for SMS/MMS services, used for OTPs, alerts, marketing, support.


### CRBT (Caller Ring Back Tone)

CRBT is a telecom service that lets users set a custom tone (like a song or message) that callers hear while waiting for the call to be answered.

Key Points:
- Replaces the default ringtone with music, voice, etc.
- Activated via USSD, IVR, app, or SMS.

Summary: Custom tone (song/message) heard by caller while waiting. Can be activated via USSD, IVR, app, or SMS.


### SIP (Session Initiation Protocol)

Session Initiation Protocol (SIP) is a signalling protocol used to establish, modify, and terminate real-time communication sessions, including voice and video calls. SIP handles session control—such as registration, call setup, routing, and termination—while the actual media is commonly carried using protocols such as RTP.

SIP is widely used in VoIP systems and is a central signalling protocol in the IMS architecture, including VoLTE.

![VoIP SIP Call Flow](diagrams/voip-sip-call-flow.svg)

### VoIP (Voice over Internet Protocol)

VoIP allows voice and multimedia communication over IP networks (like the internet) instead of traditional phone lines. It is cost-effective, flexible, and supports services like voice calls, video calls, and messaging on various devices.

Examples: WhatsApp, Zoom, Microsoft Teams.


### VoLTE (Voice over LTE)

Voice over LTE (VoLTE) is a technology that carries voice calls over an operator's 4G LTE packet network using the IP Multimedia Subsystem (IMS). Unlike traditional circuit-switched voice, VoLTE uses IP connectivity and IMS-based call control, commonly using SIP signalling.

VoLTE can provide faster call setup, high-definition voice (where supported), and simultaneous voice and LTE data services. Both the device and the operator network must support VoLTE for the service to work.

![IMS and VoLTE](diagrams/ims-volte-architecture.svg)

### IVR (Interactive Voice Response)

IVR is a system that lets callers interact with automated voice menus using keypad input or speech. It’s used to route calls, provide information, or handle tasks like checking balances or recharging accounts without human agents.


### PSTN (Public Switched Telephone Network)

The Public Switched Telephone Network (PSTN) is the traditional circuit-switched telephone network used to provide fixed-line voice communication. It consists of telephone exchanges, transmission links, and access networks that establish voice paths between callers.

Mobile operators connect their networks to the PSTN through switching and gateway systems so mobile subscribers can call fixed-line numbers and receive calls from them.


### PBX (Private Branch Exchange)

PBX is a private telephone network used by businesses for internal and external communication. It manages call routing, voicemail, conferencing, and integrations. PBX can be traditional (landlines), IP-based (VoIP), or cloud-hosted for more flexibility.

Summary: Private telephone network within organizations. Can be landline-based, VoIP, or cloud-hosted.


### Unified Communications (UC)

Integrates voice, video, messaging, email, and collaboration into one platform.


### E1

E1 is a European telecommunications standard that uses a dedicated physical/virtual line to carry multiple voice calls or data streams between network devices. It provides a total data rate of 2.048 Mbps and is commonly used in telecom and enterprise networks.


### T1

T1 is a North American telecommunications standard that uses a dedicated physical or virtual TDM connection to link phone systems and data networks. It provides a total data rate of 1.544 Mbps and was primarily used in the U.S. and Canada (with a similar 1.544 Mbps variant, J1, used in Japan) before being largely replaced by IP and fiber transport.


### CPaaS (Communications Platform as a Service)

CPaaS refers to cloud-based platforms that use APIs to let businesses integrate real-time communication features like voice, SMS, and video into their own applications. Popular CPaaS providers include Twilio, Vonage (Nexmo), and Sinch.


### Trunk

A trunk is a physical or logical communication link that carries multiple voice or data channels between switching centers (such as exchanges, PBXs, or MSCs in mobile networks). Trunks aggregate traffic instead of connecting individual users directly.


### Trunk Group

A trunk group is a set of trunks bundled together to handle large volumes of calls between two points (for example, between two exchanges or a PBX and the PSTN). The network can route calls over any available trunk in the group, improving capacity, efficiency, and redundancy.


[More voice and messaging concepts and diagrams](docs/voice-and-messaging/README.md)


---

## 5. Billing and Charging

*Usage records, rating, online charging, vouchers and reconciliation.*  
[Open the detailed billing and charging guide](docs/billing-and-charging/README.md)


### EVD (Electronic Voucher Distribution)

EVD is a system for digitally selling mobile airtime, data, and services without physical scratch cards. Retailers use a digital platform (like a POS, app, or web portal) to top up customer accounts in real time. It reduces costs, improves security, and enables real-time tracking of sales and inventory.

Summary: Digital platform for topping up mobile balances. Replaces scratch cards. Enables real-time recharge, security, and tracking.


### CDR (Call Detail Record)

A CDR logs voice call or SMS details such as caller, receiver, duration, time, and call status.
CDR is used for: Billing, call tracking, and analytics.


### Rated CDR

Rated CDR is a type of Call Detail Record (CDR) that has been processed by a rating engine and contains the charges calculated for a specific communication event. Rated CDR contains billing information such as call costs, rates, taxes, and is used for billing and financial purposes.


### XDR (eXtended Detail Record)

An XDR records data and multimedia usage (e.g., internet, video streaming), offering more detail than a CDR.
XDR is used for billing complex services and data analytics.


### EDR (Event Detail Record)

An EDR logs any network events, such as logins, SMS, handovers, or policy changes.
EDR is used for: Network monitoring, security, and service assurance.


### Billing Pulse

Billing Pulse refers to a fixed time unit (e.g., 60 seconds) used to calculate charges for telecom services such as voice calls. Users are billed in increments of this unit, regardless of whether the entire duration is used. 

Example: For a 60-second pulse rate, a 61-second call would be billed as 2 pulses.

Most common billing pulse durations are 1 second, 30 seconds, and 60 seconds.


### VOMS (Voucher Management System)

VOMS is a backend system used by telecom operators to create, manage, distribute, and validate prepaid recharge vouchers.

Key Points:
- Manages top-up PIN codes or electronic vouchers
- Tracks voucher activation and usage
- Integrates with: USSD/SMS systems, Retailer/dealer apps, Charging systems (like IN or OCS)
- Helps prevent fraud and supports audit/logging


### OCS (Online Charging System)

OCS is a real-time billing system used by telecom operators to charge customers instantly as they use services like voice calls, mobile data, SMS, roaming, and value-added services.

Summary: Real-time billing system for charging services as they are used.

![Online Charging System (OCS)](diagrams/ocs-charging-flow.svg)

### Reconciliation Types

- **VOMS vs IN:** VOMS manages recharges; IN handles real-time charging. Reconciliation ensures recharge data matches between both systems to prevent revenue loss.  
- **EVD vs IN:** EVD manages electronic recharges; IN handles balance deductions. Reconciliation ensures all EVD top-ups reflect accurately in IN to avoid discrepancies.


[More billing and charging concepts and diagrams](docs/billing-and-charging/README.md)


---

## 6. Roaming and Interconnect

*Roaming roles, TAP/RAP, interconnect records and international gateways.*  
[Open the detailed roaming and interconnect guide](docs/roaming-and-interconnect/README.md)


### IGW (International Gateway)

IGW is an exchange/switch that connects a local operator’s network to international carriers for voice, SMS, and data traffic.


### Interconnect DRs (Detailed Records)

Interconnect DRs are records generated for calls, messages, or data sessions that occur between different operator networks. They track usage details like duration, time, type of service, and destination to facilitate billing and revenue sharing between operators.

Key Points:

- Used for settlement and inter-operator charges.
- Ensure accuracy for costing and revenue assurance.
- Include fields like originating/terminating operator, timestamps, and usage metrics.

Summary: Usage records for inter-operator communication. Used for billing, reconciliation, and revenue assurance.


### Inbound Roamer (Inroamer)

An inbound roamer refers to a foreign subscriber who accesses and uses services on a local network while visiting from another country or operator.
In other words, the subscriber’s home network is abroad, but they temporarily connect to the local operator’s network through international roaming agreements.

**Example:** A Vodafone (Germany) subscriber utilizing network services on Airtel (India) while in India.


### Outbound Roamer (Outroamer)

An outbound roamer refers to a local subscriber who accesses and uses services on a foreign network while traveling outside their home country.
In this case, the subscriber’s home network is local, but they temporarily connect to a foreign operator’s network through roaming partnerships.

**Example:** An Airtel (India) subscriber utilizing network services on Vodafone (Germany) while in Germany.


### MSRN (Mobile Station Roaming Number)

MSRN is a temporary telephone number assigned to a mobile station which roams into another numbering area (usually another country).


### TAP (Transferred Account Procedure) Files

TAP files are standardized data files used between mobile operators for international roaming billing.
When you use your phone abroad, your visited network records your usage (calls, SMS, data). This data is packaged into a TAP file and sent to your home network for billing and settlement.

![Roaming TAP Flow](diagrams/roaming-tap-flow.svg)

### RAP (Returned Account Procedure) Files

RAP files are used to dispute or correct TAP files. If the home network detects an error in a TAP file (e.g., wrong duration, duplicated record), it creates a RAP file and sends it back to the visited network.


### SIM boxing

SIM boxing is a telecom fraud that uses VoIP and SIM boxes to reroute international calls as local ones.
International calls are carried over the internet to a local SIM box, which uses local SIM cards to terminate them as normal mobile calls.
This bypasses legal international gateways and termination fees, causing major revenue losses for telecom operators.
It also enables other frauds such as caller ID spoofing and phishing.

Example:

A person in the UK dials a phone number that looks like a local Afghanistan number (but is actually owned by a VoIP provider).
The call is routed via the telecom network to the VoIP provider, then sent over the internet to a SIM box in Afghanistan.
The SIM box uses a local Afghan SIM card to place the call to the receiver.
The receiver sees a local number, unaware that the call originated from the UK.


[More roaming and interconnect concepts and diagrams](docs/roaming-and-interconnect/README.md)


---

## 7. Value-Added Services

*VAS, eSIM, CPaaS and connectivity services.*  
[Open the detailed value-added services guide](docs/value-added-services/README.md)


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


[More value-added services concepts and diagrams](docs/value-added-services/README.md)


---

## 8. Business and Network Operations

*OSS/BSS, CRM, NOC, operational KPIs and service management.*  
[Open the detailed business and network operations guide](docs/business-and-operations/README.md)


### NOC (Network Operation Center)

A Network Operations Center (NOC) is a team and/or facility responsible for monitoring network health, responding to incidents, coordinating restoration and tracking operational performance. The preferred expansion is Network Operations Center.


### CRM (Customer Relationship Management)

CRM helps operators manage customer interactions, track data, and improve services. It handles sales, marketing, support, and billing, enabling personalized offers, support tracking, and better customer satisfaction. CRM systems also integrate with billing to monitor usage and charges.

Summary: Tracks customer interactions, billing, and support. Improves retention and satisfaction.

![OSS/BSS Overview](diagrams/oss-bss-overview.svg)

[More business and network operations concepts and diagrams](docs/business-and-operations/README.md)


---

## Technical references

The detailed guides cite standards and authoritative industry material where practical. Start with [the references index](references/README.md). Standards evolve; check the cited edition and release before using a detail for engineering, procurement or regulatory decisions.


## Disclaimer

This repository is an educational reference, not a substitute for current 3GPP/ITU/ETSI/GSMA specifications, national regulation, operator engineering documentation or contractual terms. Some abbreviations and platform names are used differently by vendors and operators. Where that is the case, the guides identify the term as context-dependent.
