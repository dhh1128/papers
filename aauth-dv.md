---
title: "Delayed Verifiers in AAuth"
author: "Daniel Hardman"
date: 2026-12-18
category: Analyses
citations: acm
item_id: CC-ANA-261201
language: "en"
pdf_url: https://dhh1128.github.io/papers/aauth-dv.pdf
version: "0.1"
revision_date: 2026-12-18
listed: false
keywords: "AAuth, agent authorization, OpenID Connect, HTTP message signatures, delayed verification, retrograde attack, anchored signatures, key rotation, revocation, post-quantum"
abstract: |
  The AAuth agent-authorization protocol lets a verifier that sees a signed request late treat the request's self-declared creation time as a signing-time anchor. This analysis shows that the rule enables retrograde attacks, that the post-quantum remedy proposed in the working group addresses only one way an attacker can obtain a key, and that OIDC-style key discovery cannot answer the historical question the rule asks. It then states the conditions under which delayed verification could be made safe.
image: /assets/cards/aauth-dv.png
description: "The AAuth agent-authorization protocol lets a verifier that sees a signed request late treat the request's self-declared creation time as a signing-time anchor. This analysis shows that the rule enables retrograde attacks, that the post-quantum remedy proposed in the working group addresses only one way an attacker can obtain a key, and that OIDC-style key discovery cannot answer the historical question the rule asks. It then states the conditions under which delayed verification could be made safe."
---

AAuth is a protocol for authenticating and authorizing software agents [1]. Each agent has its own identifier and signing key, signs every HTTP request with an HTTP Message Signature [2], and holds tokens bound to that key. A companion specification, Signature Keys, tells a verifier how to find the signer's key [3]. Both are young. The OpenID Foundation chartered the AAuth working group in November 2026 [4], and the first working-group editor's copies, labelled draft 00, appeared on 6 December 2026. AAuth reuses OpenID Connect scopes and claims, and its issuers publish signing keys as JWKS documents at well-known URLs. Its notion of key state is therefore OIDC's.

This analysis concerns one clause. Section 11.3.4.2 of the protocol addresses a verifier that first sees a request after a delay &mdash; a batch pipeline, or a store-and-forward hop. Such a verifier "uses the signed `created` as the signing-time anchor": it checks that the presented token "was valid at `created`", and accepts whatever delay its own policy allows [1]. The specification sets no upper limit on that delay. Section 13.17 repeats the claim: whether an artifact was valid when it was signed is a question "the signed `created` parameter answers" [1].

## The working group's diagnosis

On 17 December 2026, Victor Sizaret pointed out on the working-group list that this undoes the reason short-lived keys are safe [5]. A disposable key is supposed to stop mattering once its token expires. If some verifier will accept old requests, then whoever cracks the key later can sign a request with a backdated `created`, and that verifier will accept it. He proposed that such verifiers SHOULD require a post-quantum signature algorithm. Tejaswi Naidu agreed that the gap is real [6]. Naidu noted that the signer chooses the algorithm before the delayed verifier is involved, and offered an alternative: the first party to verify the request within its window records that it did, and the delayed verifier relies on that record.

Sizaret's diagnosis is correct. The proposed remedy is narrower than the problem.

## Why `created` is not an anchor

The failure has a name. It is a retrograde attack [7]. A simple signature cannot be sequenced relative to a key compromise, because the timestamp inside it is chosen by whoever holds the key, and a thief who holds the key holds the clock as well. `created` is that kind of timestamp. An anchor, in the sense that makes the word useful, is a record made by someone other than the signer, which the signer cannot later rewrite. Three consequences follow.

First, a post-quantum algorithm closes only one route to the key. A request key copied from a compromised agent host, a crash dump, or a log forges backdated requests as well as a cracked one does. The token that goes with the key is not secret: AAuth tokens are bound to keys rather than usable as bearer credentials, so they travel in every request and may sit in logs. An attacker with the key can sign requests dated anywhere within that token's lifetime &mdash; up to 24 hours for an agent token [1] &mdash; and can do so at any time afterward, for any verifier whose policy accepts the delay. The range of forgeable dates is bounded. The period during which forgery remains possible is not.

Second, "valid at `created`" is not a question OIDC key discovery can answer. A delayed verifier checks the token's signature against the issuer's JWKS as it stands at verification time. Section 13.17 concedes that once a key leaves the JWKS, signatures made with it can no longer be verified by fetching the JWKS again [1]. Revocation is no better. A server without a revocation endpoint "honors a revoked token until its exp", a revocation notice carries no revocation time, and a recipient may discard it once the token has expired [1, Section 11.12]. Nothing records what an issuer's keys or revocations were at an earlier time. A verifier asked to reason about the past is equipped only to describe the present, which is the limitation [7] attributes to JWT-based designs generally.

Third, the two specifications disagree. Signature Keys argues that per-request signatures may stay classical because each is a proof of possession "that no verifier accepts outside its short window", and it assigns durable evidence to "a transparency ledger" above its own layer [3, Appendix A.7]. Section 11.3.4.2 of the protocol removes the premise of that argument.

## What would be safe

Naidu's first-hop record has the right shape, because it replaces a time the signer asserts with one that another party attests. For the record to bear weight, three conditions need stating. It must be made by a party other than the signer, within the ordinary signature window. It must be tamper-evident and carry a trustworthy time, such as an RFC 3161 timestamp [8] or an entry in a transparency log. And the claim that the token was valid at that time needs issuer key and revocation history that a later verifier can consult. A JWKS endpoint does not provide that history; a tamper-evident log of the issuer's key events would. With these in place, the delayed verifier relies on the record, and the algorithm used for the original request signature stops mattering to it.

Without them, the defensible rule is that a verifier accepts no more delay than the signature window. That amounts to saying that AAuth does not support delayed verification, and the specification would do better to say so than to offer `created` as an anchor.

## References

[1] Hardt, D., Ed. 2026. *AAuth Protocol 1.0 &ndash; draft 00*. OpenID Foundation AAuth Working Group, editor's copy, 6 December 2026. Retrieved 18 December 2026 from https://openid.github.io/aauth-protocol/main.html

[2] Backman, A., Ed., Richer, J., Ed., and Sporny, M. 2024. *HTTP Message Signatures*. RFC 9421. Internet Engineering Task Force. DOI: https://doi.org/10.17487/RFC9421

[3] Hardt, D., Ed., and Meunier, T. 2026. *OpenID Signature Keys 1.0 &ndash; draft 00*. OpenID Foundation AAuth Working Group, editor's copy, 6 December 2026. Retrieved 18 December 2026 from https://openid.github.io/signature-keys/main.html

[4] OpenID Foundation. 2026. *Agent Auth (AAuth) Working Group Charter*. Retrieved 18 December 2026 from https://openid.net/wg/aauth/charter/

[5] Sizaret, V. 2026. Re: Implementer feedback: verifier algorithms (signature-keys #56), account without scope (#32), `aauth` claim object. Message to the openid-specs-aauth mailing list, 17 December 2026. https://lists.openid.net/pipermail/openid-specs-aauth/2026-December/000102.html

[6] Naidu, T. 2026. Re: Implementer feedback: verifier algorithms (signature-keys #56), account without scope (#32), `aauth` claim object. Message to the openid-specs-aauth mailing list, 18 December 2026. https://lists.openid.net/pipermail/openid-specs-aauth/2026-December/000103.html

[7] Hardman, D. 2025. *Why Anchored Signatures?* Codecraft Papers CC-PRI-250201. https://dhh1128.github.io/papers/was.html

[8] Adams, C., Cain, P., Pinkas, D., and Zuccherato, R. 2001. *Internet X.509 Public Key Infrastructure Time-Stamp Protocol (TSP)*. RFC 3161. Internet Engineering Task Force. DOI: https://doi.org/10.17487/RFC3161
