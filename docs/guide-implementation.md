<img src="docs/media/image1.png"
style="width:3.42917in;height:0.85278in" />

|                          |
|:------------------------:|
|    **PNCP PROTOCOL**     |
| **Implementation Guide** |
|                          |
|                          |
|          GIREVE          |
|      version 1.2.0       |
|        28/04/2026        |

# Table of Contents

1 Introduction 5

1.1 Aims 5

1.2 Intended Audience 5

1.3 Prerequisites 5

1.4 Document layout 5

1.5 Definitions and Abbreviations 6

2 Technical implementation guidelines 9

2.1 PNCP principles 9

2.2 PNCP Module pattern 9

2.3 URLs 9

2.4 Concepts derived from the OCPI protocol. 10

2.4.1 Headers “X-Request-ID” and “X-Correlation-ID” 10

2.4.2 Response format 10

2.4.3 Status codes returned. 10

2.4.4 Pagination 10

2.5 Gireve Trust Platform environments 11

2.5.1 Preproduction environment 11

2.5.2 Production environment 11

2.6 Communication partner and operator 11

2.6.1 Communication partner 11

2.6.2 Operator 12

2.7 Security 12

2.7.1 Communication encryption via TLS 12

2.7.2 IP Filtering 13

2.7.3 Gireve’s web application firewall 13

2.7.4 PKI security 13

2.8 Client authentication 13

2.8.1 Partner authentication via OAUTH2 tokens 13

2.8.2 Operator identification via PNCP headers 14

3 Functional implementation guidelines 15

3.1 PNCP services by roles and actors. 15

3.2 PNCP services permissions in Gireve Trust Platform. 15

3.3 PKI services guidelines 15

3.3.1 Certificates profiles: definition and usage 15

3.3.2 Leaf certificate enrolment and obtention of linked SubCAs 17

3.3.3 Renewal of a leaf certificate 19

3.3.4 Revocation of a leaf certificate 19

3.3.5 Certificate consultation services 20

3.4 RCP services guidelines 20

3.4.1 Making a root certificate available in the Gireve RCP 20

3.4.2 Retrieving root certificates from the Gireve RCP 21

3.4.3 Being notified that a root certificate has been added or removed
from Gireve RCP. 21

3.5 Notification services guidelines 22

3.5.1 How does it work? 22

3.5.2 Webhook management 22

3.5.3 List of events triggering webhooks 23

3.5.4 How to secure your webhook endpoints? 23

3.6 CPO services guidelines 24

3.6.1 Installation of all necessary certificates in the charging point
24

3.6.2 SECC certificate lifecycle management 25

3.6.3 Install the contract certificate in the vehicle. 25

3.6.4 Consultation of enrolled SECC certificate 28

3.6.5 Metadata usage for CPOs 28

3.7 eMSP services guidelines 29

3.7.1 Creation of a contract certificate and making it available in CCP
for installation in EV. 29

3.7.2 Contract certificate renewal 31

3.7.3 Contract certificate expiration notification 32

3.7.4 Contract certificate revocation and removal from CCP 32

3.7.5 Making the eMSP Root certificate available in an RCP. 34

3.7.6 Retrieve an OEM PC from a PCID 34

3.7.7 Check an OEM PC from a PCID 34

3.7.8 Retrieve OEM Root Certificate in Gireve RCP 35

3.7.9 Be notified if SCCB is removed or retrieved from Gireve CCP 35

3.7.10 Manage roaming authentication workflow with eMAIds. 35

3.7.11 Consultation of enrolled Contract Certificate 36

3.7.12 Metadata usage for eMSPs 36

3.8 OEM services guidelines 36

3.8.1 Installation of all necessary certificates in the EV 36

3.8.2 PC certificate lifecyle management 38

3.8.3 Provision and administration of PCs in Gireve pools 39

3.8.4 Make an OEM Root available in Gireve RCP. 41

3.8.5 Be notified if SCCB linked to OEM’s PC is added or removed from
Gireve CCP. 41

3.8.6 Consultation of enrolled Contract Certificate 41

4 APPENDIX 1: About PKI and digital certificates. 42

4.1.1 What is a digital certificate? 42

4.1.2 How do we make them? 43

4.1.3 The concept of certificate chain 43

4.1.4 Explanation about certificate chain validation 44

4.1.5 About certificate revocation 45

4.1.6 About certificate renewal 45

5 APPENDIX 2: ISO-15118-2 and Plug & Charge environment. 46

5.1 Global overview 46

5.1.1 ISO-15118 and the data link between electric vehicle and charging
station. 46

5.1.2 Plug & Charge feature. 47

5.1.3 ISO-15118 and Plug & Charge ecosystem. 47

5.1.4 ISO-15118 Certificates – Summary 48

5.2 Roles and actors 48

5.3 Main Use-cases 50

5.3.1 The OEM/Car-maker produces an ISO-15118-ready vehicle 50

5.3.2 The EV-User subscribes to an eMSP 51

5.3.3 The EV-User activates the Plug&Charge feature in its eMSP
subscription, for its vehicle 51

5.3.4 The OEM/Car-maker installs the Contract certificate in the vehicle
52

5.3.5 The EV-User plugs its ISO-15118-ready vehicle on an
ISO-15118-ready charging point. 53

5.3.6 The CPO prepares an ISO-15118-ready Charging Station 54

Document versions

| **Version** | **Description** | **Date** |
|----|----|----|
| **1.0.0** | Document initialization | 07/08/2023 |
| **1.0.1** | End of internal review | 14/11/2023 |
| **1.0.2** | Finalisation of first version | 01/12/2023 |
| **1.1.0** | Addition of event Notifications + controls on EMAID and PCID | 24/02/2025 |
| **1.2.0** | Enrolled certs consultation, metadata search, and expiry notifications | 28/04/2026 |

# Introduction

Gireve “Trust platform” is a Plug and Charge ecosystem that facilitates
the deployment of ISO 15-118 and Plug and Charge as it enables the
actors of the ISO-15118 protocol value chain to generate and manage
certificates. It simplifies the experience of all EV market players,
guaranteeing them the highest level of security as it combines a 10-year
experience as first European roaming network with the cybersecurity
expertise of our technical expert Thales.

The Plug aNd Charge Protocol (PNCP) by Gireve is an open protocol that
describes the communication rules enabling data transfer and service
consumption between an operator's software platform and the platform of
a PKI ecosystem service provider. PNCP covers all Plug and Charge
related services (PKI services, V2G Root CA, Certificate Provisioning
Service and Pool services).

Gireve “Trust platform” is accessible using PNCP.

## Aims

This document is intended to be a guide to the implementation of the
PNCP protocol, with its main use cases as well as its specific
implementation within the Gireve Trust platform.

## Intended Audience

This document is intended for technical teams (system administrators,
developers, project manager etc.) of systems connected or to be
connected to the Gireve’s Trust Platform.

## Prerequisites 

To be able to follow the indications and suggestions given in this
implementation guide, it is necessary to have a correct understanding
of:

1.  PKI and digital certificates

2.  The basic principles of the ISO-15118-2 standard

Appendices 1 and 2 at the end of this document will cover the essential
information you need to know on these two points.

Knowledge of the OCPI protocol is useful but not essential (OCPI
documentation is available on this link: https://github.com/ocpi/ocpi )

## Document layout

This document is in two parts. The first part is technical, describing
security, platform authentication and identification mechanisms, as well
as other parameters to be considered when establishing HTTP calls to
Gireve’s Trust platform. The second part is functional, describing the
different workflows and services to be implemented by each actor using
the platform. It also describes the specific rules applied to each of
the services presented by Gireve.

## Definitions and Abbreviations

<table>
<colgroup>
<col style="width: 19%" />
<col style="width: 60%" />
<col style="width: 20%" />
</colgroup>
<thead>
<tr>
<th style="text-align: center;"><strong>Term</strong></th>
<th style="text-align: center;"><strong>Definition</strong></th>
<th style="text-align: center;"><strong>Synonym</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>OEM</strong></td>
<td><p>OEM stands for “Original Equipment Manufacturer” which is an
ambiguous term.</p>
<p>In the context of this document, it represents the EV Maker, and thus
the actor that designs (engineering) and produces (plant) the EV. This
actor is supposed to be able to define the configuration of the vehicle
when released from the factory, and to manage the communication link
from and to the vehicle.</p></td>
<td>Car Maker</td>
</tr>
<tr>
<td><strong>Contract Certificate</strong></td>
<td><p>The contract certificate is an X509 certificate that
authenticates the eMSP contract, that will be used to pay the charging
sessions.</p>
<p>This certificate is issued on behalf the eMSP and must be installed
into the EV. It will be used for the charging session authentication
step.</p>
<p>The Common Name (CN) of this certificate contains the eMAId of the
contract.</p></td>
<td>CC</td>
</tr>
<tr>
<td><strong>Contract Certificate Bundle</strong></td>
<td>The "contract certificate bundle" is defined by the ISO-15118 norm.
It is an information package enabling the installation of a contract
certificate in a specific vehicle. It contains: the contract
certificate, its certification chain, the contract certificate's (CC)
private key encrypted with the vehicle's provisioning certificate public
key and the DHPublicKey needed to decrypt the CC private key.</td>
<td>CCB</td>
</tr>
<tr>
<td><strong>Signed Contract Certificate Bundle</strong></td>
<td>The "contract certificate bundle" is defined by the ISO-15118 norm.
It contains the CCB, a signature and a CPS certificate with its
certification chain. The vehicle must verify the signature and the CPS
certification chain before installing the contract certificate with the
CCB.</td>
<td>SCCB</td>
</tr>
<tr>
<td><strong>Provisioning Certificate</strong></td>
<td><p>The provisioning certificate is an X509 certificate that
authenticates the EV, typically during the process of Contract
Certificate Provisioning.</p>
<p>This certificate is issued on behalf the OEM (of the EV) and must be
installed into the EV.</p>
<p>The Common Name (CN) of this certificate contains the PCID of the
EV.</p></td>
<td>PC</td>
</tr>
<tr>
<td><strong>Vehicle Certificate</strong></td>
<td><p>The vehicle certificate is an X509 certificate that authenticates
the EV, typically during the Vehicle to Charging-station data-link
establishment (mutual authentication).</p>
<p>This certificate is issued on behalf the OEM (of the EV) and must be
installed into the EV.</p>
<p>This certificate is only used in ISO-15118-20.</p></td>
<td>VC</td>
</tr>
<tr>
<td><strong>CPO</strong></td>
<td><p>CPO stands for Charging Point Operator.</p>
<p>The CPO is the system actor that manages Charging Points. CPO
designates the actor and its information system. The CPO Back-end system
is supposed to be connected to the Charging Stations it manages, and to
be able to exchange information and data with them.</p></td>
<td>CSO (Charging Station Operator)</td>
</tr>
<tr>
<td><strong>eMSP</strong></td>
<td><p>eMSP stands for e-Mobility Services Provider.</p>
<p>The eMSP is the system actor that offers services to the customers,
and typically the EV Charging services.</p>
<p>The customer is supposed to be a customer of an eMSP and to have an
account with the eMSP. This account is identified by the eMAId.</p></td>
<td><p>MO (Mobility Operator),</p>
<p>MSP (Mobility Services Provider),</p>
<p>EMP (e-Mobility services Provider)</p></td>
</tr>
<tr>
<td><strong>CPS</strong></td>
<td>CPS stands for Certificate Provisioning Service. Entity in charge of
facilitating the installation of a new contract certificate for an EV
with a digital signature</td>
<td></td>
</tr>
<tr>
<td><strong>CCP</strong></td>
<td><p>CCP stands for Contract Certificates Pool.</p>
<p>CCP is a data exchange and communication facility, on which the
asynchronous (and synchronous) exchanges of Contract Certificates
between actors (eMSP, OEM, CPO) are based.</p></td>
<td></td>
</tr>
<tr>
<td><strong>PCP</strong></td>
<td><p>PCP stands for Provisioning Certificates Pool.</p>
<p>PCP is a data exchange and communication facility, on which the
asynchronous (and synchronous) exchanges of Provisioning Certificates
between actors (eMSP, OEM) are based.</p></td>
<td></td>
</tr>
<tr>
<td><strong>RCP</strong></td>
<td><p>RCP stands for Root Certificates Pool</p>
<p>RCP is a data exchange and communication facility, on which the
asynchronous (and synchronous) exchanges of RootCA Certificates between
actors are based.</p></td>
<td></td>
</tr>
<tr>
<td><strong>EV</strong></td>
<td>EV stands for electric vehicle. There is no restriction about the
nature of this EV. It could be a car, a bus, a truck, a motorcycle
…</td>
<td>EVCC (electro vehicle communication controller).</td>
</tr>
<tr>
<td><strong>SECC Certificate</strong></td>
<td><p>The SECC certificate is an X509 certificate that authenticates
the Charging Station, typically during the Vehicle to Charging-station
data-link establishment.</p>
<p>This certificate must be installed into the SECC.</p>
<p>The Common Name (CN) of this certificate contains the CPID of the
SECC.</p></td>
<td><p>EVSE Certificate,</p>
<p>Charging Point Certificate,</p>
<p>Charging Station Certificate</p></td>
</tr>
<tr>
<td><strong>SECC</strong></td>
<td><p>SECC stands for Supply Equipment Communication</p>
<p>Controller. The SECC is the ISO-15118 communication part of the
Charging Station that communicates with the EV.</p>
<p>There is only one SECC per Charging Point, but several Charging Point
could share the same SECC.</p></td>
<td></td>
</tr>
<tr>
<td><strong>eMAId</strong></td>
<td><p>eMAId stands for E-Mobility Account Identifier.</p>
<p>This is the identifier of the account that the customer has with its
eMSP.</p></td>
<td></td>
</tr>
<tr>
<td><strong>EVSE</strong></td>
<td><p>EVSE stands for Electric Vehicle Supply Equipment.</p>
<p>The EVSE is the electric part of a charging station that manages the
delivery of energy to the vehicle.</p>
<p>The Charging Point is the ability of a Charging Station to charge one
vehicle at a time.</p>
<p>Because there is one EVSE per charging Point and one Charging Point
per EVSE, both nouns are synonym.</p></td>
<td>Charging Point</td>
</tr>
<tr>
<td><strong>PCID</strong></td>
<td><p>PCID stands for Provisioning Certificate Identifier.</p>
<p>The PCID is an identifier of the EV.</p></td>
<td></td>
</tr>
<tr>
<td><strong>EV-Driver</strong></td>
<td><p>The EV-Driver is the system actor which uses the EV.</p>
<p>EV-Driver, EV-User and Customer are three separated roles that could
be played by three or two separated actors or by the same one.</p></td>
<td></td>
</tr>
<tr>
<td><strong>EV-Owner</strong></td>
<td><p>The EV-User is the system actor which owns the EV.</p>
<p>EV-Driver, EV-User and Customer are three separated roles that could
be played by three or two separated actors or by the same one.</p></td>
<td></td>
</tr>
<tr>
<td><strong>Customer</strong></td>
<td><p>The Customer is the system actor, which is the customer of the
eMSP, and which will pay the charging services.</p>
<p>EV-Driver, EV-User and Customer are three separated roles that could
be played by three or two separated actors or by the same one.</p></td>
<td></td>
</tr>
<tr>
<td><strong>Certification Authority</strong></td>
<td>A certification authority is an actor in charge of delivering PKI
services such as: generation and delivery of certificates, certificate
revocation, certificate revocation status publication. It represents the
actor and the information system.</td>
<td>CA</td>
</tr>
<tr>
<td><strong>OCSP Responder</strong></td>
<td>The OCSP Responder is a service in charge of providing revocation
status of certificates. It follows the Online Certificate Status
Protocol, and creates signed response based on the original CA
certificate revocation status publication that it has permission to
manage the OCSP for.</td>
<td></td>
</tr>
<tr>
<td><strong>OCSP Stapling</strong></td>
<td>OCSP Stapling is a mean for a server to provide his certificate
revocation status, associated (“stapled”) to its own certificate, as a
mean to prevent multiple calls to the OCSP Responder by all
clients.</td>
<td></td>
</tr>
<tr>
<td><strong>Root CA</strong></td>
<td>A Root Certification Authority is a certification authority that is
the root of a PKI hierarchy. It needs to be trusted by all bearers of
certificates and by all the parties that will check those certificates.
It is represented as a self-signed X509 certificate.</td>
<td>RCA</td>
</tr>
<tr>
<td><strong>Sub CA</strong></td>
<td>A Sub Certification Authority is a certification authority able to
deliver certificates with a trust delegated from a Root CA. There are 2
levels of Sub CA defined for ISO ISO-15118. It is represented by a X509
certificate signed by its delivering CA which can be a Root CA or a Sub
CA.</td>
<td>SCA</td>
</tr>
<tr>
<td><strong>Trust List of Root CA</strong></td>
<td>The trust list of Root CA is the list of Root Certification
Authority that are trusted in the whole system. That trust list is a
signed list of all the Root Certification Authority certificates or
their fingerprints.</td>
<td>CA TL, TL of RCA, Trust Anchors</td>
</tr>
</tbody>
</table>

\
Technical implementation guidelines
===================================

## PNCP principles

PNCP protocol is based on the same principles as OCPI protocol, to
reduce the complexity for actors using OCPI for roaming (like CPOs and
eMSPs).

The following basic principles are inherited from this “proximity” with
OCPI.

- GIREVE Trust Platform APIs use Json/Rest standards.

- GIREVE Trust Platform APIs are structured in “modules” that group APIs
  on a functional basis.

But some OCPI mechanisms are not relevant for the PNCP features and thus
have not been integrated in the protocol:

- There is no credential-like module in PNCP.

- The authentication is done through OAuth2 mechanism.

Note that, for security reasons, the GIREVE Roaming platform and the
GIREVE Trust Platform do not share a unique partner authentication
mechanism nor a common credential management.

## PNCP Module pattern 

To fulfil the principle of “proximity” with OCPI, GIREVE has implemented
4 custom modules [^1]:

- **PNCGenericCertificate** **module**: Module used to manage x509
  certificates.

- **PNCRootCACertificate** **module**: Module used to manage
  ISO-15118-Plug&Charge Root-CA Certificates.

- **PNCProvisioningCertificate** **module**: Module used to manage
  ISO-15118-Plug&Charge Provisioning Certificates of EVs.

- **PNCContractCertificate** **module**: Module used to manage
  ISO-15118-Plug&Charge contract certificates.

## URLs

The PNCP URLs are structured by the following pattern:

- URL =
  https://*\<environment\>.*gireve.com/pncp/*\<API_Version\>*/*\<module_name\>*

- with

  - *\<environment\>* which describes the production or preproduction
    environment.

    - Production environment: “trust-api”

    - Preproduction environment: “pp-trust-api”

  - \<*API_Version\>* which designate the version of the protocol.

    - Structure following the pattern “x.y.z”

  - \<*module_name\>* which designates the module:

    - “PNCContractCertificate”

    - “PNCProvisioningCertificate”

    - “PNCRootCACertificate”

    - “PNCGenericCertificate”

- Example

  - https://trust-api.gireve.com/pncp/1.0.2/PNCContractCertificate

  - is a valid URL for

    - “PNCContractCertificate” module

    - Version “1.0.2”

    - On production environment

## Concepts derived from the OCPI protocol.

### Headers “X-Request-ID” and “X-Correlation-ID”

Used for tracing and debugging, the headers *“X-Request-ID”* and
“*X-Correlation-ID*” introduced in OCPI 2.2 are used in GIREVE Trust
Platform APIs.

The implementation of the headers *“X-Request-ID”* and
“*X-Correlation-ID*” are mandatory.

*Please see
<https://github.com/ocpi/ocpi/blob/2.2.1/transport_and_format.asciidoc#12-unique-message-ids>*
*(from OCPI standard description on Github).*

### Response format

Responses returned by GIREVE Trust Platform services are compliant with
the standard OCPI response format.

*Please see
<https://github.com/ocpi/ocpi/blob/2.2.1/transport_and_format.asciidoc#117-response-format>
(from OCPI standard description on Github).*

### Status codes returned.

Status codes returned by GIREVE Trust Platform APIs are compliant with
the OCPI standard.

*Please see
<https://github.com/ocpi/ocpi/blob/2.2.1/transport_and_format.asciidoc#117-response-format>*
*(from OCPI standard description on Github).*

### Pagination

Some PNCP services, such as GetRootCA, reuse OCPI paging principles by
using offset and limit parameters in the request as well as the "link",
"X-Total-Count" and "X-limit" headers in the response.

*Please see
<https://github.com/ocpi/ocpi/blob/2.2.1/transport_and_format.asciidoc#pagination>
(from OCPI standard description on Github).*

\
Gireve Trust Platform environments
----------------------------------

Two main environments are available: “Preproduction environment” et
“Production environment”.

### Preproduction environment

This environment enables partners to test, refine and validate their
implementation before going live. It can also be used to create
proof-of-concept tools or demonstrations.

All Root-CAs, Sub-CAs and leaf certificates managed in the Preproduction
environment can only be used for test or demonstration purposes. They
cannot be used in a production context.

URL to access Preproduction environment are like
<https://pp-trust-api.gireve.com/...>

### Production environment

This is the environment for service delivery.

URL to access Production environment are like
<https://trust-api.gireve.com/...>

## Communication partner and operator

<img src="docs/media/image2.png" style="width:6.3in;height:2.56181in"
alt="Une image contenant texte, capture d’écran, Police, diagramme Description générée automatiquement" />

### Communication partner

A Communication Partner is a system actor which is technically connected
to the GIREVE’s Trust Platform and exchanges messages (requests and
responses) with it. A Communication Partner is a client in the
client/server communication .

To be authorised to be connected to the GIREVE’s Trust platform, a
Communication Partner must obtain the necessary security credentials
from GIREVE and communicate the IP addresses of its physical machines.

A Communication Partner may host one or many Operators (CPO, eMSP, OEM,
CCP, PCP).

Example: A CPO system or an eMSP “back-end” system, connected to the
GIREVE’s Platform, is a Communication Partner

### Operator

An operator is the actor in the system who is functionally connected to
the GIREVE platform and exchanges messages with it. This is a business
role, and the company to which it is linked has a "Platform Access
Contract" with GIREVE.

Operators can have one or more communication partners for the management
and monitoring of their data flows.

The separation between the two roles of "Operator" and "Communication
Partner" is particularly important when a Communication Partner hosts
several Operators. This notion also makes it possible to distinguish all
the Communication Partners of an Operator.

<u>Example</u>: a CPO or an eMSP is an Operator. A CPO system is a
Communication Partner of the CPO.

Some actors use the term “Mandant” to designate functional actor using a
given system. In this case “Mandant” is a synonym of “Operator”. Some
actors use the terms of “Sub-Operator” (Sub-CPO, Sub-eMSP, Sub-OEM …) to
designate functional actor using a given system. In this case
“Sub-Operator” is a synonym of “Operator”.

## Security

### Communication encryption via TLS

Communication between the client system and the Gireve’s Trust platform
is secured and encrypted on the transport layer using the TLS protocol
(TLSv1.3) which is the standard protocol for secure data transmission.
TLS (for Transport Layer Security) establishes a secure and encrypted
connection between the client and server, safeguarding against
eavesdropping and data tampering.

TLS works on the principle of key exchange and encryption. When a client
system connects to the server, it initiates a data exchange process
during which the server presents its digital certificate. The client
verifies the server's certificate, confirming that it is valid and
issued by a trusted entity, thus ensuring that it is communicating with
the legitimate trusted server. After verification, the client generates
a shared secret, which both parties use to obtain encryption keys. All
data that is subsequently exchanged between client and server is then
encrypted and can only be decrypted using these keys. This guarantees
the confidentiality and integrity of the information exchanged.

Gireve Trust platform presents a server certificate linked to the
Google's Root Certificate Authority "**GTS Root R1**" which can be
downloaded here: <https://pki.goog/repository/>..

The calling partner system needs to recognize this Root Certificate
Authority as a trusted entity to allow the TLS communication.

***<u>Note:</u>** "GTS Root R1" is already included in most recent trust
store (like for java in the cacerts file of the JVM’s security module).*

***<u>Note 2:</u>** The client authentication is not done by TLS client
certificates but with bearer token as described in [Section
2.8](#client-authentication).*

### IP Filtering

Calling partners must provide a list of authorised IP addresses before
connecting to the platform.

The Gireve Trust platform also uses customer IP filtering as an
additional security measure. This ensures that only trusted sources can
access the API, reinforcing security and protecting against unauthorized
access attempts.

### Gireve’s web application firewall

One of the rules in place to protect against CRLF injections will
rejects request with a JSON body not “minified”. This means containing
white spaces or line breaks between the JSON attributes.

If you make test calls via Postman on the pre-production platform you
need to “minify” your JSON payload, otherwise they’ll be rejected by the
platform.

Gireve's Trust platforms are protected by a powerful web application
firewall (WAF). This firewall features anti-DDoS protection and includes
numerous and complex protection rules to prevent any intrusion attempts
into the system and guarantee a maximum level of security.

### PKI security

The storage and use of the certificate authority private keys is secured
in some Hardware Secure Modules (HSM). Hardware security modules act as
trust anchors that protect the cryptographic infrastructure by securely
managing, processing, and storing cryptographic keys inside a hardened,
tamper-resistant device.

## Client authentication 

### Partner authentication via OAUTH2 tokens

Client authentication and identification on our platform is based on
OAuth2 tokens, a technology recognized for its reliability in securing
access. These tokens are generated by the client from information
previously transmitted to the connection by Gireve, during the technical
connexion stage, notably the **client_id** and **client_secret**.

Calling partner systems must generate valid OAuth2 tokens with the
credentials provided by Gireve to authenticate to the Gireve Trust
platform. If the token is missing or invalid, the call will be rejected.

***<u>Note</u>**: The generated token must be entered in the
“authorization” header with the value "Bearer {token}" and must be
updated when it reaches its validity limit.*

***<u>Note 2</u>**: Tokens have a limited validity period (a few hours).
Therefore, the calling partner needs to automatically regenerate a new
token at expiration of the previous one.*

***<u>Note 3</u>**: The IP filtering implemented on our platform (see
[section 2.7.2](#ip-filtering)) is also a means of identifying a calling
partner*.

### Operator identification via PNCP headers 

As explained in [Section 2.6](#communication-partner-and-operator), when
a partner system calls us, it does so on behalf of an operator who
represents the functional actor (eMSP, CPO, OEM, CCP, PCP).

The operator, source of the request, is identified using the
**PNCP-from-country-code** and **PNCP-from-party-id** headers, which are
populated respectively by the operator’s country code and party id, as
defined by the eMI3 group standard.

For each call, calling partner systems must fill in the mandatory
headers PNCP-from-country-code and PNCP-from-party-id. Gireve will then
check that the Operator has been declared in its system and that the
Communication-Partner is attached to this Operator. If either of these
conditions is not met, the call will be rejected.

***<u>Note:</u>** If the Operator doesn’t have the “country code” and
“party id” information, Gireve can create them for him.*

## 

# Functional implementation guidelines

## PNCP services by roles and actors.

The list of the PNCP services by role and actors is available in our
Stoplight documentation:

https://gireve-apis.stoplight.io/docs/pncp

## PNCP services permissions in Gireve Trust Platform.

Each service is bound to a specific permission. A permission enables the
access to a service. During the technical connection process, a Gireve
administrator bounds service's permissions to the operator based on its
subscription. New permissions can be added or remove later if needed to
be added.

If a partner makes a call for an operator on a service for which the
operator does not have permission, the call will be rejected.

## PKI services guidelines

### Certificates profiles: definition and usage

#### Definition of the “certificate profile”.

Our system is designed to enroll digital certificates using a
“Certificate Profile” (also called PKI Profile).

The Certificate Profile defines the various characteristics of the
issued certificate, such as:

- The issuer (it is the SubCA2 linked to the certificate profile),

- The certificate validity period,

- The DN of the issued certificate,

- Other parameters (certificate extensions, algorithms used, etc..).

When enrolling for a digital certificate, the system requires both the
Certificate Signing Request (CSR) and the selected Certificate Profile.
This is a way to reduce complexity, by communizing recurrent parameters.

***<u>Notes:</u>***

- *A certificate profile is linked to a specific SubCA2. Each SubCA2 can
  have multiple certificate profiles associated with different
  characteristics.*

<!-- -->

- *Each partner, user of the certificate generation services
  (certificates enrolment) will be granted with at least one certificate
  profile describing the common characteristics of the certificates it
  will request. These certificates profiles will be defined during the
  setup phase (connection).*

#### Determination of the certificate DN by the certificate profile.

**The certificate profile specifies how the DN of the issued certificate
is constructed**.

Currently, our certificate profiles take the Common Name (CN) from a CSR
and apply it to the DN of the issued certificate. The (CN) in the leaf
certificate of the “OEM”, “CPO” and “MO” (eMSP) ISO-15118 branches
correspond respectively to the PCID, the CPID and the eMAId.

The other values of the certificate DN properties, such as Domain
Component (DC), Country (C), Organization (O), and Organizational Unit
(OU), are set from constants defined in the configuration of the
certificate profile. This ensures the conformity of the certificate
issued.

The (DC) value is constraint by the ISO15118 norm. It must be equals to
one of the following values depending on the branch we are in: “OEM”,
“MO”, “CPS”, “CPO”.

<img src="docs/media/image3.png"
style="width:6.96118in;height:3.60827in"
alt="Une image contenant texte, capture d’écran, diagramme Description générée automatiquement" />

#### Affiliation of certificate profile to the Trust Users.

Certificate profiles are used for all certificate enrolment operations
in our PKI solution. The related Trust services are the following:

- [Enroll a certificate
  (PNCP)](https://gireve-apis.stoplight.io/docs/pncp/branches/main/afc0baf98a6e1-enroll-a-certificate-pncp)

- [Enroll a certificate (EST
  protocol)](https://gireve-apis.stoplight.io/docs/pncp/branches/main/7dd53d389f659-enroll-a-certificate-est-protocol)

- [Create CC, build & sign the CCB and store in
  CCP](https://gireve-apis.stoplight.io/docs/pncp/yuu57zepf5oaf-create-cc-build-and-sign-the-ccb-and-store-in-ccp)

- [Create a CC and build
  CCB.](https://gireve-apis.stoplight.io/docs/pncp/wstbyvxtxtnuy-create-a-cc-and-build-ccb)

As explained above, the certificate profiles attached to an operator
will deal with the following points:

- Under which SubCA2 the operator can enrol its certificates?

- What validity period will be applied to the issued certificates?

- What values will be specified in the DN of the issued certificates?

These three questions must be discussed and answered between Gireve, and
the operator during the technical connection and validated before the
go-live. This will determine which Certificate Profiles to assign to the
operator. They may be existing Certificate Profiles or new Certificate
Profiles created specifically to meet the operator's needs.

Gireve associates Certificate Profiles to an operator during the
operator technical connection and later if a new certificate profile
needs to be added.

***<u>Note</u>**: If an operator tries to use a certificate profile that
is not in the list associated to it by Gireve to itself, the system will
reject the request*

### Leaf certificate enrolment and obtention of linked SubCAs

In the ISO-15118 standard, communications are secured through the use
and validation of digital leaf certificates.

**<u>How does leaf certificate enrolment work?</u>**

To obtain a leaf digital certificate, an entity must:

1.  Generate an asymmetric key pair.

2.  Generate a Certificate Signing Request (CSR) from this key pair. A
    CSR contains the public key and a subject DN related to the entity.
    It is signed with the private key to prove that the private key is
    owned by the entity.

3.  Submit the CSR to the appropriate Certificate Authority (CA). The CA
    will validate the requesting entity identity and the conformity of
    the CSR. It will then use its private CA private key to issue the
    digital certificate and send it back to the requesting entity.

ISO-15118-2 standard requires that key pairs be based on Elliptic Curve
Digital Signature Algorithm (ECDSA), specifically on the **secp256r1**
elliptic curve (also called prime256v1).

Gireve will reject any CSRs based on key pairs that don't respect this
constraint.

**<u>Why certificate requesters also need the linked SubCAs?</u>**

In order to validate and authenticate a Leaf Certificate that is
associated with an end entity, the verifying entity must dispose of the
Certificate chain (Leaf Certificate and intermediate SubCAs). This chain
must be valid and linked to a Root Certificate trusted by the verifying
entity. In most cases, the verifying entity only has a Trust Store
containing a list of trusted Root certificates and do not know the
intermediate certificates. Therefore, to be authenticated and trusted,
an entity must not only transmit its leaf certificate but also the
associated intermediate SubCAs, this is why:

- The CPO must install the SubCAs associated with the SECC Leaf
  Certificate in the SECC so the SECC can pass the SECC certificate
  chain to the EV. This will allow the EV to authenticate the SECC.

- The OEM must install the SubCAs associated with the Contract
  Certificate in the EV so the vehicle can pass the Contract Certificate
  chain to the SECC. This will allow the SECC to authenticate the
  Contract Certificate.

- The eMSP must include the associated SubCAs in the Contract
  Certificate Bundle to allow the CPS to validate the Contract
  Certificate before applying the signature and so that they can be
  installed in the EV (see point above).

- The CPS must include the associated SubCAs along with the CPS leaf
  certificate in the Signed Bundle to allow the EV to verify the CPS
  chain during the certificate installation process.

- The OEM must include the associated SubCAs along with the Provisioning
  Certificate when making it available in a PCP to allow the PCP to
  validate the PC before integrating it and later for the eMSP to
  validate the PC again before using it in a Contract Certificate
  Bundle.

<img src="docs/media/image5.png"
style="width:6.29167in;height:2.30208in" />

To obtain a leaf certificate and the linked SubCAs, Gireve recommends
the use of the [Enroll a certificate
(PNCP)](https://gireve-apis.stoplight.io/docs/pncp/afc0baf98a6e1-enroll-a-certificate-pncp)
webservice that presents all this information in its response.

Gireve also supports [Enrollment over Secure Transport (EST)
protocol](https://datatracker.ietf.org/doc/html/rfc7030). EST is widely
recognized as standard and secure protocol used for securely enrolling
devices and clients into a PKI system.

Using this protocol, enrolling a leaf certificate and fetching the
associated SubCAs (and the RootCA in this case) is possible through two
separate services: [Enroll a certificate (EST
protocol)](https://gireve-apis.stoplight.io/docs/pncp/7dd53d389f659-enroll-a-certificate-est-protocol)
to enroll a leaf certificate and [Get CA certificates (EST
protocol)](https://gireve-apis.stoplight.io/docs/pncp/d6a776aea79c8-get-ca-certificates-est-protocol)
to fetch the associated SubCAs.

Certificates issued by these enrollment service (PNCP or EST version)
will not be added automatically in Gireve certificate pools (CCP or
PCP).

For the EMSP, Gireve recommends the use of EMSP dedicated services
described in [Section 3.6.1](#_Creation_of_a) that will also cover the
key pair generation and the contract certificate bundle generation.

***<u>Note:</u>** Both Enroll (EST or PNCP) service take as parameters a
CSR in PKC#10 (PEM) format without headers and line breaks, and a
**certificateProfileId** that lets you choose which CA to sign the
certificate on, and for what validity period (see [Section
3.3.1](#definition-of-the-certificate-profile.)).*

MIIBXjCCAQSgAwIBAgIEZMe+lTAKBggqhkjOPQQDAjAjMQswCQYDVQQGEwJGUjEUMBIGA1UEAwwLU1VCQ0ExLUdGUjMwHhcNMjMwNzMxMTQwMDUzWhcNMjQwNzMwMTQwMDUzWjAjMQswCQYDVQQGEwJGUjEUMBIGA1UEAwwLU1VCQ0EyLUdGUjMwWTATBgcqhkjOPQIBBggqhkjOPQMBBwNCAATzGQwTJpdJu8rZDuSHKUqXhr1DL9ZmxUdwYD+ec7ydYA/JHujOFE3Pdb4ZhjdgQxaY3nAeVfLMqvTN6WguD7iBoyYwJDASBgNVHRMBAf8ECDAGAQH/AgEBMA4GA1UdDwEB/wQEAwIBBjAKBggqhkjOPQQDAgNIADBFAiAVJySp/h3mDgNl1KqUo+r0vtCmaQEX9T6glLgi2emIrAIhAK78hZAYSeC63vxx+HG5Wl7GxIRF72CMhbiNkZ7TqK1e

-----BEGIN CERTIFICATE-----

MIIBXjCCAQSgAwIBAgIEZMe+lTAKBggqhkjOPQQDAjAjMQswCQYDVQQGEwJGUjEU

MBIGA1UEAwwLU1VCQ0ExLUdGUjMwHhcNMjMwNzMxMTQwMDUzWhcNMjQwNzMwMTQw

MDUzWjAjMQswCQYDVQQGEwJGUjEUMBIGA1UEAwwLU1VCQ0EyLUdGUjMwWTATBgcq

hkjOPQIBBggqhkjOPQMBBwNCAATzGQwTJpdJu8rZDuSHKUqXhr1DL9ZmxUdwYD+e

c7ydYA/JHujOFE3Pdb4ZhjdgQxaY3nAeVfLMqvTN6WguD7iBoyYwJDASBgNVHRMB

Af8ECDAGAQH/AgEBMA4GA1UdDwEB/wQEAwIBBjAKBggqhkjOPQQDAgNIADBFAiAV

JySp/h3mDgNl1KqUo+r0vtCmaQEX9T6glLgi2emIrAIhAK78hZAYSeC63vxx+HG5

Wl7GxIRF72CMhbiNkZ7TqK1e

-----END CERTIFICATE-----

*Cert in PEM format with headers and line breaks (wrong* *format)* *Cert
in PEM format without headers and line breaks (good format)*

***<u>Note 2:</u>** The API [Get CA certificates (EST
protocol)](https://gireve-apis.stoplight.io/docs/pncp/d6a776aea79c8-get-ca-certificates-est-protocol)
contains the SubCA2, SubCA1 and Root CA certificates linked to a
certificate profile. To enroll a leaf certificate and obtain the
associated certificate chain, the same “certificateProfileId” needs to
be specified as a parameter in both services.*

***<u>Note 3:</u>** Both EST services responses are it PKCS#7 format.
PKCS#7 is a cryptographic data container format that can, store
certificates (in X.509 format), and is sometimes used to store several
certificates at once (like for the Get CA certificates service). A
PKCS#7 file has the extension “.p7b”. This format is natively recognized
by Microsoft windows and a “.p7b” file can be opened directly for
consultation by clicking on it.*

***<u>Note 4:</u>** For CPO and eMSP, certificate creation services may
include an optional metadata object in the request body. This metadata
allows clients to associate simple business classification data with the
created certificate record in Gireve systems. Metadata is not inserted
into the X.509 certificate itself.”*

### Renewal of a leaf certificate

The renewal of a leaf certificate is performed by the same services used
for the certificate first enrolment.

Gireve prohibits “certificate renew” (the reuse of a public key for
certificate renewal) for security reasons. If the CSR entered in the
request is from a key pair already used, the system will detect it and
the request will be rejected.

The caller must generate a new key pair and issue a CSR from it to be
able to perform a certificate renewal (this is called certificate
rekeying. [See APPENDIX 1](#_APPENDIX_1:_About))

<img src="docs/media/image6.png"
style="width:6.38214in;height:1.87313in" />

***<u>Note</u>**: A certificate can be rekeyed before expiration. In
this case, the two certificates issued from the two key pairs will be
both valid until the old certificate reach expiration.*

### Revocation of a leaf certificate

Leaf certificates issued from [Enroll a certificate
(PNCP)](https://gireve-apis.stoplight.io/docs/pncp/afc0baf98a6e1-enroll-a-certificate-pncp)
or [Enroll a certificate (EST
protocol)](https://gireve-apis.stoplight.io/docs/pncp/7dd53d389f659-enroll-a-certificate-est-protocol)
services can be revoked with the [Revoke a
certificate](https://gireve-apis.stoplight.io/docs/pncp/rs5onohqhyyi2-revoke-a-certificate)
service.

Identification of the certificate to revoke is done by the couple serial
number (in decimal value) and issuer DN which is a standard way of
identifying a x509 certificate.

As a certificate can only be revoked by the certification authority that
issued it:

- Only Gireve can revoke the certificate Gireve issued.

- Gireve can only revoke the certificate Gireve issued.

In Gireve Trust solution, only the operator which owns the certificate
can request its revocation.

***<u>Note</u>**: After a revocation Gireve updates its CRL and adds the
new revoked certificate. This update is done every day. Therefore, if
you revoke a certificate and immediately check the revocation status
with an OCSP call or by downloading the CRL, the certificate will still
be displayed as valid until the CRL is updated.*

***<u>Note 2</u>**: Contract certificates that have not been issued from
the [Enroll a certificate
(PNCP)](https://gireve-apis.stoplight.io/docs/pncp/afc0baf98a6e1-enroll-a-certificate-pncp)
or [Enroll a certificate (EST
protocol)](https://gireve-apis.stoplight.io/docs/pncp/7dd53d389f659-enroll-a-certificate-est-protocol)
needs to be revoked using some specific service for eMSP ([see Section
3.6.3](#_Contract_certificate_revocation))*

***<u>Note 3</u>**: The revocation of a Contract certificate or a
provisioning certificate using the service [Revoke a
certificate](https://gireve-apis.stoplight.io/docs/pncp/rs5onohqhyyi2-revoke-a-certificate)
will revoke these certificates but will not automatically remove these
certificates from Gireve pools. To do so see [Section
3.6.3](#_Contract_certificate_revocation) for CC and [Section
3.7.3.3](#_Act_the_revocation) for PC*

### Certificate consultation services

Gireve PNCP includes certificate consultation services that complement
enrollment, renewal and revocation operations. Their purpose is to give
operators autonomous access to the list of certificates they have
enrolled without requiring manual extraction by support teams. Two
endpoints are available for the same business purpose: Retrieve enrolled
Certificates returns a paginated JSON response and Export enrolled
Certificates (CSV) returns a CSV file.

***<u>Note</u>**: Operators can only retrieve* *the certificates that
were issued for them, regardless of their certificate status (valid,
expired, revoked).* *Filters and parameters are detailed in the*
*LucidChart* *page of these WS.*

***<u>Note 2</u>**:* *<span class="mark">The</span>*
*<span class="mark">services support filtering by metadata in addition
to the existing filters. Metadata associated with a certificate is
returned in the service response.</span>*

#### 

#### 

#### 

## RCP services guidelines

There are 3 types of root certificates defined in the ISO-15118-2
standard:

- **V2G Root CA**, from which the CPO and CPS branches are derived, and
  possibly the MO or OEM branches.

- **MO Root CA**, from which the MO (eMSP) branches are derived (if not
  derived from a V2G Root CA).

All actors that generate ISO-15118 leaf certificates are required to
make sure that the Root Certificates from which their leaf certificates
derived are accessible within a Root Certificate Pool (RCP).

This provision enables the actors manipulating their leaf certificates
to validate them by checking the certificate chains after retrieving the
associated Root Certificates from the RCP.

**OEM Root CA**, from which the OEM branches are derived (if not derived
from a V2G Root CA).

- 

### 

### Making a root certificate available in the Gireve RCP

All EMSPs and OEMs connected to Gireve's Trust platform that do not use
Gireve's PKI service to generate their leaf certificates are required to
make their root certificates available to Gireve for inclusion in its
RCP.

For security reasons, the provision of a root certificate in Gireve RCP
is not an automated process. The Root CA must be communicated by the
operator to a Gireve Trust administrator using Gireve’s secured file
transfer procedure. After validation by Gireve, the Root CA will be
integrated in Gireve’s RCP by the authorized administrator.

### Retrieving root certificates from the Gireve RCP

The PNCP service to retrieve root certificates from Gireve RCP is [Get
RootCA
certificates](https://gireve-apis.stoplight.io/docs/pncp/branches/main/p9ym7t2gvcd8e-get-root-ca-certificates).

This service is paginated and reuse the OCPI pagination concepts (see
[Section 2.2.4](#pagination)).

**The OEM needs to retrieve and install** in their EV’s trust store
**the** **V2G Root CAs**. This is necessary so the vehicle can validate
the SECC certificate chain when the EV is connected to the charging
point. It is also necessary so the EV can validate the CPS certificate
chain in the SCCB before installing a contract certificate.

**The eMSP (or delegated system) needs to retrieve and install** in
their system **the** **OEMs Root CAs** (V2G or OEM Root) used to
generate the vehicle provisioning certificate. This is necessary for the
eMSP to ensure the validation of the provisioning certificate chain
before generating the CCB.

**The CCP and PCP needs to retrieve and install** in their systems
**the** **OEMs Root CAs** (V2G or OEM Root) used to generate the vehicle
provisioning certificate. This is necessary for the CCP to ensure the
provisioning certificate chain validity when receiving a
*“certificationInstallationRequest”* before sending back the appropriate
SCCB. This is necessary for the PCP to ensure the provisioning
certificate chain validity before adding the PC to the pool.

**The CPO needs to retrieve and install** in their SECC (or CSMS)
**the** **eMSPs Root CAs** (V2G or MO Root) used to generate the
contract certificates. This is necessary for the CPO to ensure the
validity of the contract certificate chain passed by the EV to the
charging point before allowing the charge.

**The CPS needs to retrieve and install** in their system **the**
**eMSPs Root CAs** (V2G or MO Root) used to generate the contract
certificates. This is necessary for the CPS to ensure the validity of
the contract certificate chain contained in the bundle before signing it
and turning it into a SCCB

### Being notified that a root certificate has been added or removed from Gireve RCP.

As detailed in [Section 3.5.2, there are three events associated with
the addition or deletion of a Root Certificate in the Gireve RCP that
can trigger a notification:](#_List_of_events)

- 

- 

- 

- [**root.certificate.available :** New Root Certificate available in
  Gireve RCP.**root.certificate.expired :** Root Certificate removed
  from Gireve RCP because it has expired](#_List_of_events)

[Subscribers will only receive notifications for the root CAs relevant
to them:](#_List_of_events)

- 

[**CPOs** will be notified for **eMSP and V2G root
CAs**.](#_List_of_events)

- 

[**eMSPs** will be notified for **OEM Root CAs.**](#_List_of_events)

- 
- 

[**OEMs** will be notified for **V2G Root.root.certificate.revoked** :
Root Certificate removed from Gireve RCP because it is
revoked](#_List_of_events)

- 

[\
](#_List_of_events)

## [Notification services guidelines](#_List_of_events)

[Events occurring in the RCP, PCP, and CCP pools can impact operators
connected to the platform. These events fall into the following
categories:](#_List_of_events)

- 
- 
- 
- 
- 
- 

[Data deposit in a pool.Data withdrawal from a pool.Data update in a
pool.Data deletion or certificate revocation in a pool.Data
(certificates) nearing expiration date](#_List_of_events)

[A **webhook notification system** is available, allowing operators to
subscribe to one or more event types. When a relevant event occurs that
directly concerns them, a notification is sent.](#_List_of_events)

### [How does it work?](#_List_of_events)

[A webhook is a **real-time notification** sent from one system to
another via an HTTP POST request when some specific events occur. The
process is the following:](#_List_of_events)

1.  

> [**Register**: The receiving system (the communication partner of an
> operator) provides a webhook endpoint URL to the sending system (the
> pool operator).](#_List_of_events)

2.  

[**Trigger**: An event happens in the sending system (e.g., new V2G
available in RCP).](#_List_of_events)

3.  

[**Send**: The sending system pushes notification data (JSON payload) to
the webhook URL](#_List_of_events)

4.  

[**Respond**: The receiving system processes the data and performs
actions (e.g., retrieval of the new V2G Root from the
RCP).](#_List_of_events)

### [Webhook management](#_List_of_events)

[The following services are available for managing webhook
configurations:](#_List_of_events)

- 
- 
- 
- 
- 

[[Create a
webhook](https://gireve-apis.stoplight.io/docs/pncp/691fd2732a1d7-create-a-webhook) Create
a new webhook to receive notifications from the platform[Get all
webhooks](https://gireve-apis.stoplight.io/docs/pncp/b6df95a558c0a-get-all-webhooks) Fetch
all webhooks configurated in the platform by the requester[Get a
webhook](https://gireve-apis.stoplight.io/docs/pncp/b47915205e4fa-get-a-webhook) Fetch
a specific webhook configurated in the platform by the requester[Update
a
webhook](https://gireve-apis.stoplight.io/docs/pncp/9bd514facbdc5-update-a-webhook) Updates
a webhooks set by the requester to receive notifications from the
platform[Delete a
webhook](https://gireve-apis.stoplight.io/docs/pncp/branches/main/f9140af5727e0-delete-a-webhook) Delete
a webhooks set by the requester to receive notifications from the
platformEach webhook is linked to one or more events (list of events in
the section below). Operators can subscribe to as many events as they
want. They can group these events together in one or more
webhooks.](#_List_of_events)

[\
](#_List_of_events)

### [List of events triggering webhooks](#_List_of_events)

<table>
<colgroup>
<col style="width: 9%" />
<col style="width: 36%" />
<col style="width: 54%" />
</colgroup>
<thead>
<tr>
<th style="text-align: center;"><a
href="#_List_of_events"><strong>Relevant for Role</strong></a></th>
<th style="text-align: center;"><a href="#_List_of_events"><strong>Event
Name</strong></a></th>
<th style="text-align: center;"><a
href="#_List_of_events"><strong>Description</strong></a></th>
</tr>
</thead>
<tbody>
<tr>
<td rowspan="3" style="text-align: left;"><a
href="#_List_of_events">ALL</a></td>
<td style="text-align: left;"><a
href="#_List_of_events">root.certificate.available</a></td>
<td style="text-align: left;"><a href="#_List_of_events">A new Root
Certificate is available in RCP.</a></td>
</tr>
<tr>
<td style="text-align: left;"><a
href="#_List_of_events">root.certificate.expired</a></td>
<td style="text-align: left;"><a href="#_List_of_events">Root
Certificate removed from Gireve RCP because it has expired</a></td>
</tr>
<tr>
<td style="text-align: left;"><a
href="#_List_of_events">root.certificate.revoked</a></td>
<td style="text-align: left;"><a href="#_List_of_events">Root
Certificate removed from Gireve RCP because it has expired</a></td>
</tr>
<tr>
<td rowspan="4" style="text-align: left;"><a
href="#_List_of_events">eMSP</a></td>
<td style="text-align: left;"><a
href="#_List_of_events">emsp.provisionning.certificate.removed</a></td>
<td style="text-align: left;"><a href="#_List_of_events">A SCCB linked
to the eMSP has been removed from the CCP because the associated PC has
been removed by the OEM</a></td>
</tr>
<tr>
<td style="text-align: left;"><a
href="#_List_of_events">emsp.provisionning.certificate.revoked</a></td>
<td style="text-align: left;"><a href="#_List_of_events">A SCCB linked
to the eMSP has been removed from the CCP because the associated PC has
been updated by the OEM.</a></td>
</tr>
<tr>
<td style="text-align: left;"><a
href="#_List_of_events">emsp.provisionning.certificate.updated</a></td>
<td style="text-align: left;"><a href="#_List_of_events">A SCCB linked
to the eMSP has been removed from the CCP because the associated PC has
been updated by the OEM.</a></td>
</tr>
<tr>
<td style="text-align: left;"><a
href="#_List_of_events">emsp.contract.certficate.delivered</a></td>
<td style="text-align: left;"><a href="#_List_of_events">An OEM or a CPO
have successfully retrieved from the CCP a SCCB linked to the eMSP for
certificate installation.</a></td>
</tr>
<tr>
<td style="text-align: left;"></td>
<td style="text-align: left;"><a
href="#_List_of_events">emsp.contract.certificate.expiring.soon</a></td>
<td style="text-align: left;"><a href="#_List_of_events">A Contract
Certificate (CC) is nearing expiration (within 50 days) and must be
renewed to avoid service disruption.</a></td>
</tr>
<tr>
<td rowspan="2" style="text-align: left;"><a
href="#_List_of_events">OEM</a></td>
<td style="text-align: left;"><a
href="#_List_of_events">oem.contract.certificate.available</a></td>
<td style="text-align: left;"><a href="#_List_of_events">A new SCCB
linked to one of the OEM PCs is available in the CCP.</a></td>
</tr>
<tr>
<td style="text-align: left;"><a
href="#_List_of_events">oem.contract.certificate.revoked</a></td>
<td style="text-align: left;"><a href="#_List_of_events">A CC linked to
one of the OEM PCs has been revoked. It needs to be uninstalled by the
OEM in the EV.</a></td>
</tr>
<tr>
<td style="text-align: left;"></td>
<td style="text-align: left;"><a
href="#_List_of_events">oem.provisionning.certificate.expiring.soon</a></td>
<td style="text-align: left;"><a href="#_List_of_events">An OEM
Provisioning Certificate (PC) is nearing expiration (within 180 days)
and must be renewed.</a></td>
</tr>
<tr>
<td style="text-align: left;"><a href="#_List_of_events">CPO</a></td>
<td style="text-align: left;"><a
href="#_List_of_events">cpo.secc.certificate.expiring.soon</a></td>
<td style="text-align: left;"><a href="#_List_of_events">A SECC
certificate is nearing expiration (within 15 days) and must be
renewed.</a></td>
</tr>
</tbody>
</table>

### [How to secure your webhook endpoints?](#_List_of_events)

[To ensure that incoming messages to your webhook endpoint URLs are sent
by Gireve and addressed to you, you can:](#_List_of_events)

1.  

[Check that the IP of the requester matches Gireve's output
IP.](#_List_of_events)

2.  

[Check the "payload-signature" header of the webhook calculated from the
secret.](#_List_of_events)

[For all outgoing calls, Gireve presents a single fixed outgoing IP.
This IP will be communicated to you during your PPROD and PROD
onboarding. You should then whitelist it and only accept connections on
your endpoint from this IP.](#_List_of_events)

[Each webhook configuration is associated with a secret. This string is
either defined by the operator during the creation or modification of
their webhook or, by default, assigned by the Gireve Trust Platform. As
a result, the secret is known only to the operator who set up the
webhook and the Gireve Trust Platform.](#_List_of_events)

[When a notification is sent by Gireve, a "payload-signature" header is
included. This header contains an HMAC-SHA256 signature (base64 format)
of the notification payload, computed using the
secret.](#_List_of_events)

[Upon receiving a notification, you should verify the signature by
recalculating it using the secret. This ensures that the sender of the
notification has knowledge of the secret, confirming that the message
originates from the Gireve Trust Platform and is intended for
you.](#_List_of_events)

[<u>Here is an example of an RCP notification payload (format described
in stoplight</u>
[here](https://gireve-apis.stoplight.io/docs/pncp/branches/main/xa0zkl1q3f5hh-webhook-rcp-events)<u>)
:</u>](#_List_of_events)

[{"timestamp":"2024-10-17T19:48:14.369Z","data":{"type":\["V2G"\],"serial_id":"279542570363453924971","subject_dn":"DC=V2G,CN=Gireve-PKI
15118-2 V2G RootCA
1,O=Gireve,C=FR"},"event_type":"root.certificate.available","iso_15118_version":"urn:iso:15118:2:2013:MsgDef"}](#_List_of_events)

[The HMAC-SHA256 "payload-signature" value calculated for this
notification with the secret "!1234!" is:](#_List_of_events)

[« mOW99fmtFHRdU7V2TuE6EHXgZVqE037NGfk9JJMi/Ow= »](#_List_of_events)

## [CPO services guidelines](#_List_of_events)

### [Installation of all necessary certificates in the charging point](#_List_of_events)

#### [Create a SECC certificate and retrieve associated SubCAs](#_List_of_events)

[The services for creating an SECC certificate and retrieving its
associated SubCAs are described in [Section
3.3.2](#leaf-certificate-enrolment-and-obtention-of-linked-subcas) of
this document.](#_List_of_events)

[As stated there, it is important to note the CPO must install the
SubCAs associated with the SECC Leaf Certificate in the SECC in order to
pass the SECC certificate chain to the EV to allow the EV to
authenticate the SECC.](#_List_of_events)

#### [Retrieve eMSP Root certificates from Gireve RCP](#_List_of_events)

[CPOs must retrieve and install **eMSP Root CAs** (V2G or MO Root) in
the trust store of their **SECC or CSMS**. These root CAs are the basis
for contract certificate validation. Ensuring their presence allows the
CPO to verify the contract certificate chain presented by the EV before
authorizing a charging session.](#_List_of_events)

[The service to retrieve eMSP Root certificates is [Get RootCA
certificates](https://gireve-apis.stoplight.io/docs/pncp/branches/main/p9ym7t2gvcd8e-get-root-ca-certificates)
as described in [Section
3.4.2](#retrieving-root-certificates-from-the-gireve-rcp).](#_List_of_events)

### 

### 

### [SECC certificate lifecycle management](#_List_of_events)

#### [SECC certificate renewal](#_List_of_events)

[Please refer to the [Section 3.3.3](#renewal-of-a-leaf-certificate) of
this document.](#_List_of_events)

#### [SECC certificate expiration notification](#_List_of_events)

[To prevent service disruptions, Gireve proactively monitors SECC
certificates (standard lifetime: 90 days). A webhook notification
(cpo.secc.certificate.expiring.soon) is automatically triggered 15 days
before the certificate expires. CPOs are strongly advised to subscribe
to this event to automate their certificate renewal
process.](#_List_of_events)

[To prevent spam and ensure operators receive one alert per expiring
certificate, Gireve flags the certificate internally as soon as the
event is successfully emitted to the notification queue. For more
information about notifications, please refer to
<span class="mark">Section 3.5</span> of this
document.](#_List_of_events)

#### [SECC certificate revocation.](#_List_of_events)

[Please refer to the Section 3.3.4 of this document.](#_List_of_events)

#### [Consultation of enrolled SECC certificate](#_List_of_events)

[CPOs may use the Certificate Consultation Services to review or export
the SECC certificates they have enrolled through the platform. This can
help technical teams reconcile issued certificates with their internal
inventories and support audit activities.](#_List_of_events)

#### [Classification of SECC data with Metadata](#_List_of_events)

[CPOs may use metadata to classify the SECC certificates they enroll
through the platform according to their own operational criteria. This
metadata can then be reused in Certificate Consultation Services to find
or export a targeted subset of certificates more
easily.](#_List_of_events)

### [Install the contract certificate in the vehicle.](#_List_of_events)

[There are two workflows for installing a contract certificate in a
vehicle: Installation via the CPO and installation via the OEM. Here, we
focus on the installation of contract certificates by
CPO.](#_List_of_events)

[This is the workflow of installing a contract certificate on a vehicle
via the EVCC/SECC link as described in [Section 5.3.5 of APPENDIX
2](#_The_EV-User_plugs).](#_List_of_events)

[In the context of this use-case, the CPO system has to get the valid
contract certificate from the CCP, before sending it to the
charging-station. The PNCP service for this feature is [Get SCCBs by
Certificate-Installation-Request](https://gireve-apis.stoplight.io/docs/pncp/m3c3u5t2098hj-get-scc-bs-by-certificate-installation-request).](#_List_of_events)

[***<u>Note:</u>** This service can be used as well by OEM when they
handle the contract certificate in their vehicles
themselves.*](#_List_of_events)

[***<u>Note 2:</u>** A summary at the end of this section recapitulates
the most important information about this service.*](#_List_of_events)

[**<u>Input and output parameters description:</u>**](#_List_of_events)

[This service takes in parameters “*iso_15118_version*” and the
*“certificate_installation_req”.*](#_List_of_events)

[The “*iso_15118_version*” parameter determines which version of the
ISO-15118 protocol is installed on the vehicle. Gireve currently
supports ISO 15118-2 and is working on integrating of ISO 15118-20. The
only accepted input for this parameter at the moment is the value
corresponding to the ISO-15118-2 version which is:
“*urn:iso:15118:2:2013:MsgDef*”.](#_List_of_events)

[The “*certificate_installation_req*” is the contract certificate
installation request issued by the EV in the ISO-15118-2 format and is
EXI and Base64 encoded. It consists of:](#_List_of_events)

- 
- 

[A body containing the vehicle’s provisioning certificate and the list
of the V2G Root CAs that the vehicle trusts.A header containing a
session ID and the body signature generated by the private key of the
provisioning certificate.The response to a certificate installation
request is, as the name implies, a certificate installation response
(“*certificate_installation_res*” parameter in the service
response)**.** It is the official format described by the ISO-15118-2
standard for carrying the SCCB in the vehicle (it can be interpreted by
the EV). It is also EXI and Base64 encoded.](#_List_of_events)

[**<u>Filtering and selection of SCCBs:</u>**](#_List_of_events)

[When receiving a certificate installation request, Gireve performs a
series of controls (detailed below) and then retrieves the valid SCCBs
in its CCP which are:](#_List_of_events)

1.  
2.  
3.  

[Associated with the vehicle PCID extracted from the PC provided in the
certificate installation request.Signed by a non-expired CPS leaf
certificate issued from a V2G Root CA trusted by the EV meaning that
V2GRoot was part of the list of Root Certificates passed in the
certificate installation request.Containing a Contract Certificate with
a validity period not expired.If one or more matching SCCBs are found,
they are then encoded in a certificate installation response format, and
the same session ID provided in the request is set in the
response.](#_List_of_events)

[All returned certificate installation responses are paired with an
*“owner_operator*” that identifies the eMSP managing the contract
certificate using country code and party id (emi3 operator ID). This
information is important because in ISO-15118-2, only one contract
certificate can be installed in the EV at a time. If multiple SCCBs are
compatible with the request and returned, the CPO selects one to send to
the vehicle. The CPO may then prefer to install one of those generated
by an eMSP with whom he has a valid roaming contract.](#_List_of_events)

[**<u>Description of the controls in place:</u>**](#_List_of_events)

[As mentioned, when receiving a certificate installation request, Gireve
performs all the necessary checks as described in the ISO-15118
standard:](#_List_of_events)

- 
- 
- 

[Conformity of the certificate installation request format.Validity of
the provisioning certificate provided in the request. This includes
Certificate chain validation, expiration check, revocation
check.Validity of the signature in the request.It is also possible that
Gireve does not have any valid SCCBs associated with this PCID and the
targeted V2G root certificates. If no data is available or if a check
fails, the service response will contain the attributes of a standard
error response format with a specific *“status_code”* and a
*“status_message”* describing the nature of the problem (see [Section
2.4.2](#response-format)). In addition, the response will also include a
certificate installation response (that can be forwarded to the EVCC) of
minimum size made of arbitrary XSD-compliant values and a
“*ResponseCode”* set to one of the values defined in the ISO-15118
standard according to the problem:](#_List_of_events)

- 
- 
- 
- 
- 
- 

[*FAILED_SignatureError* (signature of the request
invalid)*FAILED_SequenceError* (impossible to decode the EXI
request)*FAILED_CertChainError* (no certificate chain linked to the
PC)*FAILED_CertificateExpired* (PC expired)*FAILED_CertificateRevoked*
(PC revoked)*FAILED_NoCertificate_Available* (No SCCBs linked to the
PCID and the targeted V2G RootCAs) {](#_List_of_events)

[    "data": \[](#_List_of_events)

[        {](#_List_of_events)

[            "certificate_installation_res": "gJgCDEyMzQ1Njc4BFDGRAJgSATAgK0shiATAArSyGYBMACtLIZBAxMjM0NTY3ODlBQkNERQA"](#_List_of_events)

[        }](#_List_of_events)

[    \],](#_List_of_events)

[    "status_code": 2018,](#_List_of_events)

[    "status_message": "An element in the Provisioning Certificate chain is revoked",](#_List_of_events)

[    "timestamp": "2023-10-24T13:31:14Z"](#_List_of_events)

[}](#_List_of_events)

[Here is an example of a response in the provisioning certificate in the
request has been revoked:](#_List_of_events)

[**<u>To summarize</u>**:](#_List_of_events)

- 

[Gireve currently supports ISO-15118-2 certificate installation request.
The value to set in the “*iso_15118_version*” parameter is
“*urn:iso:15118:2:2013:MsgDef*](#_List_of_events)

- 

[In ISO-15118-2, only one contract certificate can be installed in the
EV at a time. If multiple “*certificate_installation_res”* are returned,
the CPO selects one to send to the vehicle. The *“owner_operator*”
parameter can help in this selection by identifying the EMSP that
manages the contract certificate contained in the
“*certificate_installation_res”*. The CPO can then prioritize the EMSPs
with which he has a valid roaming contract.](#_List_of_events)

- 

[Gireve performs all the necessary checks as described in the ISO-15118
standard. If no data is available or if a check fails, the service
response will be standard error response with a specific *“status_code”*
and a *“status_message”* describing the nature of the problem. In
addition, as required by the ISO-15118 standard, the response will also
include a “*certificate_installation_res”* of minimum size consisting of
arbitrary XSD-compliant values and a “*ResponseCode”* with the correct
value according to the problem.\<?xml version="1.0" encoding="UTF-8"
standalone="yes"?\>\
\<ns6:V2G_Message xmlns:ns6="urn:iso:15118:2:2013:MsgDef"
xmlns:ns5="http://www.w3.org/2000/09/xmldsig#"\
xmlns:ns7="urn:iso:15118:2:2013:MsgBody"
xmlns:ns2="urn:iso:15118:2:2010:AppProtocol"\
xmlns:ns4="urn:iso:15118:2:2013:MsgDataTypes"
xmlns:ns3="urn:iso:15118:2:2013:MsgHeader"\>\
\<ns6:Header\>\
\<ns3:SessionID\>3132333435363738\</ns3:SessionID\>\
\<ns3:Notification\>\
\<ns4:FaultCode\>UnknownError\</ns4:FaultCode\>\
\</ns3:Notification\>\
\</ns6:Header\>\
\<ns6:Body\>\
\<ns7:CertificateInstallationRes\>\
\<ns7:ResponseCode\>FAILED_CertificateRevoked\</ns7:ResponseCode\>\
\<ns7:SAProvisioningCertificateChain\>\
\<ns4:Certificate\>MA==\</ns4:Certificate\>\
\</ns7:SAProvisioningCertificateChain\>\
\<ns7:ContractSignatureCertChain\>\
\<ns4:Certificate\>MA==\</ns4:Certificate\>\
\</ns7:ContractSignatureCertChain\>\
\<ns7:ContractSignatureEncryptedPrivateKey
ns4:Id="id1"\>MA==\</ns7:ContractSignatureEncryptedPrivateKey\>\
\<ns7:DHpublickey ns4:Id="id3"\>MA==\</ns7:DHpublickey\>\
\<ns7:eMAID ns4:Id="id2"\>123456789ABCDE\</ns7:eMAID\>\
\</ns7:CertificateInstallationRes\>\
\</ns6:Body\>\
\</ns6:V2G_Message\>](#_List_of_events)

[This is the decoded certificate installation response
(certificate_installation_res) from the previous
error:](#_List_of_events)

#### 

#### 

#### [Manage roaming authentication workflow with eMAIds.](#_List_of_events)

[Gireve supports eMIP and OCPI roaming protocols. Roaming authentication
with eMAid uses the sames workflows and web services than with a classic
RFID token authentication.](#_List_of_events)

[End users, the eMSP customers, are identified in the eMSP's information
system, which assigns them an authentication media that can
be:](#_List_of_events)

- 
- 

[An RFID badge carrying a number (called RFID-UID) for "classic"
recharging.A digital certificate (the famous contract certificate) to be
installed in the vehicle for "Plug&Charge". This certificate carries an
identifier called eMAID (e-Mobility Account Identifier). In terms of
systems, these identifiers are contained in objects called
**authentication data** in eMIP and **tokens** in
OCPI.](#_List_of_events)

#### [Manage roaming authentication workflow with eMAIds in OCPI.](#_List_of_events)

[In OCPI, real-time authorization requests are processed via the [**POST
Token
« authorize »**](https://github.com/ocpi/ocpi/blob/release-2.1.1-bugfixes/mod_tokens.md#222-post-method)
flow between the CPO and Gireve Roaming platform.](#_List_of_events)

[In all OCPI token services, tokens for Plug&Charge contain the
**eMAID** value in the auth_id field and must be associated with the
**<u>OTHER</u>** type.](#_List_of_events)

[The OCPI protocol description for 2.1.1 version is available
[here](https://github.com/ocpi/ocpi/tree/release-2.1.1-bugfixes) and
Gireve OCPI implementation guide is available
[here](https://github.com/CNX-GIREVE/GIREVE_Tech_OCPI_V2.1.1).](#_List_of_events)

#### [Manage roaming authentication workflow with eMAIds in eMIP.](#_List_of_events)

[In eMIP, real-time authorization requests are processed via the
**eMIP_ToIOP_GetServiceAuthorisation** flow between the CPO and Gireve
Roaming platform.](#_List_of_events)

[In all eMIP authentication data services, authentication data for
Plug&Charge contains the **eMAID** value in the “userId” field and must
be associated with the **<u>EMP-SPEC</u>**
“userIdType”.](#_List_of_events)

[Gireve eMIP complete implementation guide is available
[here](https://www.gireve.com/wp-content/uploads/2022/09/Gireve_Tech_eMIP-V0.7.4_ProtocolDescription_1.0.14-en.pdf).](#_List_of_events)

### 

### 

[\
](#_List_of_events)

## [eMSP services guidelines](#_List_of_events)

### [<span id="_Creation_of_a" class="anchor"></span>Creation of a contract certificate and making it available in CCP for installation in EV.](#_List_of_events)

[<img src="docs/media/image7.png"
style="width:6.57534in;height:3.14302in" />](#_List_of_events)

[To create a Contract Certificate and make it available for installation
in the target EV, the eMSP must complete or delegate the following
actions:](#_List_of_events)

1.  
2.  
3.  1)  
    2)  
    3)  
4.  1.  
    2.  
    3.  
    4.  
5.  

[**Generate a new key pair** for the future Contract Certificate in a
secure environment.**Obtain a Contract Certificate** associated to that
key pair issued from an eMSP SubCA2.**Create a Contract Certificate
bundle (CCB)**. Creating the bundle requires the following additional
tasks to be performed beforehand:Retrieve the OEMs Root certificates
from an RCP to add them in the system trust store to validate the OEM
Provisioning Certificate chains. This needs to be done regularly as new
OEMs Root Certificates might be available over the time. Fetching the PC
linked to the eMSP’s Customer’s PCID from a PCP.Verifying the validity
of the retrieved PC before generating the bundle (certificate chain
valid and linked to a trusted OEM Root. Certificate not expired and not
revoked).**Sign the Contract Certificate Bundle** with the private key
of a CPS leaf certificate (it becomes then a SCCB). This action requires
to perform the following additional tasks beforehand:Retrieve the eMSPs
Root certificates from an RCP and add them in the system trust store to
validate the eMSP Contract Certificate chains from the CCBs. This needs
to be done regularly as new eMSP Root Certificates might be available
over the time. If the entity issuing the Contract Certificate (step 2)
and signing the bundle (step 4) is the same actor, this step might be
optional. Generate a new key pair for the future CPS Leaf certificate in
a secure environment.Obtain a Leaf CPS Certificate associated with that
key pair issued from a CPS SubCA2.Verifying the validity of the CC from
the CCB before signing it (certificate chain valid and linked to a
trusted eMSP Root. Certificate not expired and not revoked).**Make the
SCCB available in a CCP** so it can be fetched and installed by OEMs or
CPOs.Gireve strongly recommends to the EMSP the use of the [Create CC,
build & sign the CCB and store in
CCP](https://gireve-apis.stoplight.io/docs/pncp/yuu57zepf5oaf-create-cc-build-and-sign-the-ccb-and-store-in-ccp),
also known as "Build Sign Store" which covers all the required actions
for the EMSP. This service minimizes the EMSP's implementation
requirements and eliminates the need to invest in an expensive PKI
infrastructure (with a Certificate Manager, HSMs, CRL distribution
points or OCSP responders).](#_List_of_events)

[Gireve provides several services from the PNCP protocol that perform
one, multiples or all of these actions.](#_List_of_events)

#### [Creation of a contract certificate and a contract certificate bundle.](#_List_of_events)

[The actions "Generate a new Key Pair" (step 1) and "Create Contract
Certificate Bundle"(step 3) must be performed by the same actor. The
creation of the CCB requires the possession of the Contract Certificate
private key and this private key must never circulate unencrypted and
outside the specific installation workflows defined in the ISO-15118
standard.](#_List_of_events)

##### [Option 1: Gireve generates the CC key pair and the CCB.](#_List_of_events)

[Gireve exposes the PNCP services [Create a CC and build
CCB](https://gireve-apis.stoplight.io/docs/pncp/wstbyvxtxtnuy-create-a-cc-and-build-ccb)
and [Create CC, build & sign the CCB and store in
CCP](https://gireve-apis.stoplight.io/docs/pncp/yuu57zepf5oaf-create-cc-build-and-sign-the-ccb-and-store-in-ccp).
Both services take care of the creation of a new certificate key pair,
the issuance of a contract certificate and the creation of the Contract
Certificate Bundle associated to the CC and targeted PC. The second
service will also sign the bundle and store it in Gireve
PCP.](#_List_of_events)

[The eMSP must simply here specify the eMAId (E-Mobility Account
Identifier) that will be applied to the Common Name of the issued
Contract Certificate and the PCID corresponding to the vehicle (the PCID
of an EV is normally communicated by the OEM to the buyer. It must be
specified to the eMSP when activating the plug and charge on an
EV).](#_List_of_events)

[The eMSP may also choose to specify a specific *“certificate_profile”*
that determines exactly which SuBCA2 will issue the Contract
Certificate, the validity period of that certificate and how the Subject
DN of that certificate will be set (see [Section
3.3.1](#certificates-profiles-definition-and-usage) on certificate
profiles). This parameter is optional. If not set, the default
*“certificate_profile”* configured for this operator during the
technical onboarding will be used.](#_List_of_events)

##### [Option 2: The eMSP generates the CC key pair and the CCB.](#_List_of_events)

[After the creation of a key pair on its own, the eMSP can choose to
obtain its Contract Certificate by using the PNCP enrolment services
exposed by Gireve as detailed in [Section
3.3.2](#leaf-certificate-enrolment-and-obtention-of-linked-subcas).](#_List_of_events)

[As a reminder, when creating a new key pair for a contract certificate,
the eMSP must ensure the key pair is based on **secp256r1** elliptic
curve as required by the ISO-15118-2 standard. Gireve will verify this
and reject the enrolment request if it is not
applied.](#_List_of_events)

[Remember that private keys should be protected. eMSP is bound to its
MO-Root by an agreement regarding security and its MO-Root's certificate
policy.](#_List_of_events)

[To be able to generate the bundle the eMSP must:](#_List_of_events)

- 
- 

[Be able to fetch the PC linked to the eMSP’s Customer’s PCID from a
PCP. Retrieve the OEMs Root certificates from an RCP to be able to
validate the PC. As a PCP, Gireve offers a PNCP service to retrieve a PC
from a PCID. It is described in [Section
3.6.5](#_Retrieve_an_OEM)](#_List_of_events)

[As an RCP, Gireve offers a PNCP service to retrieve the OEM Root
Certificates. It is described in [Section
3.6.6](#_Retrieve_OEM_Root)](#_List_of_events)

[The eMSP can then create the Contract Certificate Bundle using the
public key of the Provisioning Certificate.](#_List_of_events)

[***<u>Note:</u>** Once the bundle has been generated, the eMSP must
remove the unencrypted private key from its system for security reasons
and delete if from any storage.*](#_List_of_events)

[***<u>Note 2</u>**: The unencrypted private key must never be logged or
traced.*](#_List_of_events)

<span id="_Signing_the_contract" class="anchor"></span> [Signing the
contract certificate bundle](#_List_of_events)

[Gireve also takes on the role of Certificate Provisioning Service and
presents PNCP services that signs the contract certificate bundle in
their process.](#_List_of_events)

[The signing of the Contract Certificate Bundle by Gireve is included in
the [Create CC, build & sign the CCB and store in
CCP](https://gireve-apis.stoplight.io/docs/pncp/yuu57zepf5oaf-create-cc-build-and-sign-the-ccb-and-store-in-ccp)
service process. It also makes available the SCCB into Gireve’s
CCP.](#_List_of_events)

[Gireve also offers two services that takes a Contract Certificate
Bundle as an input and return a Signed Contract Certificate Bundle in
the response : [Sign a CCB and return
SCCB](https://gireve-apis.stoplight.io/docs/pncp/b9rrqqo23czpv-sign-a-ccb-and-return-sccb)
and [Sign a CCB and store SCCB in
CCP](https://gireve-apis.stoplight.io/docs/pncp/6ed4bedec7e9d-sign-a-ccb-and-store-sccb-in-ccp).
The latter one also makes available the SCCB into Gireve’s
CCP.](#_List_of_events)

[These two services require to specify the whole provisioning
certificate used to generate the CCB.](#_List_of_events)

[If a EMSP doesn’t use Gireve Certificate enrollment services to
generate its Contract Certificates, it must make its EMSP Root CA
available in Gireve's RCP as described in [Section
3.6.4](#section-4).](#_List_of_events)

[Gireve recommends using the "[Create CC, build & sign the CCB and store
in
CCP](https://gireve-apis.stoplight.io/docs/pncp/yuu57zepf5oaf-create-cc-build-and-sign-the-ccb-and-store-in-ccp)".
This is much more efficient and simpler than combining the "[Create a CC
and build
CCB](https://gireve-apis.stoplight.io/docs/pncp/wstbyvxtxtnuy-create-a-cc-and-build-ccb)"
service with the two possible signing services.](#_List_of_events)

#### [Storing the SCCB in Gireve CCP](#_List_of_events)

[Adding an SCCB to the Gireve CCB is handled by two
services:](#_List_of_events)

- 
- 

[[Create CC, build & sign the CCB and store in
CCP](https://gireve-apis.stoplight.io/docs/pncp/yuu57zepf5oaf-create-cc-build-and-sign-the-ccb-and-store-in-ccp),
which also generates the key pair, the Contract Certificate, the CCB and
the SCCB beforehand.[Sign a CCB and store SCCB in
CCP](https://gireve-apis.stoplight.io/docs/pncp/6ed4bedec7e9d-sign-a-ccb-and-store-sccb-in-ccp),
which takes as an input a CCB and the linked OEM provisioning
certificate and returns an SCCB after storing it in Gireve
CCP.](#_List_of_events)

### [Contract certificate renewal](#_List_of_events)

[If the eMSP delegates to Gireve the creation of the contract
certificate key pairs, the issuance of the contract certificates and the
creation of the Contract Certificate Bundles, it uses then either the
[Create CC, build & sign the CCB and store in
CCP](https://gireve-apis.stoplight.io/docs/pncp/yuu57zepf5oaf-create-cc-build-and-sign-the-ccb-and-store-in-ccp)
or the [Create a CC and build
CCB](https://gireve-apis.stoplight.io/docs/pncp/wstbyvxtxtnuy-create-a-cc-and-build-ccb)
service. To renew a contract certificate, the eMSP simply calls again
one of these services and specifies the eMAId of the contract
certificate it wants to renew.](#_List_of_events)

[If the eMSP used Gireve certificates enrolment services, [Enroll a
certificate
(PNCP)](https://gireve-apis.stoplight.io/docs/pncp/afc0baf98a6e1-enroll-a-certificate-pncp)
or [Enroll a certificate (EST
protocol)](https://gireve-apis.stoplight.io/docs/pncp/7dd53d389f659-enroll-a-certificate-est-protocol),
to obtain its Contract Certificates (meaning it generates itself the key
pair and creates itself the bundle), it can use the same enrolment
services for its certificate renewal as described in [Section
3.3.3.](#renewal-of-a-leaf-certificate)](#_List_of_events)

### 

### [Consultation of enrolled Contract Certificate](#_List_of_events)

[eMSPs may use the Certificate Consultation Services to review or export
the Contract Certificates they have enrolled through the platform. These
services are intended for consultation and reporting use cases and do
not replace the dedicated lifecycle operations used to create, renew or
revoke certificate](#_List_of_events)

### [Metadata usage for eMSPs](#_List_of_events)

[eMSPs may use metadata to classify the Contract Certificates they
create through the platform according to their own business organization
needs. This metadata can then be reused in Certificate Consultation
Services to simplify reporting, filtering and internal
monitoring.](#_List_of_events)

### [Contract certificate expiration notification](#_List_of_events)

[Contract Certificates have a standard lifetime of 2 years. To assist
eMSPs in anticipating renewals, Gireve triggers a webhook notification
(pki.emsp.contract.certificate.expiring.soon) 50 days prior to the
certificate's expiration date. Operators must subscribe to this event to
ensure continuous roaming authentication for their
customers.](#_List_of_events)

[To prevent spam and ensure operators receive one alert per expiring
certificate, Gireve flags the certificate internally as soon as the
event is successfully emitted to the notification queue. For more
information about notifications, please refer to
<span class="mark">Section 3.5</span> of this
document.](#_List_of_events)

### [<span id="_Contract_certificate_revocation" class="anchor"></span>Contract certificate revocation and removal from CCP](#_List_of_events)

[It is important to distinguish the contract certificate revocation and
the contract certificate deactivation in the Gireve CCP (acting the
revocation of a CC in Gireve CCP). Depending on the case, some of the
PNCP services exposed by Gireve will take only one action or both
actions.](#_List_of_events)

[<img src="docs/media/image8.png"
style="width:4.37386in;height:5.63703in"
alt="Une image contenant texte, capture d’écran, Parallèle, diagramme Description générée automatiquement" />](#_List_of_events)

#### [Option 1: Gireve created the contract certificate and the bundle.](#_List_of_events)

[<img src="docs/media/image9.png"
style="width:5.30597in;height:2.06578in"
alt="Une image contenant texte, capture d’écran, Police, ligne Description générée automatiquement" />](#_List_of_events)

[In this case, the eMSP used either the [Create CC, build & sign the CCB
and store in
CCP](https://gireve-apis.stoplight.io/docs/pncp/yuu57zepf5oaf-create-cc-build-and-sign-the-ccb-and-store-in-ccp)
or the [Create a CC and build
CCB](https://gireve-apis.stoplight.io/docs/pncp/wstbyvxtxtnuy-create-a-cc-and-build-ccb)
service to generate the contract certificate (and the
bundle).](#_List_of_events)

[To revoke a contract certificate issued this way the eMSP must call
either [Revoke a
CC](https://gireve-apis.stoplight.io/docs/pncp/fxqkvxwoijkv8-revoke-a-cc)
or [Deactivate an
eMAId](https://gireve-apis.stoplight.io/docs/pncp/ea6ea0c1989ac-deactivate-an-e-ma-id).
The first service will target a specific Contract Certificate identified
by the pair serial number (In decimal value) and Issuer DN, the second
service will target all Contract Certificates linked to the requesting
eMSP and associated to the eMAId set in the request parameter. All
targeted contract certificates are first revoked by the Certificate
Authority that issued them. Then the eventual SCCBs containing these now
revoked contract certificates are deleted from Gireve’s
CCP.](#_List_of_events)

[***<u>Note</u>**: After a revocation the CA needs to update its CRL and
add the new revoked certificate. This update is done periodically every
few hours (up to a day). Therefore, if you revoke a certificate and
immediately check the revocation status with an OCSP call or by
downloading the CRL, the certificate will still be displayed as valid
until the CRL is updated.*](#_List_of_events)

[***<u>Note 2</u>**: Services [Revoke a
certificate](https://gireve-apis.stoplight.io/docs/pncp/k1cwhljgcbw3z-revoke-a-certificate)
and [Act revocation of a CC in
CCP](https://gireve-apis.stoplight.io/docs/pncp/rkknin0bix89l-act-revocation-of-a-cc-in-ccp)
are to be specifically applied on Contract Certificates issued by the
generic enrolment services (see section below). If called in this case
the request will be rejected.*](#_List_of_events)

#### [Option 2: the eMSP generated the CC key pair and the certificate bundle.](#_List_of_events)

[<img src="docs/media/image10.png"
style="width:5.61194in;height:2.18754in"
alt="Une image contenant texte, capture d’écran, Police, ligne Description générée automatiquement" />](#_List_of_events)

[We assume here that the eMSP used Gireve certificates enrolment
services, [Enroll a certificate
(PNCP)](https://gireve-apis.stoplight.io/docs/pncp/afc0baf98a6e1-enroll-a-certificate-pncp)
or [Enroll a certificate (EST
protocol)](https://gireve-apis.stoplight.io/docs/pncp/7dd53d389f659-enroll-a-certificate-est-protocol),
to obtain its Contract Certificates. If the eMSP didn’t enrolled its CC
with Gireve’s PKI services, Gireve then cannot revoke the CC as the
revocation can only be performed by the Certificate Authority that
issued the certificate.](#_List_of_events)

[In this case, the service to use to revoke a Contract Certificate is
[Revoke a
certificate](https://gireve-apis.stoplight.io/docs/pncp/k1cwhljgcbw3z-revoke-a-certificate)
as described in [Section 3.3.4](#revocation-of-a-leaf-certificate).
**<u>This service will only perform the revocation action</u>**. The
eventual SCCB in Gireve’s CCP containing the revoked certificate will
remain in the CCP.](#_List_of_events)

[After revoking a contract certificate, to act this revocation, meaning
to remove all the SCCB from Gireve CCP that are linked to a revoked
certificate, the eMSP must call either [Act revocation of a CC in
CCP](https://gireve-apis.stoplight.io/docs/pncp/rkknin0bix89l-act-revocation-of-a-cc-in-ccp)
or [Deactivate an
eMAId](https://gireve-apis.stoplight.io/docs/pncp/ea6ea0c1989ac-deactivate-an-e-ma-id).
The first service will target a specific Contract Certificate identified
by the pair serial number (in decimal value) and Issuer DN, the second
service will target all Contract Certificates linked to the requesting
eMSP and associated to the eMAId set in the request
parameter.](#_List_of_events)

[***<u>Note</u>**: The [Deactivate an
eMAId](https://gireve-apis.stoplight.io/docs/pncp/ea6ea0c1989ac-deactivate-an-e-ma-id)
service will not also handle the revocation of the targeted CCs as
described in the previous workflow where Gireve generated the CC and the
bundle itself. It is essential to call the [Revoke a
certificate](https://gireve-apis.stoplight.io/docs/pncp/rs5onohqhyyi2-revoke-a-certificate)
service on that certificate beforehand.*](#_List_of_events)

[***<u>Note 2:</u>** Services [Revoke a
CC](https://gireve-apis.stoplight.io/docs/pncp/fxqkvxwoijkv8-revoke-a-cc)
is to be specifically applied in the previous workflow where Gireve
generated the CC and the bundle itself. If called in this case the
request will be rejected.*](#_List_of_events)

### [Making the eMSP Root certificate available in an RCP.](#_List_of_events)

[If an eMSP manages its own Root Certificate, it must make it available
in Gireve’s RCP. This is necessary because the CPS and CPO need this
root certificate to validate the eMSP’s Contract Certificates. Without
this information, these actors will reject the eMSP's Contract
Certificates. This includes Gireve that acts as a CPS when the eMSP call
the PCNP signing services as described in [Section
3.6.1.2.](#_Signing_the_contract)](#_List_of_events)

[For all these reasons, all eMSP connected to Gireve's Trust platform
are required to make their root certificates available in Gireve’s
RCP.](#_List_of_events)

[The process for making available a Root Certificate in Gireve’s RCP us
described [Section 3.4.1](#section-4)](#_List_of_events)

### [<span id="_Retrieve_an_OEM" class="anchor"></span>Retrieve an OEM PC from a PCID](#_List_of_events)

[If the eMSP generates the contract certificate bundle itself and does
not delegate the task to Gireve, then the eMSP will need to retrieve the
PC that is associated to its customer PCID in a PCP and to verify the
validity of that PC before using it to generate the
bundle.](#_List_of_events)

[As a PCP, Gireve presents the PNCP service [Get PC by
PCID](https://gireve-apis.stoplight.io/docs/pncp/yemwrjvxxsjoj-get-pc-by-pcid)
that will take as param input a PCID and return the full provisioning
certificate linked to that PCID including its certificate
chain.](#_List_of_events)

[***<u>Note</u>**: Gireve’s PCP only return actives provisioning
certificate. Meaning they are not expired or*
*revoked.*](#_List_of_events)

[***<u>Note 2:</u>** If multiple actives PCs share the same PCID (in
case of a PC renew during the transition period), Gireve PCP will send
back the most recent version of the PC.*](#_List_of_events)

### [Check an OEM PC from a PCID](#_List_of_events)

[If an eMSP delegates the creation of the contract certificate and
bundle to Gireve, they may first want to verify whether the PCID
provided by their customer is valid and associated with a PC in Gireve’s
PCP.](#_List_of_events)

[To facilitate this, Gireve, as a PCP, offers the **PNCP service** Check
a PCID in PCP, a streamlined and faster alternative to Get PC by PCID.
This service takes a **PCID** as input and returns confirmation if the
PCID is valid and linked to a PC in Gireve’s PCP; otherwise, it provides
an error response.](#_List_of_events)

### [<span id="_Retrieve_OEM_Root" class="anchor"></span>Retrieve OEM Root Certificate in Gireve RCP](#_List_of_events)

[**If the eMSP generates the contract certificate bundle itself and does
not delegate the task to Gireve**, then the eMSP will need to retrieve
the PC that is associated to its customer PCID in a PCP and verify the
validity of that PC before using it to generate the
bundle.](#_List_of_events)

[To verify the validity of the PC, the eMSP must retrieve the OEM Root
Certificate from Gireve RCP like Gireve’s one.](#_List_of_events)

[The service to fetch Root Certificates from Gireve RCP is described in
Section 3.4.2.](#_List_of_events)

### [Be notified if SCCB is removed or retrieved from Gireve CCP](#_List_of_events)

[As explained in Section 3.5, the eMSP can receive webhook notifications
about the following events related to their SCCBs:](#_List_of_events)

- 
- 
- 
- 

[emsp.provisionning.certificate.removedemsp.provisionning.certificate.revokedemsp.provisionning.certificate.updatedemsp.contract.certficate.delivered](#_List_of_events)

[The first three events indicate that the SCCB has been removed from the
Gireve CCP due to the OEM deleting, revoking, or updating the
Provisioning Certificate associated with the Contract
Certificate.](#_List_of_events)

[In such cases, if the Contract Certificate has not yet been installed
in the vehicle, the eMSP must regenerate the data using the new
Provisioning Certificate.](#_List_of_events)

[The last event notifies the eMSP that one of their SCCBs has been
retrieved by an OEM or a CPO for Contract Certificate installation in
the EV. However, retrieval does not guarantee that the installation was
successfully completed afterward.](#_List_of_events)

### [Manage roaming authentication workflow with eMAIds.](#_List_of_events)

[Gireve supports eMIP and OCPI roaming protocols. Roaming authentication
with eMAid uses the sames workflows and web services than with a classic
RFID token authentication.](#_List_of_events)

[End user, the eMSP customers, are identified in the eMSP's information
system, which assigns them an authentication media that can
be:](#_List_of_events)

- 
- 

[An RFID badge carrying a number (called RFID-UID) for "classic"
recharging.A digital certificate (the famous contract certificate) to be
installed in the vehicle for "Plug&Charge". This certificate carries an
identifier called eMAID (E-Mobility Account Identifier). In terms of
systems, these identifiers are contained in objects called
"**authentication data**" in eMIP and "**tokens**" in
OCPI.](#_List_of_events)

#### [Manage roaming authentication workflow with eMAIds in OCPI.](#_List_of_events)

[In OCPI, real-time authorization requests are processed via the [**POST
Token
« authorize »**](https://github.com/ocpi/ocpi/blob/release-2.1.1-bugfixes/mod_tokens.md#222-post-method)
flow between Gireve Roaming platform and the eMSP.](#_List_of_events)

[In all OCPI token services, tokens for Plug&Charge contain the
**eMAID** value in the auth_id field and must be associated with the
**<u>OTHER</u>** type.](#_List_of_events)

[The OCPI protocol description for 2.1.1 version is available
[here](https://github.com/ocpi/ocpi/tree/release-2.1.1-bugfixes) and
Gireve OCPI implementation guide is available
[here](https://github.com/CNX-GIREVE/GIREVE_Tech_OCPI_V2.1.1).](#_List_of_events)

#### [Manage roaming authentication workflow with eMAIds in eMIP.](#_List_of_events)

[In eMIP, real-time authorization requests are processed by
**eMIP_FromIOP_GetServiceAuthorisation** between the Gireve Roaming
platform and the eMSP.](#_List_of_events)

[In all eMIP authentication data services, authentication data for
Plug&Charge contain the **eMAID** value in the “userId” field and must
be associated with the **<u>EMP-SPEC</u>**
“userIdType”.](#_List_of_events)

[Gireve eMIP complete implementation guide is available
[here](https://www.gireve.com/wp-content/uploads/2022/09/Gireve_Tech_eMIP-V0.7.4_ProtocolDescription_1.0.14-en.pdf).](#_List_of_events)

### 

### 

## [OEM services guidelines](#_List_of_events)

### [Installation of all necessary certificates in the EV](#_List_of_events)

#### [Obtain a PC certificate and its linked SubCAs](#_List_of_events)

[The services for creating a Provisioning Certificate and retrieving its
associated SubCAs are described in [Section
3.3.2](#leaf-certificate-enrolment-and-obtention-of-linked-subcas) of
this document.](#_List_of_events)

[As stated there, it is important to note that the OEM must include the
associated SubCAs along with the Provisioning Certificate when making it
available in a PCP to allow the PCP to validate the PC before
integrating it and later the eMSP to validate the PC again before using
it in a Contract Certificate Bundle](#_List_of_events)

#### [Retrieve the list of V2G Root certificates from Gireve RCP](#_List_of_events)

[**The OEM needs to retrieve and install** in their EV’s trust store
**the** **V2G Root CAs**. This is necessary so the vehicle can
validate:](#_List_of_events)

- 
- 

[the SECC certificate chain when the EV is connected to the charging
point. the CPS certificate chain in the SCCB before installing a
contract certificate. As some V2G Root CAs might be added with time in
the RCP, the OEM may call the RCP from regularly to update the trust
store of their EV and ensure their full compatibility with the actors of
the Plug&Charge ecosystem.](#_List_of_events)

[The service to retrieve V2G Root certificates is Get RootCA
certificates as described in Section 3.4.2.](#_List_of_events)

#### [Install a contract certificate in the EV.](#_List_of_events)

[There are two workflows for installing a contract in a vehicle:
Installation via the CPO and installation via the OEM. Here, we focus on
the installation of contract certificates by OEMs.](#_List_of_events)

[Gireve presents two PNCP services enabling OEMs to retrieve the Signed
Contracts Certificates Bundles (SCCB) which can be transmitted to the
vehicle for Contract Certificate installation:](#_List_of_events)

- 
- 

[[Get SCCBs by
Certificate-Installation-Request](https://gireve-apis.stoplight.io/docs/pncp/m3c3u5t2098hj-get-scc-bs-by-certificate-installation-request)
[Get SCCBs linked to
PCID](https://gireve-apis.stoplight.io/docs/pncp/ke5ca08wey2mu-get-scc-bs-linked-to-pcid)<img src="docs/media/image11.png"
style="width:6.28371in;height:2.992in" />](#_List_of_events)

##### [Option 1: Using the Get SCCBs by Certificate-Installation-Request service.](#_List_of_events)

[[Get SCCBs by
Certificate-Installation-Request](https://gireve-apis.stoplight.io/docs/pncp/m3c3u5t2098hj-get-scc-bs-by-certificate-installation-request)
is a service also used by CPOs to install a contract certificate in an
EV. It retrieves the SCCBs associated to a
*CertificateInstallationRequest* emitted by the EV. The SCCBs are
returned in an ISO-15118 *CertificateInstallationResponse* format, in
EXI and Base64 encoded. A detailed explanation of this service can be
found in [Section 3.5.3](#_Install_the_contract).](#_List_of_events)

##### [Option 2: Using the Get SCCBs linked to PCID service.](#_List_of_events)

[An OEM can only pull the SCCBs linked to its own Provisioning
Certificates from Gireve's CCP.](#_List_of_events)

[[Get SCCBs linked to
PCID](https://gireve-apis.stoplight.io/docs/pncp/ke5ca08wey2mu-get-scc-bs-linked-to-pcid)
is an OEM-only service. It retrieves the SCCBs associated with a PCID.
The format of the SCCBs returned in the response can be selected and can
be in JSON, in EXI or both.](#_List_of_events)

[**<u>Selection of the Format:</u>** The selection of the return format
of the SCCB format is done with the request query parameter
*“sccb_format*” that can take the following values:](#_List_of_events)

- 
- 
- 

[***“sccb_format=JSON***”. This is the default value, meaning if the
header is not present in the request, this format will be considered.
With this configuration the SCCBs are returned in JSON in the response
object *“signed_contract_certificate_bundle”*. ***“sccb_format=EXI”.***
With this configuration the SCCBs are returned in the response string
“*certificate_installation_res”* in EXI format and Base64
encoded.***“sccb_format=ALL***, with this configuration, each SCCBs will
be returned in EXI in the response String
**“***certificate_installation_res”* and in JSON in the response object
*“signed_contract_certificate_bundle”*.](#_List_of_events)

[**<u>Selection of a specific PC:</u>** The PCID set as input parameter,
targets most of the time one PC. However, particularly in the case of a
PC renewal, a PCID may target more than one active PC. For this reason,
optional parameters *“serial_number”* (decimal format) and *“issuer_dn”*
can also be set to ensure that only the SCCBs associated with a
particular PC are pulled.](#_List_of_events)

[**<u>Selection of a SCCB:</u>** All returned SCCBs are paired with an
*“owner_operator*” that identifies the eMSP managing the contract
certificate using country code and party id (emi3 operator ID)
pair.](#_List_of_events)

### [PC certificate lifecyle management](#_List_of_events)

#### [Renew a PC certificate.](#_List_of_events)

[The same Enrolment services used to generate a PC can be used for a PC
renewal (see [Section
3.3.3](#renewal-of-a-leaf-certificate)).](#_List_of_events)

[It is important to note that the renewal of a PC will not replace the
old PC in Gireve’s PCP. The update of a PC in Gireve PCP is performed by
another service as described in [Section
3.7.3.2](#_Updating_a_provisioning).](#_List_of_events)

#### [PC certificate expiration notification](#_List_of_events)

[Provisioning Certificates have a long lifetime (typically 5 years). To
help OEMs manage this lifecycle without service interruption, Gireve
issues an early warning webhook notification
(pki.oem.provisionning.certificate.expiring.soon) 180 days before
expiration. Upon receiving this event, OEMs should schedule the
generation and provisioning of a new PC.](#_List_of_events)

[To prevent spam and ensure operators receive one alert per expiring
certificate, Gireve flags the certificate internally as soon as the
event is successfully emitted to the notification queue. For more
information about notifications, please refer to
<span class="mark">Section 3.5</span> of this
document.](#_List_of_events)

#### [PC certificate revocation.](#_List_of_events)

[It is also important to note that a PC revocation will not
automatically remove that PC from Gireve PCP nor deactivate the SCCB
linked to this PC’s PCID. To do that another action needs to be perform
by the OEM. The action of acting the revocation of the PC. This is
detailed in [Section 3.7.3.3](#_Act_the_revocation).](#_List_of_events)

[Please refer to the [Section 3.3.4](#revocation-of-a-leaf-certificate)
of this document.](#_List_of_events)

#### [Consultation of enrolled Contract Certificate](#_List_of_events)

[OEMs may use the Certificate Consultation Services to review or export
the Provisioning Certificates they have enrolled through the platform.
These services provide a self-service view of enrolled certificate data
and can support operational follow-up or audit
preparation.](#_List_of_events)

#### [Classification of SECC data with Metadata](#_List_of_events)

[OEMs may use metadata to classify the PC certificates they enroll
through the platform according to their own operational criteria. This
metadata can then be reused in Certificate Consultation Services to find
or export a targeted subset of certificates more
easily.](#_List_of_events)

### [Provision and administration of PCs in Gireve pools](#_List_of_events)

#### [Making a provisioning certificate available in Gireve PCP](#_List_of_events)

[The service to make a provisioning certificate available in Gireve’s
PCP is [Add a PC in
PCP](https://gireve-apis.stoplight.io/docs/pncp/wjijwh6psp6xl-add-a-pc-in-pcp)](#_List_of_events)

[The OEM must include in the request:](#_List_of_events)

- 
- 
- 
- 
- 

[The OEM leaf Provisioning Certificate, The SubCAs (intermediates
certificates), The ISO-15118 versionThe list of V2G Root certificates
that are trusted by the EV.The parameter *“old_pcid”* has to specified
only for updating a PC already included in Gireve PCP. The explanations
on that process are detailed in the next section. We consider here that
this parameter is not set by the requester.](#_List_of_events)

[The provisioning certificates and the SubCA must be passed in Base64
PEM format without headers or line breaks. The SubCAs needs to be
ordered in the list from lowest certificate authority to highest
certificate authority.](#_List_of_events)

[Gireve currently supports ISO 15118-2 certificate. The value to set in
the “*iso_15118_version*” parameter is
“*urn:iso:15118:2:2013:MsgDef”*](#_List_of_events)

[The parameter “*v2g_root_ca_key_identifier_list”* contain the list of
V2G Root Certificates trusted by the EV. The V2G Root CA are identified
by their *“serial_id”* (in decimal format) and *“<u>issuer_dn”</u>*
(equals to the subject since Root CA are auto
issued).](#_List_of_events)

[When Gireve receives an [Add a PC in
PCP](https://gireve-apis.stoplight.io/docs/pncp/wjijwh6psp6xl-add-a-pc-in-pcp)
request from the OEM, it will first validates of the provisioning
certificate. This means verifying that the certificate chain is
associated to a Trusted OEM Root CA and that the chain is valid
(including expiration and revocation controls). Therefore, if the OEM
has not communicated its OEM Root CA to Gireve in advance, all PCs from
this OEM will be rejected. To do so please see [Section
3.7.4](#_Make_an_OEM).](#_List_of_events)

[\
](#_List_of_events)

#### [Updating a provisioning certificate in Gireve PCP](#_List_of_events)

[Updating a PC in the Gireve PCP is also done with the [Add a PC in
PCP](https://gireve-apis.stoplight.io/docs/pncp/wjijwh6psp6xl-add-a-pc-in-pcp)
service. The difference with the insert is that we use here of the
*“old_pcid”* property in the request body.](#_List_of_events)

[In this case, we also apply all the checks on the validity of the PC
(verification of the chain, expiration and
revocation).](#_List_of_events)

[Gireve supports the following cases:](#_List_of_events)

- 
- 

[Updating a PC with a new version with the same PCID (old_pcid and new
pcid are equal and correspond to a PC in Gireve's PCP).Update of a PC in
the PCP by a new version with a different PCID (old_pcid corresponding
to a PC in Gireve's PCP and new PCID not referenced in Gireve's
PCP).](#_List_of_events)

[Gireve rejects the following cases:](#_List_of_events)

- 

[Updating a PC in Gireve's PCP with a new version with a different PCID
that also corresponds to an existing PC (different old_pcid and new
PCID. New PCID already referenced in Gireve's PCP).](#_List_of_events)

#### [<span id="_Act_the_revocation" class="anchor"></span>Act the revocation of a provisioning certificate in Gireve PCP](#_List_of_events)

[After revoking an OEM Provisioning Certificate, the OEM **must** remove
that PC from Gireve PCP and deactivate the SCCB linked to this PC’s PCID
in Gireve CCP. The process is called “Acting the revocation of a
Provisioning Certificate”. In order to do so, the OEM must call the
service [Act revocation of a PC in
PCP](https://gireve-apis.stoplight.io/docs/pncp/9631ac36e5e6a-act-revocation-of-a-pc-in-pcp).](#_List_of_events)

[This service will target the Provisioning Certificate by identifying it
with the serial number (in decimal value) and Issuer DN set in the
request.](#_List_of_events)

[***<u>Note</u>**: Gireve does not check the revocation status of the
Provisioning Certificate before performing the actions in the [Act
revocation of a PC in
PCP](https://gireve-apis.stoplight.io/docs/pncp/9631ac36e5e6a-act-revocation-of-a-pc-in-pcp)
service. If the OEM has not revoked the Provisioning Certificate before
and calls, the PC will be removed from Gireve PCP and the linked SCCBs
will be deactivated from Gireve CCP anyway.*](#_List_of_events)

#### [Removing a provisioning certificate in Gireve PCP](#_List_of_events)

[The [Delete a PC in
PCP](https://gireve-apis.stoplight.io/docs/pncp/2dze978qcx6ao-delete-a-pc-in-pcp)
service will, as its name suggests, enable an OEM to remove a
Provisioning Certificate from the Gireve PCP.](#_List_of_events)

[An OEM can only delete its own Provisioning Certificates from Gireve's
PCP.](#_List_of_events)

[Furthermore, the deletion of a Provisioning Certificate in Gireve’s PCP
with [Delete a PC in
PCP](https://gireve-apis.stoplight.io/docs/pncp/2dze978qcx6ao-delete-a-pc-in-pcp)
will deactivate the eventual SCCBs associated to that Provisioning
Certificate in Gireve’s CCP.](#_List_of_events)

[The PCID set as input parameter, targets what PC to remove from the
Gireve PCP. Most of the time, a PCID targets exactly one PC. However,
particularly in the case of a PC renewal, a PCID may target more than
one active PC. For this reason, optional parameters *“serial_number”*
(decimal format) and *“issuer_dn”* can also be set to ensure to target
exactly the right PC.](#_List_of_events)

[***<u>Note:</u>** If only is the PCID is set as an input parameter by
the operator and that PCID matches with multiples valid PC associated to
that operator, all the targeted PC will be deleted from Gireve
PCP.*](#_List_of_events)

### [<span id="_Make_an_OEM" class="anchor"></span>Make an OEM Root available in Gireve RCP.](#_List_of_events)

[If an OEM manages its own OEM Root Certificate, it must make it
available on a Gireve’s RCP. This is necessary because the PCP and eMSP
need this root certificate to validate the OEM's PCs. Without this
information, these actors will reject the OEM's PC. This includes Gireve
as a PCP and an eMSP delegate.](#_List_of_events)

[For all these reasons, all OEMs connected to Gireve's Trust platform
are required to make their root certificates available in Gireve’s
RCP.](#_List_of_events)

[The process for making available a Root Certificate in Gireve’s RCP us
described [Section 3.4.1.](#section-4)](#_List_of_events)

### [Be notified if SCCB linked to OEM’s PC is added or removed from Gireve CCP.](#_List_of_events)

[As detailed in Section 3.5, the OEMs can receive webhook notifications
about the following events related to their EVs:](#_List_of_events)

- 

[oem.contract.certificate.available](#_List_of_events)

- 

[oem.contract.certificate.revoked](#_List_of_events)

[The first event indicates that an SCCB associated with a Provisioning
Certificate for the OEM's EVs has been added to Gireve CCP and is ready
for installation.](#_List_of_events)

[The second event notifies the OEM that the Contract Certificate linked
to a Provisioning Certificate has been revoked. If this certificate has
already been installed in an EV, the OEM must remove
it.](#_List_of_events)

### 

[<span id="_APPENDIX_1:_About" class="anchor"></span>\
](#_List_of_events)

# [APPENDIX 1: About PKI and digital certificates.](#_List_of_events)

### [What is a digital certificate?](#_List_of_events)

[<img src="docs/media/image12.png"
style="width:3.37917in;height:4.41111in" />A digital certificate is a
digital document used to verify the identity of a device or entity and
establish secure communication over a network.](#_List_of_events)

[It contains the signature of a certification authority (CA), which
attests to the authenticity of the information and the reliability of
the certificate owner.](#_List_of_events)

[It also contains other information such as the subject's distinguished
name or DN (element 1 of the displayed certificate), a public key
(element 2 of the displayed certificate), certificate validity period
(element 3 of the displayed certificate), and issuer's name (element 4
of the displayed certificate. It is the CA’s DN which signed the
certificate).](#_List_of_events)

[The DN identifies the subject, typically a device or entity, and
includes information such as the name, location, and domain
name.](#_List_of_events)

[The validity period determines how long the certificate can be used for
secure communication. For a Root-CA it can be 20 years or more, for leaf
certificates it is much shorter, typically a couple of
months.](#_List_of_events)

[\
](#_List_of_events)

### [How do we make them?](#_List_of_events)

[To obtain a digital certificate, an entity must first create a pair of
keys. The entity must then create with its key pair a Certificate
Signing Request (CSR) containing their public key and DN and submits it
to a trusted Certificate Authority (CA) to have the certificate
issued.](#_List_of_events)

[The Registration Authority (RA) of that CA validates the subject's
identity, the CA verifies then the information in the CSR (validity of
the signature, algorithm used, etc…), and issues a signed digital
certificate.](#_List_of_events)

[When it issues the signed digital certificate, the CA adds several
pieces of information to the certificate in addition to the information
provided in the Certificate Signing Request (CSR). This
includes:](#_List_of_events)

- 
- 
- 
- 
- 
- 

[Issuer Name: The CA's name is added to the certificate as the
issuer.Serial Number: The certificate is given a unique serial number to
identify it.Validity Period: The CA sets the validity period for the
certificate, which specifies the period for which the certificate will
be considered valid.Digital Signature: The CA digitally signs the
certificate to ensure its authenticity and integrity.Extensions: The CA
may add extensions to the certificate that provide additional
information or functionality, such as indicating the intended usage of
the certificate or providing a link to the CA's certificate revocation
list (CRL).Subject DN: While the DN in the CSR is typically used as the
DN in the issued certificate, the CA may add or modify some information
in the DN for consistency with their own naming
conventions.](#_List_of_events)

### [The concept of certificate chain](#_List_of_events)

[A digital certificate chain is a hierarchical structure used in Public
Key Infrastructure (PKI) to establish the authenticity and
trustworthiness of digital identities. At its core is the Root
Certificate Authority (Root CA), a trusted entity that issues
certificates. These certificates include leaf certificates (end-entity
certificates) which belong to specific users, devices, or
services.](#_List_of_events)

[PKI involves a network of CAs that issue and verify these certificates.
The Root CA, being the highest authority, signs its own certificate,
forming the foundation of trust. Intermediate CAs, in turn, sign
certificates of lower-level CAs or end entities. This chain of trust
connects the Root CA to the leaf certificates.](#_List_of_events)

[<img src="docs/media/image13.png"
style="width:4.16597in;height:2.61944in" />](#_List_of_events)

### [\
Explanation about certificate chain validation](#_List_of_events)

[To validate a leaf certificate, we need to validate the whole
certificate chain, which means verifying that all intermediate
certificates between the leaf certificate and the <u>trusted root
certificate</u> are valid and trustworthy.](#_List_of_events)

[This is necessary because a leaf certificate is only as trustworthy as
the chain of certificates leading back to the trusted root certificate.
Each intermediate certificate in the chain is responsible for verifying
the authenticity of the certificate below it in the
chain.](#_List_of_events)

[The process of validating the certificate chain involves checking the
signature of each certificate, verifying the certificate's expiration
date, and ensuring that the certificate was issued by a trusted
authority. If any certificate in the chain fails to pass these checks,
the entire chain is considered invalid, and the leaf certificate is not
trusted.](#_List_of_events)

[<img src="docs/media/image14.png"
style="width:3.22361in;height:3.62986in"
alt="Une image contenant texte Description générée automatiquement" /><img src="docs/media/image15.png"
style="width:3.26389in;height:3.84028in"
alt="Une image contenant texte Description générée automatiquement" />
**Example with a verified Certificate Chain** **Example with a
certificate chain that cannot be verified.**](#_List_of_events)

[from
<https://docs.oracle.com/cd/E19424-01/820-4811/gdzea/index.html>](#_List_of_events)

[Validation of the certificate chain is done with a **trusted root
certificate** previously installed in the system because it is the
ultimate authority in the chain. The trusted root certificate is the
foundation of the chain, and all other certificates in the chain
ultimately derive their trustworthiness from it. If the root certificate
is not trusted, then the entire chain is not trusted, and the leaf
certificate is considered invalid.](#_List_of_events)

[All trusted root certificates must be communicated in a secure way by a
trustworthy party and must be installed in a secure way in the system
(in a Truststore or another secure location).](#_List_of_events)

### [\
About certificate revocation](#_List_of_events)

[Certificate revocation is the process of invalidating a previously
issued digital certificate before its expiration date. This is necessary
when a certificate's private key is compromised, the certificate
holder's status changes, or other security concerns arise. Revocation
prevents unauthorized parties from using compromised or outdated
certificates to impersonate legitimate entities.](#_List_of_events)

[**Certificate Revocation Lists (CRLs)** are time-stamped lists
published by Certificate Authorities (CAs) that contain information
about revoked certificates. These lists help systems and applications
verify whether a certificate is still valid or has been
revoked.](#_List_of_events)

[**An Online Certificate Status Protocol (OCSP)** responder is an
alternative to CRLs. It provides real-time certificate status
information by enabling clients to query a CA or OCSP responder server
about the current validity of a certificate. This reduces the need to
download and parse lengthy CRLs, offering more timely and efficient
certificate validation.](#_List_of_events)

[During certificate chain validation, the CRL or OCSP responder
information of each CA in the chain is specified in the certificates'
extensions. The validation process involves checking if any certificate
in the chain has been revoked by consulting the CRL or OCSP responder.
If a certificate is found to be revoked, it will be rejected, enhancing
the overall security of the PKI system, and ensuring the trustworthiness
of digital identities.](#_List_of_events)

### [About certificate renewal](#_List_of_events) 

[Digital certificate renewal involves extending the validity period of
an existing certificate. This process is important to maintain secure
communication and identity verification without the need to create an
entirely new certificate from scratch. Renewal can occur in two main
ways: by reusing the same key pair or by generating a new key pair
(rekey).](#_List_of_events)

[**Renewal with Same Key Pair**: In this approach, the existing key pair
(public and private key) is retained, and a new certificate is issued
with an extended validity period. The certificate authority (CA)
verifies the identity of the certificate holder and updates the
certificate's data, such as expiration date. This process is relatively
straightforward and maintains the continuity of the cryptographic keys,
eliminating the need to distribute new public keys.](#_List_of_events)

[**Rekeying (Generating a New Key Pair):** Rekeying involves creating a
new key pair (public and private key) for the certificate holder. This
is often recommended for security reasons, as it helps mitigate the
risks associated with long-term key exposure. Rekeying provides a fresh
set of cryptographic keys, which can enhance security against potential
key compromise or advances in cryptographic attacks. The CA issues a new
certificate with the updated information, and the old certificate is
revoked to prevent its use.](#_List_of_events)

[Both approaches have their advantages and trade-offs. Renewal with the
same key pair is convenient and avoids the complexities of key
distribution. Rekeying, on the other hand, enhances security by
periodically changing the keys but requires careful key management and
distribution to ensure a smooth transition without disrupting
services.](#_List_of_events)

[Ultimately, the decision between renewal with the same key pair or
rekeying depends on the balance between security requirements,
operational considerations, and the specific policies of the
organization managing the certificates.](#_List_of_events)

[Haut du formulaire](#_List_of_events)

# [APPENDIX 2: ISO-15118-2 and Plug & Charge environment.](#_List_of_events)

## [Global overview](#_List_of_events)

[*“ISO-15118 Road vehicles -- Vehicle to grid communication interface”
is an international standard defining a vehicle to grid (V2G)
communication interface for bi-directional charging/discharging of
electric vehicles. The standard provides a Plug & Charge feature used by
some electric vehicle networks.”*[^2]](#_List_of_events)

[The standard describes a secure connection between electric vehicles
and charging stations. This "V2G-Datalink" has been designed to provide
the messages and data exchanges needed to implement several use cases,
including "Charging Process", "Authentication and authorization", and
"Smart-charging and V2G".](#_List_of_events)

[<img src="docs/media/image16.png"
style="width:5.14722in;height:1.82222in"
alt="Une image contenant texte, capture d’écran, Police, logiciel Description générée automatiquement" />](#_List_of_events)

[Figure 1 ISO-15118 - V2G Datalink and Use-cases](#_List_of_events)

[This document is focused on the establishment of the “V2G-Datalink” and
the “Plug&Charge authentication and authorization”
use-cases.](#_List_of_events)

[There are two versions of ISO-15118: the “-2” released in 2014 and the
“-20” released in “2022”. This document is based on “-2” version but the
main differences of “-20” are described and
highlighted.](#_List_of_events)

### [ISO-15118 and the data link between electric vehicle and charging station.](#_List_of_events)

[The “V2G-Datalink” uses “TLS”[^3] protocol to establish a secure IT
communication. This connection is secured by an authentication of the
parties involved authentication, based on X509
certificates:](#_List_of_events)

- 

[The vehicle authenticates the charging-station: The charging-station
presents its certificate, and the vehicle verifies it to ensure it can
trust the charging station. This certificate is named “**Charging
Station Certificate”**, or **“Charging Point Certificate”** or **“SECC
Certificate”.**](#_List_of_events)

- 

[In ISO-15118-20 only, the authentication is mutual, and the charging
station also authenticates the vehicle: The vehicle presents its
certificate, and the charging-station verifies it and checks whether it
can trust the vehicle. Please note that, for this feature, the vehicle
presents a specific x509 certificate which is not the **“Provisioning
Certificate”** but a dedicated one. In this document, we will refer to
this certificate as the **“Vehicle certificate”.**If this TLS connection
fails, for reasons related to the certificate or for any other reason,
no ISO-15118 functions can be activated, and use cases will stop. The
Plug & Charge system will not work.](#_List_of_events)

### [Plug & Charge feature.](#_List_of_events)

[The Plug & Charge system is a solution in which EV-Users authentication
is automated and initiated by the vehicle (and therefore does no longer
rely on a RFID badge, or smartphone app etc.). From the user point of
view, it simplifies the process: “I plug, it
charges!”.](#_List_of_events)

[Plug & Charge is based on two principles.](#_List_of_events)

- 
- 

[The user subscribes to an eMobility Service Provider (eMSP) which will
pay the charging session to the Charging Point Operator (CPO).
Authenticating the user ultimately means authenticating the relation
between the user and his eMSP. This relation is identified by an
identifier called the “eMobility Account Identifier” (eMAId).The vehicle
has a X509 certificate that authenticates the relation between the user
and its eMSP. This certificate is called the “Contract
Certificate”.](#_List_of_events)

[When the vehicle is plugged to the charging station (and after the
“V2G-Datalink” has been established), it presents this “Contract
Certificate” to the Charging Station, and its CPO
will:](#_List_of_events)

- 
- 

[**Authenticate** the eMSP-user contract, by verifying the “Contract
Certificate” and ensuring that it is trustworthy,Perform the
**authorization** process, based on the eMAId contained in the
certificate.](#_List_of_events)

[Please note that there are two different steps, the **authentication**
is a process based on cryptography and PKI, and **authorization** is an
e-mobility process.](#_List_of_events)

[The charging session will only start if both authentication and
authorization are successful.](#_List_of_events)

### [ISO-15118 and Plug & Charge ecosystem.](#_List_of_events)

[In previous chapters, we saw that ISO-15118 and Plug & Charge require 3
certificates:](#_List_of_events)

- 
- 
- 

[Charging Station CertificateVehicle Certificate (only for
ISO-15118-20)Contract Certificate](#_List_of_events)

[The generation and installation of the Charging Station Certificate and
Vehicle Certificate are conventional: the target generates its key pair,
a PKI issues the certificate, and the certificate is stored in the
target during the installation process.](#_List_of_events)

[The generation of the Contract Certificate is more complex as the
initiative and generation of the key pair are not managed by the target
(which is the vehicle), but by the user and his eMSP. To perform this
generation and the necessary transfer to the vehicle (in which the
certificate must ultimately be installed), authenticated data related to
the vehicle is required. These are stored in the vehicle “Provisioning
Certificate”.](#_List_of_events)

[The principal steps in this process are as follows:](#_List_of_events)

- 
- 
- 
- - 

> [The OEM generates the “Provisioning Certificate” of each vehicle.A
> transmission mechanism, named “Provisioning Certificate Pool” makes
> the “Provisioning Certificate” available for the eMSP.The eMSP
> generates the “Contract Certificate” and packages it in a “Signed
> Contract Certificate Bundle”.A transmission mechanism, named “Contract
> Certificate Pool” makes the “Contract Certificate” available to the
> CPO or OEM for its installation in the vehicle using:the “CPO →
> Charging Station → Vehicle” path.Or](#_List_of_events)

- 

> [the “OEM-back-end → Vehicle” path.](#_List_of_events)

[<img src="docs/media/image17.png" style="width:5.325in;height:1.10417in"
alt="Une image contenant capture d’écran Description générée automatiquement" />](#_List_of_events)

[Figure 2 ISO-15118 and Plug & Charge ecosystem](#_List_of_events)

[All these actors, transmission means, and processes form the “ISO-15118
and Plug & Charge ecosystem”.](#_List_of_events)

### [ISO-15118 Certificates – Summary](#_List_of_events)

[The following table summarizes the main characteristics of the
certificates, involved in ISO-15118 and Plug&Charge.](#_List_of_events)

[<img src="docs/media/image18.emf"
style="width:7.08611in;height:1.00625in" />](#_List_of_events)

[Table 1 ISO-15118 Certificates – Summary](#_List_of_events)

## [Roles and actors](#_List_of_events)

[<img src="docs/media/image19.png"
style="width:5.24514in;height:2.95694in" />](#_List_of_events)

[Figure 3 - Plug&Charge ecosystem - Roles and actors](#_List_of_events)

[The main actor roles involved are:](#_List_of_events)

- - 
  - 
  - 

- - 
  - 
  - 

- - 
  - 
  - 

  <!-- -->

  - 

<!-- -->

- - 
  - 
  - 

<!-- -->

- - 
  - 
  - 
  - 
  - 
- - 
  - 
  - 

[**The vehicle:** Contains the Provisioning Certificate, the Vehicle
certificate (ISO-15118-20) and the Contract CertificateReceive a “Signed
Contract Certificate Bundle” and register the Contract Certificate it
contains.Authenticate the SECC Certificate attached to a list of
recognized V2G Root Certificate Authority(es)**The EV-User**Uses / has a
vehicle compatible with Plug&ChargeSubscribes to an eMSP. The
Plug&Charge feature in included in his eMSP subscription for his
vehicle(s)**The OEM/Car-Maker**Produces ISO-15118-ready vehicles.
Installs the Provisioning certificate and the Vehicle Certificates
(ISO-15118-20) in the vehicle.Makes the Provisioning Certificates
available in a “Provisioning Certificate Pool”.Option: Retrieve the eMSP
contract certificate (packed in a SCCB) from a CCP and transmit it to
the vehicle for installation. **The OEM-Side PKI**Generates the vehicle
Provisioning CertificatesManages the PCs lifecycle (revocation and
renewal)The Root-CA linked to the PC is not necessarily a
V2GRoot-CA.**The eMSP**Creates the contract certificate bundle (CCB)
containing the CC and other necessary information for its future
installation in the vehicle.Packages the “Contract Certificate” in a
“Signed Contract Certificate Bundle”Have their bundles signed by a
CPS.Make the SCCBs available in a CCP for their future installation in
the vehicle. Authorizes the charge.**The eMSP-Side PKI**Generates the
Contract CertificatesManages the CCs lifecycle (revocation and
renewal)The Root-CA linked to the CC is not necessarily a
V2GRoot-CA.](#_List_of_events)

- - 
  - 

> [**The CPO**Installs a certificate SECC (issued from a V2G PKI) in
> each of its charging stations, so that the vehicle can securely
> identify them.Retrieves the eMSP contract certificate (packed in a
> SCCB) from a CCP and transmits it to the vehicle for
> installation.](#_List_of_events)

- - 
  - 
  - 
- - 
  - 
- - 
  - 
  - 
- - 
  - 
  - 

> [**The CPO-side PKI and its V2G-RootCA anchor**Generates the SECC
> CertificatesManages the SECC lifecycle (revocation and renewal)The
> Root-CA linked to the SECC <u>must be</u> a V2GRoot-CA.**The
> Provisioning Certificates Pool (PCP)**Stores and makes available the
> PC of the OEM manufacturers.Must be able to retrieve a PC from another
> PCP if they don’t have it in their own pool (in a context of pool
> interoperability).**The Contract Certificates Pool (CCP)**Stores and
> makes available the valid SCCBs (not linked to an expired of revoke CC
> or PC). CPOs and OEMs can come and get them. It is the Responsibility
> of the CCP to make the necessary security checks (check the request,
> checks validity on the PC in the request, etc..) when it receives the
> certificate installation requests.Must be able to retrieve a SCCB from
> another CCP if they don’t have it in their own pool (in a context of
> pool interoperability).**The CPS and its V2G-RootCA anchor**Must have
> some CPS leaf certificates (issued from V2G PKIs) to be able to sign
> the SCCB. Before signing the contract certificate bundle, it must
> verify the validity of the CC provided. Sign the CCB (it becomes the
> SCCB) with the private key linked to a selected CPS leaf
> certificate.](#_List_of_events)

## [Main Use-cases](#_List_of_events)

[The main use cases are as follows:](#_List_of_events)

1.  
2.  
3.  
4.  
5.  
6.  

[The OEM/Car-maker produces an ISO-15118-ready vehicleThe EV-User
subscribes to an eMSP.The EV-User activates the Plug&Charge feature in
its eMSP subscription, for its vehicle.\[option\]The OEM/Car-maker
installs the Contract certificate in the vehicleThe EV-User plugs its
ISO-15118-ready vehicle on an ISO-15118-ready charging point.The CPO
prepares an ISO-15118-ready Charging Station](#_List_of_events)

[<img src="docs/media/image20.png"
style="width:6.00625in;height:1.96319in" />](#_List_of_events)

[Figure 4 - Main use-cases](#_List_of_events)

### [The OEM/Car-maker produces an ISO-15118-ready vehicle](#_List_of_events)

[An ISO-15118 Plug & Charge ready vehicle must have some specific
hardware and software components. These requirements and actions are
entirely internal to the car maker.](#_List_of_events)

[The specific actions involving the fact that the vehicle must comply
with ISO-15118 and Plug & Charge, on which we will focus in this
document, are related to the PKI and Plug & Charge
ecosystem.](#_List_of_events)

- 
- 

[Install the relevant V2Groot-certificates in the vehicle.Generate the
provisioning certificate of the vehicle and make it available (as
described in the table [***Erreur ! Source du renvoi
introuvable.***](#_Ref101860171) page [**Erreur ! Signet non
défini.**](#_Ref101860174)).<img src="docs/media/image21.png"
style="width:5.50278in;height:2.9875in" />](#_List_of_events)

[Figure 5 - The OEM/Car-maker produces an ISO-15118-ready
vehicle](#_List_of_events)

[The car-maker backend system:](#_List_of_events)

- 
- 

[Must generate the Provisioning Certificate Identifier (PCID) in
compliance with the standard definition (see step 1.0 on
illustration).Must transmit to the vehicle, the relevant V2Groot-CA
certificates, to be installed in it. (See step 1.1). this could be done
using a “V2G-Root-CA-TrustList” or individually, certificate per
certificate.The vehicle:](#_List_of_events)

- 
- 

[Must receive and install the relevant V2Groot-CA certificates in its
“Trust store” to ensure a valid authentication of the trusted charging
points, and of the trusted “Signed contract certificate bundles” (see
step 1.1).Must generate a key-pair, store it in its “key-store” (see
1.2) and request a certificate generation based on this pair: the
Provisioning Certificate. This certificate “CN” field must contain the
PCID (see step 1.3)The vehicle and the car-maker backend
system:](#_List_of_events)

- 

[Must make available the Provisioning Certificate to all eMSP, using a
Provisioning Certificate Pool (see step 1.4).](#_List_of_events)

### [The EV-User subscribes to an eMSP](#_List_of_events)

[This step is not very impacted by the ISO-15118 and Plug&Charge
feature. There is no specific action related to these features. But this
step is really important (and mandatory) because it generates the eMSP
EV-user contract and its identifier (eMAId) (see 2.0 in the following
illustration).](#_List_of_events)

- 

[Generate the eMAId.](#_List_of_events)

[<img src="docs/media/image22.png"
style="width:5.50903in;height:3.08611in" />](#_List_of_events)

[Figure 6 - The EV-User subscribes to an eMSP](#_List_of_events)

[The eMSP backend system](#_List_of_events)

- 

[Must generate the eMAId (see step 2.0)](#_List_of_events)

### [The EV-User activates the Plug&Charge feature in its eMSP subscription, for its vehicle](#_List_of_events)

[For the Plug&Charge feature, the authentication verified for each
session is based on a x509 certificate named “Contract Certificate”,
which contains the eMAId identifier. The activation process
must:](#_List_of_events)

- 
- 
- 
- 

[Generate the contract certificate (as described in the table
[***Erreur ! Source du renvoi introuvable.***](#_Ref101860171) page
[**Erreur ! Signet non défini.**](#_Ref101860174)) and the required
associated data elements.Package them in a “contract certificate
bundle”Sign this bundle with a CPS entity attached to a V2G-RootCAMake
the signed bundle available.](#_List_of_events)

[<img src="docs/media/image23.png"
style="width:5.50903in;height:3.07361in" />](#_List_of_events)

[Figure 7 - The EV-User activates the Plug&Charge feature in its eMSP
subscription, for its vehicle.](#_List_of_events)

[The user asks his eMSP to activate the Plug&Charge function for a given
vehicle.](#_List_of_events)

- 

[The user sends his vehicle “PCid” to his eMSP (see step 3.0)The eMSP
system](#_List_of_events)

- 
- 
- 
- 

<!-- -->

- 

[Must retrieve the vehicle Provisioning Certificate (knowing the PCId)
(see step 3.1)Must generate the Contract Certificate (see step 3.2).Must
package the Contract certificate with additional data in a “contract
certificate bundle”. Must have this bundle signed by a CPS attached to a
V2G-RootCA (see step 3.3)Must make available the “Signed Contract
Certificate Bundle” to the Car-Maker and to all CPO by deposing it in a
Contract Certificate Pool (see step 3.4).](#_List_of_events)

### [The OEM/Car-maker installs the Contract certificate in the vehicle](#_List_of_events)

[The contract certificate must be transferred to the vehicle for
installation. This can be done via the OEM's back-end system, or via the
charging point.](#_List_of_events)

[We describe below the situation in which the Contract Certificate is
transferred via the OEM’s back-end system.](#_List_of_events)

[<img src="docs/media/image24.png"
style="width:5.50903in;height:3.07361in" />](#_List_of_events)

[Figure 8 - The OEM/Car-maker installs the Contract certificate in the
vehicle](#_List_of_events)

[The OEM’s backend system](#_List_of_events)

- 
- 

[Must get the “Signed Contract Certificate Bundle” from the Contract
certificate Pool (see step 4.0)Must send the “Signed Contract
Certificate Bundle” to the vehicle, using the “telematic” data link to
the vehicle (see step 4.1)The vehicle,](#_List_of_events)

- 

[Must receive the “Signed Contract Certificate Bundle”, unwrap, verify,
and install it. The vehicle now contains the Contract
Certificate.](#_List_of_events)

### [<span id="_The_EV-User_plugs" class="anchor"></span>The EV-User plugs its ISO-15118-ready vehicle on an ISO-15118-ready charging point.](#_List_of_events)

[When the EV-User plugs its vehicle on an ISO-15118-ready charging
point, two situations could be encountered:](#_List_of_events)

1.  
2.  

[The vehicle presents a valid Contract Certificate to the Charging
Point,The vehicle has no valid Contract Certificate to be presented to
the Charging Point](#_List_of_events)

[If the vehicle presents a valid Contract Certificate to the Charging
Point, the authentication process, and then the authorization process
will be performed, and the charging session will start (if the
authorization is OK).](#_List_of_events)

[If the vehicle has no valid Contract Certificate to be presented to the
Charging Point, the Charging Point will try to get one and to transfer
it to the vehicle.](#_List_of_events)

[<img src="docs/media/image25.png"
style="width:5.52153in;height:3.14722in" />](#_List_of_events)

[Figure 9 - The EV-User plugs its ISO-15118-ready vehicle on an
ISO-15118-ready charging point](#_List_of_events)

[The vehicle](#_List_of_events)

- 
- 

[Is plugged to the Charging Point and the ISO-15118 data link is
established (see step 5.0)Has no Contract Certificate to be presented to
the Charging Station (see step 5.1), and thus request the Charging Point
for a Contract Certificate (if available).The Charging
Station](#_List_of_events)

- 

[Requests its CPO backend system (see step 5.2).The CPO backend
system](#_List_of_events)

- 
- 

[Retrieves the available “Contract Certificates Bundle” (if any) for
this vehicle (for this PCId) (see step 5.3)Sends it back to the Charging
Station (see step 5.4)The Charging Station](#_List_of_events)

- 

[Pushes the “Contract Certificate Bundle” to the vehicle (see step
5.5)The vehicle,](#_List_of_events)

- 

[Must receive the “Contract Certificate Bundle”, unwrap, verify, and
install it. The vehicle now contains the Contract
Certificate.](#_List_of_events)

[At this step, the vehicle can present a valid Contract Certificate to
the Charging Point. The authentication process, and then the
authorization process can be performed, and the charging session can
start (if the authorization is OK).](#_List_of_events)

### [The CPO prepares an ISO-15118-ready Charging Station](#_List_of_events)

[A Charging Station compliant with ISO-15118 must have a Certificate for
each SECC. The usual implementations are one SECC per Charging Point or
one SECC per Charging Station. Whatever this topology, each SECC must
have a Certificate as described in the table [***Erreur ! Source du
renvoi introuvable.***](#_Ref101860171) page [**Erreur ! Signet non
défini.**](#_Ref101860174). The CPO must](#_List_of_events)

- 
- 

[Generate the SECC certificate (as described in the table [***Erreur !
Source du renvoi introuvable.***](#_Ref101860171) page [**Erreur !
Signet non défini.**](#_Ref101860174)) Install the certificate in the
SECC<img src="docs/media/image26.png"
style="width:5.47222in;height:2.97569in" />](#_List_of_events)

[The CPO backend system](#_List_of_events)

- 

[Must generate the SECC Identifier (SECCId) in compliance with the
standard definition (see 6.0 on illustration).The
SECC,](#_List_of_events)

- 

[Must generate a key-pair, store it in its “key-store” (see 6.1) and
request a certificate generation based on this pair: the SECC
Certificate. This certificate “CN” field must contain the SECCId (see
6.2)](#_List_of_events)

[^1]: The names of these modules have been prefixed by “PNC” (for
    “Plug’n Charge”) to avoid any confusion in case of OCPI defines an
    OCPI standard plug & charge related module and/or object.

[^2]: Wikipedia: *https://en.wikipedia.org/wiki/ISO_15118*

[^3]: TLS stands for “*Transport Layer Security” which “is a
    cryptographic protocol designed to provide communications security
    over a computer network*”. In Wikipedia:
    *https://en.wikipedia.org/wiki/Transport_Layer_Security*
