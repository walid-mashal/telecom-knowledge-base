# Telecom Fundamentals

> Operator models, subscriber identities, SIMs, numbering and commercial terminology.

[Back to the complete README glossary](../../README.md)


## Topics in this category

- [MNO (Mobile Network Operator)](../../README.md#mno-mobile-network-operator)
- [Voucher Card (VC)](../../README.md#voucher-card-vc)
- [Electronic Voucher (EV)](../../README.md#electronic-voucher-ev)
- [Postpaid Virtual Card](../../README.md#postpaid-virtual-card)
- [ICCID (Integrated Circuit Card Identifier)](../../README.md#iccid-integrated-circuit-card-identifier)
- [SIM (Subscriber Identity Module)](../../README.md#sim-subscriber-identity-module)
- [MS (Mobile Station)](../../README.md#ms-mobile-station)
- [MSISDN (Mobile Station International Subscriber Directory Number)](../../README.md#msisdn-mobile-station-international-subscriber-directory-number)
- [On-Net](../../README.md#on-net)
- [Off-Net](../../README.md#off-net)
- [Number Normalization](../../README.md#number-normalization)
- [Denomination](../../README.md#denomination)
- [MSI (Mobile Subscriber Identity)](../../README.md#msi-mobile-subscriber-identity)
- [Country Code vs Mobile Country Code](../../README.md#country-code-vs-mobile-country-code)
- [MNC (Mobile Network Code)](../../README.md#mnc-mobile-network-code)
- [MSIN (Mobile Subscriber Identification Number)](../../README.md#msin-mobile-subscriber-identification-number)
- [MEI (Mobile Equipment Identity)](../../README.md#mei-mobile-equipment-identity)
- [IMEI (International Mobile Equipment Identity)](../../README.md#imei-international-mobile-equipment-identity)
- [MNP (Mobile Number Portability)](../../README.md#mnp-mobile-number-portability)
- [Churn Rate](../../README.md#churn-rate)
- [Enterprise Business Unit (EBU)](../../README.md#enterprise-business-unit-ebu)
- [Consumer Business Unit (CBU)](../../README.md#consumer-business-unit-cbu)
- [SDR (Special Drawing Rights)](../../README.md#sdr-special-drawing-rights)
- [Mobile Terminal (MT)](../../README.md#mobile-terminal-mt)

## Existing glossary explanations


### MNO (Mobile Network Operator)

A Mobile Network Operator (MNO) is a company that provides wireless communication services to users. It owns or controls the infrastructure (e.g., cell towers) and offers services like voice calls, SMS, and mobile internet.  

**Examples:** 
- Afghanistan: ATOMA (formerly MTN), Roshan, Etisalat
- United States: Verizon, AT&T, T-Mobile
- India: Jio, Airtel, Vi (Vodafone Idea)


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
**Example:** `+93-70-123-****`  
- Country Code (CC): +93 → Afghanistan  
- National Destination Code (NDC): 70 → Operator prefix (dialed domestically as `070`)  
- Subscriber Number: 123-****


### On-Net

Communication between users on the same network.
**Example:** ATOMA user to ATOMA user call. Often cheaper or free.


### Off-Net

Communication between different networks.
**Example:** Roshan user to ATOMA user call in Afghanistan. Usually incurs higher charges.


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

A two- or three-digit code that uniquely identifies a mobile network operator within a specific country. It is used in combination with an MCC (Mobile Country Code) to form the PLMN ID and distinguish between carriers in the same country.

Example MNCs:

- **80** → Afghan Telecom (Afghanistan, MCC 412)
- **410** → AT&T (USA, MCC 310)
- **10** → Airtel (India – Delhi & NCR, MCC 404)
- **01** → Telekom / T-Mobile (Germany, MCC 262)


Note: The same MNC can exist in different countries but with different MCCs.


### MSIN (Mobile Subscriber Identification Number)

A unique number assigned to each mobile subscriber by their mobile network operator. It identifies the individual user within that operator’s network. The format and length may vary between operators but typically consists of 9–10 digits.

**Illustrative synthetic MSIN examples (not real subscriber identifiers):**

- 74121****
- 98765****
- 123456****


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


## Additional foundational concepts

### MNO and MVNO operating models
An MNO operates or controls radio access and core-network capabilities and holds the relevant spectrum and regulatory authorizations. A Mobile Virtual Network Operator (MVNO) provides retail mobile services using wholesale access to an MNO's network. MVNO models vary: some own customer-care, SIM, numbering, billing and service platforms; others rely more heavily on the host MNO. The term does not imply one fixed technical architecture.

### Subscriber, equipment and SIM identifiers
Do not treat these identifiers as interchangeable:

| Identifier | Identifies | Typical context |
|---|---|---|
| ICCID | UICC/eUICC card or profile | SIM lifecycle and inventory |
| IMSI | 2G/3G/4G subscription identity | Subscriber identification |
| SUPI | 5G subscription permanent identity | 5G Core |
| SUCI | Concealed form of SUPI | 5G privacy-preserving identity transfer |
| MSISDN | Dialable telephone number | Public numbering and routing |
| IMEI | Mobile equipment | Equipment identity checks |

A subscriber may change device while keeping a subscription, or change SIM/profile while retaining a telephone number. Therefore, these identifiers serve different purposes.

### Numbering and normalization
E.164 is the international public telecommunication numbering plan. A normalized number should be represented consistently for the application context, but normalization rules must account for country-specific national prefixes, numbering-plan changes, number portability and service codes. Do not assume that a mobile prefix permanently identifies the serving operator: number portability and routing databases can change that relationship.

### MNO, MVNO, MNP and roaming
These concepts describe different relationships:
- MNP allows a customer to retain a number when changing provider, subject to national rules.
- Roaming allows a subscriber to use a visited network under commercial and technical arrangements.
- MVNO service uses wholesale network access and is not the same as roaming.


## Further reading
- [Standards and references](../../references/README.md)
- [Architecture diagrams index](../../diagrams/README.md)
