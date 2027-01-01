---
title: "Vet Once, Recognize Often"
author: "Daniel Hardman"
date: 2026-12-31
category: Positions
citations: acm
item_id: CC-POS-261203
language: "en"
pdf_url: https://dhh1128.github.io/papers/vet-once.pdf
version: "0.9"
revision_date: 2026-12-31
keywords: "administrative trust, cryptographic trust, PKI, X.509, key continuity, certificate renewal, KERI"
abstract: "Public key infrastructure (PKI)'s design choice to put a claim about a name and a claim about a key under one authority and one lifespan is suboptimal."
image: /assets/cards/vet-once.png
description: "Public key infrastructure (PKI)'s design choice to put a claim about a name and a claim about a key under one authority and one lifespan is suboptimal."
listed: false
sitemap: false
---

Imagine a military base that issues no passes and keeps no record of who comes and goes. At 0800 hours, a contractor arrives at the gate for the first time. The guard phones the security office, which checks her name, ID, contract, and background vet. Fifteen minutes later the office vouches for her, and he lets her in.

At 1200 hours she walks out to buy a sandwich. Twenty minutes later she's back, but the gate has had a shift change, and the new guard has never seen her. So he phones the security office, which looks up her name, ID, contract, and background vet all over again.

It goes a bit faster this time, because her paperwork is in order, but this check is still a waste, because now the gate doesn't need all the findings of the security office. It only needs to know one thing: *is this woman recognized as someone authorized to enter?* But it can't ask that simpler question, because the security office only answers a combined question: *what is this woman's name and attributes, and how can she be recognized?*

Public key infrastructure (PKI) works a lot like this imaginary base. Its security offices are called certificate authorities (CAs). A CA checks that someone controls a name, attests that name and attributes, then signs a certificate that ties its findings to a key (a way to recognize). In other words, it combines the *who-with-attributes* question and the *how-to-recognize* question, and makes CAs answer both. This choice goes back to 1978, when the certificate was invented as "a digitally signed data record containing a name and a public key" [1].

Only administrators can settle the *who-with-attributes* question, because the authority on such questions is human and error-prone [2], and whether an authority is trustworthy is subjective. But mathematics could settle *how-to-recognize*, because recognition of sameness is an objective cryptographic test that can run in a split second. And it can stay cryptographic as long as the keys are kept safe; a key can sign a statement that names its successor. (See [*Faces and Name Tags*](https://dhh1128.github.io/papers/faces-nametags.html) [3].)

Except for root certificates, PKI has no concept of continuity from one cert to the next. Browse to a site, and browse to it again later. If certs have changed, PKI might help you see that the names are the same, but it's not because of a cryptographic proof; it's purely because a CA happened to assert the name with the same value. This is risky. In 2017, attackers who compromised Togo's .tg registry got a valid certificate for google.tg [4]. As far as PKI could tell, anyone holding those certificates *was* Google, since the name was right.

Names also collide. A researcher registered a company called Stripe, Inc in Kentucky and got a certificate in that name, though the well-known Stripe is a different company. In 2018 the CA revoked the certificate, then said it had done so in error [5]. The dispute was entirely about the name, but the key lost its standing too.

Real bases are smarter than my imaginary one. They issue passes, so that one check covers many visits. PKI does the same, and a certificate is its pass. But a pass that answers both questions has only one expiration date. If it's long, the gate trusts facts that have gone stale. If it's short, the security office keeps vetting people it already knows. PKI has been moving toward short: by 2029, certificates for public websites will last no more than 47 days [6]. No setting is right, because the two questions have different lifecycles. When they're combined, both become subjective, error-prone, slow, human, and expensive to maintain.

It doesn't have to be this way. CAs could vouch for names and attributes, and old keys could prove a handoff to their successors, with no CA involvement. Names and attributes would only have to rotate if their values changed. Rotation would be cheap, mechanical, self-service, and verifiable. And it could happen without phoning the CA.

Some systems (including KERI, which I contribute to) already do this [7]. They keep the security office and its deep, human-centric evaluation, but they only do that when an identity is onboarded or revoked; the rest of the time, they turn the gate into a mathematical recognition test. This is objective, safe, fast, and cheap. That's a win for everyone.

## References
[1] Ellison, C., Frantz, B., Lampson, B., Rivest, R., Thomas, B., and Ylonen, T. 1999. SPKI Certificate Theory. RFC 2693. IETF. (Describes Kohnfelder's 1978 MIT thesis.) DOI: https://doi.org/10.17487/RFC2693

[2] Hardman, D. 2026. Administrative Trust in PKI: An Inventory. Codecraft Papers. https://dhh1128.github.io/papers/admin-trust-pki.html

[3] Hardman, D. 2026. Faces and Name Tags: Two Kinds of Trust. Codecraft Papers. https://dhh1128.github.io/papers/faces-nametags.html

[4] Mozilla. 2017. Bug 1414039: Let's Encrypt: Attacker-controlled google.tg certificate being used in the wild. Mozilla Bugzilla, comments 0 and 25. https://bugzilla.mozilla.org/show_bug.cgi?id=1414039

[5] Comodo CA. 2018. On Comodo CA's Recent Revocation of an SSL Certificate for Kentucky-based Stripe, Inc. https://www.sectigo.com/resource-library/on-comodo-cas-recent-revocation-of-an-ssl-certificate-for-kentucky-based-stripe-inc

[6] CA/Browser Forum. 2026. Baseline Requirements for the Issuance and Management of Publicly-Trusted TLS Server Certificates. Version 2.3.2, December 3, 2026. https://github.com/cabforum/servercert/blob/516bc788f226/docs/BR.md

[7] Smith, S. M. Key Event Receipt Infrastructure (KERI) Specification. Trust Over IP Foundation, living draft. Retrieved December 31, 2026 from https://trustoverip.github.io/kswg-keri-specification/
