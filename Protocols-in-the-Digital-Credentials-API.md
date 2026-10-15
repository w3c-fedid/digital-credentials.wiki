# Protocols in the Digital Credentials API: what we ask of them, and how the listed ones answer

Proposed content for a Working Group Note, to close [issue #255 (Define concrete privacy and security requirements for the supported protocols)](https://github.com/w3c-fedid/digital-credentials/issues/255). A co-chair's summary of the 13 May 2026 call, posted on that issue, floated a Working Group Note. The Note would be one place to document what future protocols must go through to be included.

Until January 2026, the spec had rules a protocol had to meet to get into the registry. [PR #401 (Change from Registry to Protocols)](https://github.com/w3c-fedid/digital-credentials/pull/401) replaced the registry with a fixed list and removed those rules. The spec now lists OpenID for Verifiable Presentations (OpenID4VP) and ISO mdoc. The spec's Privacy Considerations still say what the spec expects protocols to do. Nothing records how these two protocols measure up to those expectations, or links the expectations to the reasons for listing a protocol. At the W3C TPAC meeting in November 2025, Nick Doty said that writing down our reasons for including protocols "would be valuable". Nick Doty added: "Let's make them accurate." This Note does that.

This Note adds no requirements to the spec. The Note follows the structure of the W3C [Self-Review Questionnaire: Security and Privacy](https://www.w3.org/TR/security-privacy-questionnaire/). The Note adds the questions the group asks when it chooses a protocol, and answers them for the protocols the spec lists today. The Note also proposes a minimum bar for adding a new protocol. The bar is the list near the end, under "Proposed minimum bar for a new protocol".

## How to read the questions

The numbered headings in the ISO mdoc and OpenID4VP sections are the questionnaire's own questions and numbers. The Digital Credentials API has already answered them in [its self-review](https://github.com/w3c-fedid/digital-credentials/issues/232#issuecomment-4720034756).

This Note answers a questionnaire question only where the protocol changes the answer. Those questions are about:

- the minimum amount of information exposed
- sensitive information
- related but distinct information
- an origin sending data to the platform
- whether the specification has Security Considerations and Privacy Considerations sections

The API's self-review answers all the other questions, listed here. For some of them, such as what information the feature exposes, the protocol and the credential format may also matter. This Note does not answer that part.

- What information does this feature expose, and for what purposes?
- Do the features in your specification expose personal information, personally-identifiable information (PII), or information derived from either?
- Do the features in your specification introduce state that persists across browsing sessions?
- Do the features in your specification expose information about the underlying platform to origins?
- Do features in this specification enable access to device sensors?
- Do features in this specification enable new script execution/loading mechanisms?
- Do features in this specification allow an origin to access other devices?
- Do features in this specification allow an origin some measure of control over a user agent's native UI?
- How does this specification distinguish between behavior in first-party and third-party contexts?
- How do the features in this specification work in the context of a browser's Private Browsing or Incognito mode?
- Do features in your specification enable origins to downgrade default security protections?
- What happens when a document that uses your feature is kept alive in BFCache (instead of getting destroyed) after navigation, and potentially gets reused on future navigations back to the document?
- What happens when a document that uses your feature gets disconnected?
- Does your spec define when and how new kinds of errors should be raised?
- Does your feature allow sites to learn about the user's use of assistive technology?

One more question depends on the protocol: what temporary identifiers do the features in this specification create or expose to the web? This Note has no answer to that question yet.

The questionnaire's last question asks what the questionnaire should have asked. The questions listed below are our answer. Each protocol answers them under that last question, or under the questionnaire question each one matches.

Many of these questions ask whether a protocol "supports" something, and that word can mean two things. So each question says which one it asks:

- **Has a way:** the protocol offers the property, but a verifier, wallet or issuer can choose not to use the property.
- **Always:** the protocol guarantees the property on every exchange.

Where both matter, the answer gives both.

This Note leaves out OpenID4VCI, because the spec's table still lists its binding to this API as "Coming Soon" ([issue #410 in the OpenID4VCI repository, OID4VCI with Digital Credentials API](https://github.com/openid/OpenID4VCI/issues/410)).

## Technical questions

These ask how the protocol works with the API.

- **Request and response objects:** Does the protocol define the request and the response as objects the API can carry? *Always.*
- **Reading the request in the browser:** Can the browser read the request? *Always.*
- **Binding the response to the origin:** Does the protocol bind the response to the origin the browser supplies? *Always.*
- **Validation rules:** Does the protocol define validation rules for the request and the response? For the wallet, and for the browser?
- **Asking for only the claims needed:** Can the verifier ask for only the claims it needs? *Has a way.*
- **Response encryption:** Does the protocol encrypt the response? *Has a way, and always.*
- **Identifying the verifier:** Can the wallet identify the verifier beyond its origin? *Has a way, and always.*
- **Linking presentations:** Can a verifier link presentations of the same credential across verifiers? Can a verifier and the issuer link a presentation together? *Has a way, and always.*
- **Presenting without contacting the issuer:** Can a presentation happen without contacting the issuer? *Has a way, and always.*
- **Revocation:** How does the protocol handle revocation, and can a verifier check revocation without telling the issuer?
- **Informed consent:** Does the protocol give the wallet what it needs to ask the user for informed consent?

## Process questions

These ask how the protocol got here. They inform the group's decision, but none of them describes how the protocol behaves.

- **Standards body and status:** Which body standardizes the protocol, and what is its status?
- **Reading the specification:** How can implementers and reviewers read the specification?
- **Privacy and security reviews:** Which privacy and security reviews has the protocol had?
- **Implementer commitments:** Who has committed to implement the protocol: browsers, wallets and verifiers?
- **Group consensus:** Did the group record consensus to include the protocol?

## Process answers that are the same for both protocols

ISO mdoc and OpenID4VP answer these three process questions the same way.

**Privacy and security reviews:** Neither protocol had a W3C Privacy WG or Security IG review. The FedID WG's own review is open as [PR #543 (Privacy Considerations: ecosystem note and per-protocol privacy review)](https://github.com/w3c-fedid/digital-credentials/pull/543).

**Implementer commitments:** Both need input from implementers.

**Group consensus:** Tentative. At TPAC on 14 November 2025, a co-chair asked for consensus on Option 7 in [issue #396 (Paths towards resolution on the registry \[TPAC\])](https://github.com/w3c-fedid/digital-credentials/issues/396). Option 7 drops the registry and normatively references OpenID4VP 1.0, OpenID4VCI and ISO 18013-7 Annex C in the spec. The minutes call the result a "tentative conclusion". [PR #401 (Change from Registry to Protocols)](https://github.com/w3c-fedid/digital-credentials/pull/401) made the change.

## ISO mdoc

Numbers starting with C refer to Annex C of ISO/IEC TS 18013-7:2025. Other references name the document. The headings are questions from the W3C Security and Privacy Self-Review Questionnaire, with its numbers.

### 2.2. Do features in your specification expose the minimum amount of information necessary to implement the intended functionality?

**Asking for only the claims needed:** Has a way: yes. The verifier requests data elements one by one (18013-5, Annex E).

### 2.4. How do the features in your specification deal with sensitive information?

**Informed consent:** Yes. Consent before or during the exchange, and an intent-to-retain flag on each data element (18013-5, Annex E).

### 2.5. Does data exposed by your specification carry related but distinct information that may not be obvious to users?

**Linking presentations:** Across verifiers: has a way, if the issuer gives the wallet many copies of the credential and the wallet uses each copy only once (18013-5, Annex E). Always: no. Verifier with issuer: the threat list in 18013-5, E.8.1, names colluding verifiers and passive observers, but not an issuer and a verifier working together. See [issue #279 (Linkability and issuer involvement as a protocol requirement)](https://github.com/w3c-fedid/digital-credentials/issues/279).

### 2.8. Does this specification allow an origin to send data to the underlying platform?

**Reading the request in the browser:** Yes. The request is CBOR (Concise Binary Object Representation), not encrypted (C.2).

### 2.16. Does this specification have both "Security Considerations" and "Privacy Considerations" sections?

ISO/IEC 18013-7 has a short protocol considerations clause (6.5) on custom URI schemes and a relay attack, and refers to the privacy recommendations in ISO/IEC 18013-5, Annex E.

### 2.22. What should this questionnaire have asked?

These are the answers to the questions this Note adds.

**Request and response objects:** Yes (C.2, C.3).

**Binding the response to the origin:** Yes. The origin goes into the session transcript, and the wallet stops if it gets no origin (C.5).

**Validation rules:** Rules for the wallet (C.2, C.5, and 18013-5). None for the browser. See [PR #520 (Specify protocol validation + enforce encryption)](https://github.com/w3c-fedid/digital-credentials/pull/520).

**Response encryption:** Always: yes. The wallet encrypts every response with HPKE, the Hybrid Public Key Encryption of RFC 9180 (C.4).

**Identifying the verifier:** Has a way: yes, reader authentication. Always: no, reader authentication is optional (18013-7, 6.4.4.2), though a wallet may require reader authentication before releasing data (18013-7, clause 7).

**Presenting without contacting the issuer:** Has a way: yes. Annex C uses device retrieval, which needs no issuer contact. Always: no. A verifier can ask for server retrieval details as ordinary data elements (18013-5, 8.2.1.2), and 18013-7 adds no requirements for server retrieval (6.4.3.3). Server retrieval contacts the issuer. Annex E recommends that the issuer not use that call to track usage (18013-5, E.9).

**Revocation:** Out of scope. Freshness comes from validity periods (18013-7, 6.4.4.1, and 18013-5). Annex E recommends that any revocation method beyond validity periods keep past presentations unlinkable (18013-5, E.8.1).

**Standards body and status:** ISO/IEC JTC 1/SC 17. Technical Specification, second edition, 2025.

**Reading the specification:** ISO sells the specification. DIN Media offers a sponsored, read-only viewer, and says it can discontinue the viewer at any time. A formal objection said the spec should not normatively reference a paid specification, and the W3C Council overruled the objection (Council report, 19 June 2026). See [issue #578 (Annex C being optional)](https://github.com/w3c-fedid/digital-credentials/issues/578).

## OpenID4VP (unsigned, signed, multisigned)

Section numbers refer to OpenID4VP 1.0. The headings are questions from the W3C Security and Privacy Self-Review Questionnaire, with its numbers.

### 2.2. Do features in your specification expose the minimum amount of information necessary to implement the intended functionality?

**Asking for only the claims needed:** Has a way: yes, through DCQL, its query language, if the credential format supports selective disclosure (15.4).

### 2.4. How do the features in your specification deal with sensitive information?

**Informed consent:** Yes. Wallets should get informed consent (15.1), and requests can carry purpose and verifier information (15.3, A.2).

### 2.5. Does data exposed by your specification carry related but distinct information that may not be obvious to users?

**Linking presentations:** Across verifiers: has a way, if the issuer gives the wallet many copies of the credential and the wallet uses each copy only once (15.5). Always: no. Verifier with issuer: not addressed. See [issue #279 (Linkability and issuer involvement as a protocol requirement)](https://github.com/w3c-fedid/digital-credentials/issues/279).

### 2.8. Does this specification allow an origin to send data to the underlying platform?

**Reading the request in the browser:** Yes, for every form Appendix A defines: plain JSON, or a signed JWS, a JSON Web Signature (A.3). The only encrypted requests OpenID4VP mentions arrive through `request_uri` (5.10), and the API does not support `request_uri`. The wallet also ignores parameters it does not recognize (A.2). See the open question at the end.

### 2.16. Does this specification have both "Security Considerations" and "Privacy Considerations" sections?

Yes. Section 14 is Security Considerations and Section 15 is Privacy Considerations. Appendix A adds a Security Considerations section (A.5) and a Privacy Considerations section (A.6) for the Digital Credentials API.

### 2.22. What should this questionnaire have asked?

These are the answers to the questions this Note adds.

**Request and response objects:** Yes (A.2, A.4).

**Binding the response to the origin:** Yes. The response's audience is the origin (A.4).

**Validation rules:** Rules for the wallet (A.2). None for the browser. See [PR #520 (Specify protocol validation + enforce encryption)](https://github.com/w3c-fedid/digital-credentials/pull/520).

**Response encryption:** Has a way: yes (8.3). Always: no. The verifier chooses an encrypted or unencrypted response mode (A.2). See [issue #519 (Spec doesn’t enforce encrypted response requirement)](https://github.com/w3c-fedid/digital-credentials/issues/519).

**Identifying the verifier:** Unsigned: no, the origin only. Signed and multisigned: always, through a trust framework (A.3.2).

**Presenting without contacting the issuer:** Has a way: yes. Always: no. A verifier's policy can include revocation checks (8.6), and trust checks that need online lookups can leak information (15.10).

**Revocation:** The protocol defines no revocation mechanism.

**Standards body and status:** OpenID Foundation. Final, 9 July 2025.

**Reading the specification:** Free on the web.

## Why the spec lists these protocols

Both protocols define the request and response the API carries. Both send requests the browser can read. Both bind the response to the origin the browser supplies. Both let a verifier ask for only the claims it needs. Both offer an encrypted response. Both can complete a presentation without contacting the issuer.

At TPAC, the room reached a tentative conclusion to list these protocols in the spec (see the group consensus answer above). The Chrome representative gave these reasons for including them:

- "the protocols I've listed have all put a lot of thought into their privacy and security properties"
- "They all have WGs where I can engage to suggest improvements"
- "if we don't include all these protocols, I believe we won't get adoption"

Both protocols have gaps. OpenID4VP leaves response encryption to the verifier, and an unsigned OpenID4VP request identifies the verifier by origin only. Neither protocol stops linking between a verifier and the issuer, neither rules out contacting the issuer during a presentation, and neither defines how to check revocation. Neither has had a W3C Privacy WG or Security IG review.

## Proposed minimum bar for a new protocol

A protocol the group adds in future would meet this bar:

- **Always:** the protocol defines the request and response as objects the API can carry, lets the browser read the request, and binds the response to the origin.
- **Has a way:** the verifier can ask for only the claims it needs, the protocol can encrypt the response, and a presentation can complete without contacting the issuer. Whether encryption should become "always" is open in [issue #519 (Spec doesn’t enforce encrypted response requirement)](https://github.com/w3c-fedid/digital-credentials/issues/519) and [PR #520 (Specify protocol validation + enforce encryption)](https://github.com/w3c-fedid/digital-credentials/pull/520).
- **Published:** a standards body publishes the protocol.
- **Consensus:** the group records consensus to include the protocol.

Both listed protocols meet this bar today, subject to the open question on whether the browser can read an OpenID4VP request. The group consensus for both is tentative, so the Consensus item holds only if the group counts that conclusion as recorded.

The proposer would also answer every other question in writing before the group decides. That way, the group sees the gaps before adding the protocol, not after.

## Open questions for the group

- **Response encryption:** should a protocol always encrypt the response? The spec's Privacy Considerations already say protocols "are required to support and mandate encrypted responses", and OpenID4VP does not mandate them. [PR #520 (Specify protocol validation + enforce encryption)](https://github.com/w3c-fedid/digital-credentials/pull/520) would make the browser reject an OpenID4VP request that does not ask for an encrypted response. [Issue #519 (Spec doesn’t enforce encrypted response requirement)](https://github.com/w3c-fedid/digital-credentials/issues/519) tracks the gap.
- **Linking presentations:** is linking between a verifier and the issuer acceptable for the listed protocols? [Issue #279 (Linkability and issuer involvement as a protocol requirement)](https://github.com/w3c-fedid/digital-credentials/issues/279) tracks this.
- **Reading OpenID4VP requests:** Appendix A defines only plain and signed requests, but does not say whether the `request` value can carry an encrypted object. If one could, the browser could not read the request. We could ask the OpenID Foundation to confirm.
- **Presenting without contacting the issuer:** neither protocol rules out contacting the issuer. With ISO mdoc, a verifier can ask for server retrieval details through the API. Should the spec say anything about asking for server retrieval details?
- **Implementer commitments:** each implementer should state which protocols they have committed to implement.
