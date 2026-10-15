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

These ask what the group looks at when it decides to include a protocol in the spec. None of them describes how the protocol behaves.

- **Standards body and status:** Which body standardizes the protocol, and what is its status?
- **Reading the specification:** How can implementers and reviewers read the specification?
- **Privacy and security reviews:** Which privacy and security reviews has the protocol had?
- **Implementer commitments:** Who has committed to implement the protocol: browsers, wallets and verifiers?
- **Group consensus:** Did the group record consensus to include the protocol?

## ISO mdoc

This section covers ISO/IEC TS 18013-7:2025, whose Annex C defines the Digital Credentials API retrieval, and ISO/IEC 18013-5:2021. The headings are questions from the W3C Security and Privacy Self-Review Questionnaire.

### Do features in your specification expose the minimum amount of information necessary to implement the intended functionality?

Yes, ISO mdoc has a way of asking for only the claims needed. The verifier requests data elements one by one, and 18013-5 tells verifiers to request only the data they need.

### How do the features in your specification deal with sensitive information?

Yes, ISO mdoc gives the wallet what it needs to ask the user for informed consent. 18013-5 lets the holder consent before or during the exchange, and each data element carries an intent-to-retain flag.

### Does data exposed by your specification carry related but distinct information that may not be obvious to users?

ISO mdoc has a way of preventing linking across verifiers, but does not always do so. The way works if the issuer gives the wallet many copies of the credential and the wallet uses each copy only once. For linking between a verifier and the issuer, 18013-5 lists colluding verifiers and passive observers as threats, but not an issuer and a verifier working together. See [issue #279 (Linkability and issuer involvement as a protocol requirement)](https://github.com/w3c-fedid/digital-credentials/issues/279).

### Does this specification allow an origin to send data to the underlying platform?

Yes, the browser can read an ISO mdoc request. The request is CBOR (Concise Binary Object Representation) and is not encrypted.

### Does this specification have both "Security Considerations" and "Privacy Considerations" sections?

ISO/IEC 18013-7 has a short clause on protocol considerations. The clause covers custom URI schemes and a relay attack, and refers to the privacy recommendations in ISO/IEC 18013-5, Annex E.

### What should this questionnaire have asked?

These are the answers to the questions this Note adds.

Yes, ISO mdoc defines the request and the response as objects the API can carry. Annex C defines both.

Yes, ISO mdoc always binds the response to the origin. The origin goes into the session transcript, and the wallet stops if it gets no origin.

ISO mdoc defines validation rules for the wallet, but none for the browser. See [PR #520 (Specify protocol validation + enforce encryption)](https://github.com/w3c-fedid/digital-credentials/pull/520).

Yes, ISO mdoc always encrypts the response. The wallet encrypts every response with HPKE, the Hybrid Public Key Encryption of RFC 9180.

ISO mdoc has a way of identifying the verifier beyond its origin, but does not always do so. The way is reader authentication. 18013-7 makes reader authentication optional, though a wallet may require reader authentication before releasing data.

ISO mdoc has a way of presenting without contacting the issuer, but a presentation may still contact the issuer. Annex C uses device retrieval, which needs no issuer contact. A verifier can also ask for server retrieval details as ordinary data elements, and 18013-7 adds no requirements for server retrieval. Server retrieval contacts the issuer. 18013-5 recommends that the issuer not use that call to track usage. [PR #520 (Specify protocol validation + enforce encryption)](https://github.com/w3c-fedid/digital-credentials/pull/520) would make the browser refuse a request for those details.

ISO mdoc leaves revocation out of scope. Freshness comes from validity periods. 18013-5 recommends that any revocation method beyond validity periods keep past presentations unlinkable.

ISO/IEC JTC 1/SC 17 standardizes ISO mdoc. The status is Technical Specification, second edition, 2025.

ISO sells the specification. DIN Media offers a sponsored, read-only viewer, and says it can discontinue the viewer at any time. A formal objection said the spec should not normatively reference a paid specification, and the W3C Council overruled the objection (Council report, 19 June 2026). See [issue #578 (Annex C being optional)](https://github.com/w3c-fedid/digital-credentials/issues/578).

No W3C Privacy WG or Security IG has reviewed ISO mdoc. The FedID WG's own review is open as [PR #543 (Privacy Considerations: ecosystem note and per-protocol privacy review)](https://github.com/w3c-fedid/digital-credentials/pull/543).

The spec's [pull request template](https://github.com/w3c-fedid/digital-credentials/blob/main/.github/PULL_REQUEST_TEMPLATE.md) asks for an implementation commitment from WebKit, Chromium and Gecko on each change.

The group's consensus is tentative. At TPAC on 14 November 2025, a co-chair asked for consensus on Option 7 in [issue #396 (Paths towards resolution on the registry \[TPAC\])](https://github.com/w3c-fedid/digital-credentials/issues/396). Option 7 drops the registry and normatively references OpenID4VP 1.0, OpenID4VCI and ISO 18013-7 Annex C in the spec. The minutes call the result a "tentative conclusion". [PR #401 (Change from Registry to Protocols)](https://github.com/w3c-fedid/digital-credentials/pull/401) made the change.

## OpenID4VP (unsigned, signed, multisigned)

This section covers OpenID4VP 1.0 and its appendix for the Digital Credentials API. The headings are questions from the W3C Security and Privacy Self-Review Questionnaire.

### Do features in your specification expose the minimum amount of information necessary to implement the intended functionality?

Yes, OpenID4VP has a way of asking for only the claims needed. The verifier uses DCQL, its query language, and this works if the credential format supports selective disclosure.

### How do the features in your specification deal with sensitive information?

Yes, OpenID4VP gives the wallet what it needs to ask the user for informed consent. Wallets should get informed consent, and requests can carry purpose and verifier information.

### Does data exposed by your specification carry related but distinct information that may not be obvious to users?

OpenID4VP has a way of preventing linking across verifiers, but does not always do so. The way works if the issuer gives the wallet many copies of the credential and the wallet uses each copy only once. OpenID4VP does not address linking between a verifier and the issuer. See [issue #279 (Linkability and issuer involvement as a protocol requirement)](https://github.com/w3c-fedid/digital-credentials/issues/279).

### Does this specification allow an origin to send data to the underlying platform?

Yes, the browser can read an OpenID4VP request. The appendix for the Digital Credentials API defines two forms of request: plain JSON, and a signed JWS, a JSON Web Signature. The appendix does not mention encrypting the request. The only encrypted request OpenID4VP describes is one fetched through `request_uri`, and the API does not support `request_uri`.

### Does this specification have both "Security Considerations" and "Privacy Considerations" sections?

Yes. OpenID4VP has a Security Considerations section and a Privacy Considerations section. Its appendix for the Digital Credentials API adds a Security Considerations section and a Privacy Considerations section of its own.

### What should this questionnaire have asked?

These are the answers to the questions this Note adds.

Yes, OpenID4VP defines the request and the response as objects the API can carry.

Yes, OpenID4VP always binds the response to the origin. The response's audience is the origin.

OpenID4VP defines validation rules for the wallet, but none for the browser. See [PR #520 (Specify protocol validation + enforce encryption)](https://github.com/w3c-fedid/digital-credentials/pull/520).

OpenID4VP has a way of encrypting the response, but does not always do so. The verifier chooses an encrypted or unencrypted response mode. See [issue #519 (Spec doesn’t enforce encrypted response requirement)](https://github.com/w3c-fedid/digital-credentials/issues/519).

Signed and multisigned OpenID4VP requests always identify the verifier through a trust framework. Unsigned requests identify the verifier by origin only.

OpenID4VP has a way of presenting without contacting the issuer, but a presentation may still contact the issuer. A verifier's policy can include revocation checks, and trust checks that need online lookups can leak information.

OpenID4VP defines no revocation mechanism.

The OpenID Foundation standardizes OpenID4VP. The status is Final, published 9 July 2025.

OpenID4VP is free to read on the web.

No W3C Privacy WG or Security IG has reviewed OpenID4VP. The FedID WG's own review is open as [PR #543 (Privacy Considerations: ecosystem note and per-protocol privacy review)](https://github.com/w3c-fedid/digital-credentials/pull/543).

The spec's [pull request template](https://github.com/w3c-fedid/digital-credentials/blob/main/.github/PULL_REQUEST_TEMPLATE.md) asks for an implementation commitment from WebKit, Chromium and Gecko on each change.

The group's consensus is tentative. At TPAC on 14 November 2025, a co-chair asked for consensus on Option 7 in [issue #396 (Paths towards resolution on the registry \[TPAC\])](https://github.com/w3c-fedid/digital-credentials/issues/396). Option 7 drops the registry and normatively references OpenID4VP 1.0, OpenID4VCI and ISO 18013-7 Annex C in the spec. The minutes call the result a "tentative conclusion". [PR #401 (Change from Registry to Protocols)](https://github.com/w3c-fedid/digital-credentials/pull/401) made the change.

## Why the spec lists these protocols

Both protocols define the request and response the API carries. Both send requests the browser can read. Both bind the response to the origin the browser supplies. Both let a verifier ask for only the claims it needs. Both offer an encrypted response. Both can complete a presentation without contacting the issuer.

At TPAC, the room reached a tentative conclusion to list these protocols in the spec (see the group consensus answer above). The Chrome representative gave these reasons for including them:

- "the protocols I've listed have all put a lot of thought into their privacy and security properties"
- "They all have WGs where I can engage to suggest improvements"
- "if we don't include all these protocols, I believe we won't get adoption"

Both protocols have gaps. OpenID4VP leaves response encryption to the verifier, and an unsigned OpenID4VP request identifies the verifier by origin only. Neither protocol stops linking between a verifier and the issuer, neither rules out contacting the issuer during a presentation, and neither defines how to check revocation. [PR #520 (Specify protocol validation + enforce encryption)](https://github.com/w3c-fedid/digital-credentials/pull/520) would stop the browser from passing an ISO mdoc request for server retrieval details to the wallet. Neither has had a W3C Privacy WG or Security IG review.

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
