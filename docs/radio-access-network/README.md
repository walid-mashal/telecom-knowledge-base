# Radio Access Network

> GSM through 5G radio technologies, access nodes and radio control.

[Back to the complete README glossary](../../README.md)


## Topics in this category

- [2G Networks](../../README.md#2g-networks)
- [2.5G Networks / GPRS (General Packet Radio Service)](../../README.md#25g-networks--gprs-general-packet-radio-service)
- [3G Networks / UMTS (Universal Mobile Telecommunications System)](../../README.md#3g-networks-umts-universal-mobile-telecommunications-system)
- [4G Networks / LTE (Long-Term Evolution)](../../README.md#4g-networks-lte-long-term-evolution)
- [5G Networks](../../README.md#5g-networks)
- [RAT (Radio Access Technology)](../../README.md#rat-radio-access-technology)
- [HSPA+ (Evolved High-Speed Packet Access)](../../README.md#hspa-evolved-high-speed-packet-access)
- [Base Station](../../README.md#base-station)
- [Base Station Controller (BSC)](../../README.md#base-station-controller-bsc)
- [BTS (Base Transceiver Station)](../../README.md#bts-base-transceiver-station)
- [Node B](../../README.md#node-b)
- [eNodeB](../../README.md#enodeb)
- [gNodeB](../../README.md#gnodeb)
- [RNC (Radio Network Controller)](../../README.md#rnc-radio-network-controller)
- [CDMA (Code Division Multiple Access)](../../README.md#cdma-code-division-multiple-access)
- [GSM (Global System for Mobile Communications)](../../README.md#gsm-global-system-for-mobile-communications)

## Existing glossary explanations


### 2G Networks

2G was the first digital generation of mobile networks, replacing analog systems. It introduced GSM, enabled encrypted voice calls, and brought text messaging to users. It also improved call quality, used radio spectrum (the range of frequencies used for wireless communication) more efficiently, and laid the foundation for 3G, 4G, and 5G Networks.


### 2.5G Networks / GPRS (General Packet Radio Service)

GPRS, also called 2.5G, is a mobile data standard built on 2G networks. It enabled packet-based data transfers at speeds around 56 to 114 Kbps. GPRS is a packet-switched enhancement to GSM (2G). UMTS/3G networks use their own packet-core architecture, although interworking and shared services are possible. GPRS enabled early mobile data services such as:

- MMS (picture messaging)  
- Web browsing  
- Email  
- Basic apps (e.g., weather, news)


### 3G Networks / UMTS (Universal Mobile Telecommunications System)

UMTS, known as 3G, brought faster internet and improved voice quality. It enabled:

- Better web browsing  
- Video calling  
- Music/video streaming  
- Support for more advanced mobile apps (e.g., Facebook, YouTube)  

Speeds were typically up to 384 Kbps, and up to 42 Mbps with later upgrades (like HSPA+).


### 4G Networks / LTE (Long-Term Evolution)

LTE is the 3GPP radio-access technology used in 4G mobile broadband deployments. In everyday usage it is commonly called 4G; the formal ITU IMT-Advanced requirements distinguish LTE-Advanced from early LTE releases. It delivers high-speed internet to smartphones, tablets, and other mobile devices.

LTE supports:

- HD video streaming  
- Online gaming  
- Smooth app usage  
- VoIP (e.g., WhatsApp, FaceTime)  

Typical speeds can reach 100+ Mbps, with some versions offering even more. LTE powers modern smartphone use including Netflix, cloud apps, social media, and more.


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


## Additional radio-access concepts

### LTE radio access and 4G terminology
LTE radio access uses the E-UTRAN architecture. The eNodeB provides radio functions and connects to the EPC. LTE removes the separate RNC found in UMTS radio access and places many radio-resource functions in the eNodeB. LTE-Advanced adds capabilities such as carrier aggregation and enhanced MIMO; actual performance depends on deployment.

### 5G NR and deployment modes
5G New Radio (NR) is the 5G radio-access technology. Common deployment modes include:
- **NSA (Non-Standalone):** NR radio is deployed with an LTE/EPC anchor in common Option 3-family deployments.
- **SA (Standalone):** NR connects to the 5G Core using the 5GC architecture.
- **DSS (Dynamic Spectrum Sharing):** compatible LTE and NR deployments can share spectrum resources under supported configurations.

These are architecture/deployment terms, not speed tiers. A 5G icon on a handset does not by itself establish whether the network is NSA or SA.

### Radio concepts worth adding
- **Cell:** a coverage area served by a radio sector/carrier configuration.
- **Handover:** transfer of an active connection between cells or radio nodes.
- **RAN sharing:** sharing selected radio or network infrastructure between operators under an agreement.
- **MIMO:** use of multiple transmit/receive antenna paths to improve capacity, coverage or reliability.
- **Carrier aggregation:** combining component carriers to increase available bandwidth.
- **Small cell:** a lower-power radio access node used to add capacity or coverage.
- **SON:** Self-Organizing Network functions that automate selected configuration and optimization tasks.


## Related architecture diagrams

- [Gsm Gprs Architecture](../../diagrams/gsm-gprs-architecture.md)
- [Umts Architecture](../../diagrams/umts-architecture.md)
- [Lte Epc Architecture](../../diagrams/lte-epc-architecture.md)
- [5G Core Architecture](../../diagrams/5g-core-architecture.md)

## Further reading
- [Standards and references](../../references/README.md)
- [Architecture diagrams index](../../diagrams/README.md)
