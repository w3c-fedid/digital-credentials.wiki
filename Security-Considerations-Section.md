This section is a work in progress as this document evolves.

Note that there is a separate section for Privacy Considerations.

### Use Scenario

*This section lists the API's use scenarios— in other words, information about its expected use.*

Digital Credentials APIs are part of and integrated into a broader ecosystem related to digital credentials. Therefore, this section does not specify all security considerations, threats, and mitigations of the ecosystem, but only those related to, directly linked to, or influenced by the Digital Credentials API.

It is important to note that Digital Credentials APIs were created as a mitigation to other possible approaches to presenting digital credentials on the Web, such as customs schemes \[\[concerns-with-custom-schemes-for-identity-presentment\]\], and that Digital Credentials are also a mitigation to sending paper documents (e.g., scanned government documents) over the Web.

Digital Credentials APIs mediate communication between the Presentation from a verifier via a web application and the user's Wallet, and between the issuance of the credential to the user's Wallet when the issuer uses a web application. 

Presentation Workflow

1. WebIDL Dispatch & Preconditions (Browser)  
2. Internal Discovery Hook  (Browser)  
3. Cross-Device Handshake (OS / OS)   
4. Credential Matching (OS / Browser)   
5. User-Picker UI (System)  
6. Credential Retrieval (Wallet / Browser)  
7. Promise Resolution & Object Construction (Browser)  
8. Application-Level Handling (Browser / Verifier )

### External Dependencies

*The section lists the external dependencies on other entities that can impact the security. These dependencies contain assumptions made about the usage or behaviour of those other components or products. External dependencies are requirements levied on systems outside the API.*

Therefore, the Threat Model for Digital Credentials API \- and the resulting Security considerations \- depend on other Threat Models:

* **Threat Model for Decentralized Credentials**, which describes threats at a broader level \[\[threat-model-decentralized-credentials\]\].  
* **Threat Model for the Web**, which describes threats related to the Web Platform \[\[threat-model-web\]\]  
* **FIDO Security Reference**, which describes threats related to the cross-device flow as it uses CTAP \[\[fido-security-reference\]\].

Other dependencies relate to the ecosystem, in particular: supported protocols, credential formats, and revocation methods.

Finally, another important aspect concerns the security posture of the verifier application, which, even if legitimate, could have vulnerabilities, e.g., Cross-Site Scripting (XSS) or Cross-Site Request Forgery (CSRF), or otherwise be compromised.

### Assumptions

*This section describes the security assumptions, implicit or explicit facts or conditions on which the API security relies. These conditions or facts are expected to be true for the API to operate securely. If these assumptions prove false, they can introduce vulnerabilities.*

#### Browser

The browser acts as a trusted entity. It enforces its security features—such as same-origin policies (SOP), Content Security Policy (CSP), and Cross-Origin Resource Sharing (CORS) —provides a secure, non-forgeable UI that users can trust, and avoids containing or executing malicious third-party scripts or malicious privileged/host-level extensions.

The browser is responsible for mediating the flow and preventing unauthorized access to credentials, and has established a trusted relationship with the Wallet.

#### Wallet

The Wallet assumes the role of a trusted entity. The Wallet displays a native, non-forgeable approval UI (e.g., PIN or biometric prompt) to confirm the requester's identity and the requested data before signing the Verifiable Presentation and upon receiving a Verifiable Credential during issuance.

#### Protocols

Given that the API acts as a mediator in the Presentation of credentials, which are the assets to be protected, and contains a registry of a series of protocols, it assumes that the protocols handle some threats and that, being Internet protocols, they MUST comply with the provisions of RFC 3552 \[\[RFC3552\]\]. Additionally, they need to comply with the privacy provisions of RFC 6973 \[\[RFC6973\]\] and the ones specified in the Privacy Considerations section.

In terms of protocols, this also applies to CTAP, which is used in cross-device flows.

The protocols need to consider and mitigate at least the following attacks: eavesdropping, replay, message insertion, deletion, modification, and man-in-the-middle. 

Furthermore, if they include query languages, they must be protected against injection vulnerabilities.

#### Operating System and Platform

It is assumed that the device's operating system, including all platform services such as the Credential Manager and browser processes, operates in a trusted, uncompromised environment. The DC API relies on the OS to correctly enforce process isolation, inter-process communication (IPC) protections, application sandboxing, and non-spoofable user interfaces for system-level interactions (e.g., the Credential Manager's native picker or biometric prompts). If any of these components are compromised—through malware, privilege escalation, or unauthorized debugging—the confidentiality, integrity, and authenticity of credential exchanges and API operations cannot be guaranteed.

### Threats

This section lists the threats. These threats do not imply vulnerabilities. Rather, they are actions that a malicious external entity might try to perform to exploit the API. 

Before discussing the individual threats, the table below illustrates how they are distributed across the architectural layers—particularly within the **Application** **DC API**, and **Wallet** layers—which are the components most directly introduced or tightly coupled through the DC API interaction model to enable credential Presentation on the Web.

These layers define the new mediation, consent, and communication paths that form the **core focus of this analysis**, as they represent the points at which the DC API introduces new interactions among the Verifier, the browser (UA), the CM, and the Wallet.

Threats **T1–T10** therefore arise from how the DC API structures and exposes this flow—covering request construction, origin enforcement, wallet invocation, user consent handling, and response delivery. Examples include request or response tampering (T1–T2, T10), misconfigured permissions (T6), origin or UI confusion (T5, T7), and cross-device pairing errors (T8).

In contrast, the **lower layers**—**Exchange Protocol**, **Transport**, and **System**—host threats already known from existing credential infrastructures. These (T11–T16) concern protocol correctness, credential lifecycle, or channel security and are mentioned here **only to highlight the mitigations required at those layers**, rather than as part of the DC API's intrinsic threat surface.

Each threat in the table may span multiple architectural layers, reflecting where it can be **initiated**, **propagated**, or **completed**. For example, a single attack such as **T2 (Malicious Browser Extension)** may originate in the **System Layer** (through an over-privileged extension restricted to its domain), exploit mediation weaknesses in the **DC API Layer**, and complete at the **Application Layer** when the Verifier accepts a tampered response.

This multi-layer assignment does not imply that all these layers introduce the vulnerability—it highlights the **path of exploitation across components**. In our analysis, the **DC API interaction model** (covering the Application, DC API, and Wallet layers) remains the **primary source of new attack surfaces**. In contrast, occurrences of the same threats at lower layers (Protocol, Transport, System) are **inherited effects or enabling factors** that leverage existing infrastructure weaknesses rather than the DC API itself.

| Architectural Layer | Role in DC API Interaction Model | Associated Threats (T\#) |
| :---- | :---- | :---- |
| **Application Layer**(Verifier  frontend \+ backend) | Initiates the presentation request via navigator.credentials.get() and processes the returned presentation response. | **T1, T2, T3, T4, T5, T6, T7, T10, T16** |
| **DC API Layer**(Browser / User Agent) | Mediates between the Verifier, Wallet, and the protocol layer; enforces origin, consent, and wallet-selection policies. | **T1–T7, T10** |
| **Credential Manager Layer** | Handles credential discovery and wallet invocation; manages same-device IPC and cross-device pairing. | **T4, T7, T8, T9, T10, T11, T16** |
| **Exchange Protocol Layer**(OID4VP, SD-JWT, etc.) | Defines structure and validation of requests/responses (audience, nonce, proof, revocation). | **T7**, **T9**, **T10.1**, **T11**, **T13**, **T14**, **T16** |
| **Wallet Layer** | Stores credentials, collects user consent, and builds presentations. | **T1**, **T2**, **T5**, **T7**, **T8**, **T9**, **T10**, **T13**, **T15** |
| **Transport Layer** | Ensures integrity and confidentiality across the UA, Wallet, and Verifier backends. | **T8**, **T10**, **T10.1**, **T11**, **T12** |
| **System Layer**(Device / OS) | Provides a runtime environment, IPC mechanisms, and extension control. | **T2**, **T8**, **T9**, **T12** |

####            T1: Presentation Request Modification (Tampering). 

**Threat:** An attacker gains access to the presentation request before it is securely processed by the DC API or encoded into a QR payload, and substitutes it with modified values under their control. This manipulation can cause the Wallet to sign and send a presentation response for an altered or attacker-defined request, compromising integrity and user intent.

**Scenarios:**

* Same-/Cross-Device (Pre-QR): A compromised Verifier page, via an XSS exploit or a malicious browser extension, modifies the presentation request (digital.requests) before it is handed off to the DC API or to the Credential Manager for QR encoding.

* Cross-Device (Post-QR – "Quishing" ): An attacker replaces the legitimate QR code (containing the genuine Presentation request) with a malicious one, embedding modified request data. The Wallet scans and acts on the attacker's request, leading to unintended credential disclosure or signing under the wrong Verifier context.

#### T2: Malicious Browser Extension Threat 

**Threat:** A malicious browser extension with page-level or script-injection privileges interferes with the DC API flow by manipulating requests, altering responses, or exfiltrating credential data.   
Scenarios:

* **Request Mutation:** The extension edits digital. requests or their parameters immediately before the page invokes navigator.credentials.get(), altering requested attributes or policy flags.  
* **Response Interception or Modification:** The extension intercepts the Wallet-produced presentation result before it is sent to the Verifier, changing values or injecting malicious data distinct from the legitimate Wallet output.  
* **Response Exfiltration:** The extension hooks or monitors network submissions from the Verifier page and forwards the captured presentation response to an attacker-controlled endpoint for external use or later replay.

#### T3: API Flooding  
**Threat:**  Abusive origins repeatedly invoke the DC API to degrade the user experience, overwhelm permission UI, or create an opportunity for other attacks (e.g., habituation to prompts). The attack targets UA mediation and the permission surfaces, causing denial-of-service-like effects at the user interaction layer.

**Scenarios:**

* **Gesture-less Calls:** A page loops navigator.credentials.get() or similar calls without real user activation to trigger repeated permission prompts or CM interactions.  
* **Prompt Storm:** Rapid, repeated invocations produce an overwhelming sequence of permission dialogs, leading users to accept them reflexively or miss legitimate prompts.  
* **Cross-origin Iframe Abuse:** A hidden or nested cross-origin iframe repeatedly invokes the DC API (due to mis-scoped permissions), generating background load and prompt churn for the top-level origin.

#### T4: CM Leakage  
**Threat:** Even if the CM confines detailed discovery to post-permission flows, coarse signals produced by the CM (promise outcome, timing, error class) can leak privacy-relevant information to the origin. Repeated probing or measurement can turn those coarse signals into a profiling oracle for the presence or attributes of credentials.

**Scenarios:**

* **Timing Oracle:** The origin varies the requested attributes and measures the navigator.credentials.get() resolve/reject times to infer whether matching credentials exist.  
* **Outcome Oracle:** Distinct promise outcomes or error codes (e.g., "no match" vs "user cancel") allow the origin to distinguish the presence/absence of credentials.  
* **Differential Probing:** Small predicate changes across multiple calls (e.g., age \> 18 vs age \> 21\) produce consistent timing/outcome deltas that reveal sensitive attribute information when aggregated.

T5: Improper Verifier Authorization  
**Threat:** A verifier requests sensitive attributes without proper authorization, or the UA/Wallet fails to clearly indicate the Verifier's authorization status to the user. This can lead to inappropriate disclosure of high-value credentials.

**Scenarios:**

* **No Entitlement Policy:** Any origin can request high-sensitivity credentials (e.g., government IDs) because Verifier authorization checks are absent or not enforced.  
* **Weak Authorization Signal:** The Wallet or UA does not surface Verifier authorization information (or displays it ambiguously), so the user cannot distinguish authorized from unauthorized requests.  
* **Delegation Abuse:** A middle actor or proxy replays or delegates requests from an unauthorized Verifier that appears legitimate due to weak server-side authorization checks.

#### T6: Cross-Origin Request Initiation via Misconfigured Permissions Policy

**Threat:** A third-party frame embedded in a page initiates DC API calls under a misleading context because digital-credentials-get or frame policies are misconfigured. This can lead to confusion about origin and user intent and may allow third parties to trigger sensitive flows.

**Scenarios:**

* **Policy Mis-scope:** Top-level origins inadvertently allow third-party frames to use the DC API (missing allow scoping), letting embedded content invoke the API as if it were first-party.  
* **Clickjacking / UI Redress:** Malicious embedded frames or overlaid UI trick the user into interacting with the DC API flow under an attacker-controlled visual context.  
* **Frame-Tree Confusion:** Lack of enforcement of sameOriginWithAncestors enables cross-origin frames to present misleading request contexts that the UA fails to disambiguate.

T7: Verifier  Spoofing:   
**Threat:** An attacker deceives a user into completing a presentation request flow on their behalf, then uses the resulting presentation response to impersonate the user at a legitimate verifier, reusing the legitimate Verifier's parameters (e.g., aud, nonce) in a forged or relayed request.   
   
**Scenarios:**

* **Same-Device Phishing:** A malicious page mimics a legitimate verifier's site and calls navigator.credentials.get() with a forged presentation request that reuses the genuine Verifier's parameters. The user, unaware of the spoofed origin, consents, and the Wallet issues a valid presentation response that the attacker forwards to the real Verifier.  
* **Cross-Device Quishing (Fake Verifier Page):** An attacker hosts a fake verifier page displaying a QR code that encodes a malicious request and includes the real Verifier's aud and nonce. The user scans the fake QR, the Wallet constructs the Presentation, and the attacker submits it to the legitimate Verifier.  
* **Cross-Device Quishing:** An attacker swaps out the genuine QR code with one that encodes a maliciously crafted presentation request, while still using the real Verifier's parameters (e.g., aud, nonce). When the user scans this fake QR code, their Wallet generates a presentation response to the attacker's request, which the attacker then forwards to the Verifier.

#### T8: Cross-Device Pairing Misdirection  
**Threat:** During the cross-device pairing phase, an attacker misleads the user so that the local Credential Manager establishes a secure channel with the wrong device or for the wrong Verifier session. This results in the remote CM or Wallet producing unintended presentations or associating with an unintended origin.

**Scenarios:**

* **QR Substitution:** The displayed QR code is replaced with an attacker-controlled code, causing the victim to scan and pair with the attacker's device instead of the legitimate one.  
* **Stale or Rehydrated Pairing Token:** A previously valid QR or pairing token containing a still-active qrSecret is reused, creating an unauthorized channel or reviving an expired session.

#### T9: Wallet Spoofing  
**Threat:** A verifier mistakenly accepts a presentation as if the user's legitimate Wallet issued it. In reality, it originates from a malicious Wallet or from a legitimate instance running on another device. The attack targets the binding between the CM, Wallet, and Verifier, exploiting weak or outdated Wallet registration metadata.

**Scenarios:**

* **CM Mapping Spoof:** The Credential Manager incorrectly associates a presentation request with a malicious Wallet registered under the same type or identifier.  
* **Stale Registration Metadata:** Outdated or hijacked Wallet registration records can make a compromised Wallet appear legitimate.  
* **Wallet Proxying/Relay:** A local malicious Wallet forwards a presentation request to another device holding a legitimate Wallet instance, relaying the result back to the Verifier.

#### T10: Presentation Response Modification (Tampering)

**Threat:** An attacker could gain access to the Wallet-produced presentation response and substitute it with values under their control, causing the Verifier to receive a tampered or fraudulent presentation response.

**Scenarios:**

* **Same-/Cross-Device (Pre-Response Delivery):** A compromised Verifier page, XSS injection, or malicious browser extension modifies the Wallet-produced Presentation object before it is consumed by the Verifier's frontend or forwarded to the Backend, replacing it with attacker-controlled values.

#### T10.1: Digital Credential Tampering

**Threat:** An attacker alters one or more digital credentials in a presentation response to forge, replace, or corrupt the signed data, aiming to mislead the Verifier or gain unauthorized access. This threat targets the integrity of the credential payload itself rather than the outer presentation container. It assumes the presentation structure is valid, but the embedded credential(s) have been manipulated or replaced..  
Scenarios:

* **Same-/Cross-Device (Pre-Response Delivery):** A compromised Verifier page, XSS injection, or malicious browser extension modifies the digital credential contents within a Wallet-produced presentation object before it is consumed by the Verifier's frontend or forwarded to the Backend, replacing it with attacker-controlled values.

#### T11: Presentation Replay

**Threat:** An attacker who obtains a valid presentation response can reuse ("replay") it to impersonate the user at the Verifier.

**Scenarios:**

* **In-Session Replay:** An attacker intercepts a presentation response as it's transmitted. They immediately inject that live copy into their own active session—before the original flow completes—to authenticate as the victim.  
* **Offline Replay:** An attacker captures a presentation response after a legitimate session—e.g., from a backup, or compromised storage. At any later time (within the token's validity window), they submit that stored presentation response in a different context or session to the Verifier to gain unauthorized access.

#### T12: Man-in-the-Middle Attack (Spoofing/Tampering/Information Disclosure)

**Threat:** An attacker intercepts, modifies, or eavesdrops on DC API messages sent over externally exposed transports—such as HTTPS between the browser and the verifier backend or the network channel in a cross-device flow—and thereby can tamper with presentation requests or responses or harvest sensitive data. 

**Scenarios:**

* **TLS Downgrade / Strip:** The attacker forces fallback to insecure HTTP or bypasses certificate validation, enabling interception and message alteration.  
* **Cross-Device Tunnel Interception:** A nearby or on-path attacker compromises the BLE/WebSocket tunnel between CMs and captures or modifies relayed messages.  
* **Session Hijacking:** The attacker reuses stolen session keys or tokens to replay or inject messages within an active channel.

#### T13: Use of a Stolen Digital Credential (Spoofing)

**Threat:** An attacker uses a stolen or leaked digital credential to generate a valid presentation response and gain unauthorized access to services.

* An attacker imports a stolen digital credential into their Wallet. When it receives a presentation request via navigator.credentials.get(...), it builds a response that includes a proof signed with its own private key, hoping the Verifier does not verify its authenticity.  

#### T14: Use of Expired/Revoked Digital Credentials (Elevation of Privilege)

**Threat:** An attacker uses invalid or revoked digital credentials to gain unauthorized access to services.  

* An attacker retains an expired or revoked digital credential in their Wallet. When it receives a presentation request via navigator.credentials.get(...), it builds a response. The Verifier verifies the signature and nonce but omits checking exp/nbf and revocation status.

#### T15: Data Minimization Violation (Information Disclosure)

**Threat:** A verifier requests, obtains, or stores excessive personal data from individuals beyond what is necessary for the intended service or transaction. 

* A verifier only needs to confirm that a user is over 18, but instead constructs a query that asks for the user's full name, email address, and residential address, in addition to the age proof. The wallet UI then displays all requested attributes, and when the user consents, it discloses every piece of data—including unnecessary PII—to the Verifier.

#### T16: Acceptance of Faulty Presentation Response (Tampering)

**Threat:**  A verifier fails to adequately validate a presentation response received from a wallet, accepting a faulty or malicious response.

### Mitigations

This section defines security mitigations to address threats in the DC API–mediated presentation flow. The mitigation structure follows the **layered architecture. This layered view clarifies which security controls are enforced within the DC API boundary (**the Browser/User-Agent layer) and which depend on adjacent trusted components, such as the Credential Manager or Wallet.

* **Application Layer (Verifier )**  
   Includes the Verifier's frontend (browser JavaScript) and Backend.  
   Mitigations at this layer focus on ensuring request integrity, secure content handling, backend validation, and minimal data disclosure during the credential request and response process.  
* **DC API Layer (Browser / User Agent)**  
   Represents the browser's implementation of the Digital Credentials API (navigator.credentials.\*).  
   Mitigations ensure that API calls are initiated securely, mediated through explicit user consent, and isolated from malicious scripts or origins.  
* **Credential Manager Layer**  
   Covers the operating system service that manages credential discovery and wallet invocation.  
   Mitigations aim to prevent spoofing and unauthorized wallet access through verified registration, native pickers, and authenticated inter-CM communication channels.  
* **Exchange Protocol Layer (e.g., OpenID4VP)**  
   Defines the formal message structures and cryptographic guarantees used during credential Presentation.  
   Mitigations at this layer enforce message signing, nonce and origin binding, revocation checking, and encryption of data exchanged between parties.  
* **Wallet Layer**  
Represents the user's wallet application, which stores credentials, obtains consent, and produces verifiable presentations.  
Mitigations ensure that consent dialogs are trustworthy, credential storage is protected, and sensitive disclosures require explicit user confirmation.

####           Application Layer (Verifier)

#####            **Content Security Policy (Verifier Frontend)**
Verifier web pages that call DC API **SHOULD** enforce a strict Content Security  Policy (e.g., script-src 'self') to block any untrusted scripts from running.

**Mitigates:** T1 *(Request Modification)*, T2 *(Malicious Browser Extension)*, T3 *(API Flooding)*, T10 *(Response Tampering)*        

#####            **Backend Nonce and Timestamp Validation**

Backends MUST verify that each received VP Token's nonce matches the one issued in the original request, and that the claims indicate it falls within a valid time window.

**Mitigates:** T7 *(Verifier Spoofing)*, T8 *(Pairing Misdirection)*, T11 *(Replay)*, T16 *(Faulty Response Acceptance)*

#####            **Comprehensive Presentation Validation**

Relying Parties MUST verify, at a minimum, the following on each received Presentation:

* Cryptographic signature/proof (Holder Binding)  
* Nonce  
* Timestamps  
* Trusted issuer  
* Revocation status of all included credentials

**Mitigates:** T10 *(Response Tampering)*, T10.1 *(Digital Credential Tampering)*, T13 *(Use of Stolen Credential)*, T14 *(Use of Expired/Revoked Credential)*, T16 *(Faulty Response Acceptance)*

#####            **Minimal Credentials Queries**

If Relying Parties use query languages, the queries requesting only the claims necessary for their service, as defined by the use case or service agreement, and include a signed access credential specifying the authorized claim scope.

The Wallet MUST automatically reject queries that request unauthorized claims, and provide an error message to the Verifier. It SHOULD offer a user consent interface to review and approve/reject requested claims or selectively share authorized claims.

**Mitigates**: T15 (Data minimization violation)

#####            **Minimize Exposure of Credentials Requests and Presentations in Client-Side JavaScript**

Implementations SHOULD avoid storing full request or response payloads in global JavaScript variables; instead, handle them in isolated functions or native code contexts to limit exposure.

**Mitigates:** T1 *(Request Modification)*, T2 *(Malicious Browser Extension)*, T4 *(CM Leakage)*, T10 *(Response Tampering)*, T10.1 *(Digital Credential Tampering)*

####            DC API-Level Mitigations

#####            **Secure Context Enforcement**

The *User Agent* MUST only allow DC API methods (get(), create(), store()) to be invoked in a secure context (e.g., HTTPS). Calls in an insecure context MUST throw a NotAllowedError.

**Mitigates: T1 *(Request Modification)*, T4 *(CM Leakage)***          

#####            **Transient Activation Enforcement**

The *User Agent*  MUST require a transient activation (i.e., a genuine user gesture) before performing any navigator.credentials.get() or cross-device presentation/issuance request. If no such activation is present, the *User Agent*  MUST immediately throw a NotAllowedError.

**Mitigates:** T3 *(API Flooding)*, T6 *(Cross-Origin Request Initiation)*

#####             **Mandatory User Mediation**

The *User Agent* MUST enforce that all navigator.credentials.get() and navigator.credentials.create() calls for the DC API use CredentialMediationRequirement.required. Any other mediation requirement value (e.g., "silent", "optional") MUST cause a TypeError.

**Mitigates:** T3 *(API Flooding)*, T6 *(Cross-Origin Request Initiation)*, T7 *(Verifier  Spoofing)*

#####            **Permissions Policy Enforcement**

*  The User Agent MUST enforce a strict Permissions Policy for the digital-credentials-get feature. By default, only same-origin contexts are authorized to invoke DC API methods; cross-origin iframes MUST be explicitly delegated through the allow attribute.*

*Any invocation outside these constraints MUST be blocked and raise a NotAllowedError.*

***Mitigates:** T3 (API Flooding), T6 (Cross-Origin Request Initiation), T7 (Verifier Spoofing)*

#####           **Unencrypted Request Visibility**

The *User Agent* MUST allow DigitalCredentialGetRequest and DigitalCredentialCreateRequest objects to be passed in the clear (i.e., unencrypted) so that the *User Agent* can inspect them for risk analysis.

**Mitigates:** T5 (Improper Verifier  Authorization), T15 (Data minimization violation)

#####             **Verifier  Allowlist Enforcement**

*The User Agent **MUST** enforce a **Verifier  Origin Allowlist**, accepting only those DigitalCredentialGetRequest objects whose calling window.origin matches one of the origins explicitly listed in the request's signed expected\_origins parameter.*  
*If the calling origin is not on the allowlist, the User Agent MUST reject the request with a NotAllowedError.*

**Mitigates:** T5 *(Improper Verifier Authorization)*, T6 *(Cross-Origin Request Initiation)*

#####             **Secure UA-Consent Interface**

The Wallet MUST display a non-spoofable UI that clearly shows the requesting origin, verifier identity, and exactly which claims/credentials are being requested before obtaining user consent.

**Mitigates:** T1 *(Request Modification)*, T2 *(Malicious Browser Extension)*, T5 *(Improper Verifier  Authorization)*, T7 *(Verifier  Spoofing)*, T9 *(Wallet Spoofing)*, T15 *(Data Minimization Violation)*

#####            **Prompt Sequencing Consistency**

*    The User Agent and operating system MUST present consent dialogs in a predictable and consistent sequence, avoiding overlapping or redundant permission prompts that could confuse or desensitize users.*
***Mitigates:** T3 (API Flooding/habituation), T7 (Verifier  Spoofing)*

#### Credential Manager-Level Mitigations

#####            **Secure QR Code Display**

The Credential Manager** MUST generate and render all cross-device pairing QR codes in a privileged, non-spoofable UI surface (e.g., a system modal or OS overlay, outside the web page's DOM).

Each QR code MUST represent a single, short-lived pairing session and be automatically invalidated after use or expiration.

**Mitigates:** T1 (Request Modification – Quishing), T7 (Verifier Spoofing), T8 (Cross-Device Pairing Misdirection)

#####           **Wallet Binding** 

The Credential Manager MUST bind each presentation request and response to the selected Wallet instance identifier, ensuring that the session cannot be relayed or completed by another Wallet application, device, or process.

**Mitigates:** T9 (Wallet Spoofing), T8 (Cross-Device Pairing Misdirection)

#####           **Protection of Transient State** 

The Credential Manager MUST keep all per-transaction handshake data — such as nonces, session handles, or cross-device pairing secrets (e.g., qrSecret) — confined to ephemeral, implementation-private memory.  
As soon as the Presentation completes or is aborted, this data MUST be securely wiped so it cannot be replayed, rehydrated, or inspected by page scripts, extensions, or other processes.

**Mitigates:** T8 (Cross-Device Pairing Misdirection), T11 (Presentation Replay), T16 (Acceptance of Faulty Presentation Response)

#### Exchange Protocol-Level Mitigations

#####           **Cryptographic Signature of Request Object**

The Verifier MUST sign each DigitalCredentialGetRequest, where the Wallet MUST verify the signature on every incoming DigitalCredentialGetRequest before constructing or sending a Verifiable Presentation.

The Verifier MUST verify the signature on any received VP Token before accepting it.

**Mitigates:** T1 *(Presentation Request Modification)*, T10 *(Presentation Response Tampering)*, T10.1 *(Digital Credential Tampering)*, T16 *(Acceptance of Faulty Presentation Response)*

#####           **Origin Verification**

The *User Agent* MUST verify that the actual calling origin (e.g., window.origin) matches one of the strings in the expected\_origins array embedded in the signed DigitalCredentialGetRequest. If no match exists, the *User Agent* MUST reject the request with a NotAllowedError.

**Mitigates:** T5 *(Improper Verifier  Authorization)*, T6 *(Cross-Origin Request Initiation)*, T7 *(Verifier  Spoofing)*

#####           **Nonce Binding**

The Verifier MUST include a fresh, cryptographically random nonce in every DigitalCredentialGetRequest. The Wallet MUST ensure that the same nonce appears in the VP Token's nonce before returning it. The Verifier MUST verify that the nonce in each received VP Token matches the one originally sent.

**Mitigates:** T7 *(Verifier Spoofing)*, T8 *(Cross-Device Pairing Misdirection)*, T11 *(Presentation Replay)*, T16 *(Acceptance of Faulty Presentation Response)*

#####            **Short-Lived Tokens**

Each VP Token SHOULD include validity claims (exp, nbf) to limit its validity window.

The Verifier MUST reject any VP Token whose exp timestamp is earlier than the current time.

**Mitigates:** T11 *(Presentation Replay)*, T14 *(Use of Expired/Revoked Credentials)*

#####            **Revocation Status Checking**

The Verifier MUST verify the revocation status of every credential inside a received VP Token (e.g., by consulting status lists or cryptographic accumulators). Any credential found revoked MUST cause the VP Token to be rejected.

**Mitigates:** T14 *(Use of Expired/Revoked Credentials)*

#####            **Data Minimization Validation**

The Verifier MUST construct a credential query to request only the claims strictly necessary for the service.  
The Wallet SHOULD validate incoming queries to ensure they do not request attributes beyond the declared minimum.

**Mitigates:** T15 *(Data Minimization Violation)*

#####            **Response Encryption (Registry Criterion)**

Any exchange protocol registered for use with navigator.credentials.get() MUST support response encryption, and MUST encrypt any response containing personally identifiable information (PII).

**Mitigates:** T4 *(CM Leakage)*

####           Wallet-Level Mitigations

#####            **Secure Wallet-Consent Interface**

Wallets MUST display a clear, human-readable verifier identity alongside the list of requested claims in the consent UI.

**Mitigates:** T5 *(Improper Verifier  Authorization)*, T7 *(Verifier  Spoofing)*, T15 *(Data Minimization Violation)*

#####           **Verifier  Authorization Check for Sensitive Credentials**

Wallets MUST verify that the requesting Verifier is authorized to access sensitive or high-value credentials (e.g., government-issued IDs) before allowing disclosure.  
If authorization metadata or policies are absent or invalid, the Wallet MUST deny the request and notify the user.  

**Mitigates:** T5 (Improper Verifier Authorization), T15 (Data Minimization Violation)

#####            **Secure Storage for Wallet Credentials and Revocation Checks**

Wallet providers MUST store private keys and sensitive credential data in a secure enclave or OS-provided keystore with hardware-backed protection.  
Wallets SHOULD periodically check credential status against issuer revocation registries and mark any revoked credentials as unusable.

**Mitigates:** T13 *(Stolen Credential Use)*, T14 *(Expired/Revoked Credential Use)*

#####            **Wallet App Attestation Presentation**

*The Wallet MUST present verifiable trust evidence, such as a signed attestation issued by a trusted Wallet provider, BaBackendor platform authority, to the Credential Manager or Verifier during registration or Presentation, proving its authenticity and integrity.*

***Mitigates:** T9 (Wallet Spoofing), T13 (Stolen Credential Use)*

#####           **Second-Factor Confirmation for High-Value Credentials**

For any Presentation Token that contains sensitive PII (as defined by policy), the Wallet SHOULD require second-factor confirmation (e.g., a *User Agent*-Rendered dialog prompting the user to confirm the Verifier's exact URL) before releasing the credential.

**Mitigates:** T3 *(API Flooding/habituation risk)*, T4 *(CM Leakage)*, T7 *(Verifier  Spoofing)*, T8 *(Pairing Misdirection)*, T15 *(Data Minimization Violation)*

####            

####            References

The documents listed below outline initial security considerations for the Digital Credentials API. Their contents will be gradually integrated into this document. Preventing Abuse of Digital Identities (W3C Draft TAG Finding)
