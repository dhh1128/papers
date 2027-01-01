---
title: "Delayed Verifiers in AAuth"
author: "Daniel Hardman"
date: 2026-12-18
category: Analyses
citations: acm
item_id: CC-ANA-261201
language: "en"
pdf_url: https://dhh1128.github.io/papers/aauth-dv.pdf
version: "0.9"
revision_date: 2026-12-18
listed: false
sitemap: false
keywords: "AAuth, agent authorization, OpenID Connect, HTTP message signatures, delayed verification, retrograde attack, anchored signatures, key rotation, revocation, post-quantum"
abstract: |
  The AAuth agent-authorization protocol lets a verifier that sees a signed request late treat the request's self-declared creation time as a signing-time anchor. This analysis shows that the rule enables retrograde attacks, that the post-quantum remedy proposed in the working group addresses only one way an attacker can obtain a key, and that OIDC-style key discovery cannot answer the historical question the rule asks. It then states the conditions under which delayed verification could be made safe.
image: /assets/cards/aauth-dv.png
description: "The AAuth agent-authorization protocol lets a verifier that sees a signed request late treat the request's self-declared creation time as a signing-time anchor. This analysis shows that the rule enables retrograde attacks, that the post-quantum remedy proposed in the working group addresses only one way an attacker can obtain a key, and that OIDC-style key discovery cannot answer the historical question the rule asks. It then states the conditions under which delayed verification could be made safe."
---


AAuth is a protocol for authenticating and authorizing software agents [1]. Each agent has its own identifier and signing key, and signs every HTTP request with an HTTP Message Signature [2]. Its tokens are bound to that key. Unlike a bearer token, which works for whoever holds it, a key-bound token is useless without the matching private key. A companion specification, Signature Keys, tells a verifier how to find the signer's key [3]. Both are young. The OpenID Foundation announced the AAuth working group and its charter [4] on 24 November 2026 [5], and the first working-group editor's copies, labeled draft 00, appeared on 6 December 2026. AAuth reuses OpenID Connect scopes and claims, and its issuers publish signing keys as JWKS documents at well-known URLs. Its notion of key state is therefore OIDC's.

This analysis concerns one clause. Section 11.3.4.2 of the protocol addresses a verifier that first sees a request after a delay &mdash; a batch pipeline, or a store-and-forward hop. Such a verifier "uses the signed `created` as the signing-time anchor": it checks that the presented token "was valid at `created`", and accepts whatever delay its own policy allows [1]. The specification sets no upper limit on that delay. Section 13.17 repeats the claim: whether a signed request was valid when it was signed is a question "the signed `created` parameter answers" [1].

The word "anchor" carries the argument, so it needs a precise meaning. An anchored signature is one backed by a tamper-evident record that proves how the signing event relates in time to changes in the signer's key state [6]. An entry in a key event log, a blockchain transaction, and a timestamp from an independent authority can all serve. What they share is that someone who obtains the key later cannot insert an entry that claims to come earlier. `created` has no such property. It is a value the signer writes into its own signature.

## The working group's diagnosis

On 17 December 2026, Victor Sizaret pointed out on the working-group list that this undoes the reason short-lived keys are safe [7]. A disposable key is supposed to stop mattering once its token expires. If some verifier will accept old requests, then whoever cracks the key later can sign a request with a backdated `created`, and that verifier will accept it. He proposed that such verifiers SHOULD require a post-quantum signature algorithm. Tejaswi Naidu agreed that the gap is real [8]. Naidu noted that the signer chooses the algorithm before the delayed verifier is involved, and offered an alternative: the first party to verify the request within its window records that it did, and the delayed verifier relies on that record.

Sizaret's diagnosis is correct. The proposed remedy is narrower than the problem.

## Why `created` is not an anchor

The failure has a name. It is a retrograde attack [6], in which someone who obtains a key after the fact uses it to forge signatures that claim to predate the compromise. A simple signature cannot be sequenced relative to a key compromise, because the timestamp inside it is chosen by whoever holds the key, and a thief who holds the key holds the clock as well. `created` is that kind of timestamp. Three consequences follow.

First, a post-quantum algorithm closes only one route to the key. A request key copied from a compromised agent host, a crash dump, or a log forges backdated requests as well as a cracked one does. The token that goes with the key is not secret: because it is useless without the key, it travels in every request and may sit in logs. An attacker with the key can sign requests dated anywhere within that token's lifetime &mdash; which for an agent token SHOULD NOT exceed 24 hours [1, Section 5.3.1] &mdash; and can do so at any time afterward, for any verifier whose policy accepts the delay. The token bounds the range of forgeable dates. Only the most permissive verifier's policy bounds the period during which forgery remains possible, and the specification sets no limit on that policy.

Second, "valid at `created`" is not a question OIDC key discovery can answer. A delayed verifier checks the token's signature against the issuer's JWKS as it stands at verification time. Section 13.17 concedes that once a key leaves the JWKS, signatures made with it can no longer be verified by fetching the JWKS again [1]. Revocation is no better. A server without a revocation endpoint "honors a revoked token until its exp", a revocation notice carries no revocation time, and a recipient may discard it once the token has expired [1, Section 11.12]. Nothing records what an issuer's keys or revocations were at an earlier time. A verifier asked to reason about the past is equipped only to describe the present, which is the limitation that [6] attributes to JWT-based designs generally.

Third, the two specifications disagree. Signature Keys argues that per-request signatures may stay classical because each is a proof of possession "that no verifier accepts outside its short window", and it assigns durable evidence to "a transparency ledger" above its own layer [3, Appendix A.7]. That argument holds only if the window is short for every verifier. Section 11.3.4.2 of the protocol lets any verifier lengthen the window without limit. Wherever such a verifier exists, the premise fails, and so does the case for classical per-request signatures.

## What would be safe

Naidu's first-hop record has the right shape, because it replaces a time the signer asserts with one that another party attests. Three conditions must hold for the record to bear weight. It must be made by a party other than the signer, within the ordinary signature window. It must be tamper-evident and carry a trustworthy time, such as an RFC 3161 timestamp [9] or an entry in a transparency log. And a later verifier must be able to consult the issuer's history of keys and revocations, to confirm that the token was valid at that time. A JWKS endpoint does not provide that history; a tamper-evident log of the issuer's key events would. Even then, the delayed verifier trusts the first hop to be honest. Tamper evidence stops a record from being altered afterward, not from being false when written. With these conditions met and that trust stated openly, the delayed verifier relies on the record, and the algorithm used for the original request signature stops mattering to it.

A cap on delay is the obvious compromise, and it does help. If every verifier refuses requests more than some fixed interval old, a thief can forge only until the token expires plus that interval, so the exposure has an end. Inside the cap, though, a forged request is indistinguishable from a genuine one, which is the property the signature window exists to keep small. A cap measured in hours defends against a key recovered by cryptanalysis, which takes far longer, but not against a key exfiltrated from a running agent, which can take minutes. A cap is therefore a risk setting rather than a fix, and the specification should present it as one and give it a default.

Without a first-hop record, the defensible default is that a verifier accepts no more delay than the signature window. That amounts to saying that AAuth does not support delayed verification, and the specification would do better to say so than to offer `created` as an anchor.

## References

[1] Hardt, D., Ed. 2026. *AAuth Protocol 1.0 &ndash; draft 00*. OpenID Foundation AAuth Working Group, editor's copy, 6 December 2026. Retrieved 18 December 2026 from https://openid.github.io/aauth-protocol/main.html

[2] Backman, A., Ed., Richer, J., Ed., and Sporny, M. 2024. *HTTP Message Signatures*. RFC 9421. Internet Engineering Task Force. DOI: https://doi.org/10.17487/RFC9421

[3] Hardt, D., Ed., and Meunier, T. 2026. *OpenID Signature Keys 1.0 &ndash; draft 00*. OpenID Foundation AAuth Working Group, editor's copy, 6 December 2026. Retrieved 18 December 2026 from https://openid.github.io/signature-keys/main.html

[4] OpenID Foundation. 2026. *Agent Auth (AAuth) Working Group Charter*. Retrieved 18 December 2026 from https://openid.net/wg/aauth/charter/

[5] Hallam, S. 2026. *Announcing the Agent Auth (AAuth) Working Group*. OpenID Foundation, 24 November 2026. https://openid.net/announcing-the-agent-auth-aauth-working-group/

[6] Hardman, D. 2025. *Why Anchored Signatures?* Codecraft Papers CC-PRI-250201. https://dhh1128.github.io/papers/was.html

[7] Sizaret, V. 2026. Re: Implementer feedback: verifier algorithms (signature-keys #56), account without scope (#32), `aauth` claim object. Message to the openid-specs-aauth mailing list, 17 December 2026. https://lists.openid.net/pipermail/openid-specs-aauth/2026-December/000102.html

[8] Naidu, T. 2026. Re: Implementer feedback: verifier algorithms (signature-keys #56), account without scope (#32), `aauth` claim object. Message to the openid-specs-aauth mailing list, 18 December 2026. https://lists.openid.net/pipermail/openid-specs-aauth/2026-December/000103.html

[9] Adams, C., Cain, P., Pinkas, D., and Zuccherato, R. 2001. *Internet X.509 Public Key Infrastructure Time-Stamp Protocol (TSP)*. RFC 3161. Internet Engineering Task Force. DOI: https://doi.org/10.17487/RFC3161
