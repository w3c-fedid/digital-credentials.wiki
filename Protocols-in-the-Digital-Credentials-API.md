# Protocols in the Digital Credentials API: what we ask of them, and how the listed ones answer

Proposed content for a Working Group Note, to close [issue #255 (Define concrete privacy and security requirements for the supported protocols)](https://github.com/w3c-fedid/digital-credentials/issues/255). A co-chair's summary of the 13 May 2026 call, posted on that issue, floated a Working Group Note. The Note would be one place to document what future protocols must go through to be included.

Until January 2026, the spec had rules a protocol had to meet to get into the registry. [PR #401 (Change from Registry to Protocols)](https://github.com/w3c-fedid/digital-credentials/pull/401) replaced the registry with a fixed list and removed those rules. The spec now lists OpenID for Verifiable Presentations (OpenID4VP) and ISO mdoc. The spec's Privacy Considerations still say what the spec expects protocols to do. Nothing records how these two protocols measure up to those expectations, or links the expectations to the reasons for listing a protocol. At the W3C TPAC meeting in November 2025, Nick Doty said that writing down our reasons for including protocols "would be valuable". Nick Doty added: "Let's make them accurate." This Note does that.

This Note adds no requirements to the spec. The Note follows the structure of the W3C [Self-Review Questionnaire: Security and Privacy](https://www.w3.org/TR/security-privacy-questionnaire/). The Note adds the questions the group asks when it chooses a protocol, and answers them for the protocols the spec lists today. The Note also proposes a minimum bar for adding a new protocol. The bar is the list near the end, under "Proposed minimum bar for a new protocol".

## How to read the questions

The headings in the ISO mdoc and OpenID4VP sections are the questionnaire's own questions. The Digital Credentials API has already answered them in [its self-review](https://github.com/w3c-fedid/digital-credentials/issues/232#issuecomment-4720034756).

This Note answers a questionnaire question only where the protocol changes the answer. Those questions are about:

- the minimum amount of information exposed
- sensitive information
- related but distinct information
- an origin sending data to the platform
- whether the specification has Security Considerations and Privacy Considerations sections

Some of the other questions, such as what information the feature exposes, may also depend on the protocol and the credential format. This Note does not answer that part.

One more question depends on the protocol: what temporary identifiers do the features in this specification create or expose to the web? This Note has no answer to that question yet.

The questionnaire's last question asks what the questionnaire should have asked. The extra questions under that last question are our answer. Each protocol answers them there, or under the questionnaire question each one matches.

Many of the questions ask whether a protocol "supports" something, and that word can mean two things. So each answer says which one it means:

- **Has a way:** the protocol offers the property, but a verifier, wallet or issuer can choose not to use the property.
- **Always:** the protocol guarantees the property on every exchange.

Where both matter, the answer gives both.

This Note leaves out OpenID4VCI, because the spec's table still lists its binding to this API as "Coming Soon" ([issue #410 in the OpenID4VCI repository, OID4VCI with Digital Credentials API](https://github.com/openid/OpenID4VCI/issues/410)).

## Words used in this Note

- **Verifier:** a website or app that asks the user for a credential.
- **Wallet:** the app that holds credentials and shares them when the user agrees.
- **Credential:** a digital document about a person, such as a driving license. The issuer creates and signs the credential.
- **Issuer:** the organization that creates and signs a credential, such as a government office.
- **Holder:** the person who keeps the credential in a wallet.
- **Claim:** one fact in a credential, such as a birth date.
- **Presentation:** sharing a credential, or some of its claims, with a verifier.
- **Origin:** the part of a web address that names the website, such as https://example.com.
- **Browser:** the program that runs the website and offers the API to the website.
- **API:** the Digital Credentials API, the browser feature that a website calls to ask for a credential.
- **Protocol:** the rules that a verifier and a wallet follow to talk to each other. OpenID4VP and ISO mdoc are protocols.
- **Spec:** the Digital Credentials API specification, unless the text names another document.
- **Encrypt:** lock data so that only the right party can read the data.
- **Revocation:** the issuer cancels a credential before the credential expires.
- **Selective disclosure:** sharing only some claims from a credential.
- **Linking:** connecting two presentations to the same person.

## ISO mdoc

This section covers ISO/IEC TS 18013-7:2025, whose Annex C defines the Digital Credentials API retrieval, and ISO/IEC 18013-5:2021. The headings are questions from the W3C Security and Privacy Self-Review Questionnaire, and the questions this Note adds.

### Do features in your specification expose the minimum amount of information necessary to implement the intended functionality?

Yes, ISO mdoc has a way to ask for only the claims the verifier needs. The verifier requests data elements one by one. ISO/IEC 18013-5 tells verifiers to request only the data they need. See ISO/IEC 18013-5, Annex E, the part called "Collection limitation".

### How do the features in your specification deal with sensitive information?

Yes, ISO mdoc gives the wallet what the wallet needs to ask the user for informed consent. ISO/IEC 18013-5 lets the holder consent before or during the exchange. See ISO/IEC 18013-5, Annex E, the part called "mDL holder consent", with the sub-parts "Pre-consent" and "Transaction-time consent". Each data element carries an intent-to-retain flag. See ISO/IEC 18013-5, Annex E.

### Does data exposed by your specification carry related but distinct information that may not be obvious to users?

ISO mdoc has a way to prevent linking across verifiers. The protocol does not always prevent linking. The method works if the issuer gives the wallet many copies of the credential. The wallet uses each copy only once. See ISO/IEC 18013-5, Annex E, the part called "Rotation of public keys". ISO/IEC 18013-5 lists colluding verifiers and passive observers as threats. The standard does not list an issuer and a verifier working together as a threat. See ISO/IEC 18013-5, Annex E, the part called "Anonymity and unlinkability", sub-part "Applicability", and the part called "Tracking mDL usage". See [issue #279 (Linkability and issuer involvement as a protocol requirement)](https://github.com/w3c-fedid/digital-credentials/issues/279).

### Does this specification allow an origin to send data to the underlying platform?

Yes. The website sends the request through the API, and the browser can read the request. The request uses CBOR. CBOR is a binary data format. The request is not encrypted. See ISO/IEC TS 18013-7:2025, Annex C ("Digital credentials API retrieval"), the part called "Request".

### Does this specification have both "Security Considerations" and "Privacy Considerations" sections?

ISO/IEC 18013-7 has a short clause on protocol considerations. The clause covers custom URI schemes. A URI is a web address. The clause covers a relay attack. The clause refers to the privacy recommendations in ISO/IEC 18013-5, Annex E. See ISO/IEC TS 18013-7:2025, the clause called "Protocol considerations".

### What should this questionnaire have asked?

These are the answers to the questions this Note adds.

#### Does the protocol define the request and the response as objects the API can carry?

Yes, ISO mdoc defines the request and the response as objects the API can carry. Annex C defines both objects. See ISO/IEC TS 18013-7:2025, Annex C, the parts called "Request" and "Response".

#### Does the protocol bind the response to the origin the browser supplies?

Yes, ISO mdoc always binds the response to the origin. The browser supplies the origin. The origin goes into the session transcript. The wallet stops if the wallet gets no origin. See ISO/IEC TS 18013-7:2025, Annex C, the part called "Session transcript".

#### Does the protocol define validation rules for the request and the response? For the wallet, and for the browser?

ISO mdoc defines validation rules for the wallet. The protocol defines no rules for the browser. See ISO/IEC TS 18013-7:2025, Annex C, the parts called "Request", "Response" and "Session transcript". See [PR #520 (Specify protocol validation + enforce encryption)](https://github.com/w3c-fedid/digital-credentials/pull/520).

#### Does the protocol encrypt the response?

Yes, ISO mdoc always encrypts the response. The wallet encrypts every response with HPKE. HPKE, short for Hybrid Public Key Encryption, is a standard way to lock data. RFC 9180 defines HPKE. See ISO/IEC TS 18013-7:2025, Annex C, the part called "Encryption".

#### Can the wallet identify the verifier beyond its origin?

ISO mdoc has a way to identify the verifier beyond the origin. The protocol does not always identify the verifier. The method is reader authentication. ISO/IEC 18013-7 makes reader authentication optional. See ISO/IEC TS 18013-7:2025, the clause called "Security mechanisms support requirements". A wallet may require reader authentication before the wallet releases data. See ISO/IEC TS 18013-7:2025, the clause called "mDL data model".

#### Can a presentation happen without contacting the issuer?

ISO mdoc has a way to make a presentation without contacting the issuer. A presentation may still contact the issuer. Annex C uses device retrieval. Device retrieval needs no issuer contact. See ISO/IEC TS 18013-7:2025, Annex C, the part called "General". A verifier can also ask for server retrieval details as ordinary data elements. See ISO/IEC 18013-5, the clause called "Server retrieval information". ISO/IEC 18013-7 adds no requirements for server retrieval. See ISO/IEC TS 18013-7:2025, the clause called "Device retrieval data transmission technology". Server retrieval contacts the issuer. ISO/IEC 18013-5 recommends that the issuer not use the call to track usage. See ISO/IEC 18013-5, Annex E, the part called "Tracking mDL usage". [PR #520 (Specify protocol validation + enforce encryption)](https://github.com/w3c-fedid/digital-credentials/pull/520) would make the browser refuse a request for server retrieval details.

#### How does the protocol handle revocation, and can a verifier check revocation without telling the issuer?

ISO mdoc leaves revocation out of scope. Freshness comes from validity periods. See ISO/IEC TS 18013-7:2025, the clause called "Security architecture". ISO/IEC 18013-5 recommends that any revocation method beyond validity periods keep past presentations unlinkable. See ISO/IEC 18013-5, Annex E, the part called "Anonymity and unlinkability", sub-part "Applicability".

#### Which body standardizes the protocol, and what is its status?

ISO/IEC JTC 1/SC 17 standardizes ISO mdoc. The status is Technical Specification, second edition, 2025. See the title page and foreword of ISO/IEC TS 18013-7:2025 ("Second edition", "2025-05", "Joint Technical Committee ISO/IEC JTC 1", "Subcommittee SC 17").

#### How can implementers and reviewers read the specification?

ISO sells the specification. DIN Media offers a sponsored viewer. The viewer is read-only. "Access is read-only. Printing, copying, and downloading are not possible and are expressly prohibited." [issue #578 (Annex C being optional)](https://github.com/w3c-fedid/digital-credentials/issues/578). DIN Media reserves the right to stop the viewer at any time. "DIN Media reserves the right to discontinue the Viewer and the access to the Sponsored Standards at any time" [issue #578 (Annex C being optional)](https://github.com/w3c-fedid/digital-credentials/issues/578). A formal objection said the spec should not normatively reference a paid specification. To normatively reference a document means the spec depends on that document. "a normative reference to a fee-gated specification" [the W3C Council report](https://www.w3.org/2026/06/council-digital-credentials-report.html). The W3C Council overruled the objection. "to overrule the Formal Objection, allowing the normative reference to [ISO18013-7] to stand" [the W3C Council report](https://www.w3.org/2026/06/council-digital-credentials-report.html). The Council report is dated 19 June 2026. [the W3C Council report](https://www.w3.org/2026/06/council-digital-credentials-report.html).

#### Which privacy and security reviews has the protocol had?

No W3C Privacy Working Group or W3C Security Interest Group has reviewed ISO mdoc. On 15 October 2026 we searched [the W3C Privacy request list](https://github.com/w3cping/privacy-request) and [the W3C Security request list](https://github.com/w3c/security-request) for mdoc and for mobile driving licence. Neither list had a request to review ISO mdoc. (A search for another topic on the same lists did return results, so the search works.) The FedID Working Group's own review of the supported protocols is still open. See [PR #543 (Privacy Considerations: ecosystem note and per-protocol privacy review)](https://github.com/w3c-fedid/digital-credentials/pull/543).

#### Who has committed to implement the protocol: browsers, wallets and verifiers?

The spec's pull request template asks for an implementation commitment from WebKit, Chromium and Gecko on each change. The template has the line "Implementation commitment:" and lists "WebKit (link to issue)", "Chromium (link to issue)" and "Gecko (link to issue)". See [the pull request template](https://github.com/w3c-fedid/digital-credentials/blob/main/.github/PULL_REQUEST_TEMPLATE.md).

#### Did the group record consensus to include the protocol?

The group's consensus is tentative, which means not final. At the TPAC session on 14 November 2025, a co-chair asked: "Do I hear a consensus on this topic?" The minutes list the co-chair as "Heather Flanagan (co-chair, Spherical Cow Consulting)" and say: "It is exciting to have a tentative conclusion." See [the minutes of the TPAC session on 14 November 2025](https://github.com/w3c-fedid/meetings/blob/main/2025/2025-11-14-DCAPI-TPAC-notes.md).

The topic was Option 7 in [issue #396 (Paths towards resolution on the registry \[TPAC\])](https://github.com/w3c-fedid/digital-credentials/issues/396). Option 7 says: "Drop registry from the spec" and "Normatively reference OpenID4VP 1.0 (signed, unsigned, multisigned), OpenID4VCI, and ISO 18013-7 Annex C in the spec". To normatively reference a document means the spec depends on that document. [PR #401 (Change from Registry to Protocols)](https://github.com/w3c-fedid/digital-credentials/pull/401) made the change, and the group merged it on 28 January 2026.

## OpenID4VP (unsigned, signed, multisigned)

This section covers OpenID4VP 1.0 and its appendix for the Digital Credentials API. The headings are questions from the W3C Security and Privacy Self-Review Questionnaire, and the questions this Note adds.

### Do features in your specification expose the minimum amount of information necessary to implement the intended functionality?

Yes, OpenID4VP has a way for the verifier to ask for only the claims the verifier needs. "allowing the Wallet to disclose only the claims that are relevant to the Verifier's request" [Selective Disclosure in OpenID4VP](https://openid.net/specs/openid-4-verifiable-presentations-1_0.html#name-selective-disclosure). The verifier uses DCQL, a query language. The way works if the credential format supports selective disclosure. "Some Credential formats support selective disclosure" [Selective Disclosure in OpenID4VP](https://openid.net/specs/openid-4-verifiable-presentations-1_0.html#name-selective-disclosure).

### How do the features in your specification deal with sensitive information?

Yes, OpenID4VP gives the wallet what the wallet needs to ask the user for informed consent. Wallets should get informed consent. "Wallets SHOULD obtain explicit, informed consent from the End-User before releasing any Verifiable Credential or Presentation to a Verifier" [User Consent in OpenID4VP](https://openid.net/specs/openid-4-verifiable-presentations-1_0.html#name-user-consent). Requests can carry a purpose. "the purpose is shown to the End-User before or within the presentation request that is sent to the Wallet" [Purpose Legitimacy in OpenID4VP](https://openid.net/specs/openid-4-verifiable-presentations-1_0.html#name-purpose-legitimacy). Requests can also carry verifier information. "Verifier Info parameter allows the Verifier to provide additional context or metadata as part of the Authorization Request" [Verifier Info in OpenID4VP](https://openid.net/specs/openid-4-verifiable-presentations-1_0.html#name-verifier-info).

### Does data exposed by your specification carry related but distinct information that may not be obvious to users?

OpenID4VP has a way to prevent linking across verifiers, but the protocol does not always prevent linking. The way works if the issuer gives the wallet many copies of the credential and the wallet uses each copy only once. "a Wallet can use an issued Credential instance only once in a Presentation to a specific Verifier, before discarding the Credential" [Verifier-to-Verifier Unlinkable Presentations in OpenID4VP](https://openid.net/specs/openid-4-verifiable-presentations-1_0.html#name-verifier-to-verifier-unlink). "One technique mentioned to achieve some important unlinkability properties is the use of batch issuance" [Verifier-to-Verifier Unlinkable Presentations in OpenID4VP](https://openid.net/specs/openid-4-verifiable-presentations-1_0.html#name-verifier-to-verifier-unlink). OpenID4VP does not address linking between a verifier and the issuer. The unlinkability section of OpenID4VP is only about linking between verifiers. We searched the whole OpenID4VP specification and found no text about an issuer and a verifier linking presentations together. (We searched for the words collude and collusion and found none.) [Verifier-to-Verifier Unlinkable Presentations in OpenID4VP](https://openid.net/specs/openid-4-verifiable-presentations-1_0.html#name-verifier-to-verifier-unlink). See [issue #279 (Linkability and issuer involvement as a protocol requirement)](https://github.com/w3c-fedid/digital-credentials/issues/279).

### Does this specification allow an origin to send data to the underlying platform?

Yes. The website sends the request through the API, and the browser can read the request. "Depending on the mechanism used to identify and authenticate the Verifier, the request can be signed or unsigned." [Signed and Unsigned Requests in the Digital Credentials API appendix of OpenID4VP](https://openid.net/specs/openid-4-verifiable-presentations-1_0.html#name-signed-and-unsigned-request). The API appendix defines a plain JSON request. "The Verifier MAY send all the OpenID4VP request parameters as members in the request member passed to the API." [Unsigned Request in the Digital Credentials API appendix of OpenID4VP](https://openid.net/specs/openid-4-verifiable-presentations-1_0.html#name-unsigned-request). The appendix also defines a signed JWS request, which uses a JSON Web Signature. "Verifiers SHOULD format signed Requests using JWS Compact Serialization but MAY use JWS JSON Serialization" [Signed Request in the Digital Credentials API appendix of OpenID4VP](https://openid.net/specs/openid-4-verifiable-presentations-1_0.html#name-signed-request). The appendix does not mention encrypting the request. OpenID4VP describes an encrypted request using a web address or URI. "a signed, optionally encrypted, request object" [Request URI Method post in OpenID4VP](https://openid.net/specs/openid-4-verifiable-presentations-1_0.html#name-request-uri-method-post). The API does not support the URI method. The list of request parameters the API supports does not include request_uri. The list names client_id, response_type, response_mode, nonce, client_metadata, request, transaction_data, dcql_query and verifier_info. The Digital Credentials API appendix never says the request can be encrypted. The only encrypted request is the one in the Request URI part. [the Request part of the Digital Credentials API appendix of OpenID4VP](https://openid.net/specs/openid-4-verifiable-presentations-1_0.html#name-request).

### Does this specification have both "Security Considerations" and "Privacy Considerations" sections?

Yes, the specification has both a [Security Considerations section](https://openid.net/specs/openid-4-verifiable-presentations-1_0.html#name-security-considerations) and a [Privacy Considerations section](https://openid.net/specs/openid-4-verifiable-presentations-1_0.html#name-privacy-considerations). The appendix for the Digital Credentials API adds a Security Considerations section. "The following security considerations from OpenID4VP apply" [Security Considerations in the Digital Credentials API appendix of OpenID4VP](https://openid.net/specs/openid-4-verifiable-presentations-1_0.html#name-security-considerations-2). The appendix also adds a Privacy Considerations section. "The following privacy considerations from OpenID4VP apply" [Privacy Considerations in the Digital Credentials API appendix of OpenID4VP](https://openid.net/specs/openid-4-verifiable-presentations-1_0.html#name-privacy-considerations-2).

### What should this questionnaire have asked?

These are the answers to the questions this Note adds.

#### Does the protocol define the request and the response as objects the API can carry?

Yes, OpenID4VP defines the request and the response as objects the API can carry. The protocol defines a request object. "The Verifier MAY send a request, as defined in Section 5, to the DC API." [the Request part of the Digital Credentials API appendix of OpenID4VP](https://openid.net/specs/openid-4-verifiable-presentations-1_0.html#name-request). The protocol defines a response object. "the response is an instance of the DigitalCredential interface" [the Response part of the Digital Credentials API appendix of OpenID4VP](https://openid.net/specs/openid-4-verifiable-presentations-1_0.html#name-response-2).

#### Does the protocol bind the response to the origin the browser supplies?

Yes, OpenID4VP always binds the response to the origin the browser supplies. "achieved by binding the response to the Origin it was received from" [the Response part of the Digital Credentials API appendix of OpenID4VP](https://openid.net/specs/openid-4-verifiable-presentations-1_0.html#name-response-2). The audience for the response is the origin. "The audience for the response (for example, the aud value in a Key Binding JWT) MUST be the Origin" [the Response part of the Digital Credentials API appendix of OpenID4VP](https://openid.net/specs/openid-4-verifiable-presentations-1_0.html#name-response-2).

#### Does the protocol define validation rules for the request and the response? For the wallet, and for the browser?

OpenID4VP defines validation rules for the wallet, but the protocol defines none for the browser. The wallet must check the origin. "The Wallet MUST compare values in this parameter to the Origin to detect replay of the request from a malicious Verifier." [the Request part of the Digital Credentials API appendix of OpenID4VP](https://openid.net/specs/openid-4-verifiable-presentations-1_0.html#name-request). The wallet must ignore unknown parameters. "The Wallet MUST ignore any unrecognized parameters." [the Request part of the Digital Credentials API appendix of OpenID4VP](https://openid.net/specs/openid-4-verifiable-presentations-1_0.html#name-request). The Digital Credentials API appendix mentions the browser once, in the words "the Web PKI utilized by the browser", and gives the browser no rules. [Signed Request in the Digital Credentials API appendix of OpenID4VP](https://openid.net/specs/openid-4-verifiable-presentations-1_0.html#name-signed-request). See [PR #520 (Specify protocol validation + enforce encryption)](https://github.com/w3c-fedid/digital-credentials/pull/520).

#### Does the protocol encrypt the response?

OpenID4VP has a way to encrypt the response, but the protocol does not always do so. "Encrypting the Authorization Response can, for example, prevent personal data in the Authorization Response from leaking" [Encrypted Responses in OpenID4VP](https://openid.net/specs/openid-4-verifiable-presentations-1_0.html#name-encrypted-responses). The verifier chooses an encrypted or unencrypted response mode. "The value of the response_mode parameter MUST be dc_api when the response is not encrypted and dc_api.jwt when the response is encrypted" [the Request part of the Digital Credentials API appendix of OpenID4VP](https://openid.net/specs/openid-4-verifiable-presentations-1_0.html#name-request). See [issue #519 (Spec doesn’t enforce encrypted response requirement)](https://github.com/w3c-fedid/digital-credentials/issues/519).

#### Can the wallet identify the verifier beyond its origin?

Signed and multisigned OpenID4VP requests always identify the verifier through a trust framework. "The signed request allows the Wallet to authenticate the Verifier using one or more trust framework(s)" [Signed Request in the Digital Credentials API appendix of OpenID4VP](https://openid.net/specs/openid-4-verifiable-presentations-1_0.html#name-signed-request). The wallet checks more than the origin. "the Wallet can no longer rely only on the web origin of the Verifier" [Signed Request in the Digital Credentials API appendix of OpenID4VP](https://openid.net/specs/openid-4-verifiable-presentations-1_0.html#name-signed-request). Unsigned requests identify the verifier by origin only. "The client_id parameter MUST be omitted in unsigned requests" [the Request part of the Digital Credentials API appendix of OpenID4VP](https://openid.net/specs/openid-4-verifiable-presentations-1_0.html#name-request).

#### Can a presentation happen without contacting the issuer?

OpenID4VP has a way to make a presentation without contacting the issuer, but a presentation may still contact the issuer. A verifier policy can include revocation checks. "Perform the checks required by the Verifier's policy based on the set of trust requirements such as trust frameworks it belongs to (e.g., revocation checks)" [VP Token Validation in OpenID4VP](https://openid.net/specs/openid-4-verifiable-presentations-1_0.html#name-vp-token-validation). Trust checks that need online lookups can leak information. "Mechanisms that require online resolution can leak information that could be used to profile the usage of the Credentials." [Establishing Trust in the Issuers in OpenID4VP](https://openid.net/specs/openid-4-verifiable-presentations-1_0.html#name-establishing-trust-in-the-i).

#### How does the protocol handle revocation, and can a verifier check revocation without telling the issuer?

OpenID4VP defines no revocation mechanism. We searched the whole OpenID4VP specification for the word revocation. The main text uses the word once, as an example of a check in the VP Token Validation part: "(e.g., revocation checks)". The specification describes no way to check revocation. [VP Token Validation in OpenID4VP](https://openid.net/specs/openid-4-verifiable-presentations-1_0.html#name-vp-token-validation).

#### Which body standardizes the protocol, and what is its status?

The OpenID Foundation standardizes OpenID4VP. "Workgroup: OpenID Digital Credentials Protocols" [the OpenID4VP specification](https://openid.net/specs/openid-4-verifiable-presentations-1_0.html). The status is Final, published 9 July 2025. "Status: Final" [the OpenID4VP specification](https://openid.net/specs/openid-4-verifiable-presentations-1_0.html). "Published: 9 July 2025" [the OpenID4VP specification](https://openid.net/specs/openid-4-verifiable-presentations-1_0.html).

#### How can implementers and reviewers read the specification?

OpenID4VP is free to read on the web. You can read the specification on the web for free. [the OpenID4VP specification](https://openid.net/specs/openid-4-verifiable-presentations-1_0.html).

#### Which privacy and security reviews has the protocol had?

No W3C Privacy Working Group or W3C Security Interest Group has reviewed OpenID4VP. On 15 October 2026 we searched the W3C Privacy request list and the W3C Security request list for openid4vp. Neither list had a result. (A search for another topic on the same lists did return results, so the search works.) [the W3C Privacy request list](https://github.com/w3cping/privacy-request) and [the W3C Security request list](https://github.com/w3c/security-request). The FedID Working Group's own review of the supported protocols is still open. See [PR #543 (Privacy Considerations: ecosystem note and per-protocol privacy review)](https://github.com/w3c-fedid/digital-credentials/pull/543).

#### Who has committed to implement the protocol: browsers, wallets and verifiers?

The spec's pull request template asks for an implementation commitment from WebKit, Chromium and Gecko on each change. The template has the line "Implementation commitment:" and lists "WebKit (link to issue)", "Chromium (link to issue)" and "Gecko (link to issue)". See [the pull request template](https://github.com/w3c-fedid/digital-credentials/blob/main/.github/PULL_REQUEST_TEMPLATE.md).

#### Did the group record consensus to include the protocol?

The group's consensus is tentative, which means not final. At the TPAC session on 14 November 2025, a co-chair asked: "Do I hear a consensus on this topic?" The minutes list the co-chair as "Heather Flanagan (co-chair, Spherical Cow Consulting)" and say: "It is exciting to have a tentative conclusion." See [the minutes of the TPAC session on 14 November 2025](https://github.com/w3c-fedid/meetings/blob/main/2025/2025-11-14-DCAPI-TPAC-notes.md).

The topic was Option 7 in [issue #396 (Paths towards resolution on the registry \[TPAC\])](https://github.com/w3c-fedid/digital-credentials/issues/396). Option 7 says: "Drop registry from the spec" and "Normatively reference OpenID4VP 1.0 (signed, unsigned, multisigned), OpenID4VCI, and ISO 18013-7 Annex C in the spec". To normatively reference a document means the spec depends on that document. [PR #401 (Change from Registry to Protocols)](https://github.com/w3c-fedid/digital-credentials/pull/401) made the change, and the group merged it on 28 January 2026.

## Why the spec lists these protocols

Both protocols define the request and response the API carries. Both send requests the browser can read. Both bind the response to the origin the browser supplies. Both let a verifier ask for only the claims it needs. Both offer an encrypted response. Both can complete a presentation without contacting the issuer.

At TPAC, the room reached a tentative conclusion to list these protocols in the spec (see the group consensus answer above). The Chrome representative gave these reasons for including them:

- "the protocols I've listed have all put a lot of thought into their privacy and security properties"
- "They all have WGs where I can engage to suggest improvements"
- "if we don't include all these protocols, I believe we won't get adoption"

Both protocols have gaps. OpenID4VP leaves response encryption to the verifier, and an unsigned OpenID4VP request identifies the verifier by origin only. Neither protocol stops linking between a verifier and the issuer, neither rules out contacting the issuer during a presentation, and neither defines how to check revocation. [PR #520 (Specify protocol validation + enforce encryption)](https://github.com/w3c-fedid/digital-credentials/pull/520) would stop the browser from passing an ISO mdoc request for server retrieval details to the wallet. Neither has had a review by the W3C Privacy Working Group or the W3C Security Interest Group.

## Proposed minimum bar for a new protocol

A protocol the group adds in future would meet this bar:

- **Always:** the protocol defines the request and response as objects the API can carry, lets the browser read the request, and binds the response to the origin.
- **Has a way:** the verifier can ask for only the claims it needs, the protocol can encrypt the response, and a presentation can complete without contacting the issuer. Whether encryption should become "always", except for error responses, is open in [issue #519 (Spec doesn’t enforce encrypted response requirement)](https://github.com/w3c-fedid/digital-credentials/issues/519) and [PR #520 (Specify protocol validation + enforce encryption)](https://github.com/w3c-fedid/digital-credentials/pull/520).
- **Published:** a standards body publishes the protocol.
- **Consensus:** the group records consensus to include the protocol.

Both listed protocols meet this bar today. The group consensus for both is tentative, so the Consensus item holds only if the group counts that conclusion as recorded.

The proposer would also answer every other question in writing before the group decides. That way, the group sees the gaps before adding the protocol, not after.

## Open questions for the group

- **Response encryption:** should a protocol always encrypt the response, except when the response reports an error? The spec's Privacy Considerations already say protocols "are required to support and mandate encrypted responses", and OpenID4VP does not mandate them. [PR #520 (Specify protocol validation + enforce encryption)](https://github.com/w3c-fedid/digital-credentials/pull/520) would make the browser reject a request that does not ask for an encrypted response, and it lets an error response arrive unencrypted. [Issue #519 (Spec doesn’t enforce encrypted response requirement)](https://github.com/w3c-fedid/digital-credentials/issues/519) tracks the gap.
- **Linking presentations:** is linking between a verifier and the issuer acceptable for the listed protocols? [Issue #279 (Linkability and issuer involvement as a protocol requirement)](https://github.com/w3c-fedid/digital-credentials/issues/279) tracks this.
