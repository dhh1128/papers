---
title: "Administrative Trust in PKI: An Inventory"
author: "Daniel Hardman"
date: 2026-12-31
category: Analyses
citations: acm
item_id: CC-ANA-261202
language: "en"
pdf_url: https://dhh1128.github.io/papers/admin-trust-pki.pdf
version: "0.9"
revision_date: 2026-12-31
keywords: "administrative trust, cryptographic trust, PKI, X.509, certificate authorities, certificate transparency, revocation, OCSP, STIR/SHAKEN, eIDAS, RPKI, key ceremony, root of trust"
abstract: "A public key infrastructure (PKI) proves some things with mathematics and takes others on the word of people. This paper inventories the second kind, on the web and beyond it. An item is included if a verifier relies on someone other than the party it is dealing with, and that reliance can fail while every signature still verifies. Standards text or a documented case supports each one. Each is labeled by what could settle the matter: only people, mathematics, or evidence that someone has to look at. Most of the dependencies are unavoidable. The clearest exception is sameness, meaning whether a party is the one encountered before, whoever that may be."

image: /assets/cards/admin-trust-pki.png
description: "A public key infrastructure (PKI) proves some things with mathematics and takes others on the word of people. This paper inventories the second kind, on the web and beyond it. An item is included if a verifier relies on someone other than the party it is dealing with, and that reliance can fail while every signature still verifies. Standards text or a documented case supports each one. Each is labeled by what could settle the matter: only people, mathematics, or evidence that someone has to look at. Most of the dependencies are unavoidable. The clearest exception is sameness, meaning whether a party is the one encountered before, whoever that may be."
listed: false
sitemap: false
---

On April 30, 2025, the Indian certificate authority eMudhra held a key ceremony. A custom script used at the ceremony had a flaw that cut eight private keys down to a single byte each, which leaves fewer than 256 possibilities. The ceremony was "witnessed by the compliance function", the hierarchy passed through its audit cycles, and certificates for the eight keys sat in public view for about 18 months [1]. When outsiders finally looked, in October 2026, they recovered the keys almost instantly [2]. Within days, others had used six of the keys to sign 107,107 certificates, nearly all of them demonstrations naming google.com [3].

Every one of those signatures verifies. There had been one warning: in 2025, revocation lists for six of the certificates failed to verify, but by its own account eMudhra resolved that "at the symptom level" [2, 1]. The keys themselves raised no alarm. As eMudhra explained, they "still produce valid signatures, a valid public point on the curve, a CSR whose signature verifies, and certificates that lint cleanly" [1].

A boundary runs through every public key infrastructure (PKI). On one side are the things a verifier can compute. On the other are the things a verifier has to be told, by people or by processes that people run. This paper calls confidence in the first kind cryptographic trust and confidence in the second administrative trust, adapting a distinction drawn by Smith [4, 5]. A companion primer explains it [6]. The question here is narrower: where, exactly, does PKI depend on administration?

Others have mapped parts of this ground. Ellison and Schneier listed ten risks of PKI in 2000 [7], and Clark and van Oorschot surveyed the weaknesses of HTTPS and its certificates in 2013 [8]. This paper adds a test for what belongs on the list, a label for what could settle each question, and the evidence of the years since.

Administration is the only possible source for many of the answers PKI provides, and much of the evidence below exists because PKI operators publish their failures with unusual candor. Most of the entries can't be removed. A few can, and the largest is the question of whether a party is the one the verifier dealt with before.

## 1. What counts

Any system run by people can fail through people, so an inventory without a test would never end. An item is included here if it meets two conditions:

1. To reach a conclusion that PKI offers, the verifier relies on the word or the diligence of someone other than the party it's dealing with.
2. That reliance can fail while every signature still verifies.

The first condition leaves out a site owner who loses a private key. That's a serious problem, but it's a failure of the party being identified, and any system based on keys has it. The second leaves out expired certificates and broken chains, where the math does its job and says no.

Not all of the items that pass are alike, so each gets one of three labels:

- *People only.* No computation could answer the question. Whether a key belongs to SomeCorp Ltd is a fact about the human world, and someone has to look at that world and report.
- *Math could.* The question has a cryptographic answer, but PKI as deployed gets it from an administrator instead.
- *Math, if someone looks.* Evidence exists that an outsider could check, but the verifier doesn't check it, and trusts that somebody else will.

Table 1 summarizes the inventory. The labels are judgments, and some items could be split or merged, so counting the rows proves nothing.

| Dependency | Who is believed | Label | Documented case |
|:-----------------------|:-----------------------|:-------------|:-------------------------|
| Choice of trust anchors | Root programs, governments | People only | Kazakhstan, 2019 |
| Fitness of an authority | Auditors, root programs | People only | Symantec, 2017 |
| Control of a root after a sale | Buyer, seller, root programs | People only | WoSign, 2016 |
| Control of a domain name | Registries, registrars | People only | google.tg, 2017 |
| Observation of that control | CA, network operators | People only | KLAYswap, 2022 |
| Legal identity | Company registers, vouching professionals | People only | "Stripe, Inc", 2018 |
| Conduct of CA staff and delegates | CA | People only | CrossCert, 2017 |
| Generation and protection of CA keys | Ceremony staff, hardware vendors, laboratories | People only | Certainly, 2026 |
| Detectable flaws in CA keys | Witnesses, auditors | Math, if someone looks | eMudhra, 2026 |
| Integrity of a CA's logs | CA | Math could | DigiNotar, 2011 |
| Completeness of a CA's logs | CA | People only | Certainly, 2026 |
| Sameness across renewals | CA | Math could | google.tg, 2017 |
| Decision to revoke | CA | People only | Let's Encrypt, 2020 |
| Revocation status from a CA | CA | Math, if someone looks | certSIGN, 2026 |
| Revocation lists from a browser | Browser vendor | People only | Chrome CRLSets |
| Time of signing | CA, timestamp authority | Math could, in part | WoSign, 2016 |
| Logging of certificates | Log operators | Math, if someone looks | Nimbus, 2021 |
| Discovery of unexpected certificates | Domain owners, monitors | Math, if someone looks | Fina, 2025 |
| Settings on the verifier's device | Software vendors, employers | People only | Android, 2020 |
| Caller's right to a number | Originating carrier | People only | Lingo, 2024 |
| Who may sign for an address block | Regional registry | People only | Orange España, 2024 |
| Root certificates for passports | Diplomats | People only | ICAO Master List |
| Uniqueness of a smart card's key | Card manufacturer | Math, if someone looks | Estonia, 2020 |
| Retirement of weak algorithms | Root programs, regulators | People only | Worldpay, 2016 |

*Table 1. Administrative dependencies in PKI-based systems.*

## 2. Who may be an authority

A chain of certificates ends at a root, or trust anchor, and nothing cryptographic makes a root trustworthy. It's trusted because a vendor put it on a list. Mozilla's policy says that it may remove a certificate "at its sole discretion", "at any time and for any reason" [9]. Chrome's says that roots are included as Google "deems appropriate and at its sole discretion" [10]. Both programs do much of this work in public. Still, a user who relies on them is relying on judgment.

Governments make judgments too, and theirs can conflict with the vendors'. In 2019, internet providers in Kazakhstan told customers to install a government root that was used to intercept traffic. Firefox and Chrome blocked the root even for users who had installed it [11]. No public CA had failed. The dispute was over who gets to choose the anchors. In the European Union, part of that choice has moved into law. Under the amended eIDAS regulation, browsers must recognize qualified certificates for website authentication, those certificates "shall not be subject to any mandatory requirements other than the requirements laid down in paragraph 1", and a browser may take precautions against them only when there are "substantiated concerns" about a breach or a loss of integrity [12] (Articles 45 and 45a).

Some judgments are about conduct. Chrome withdrew trust from Symantec's certificates in 2017 after "a continuing pattern of issues" [13], and from Entrust's in 2024 because incident reports had "eroded confidence in their competence, reliability, and integrity" [14]. In neither case had a signature failed.

Root programs lean on auditors, who have limits of their own. EU rules have qualified providers "audited at their own expense at least every 24 months" [12] (Article 20). The CA/Browser Forum's Baseline Requirements for TLS certificates call for "Independence from the subject of the audit", yet the section reserved for the auditor's relationship to the audited CA is blank [15] (sections 8.2 and 8.3). Mozilla insists on annual audits that cover a continuous period, not a single date [9] (section 3.1.3). Even so, auditors work from samples, and Cloudflare, which is preparing to become a CA, says that audits "tell you a CA passed, not how it runs on an ordinary Tuesday" [16].

Control of a root can also be sold. Cloudflare has agreed to buy "an established, broadly trusted root from GlobalSign" [16]. It announced this openly, and root programs have rules for such transfers; Mozilla tells CAs that they "SHALL NOT assume that trust is transferable" [9] (section 8). But a certificate doesn't say who controls the root behind it, and the signatures look the same before and after a sale. WoSign showed what can happen without disclosure. When it quietly bought another CA, StartCom, and the ownership came to light, Mozilla concluded that WoSign had "attempted to suppress further information" about it [17]. No cryptography would have helped. A signed notice of transfer reveals only the sales that the parties choose to disclose.

## 3. What authorities rely on

A CA can do everything right and still certify something false, because its own sources are administrative.

In the autumn of 2017, the registry for Togo's .tg domain was compromised. An attacker pointed domains at name servers of their own, proved control of google.tg to Let's Encrypt, and received a certificate for it [18]. Let's Encrypt asked that the event be classed "as a registry compromise, not a CA misissuance", and in the sense that the rules use those words, it was right. The certificate was correctly issued to the wrong party. The Sea Turtle campaign worked in a similar way on a larger scale, altering DNS records and then obtaining certificates, and it compromised at least 40 organizations in 13 countries [19].

The CA's view of the network is another source. In 2018, researchers hijacked internet routes to their own domains and obtained bogus certificates "from all of the top five CAs" [20]. In February 2022, attackers did it for profit. They hijacked the route to a server belonging to Kakao, a Korean technology company, obtained a certificate for it from ZeroSSL, and used it to steal about $2 million from users of KLAYswap, a cryptocurrency exchange that loaded a script from that server [21]. The attack was technical, but the dependency is administrative: a verifier sees the CA's conclusion and never the observation behind it. The rules now require CAs to check from several network locations, which makes this attack much harder. Apart from a short list of precautions, they place the systems that perform those checks "outside of the audit scope" [15] (section 3.2.2.9).

For the names of organizations, the sources are more human still. The Baseline Requirements let a CA rely on a letter "written by an accountant, lawyer, government official, or other reliable third party customarily relied upon for such information" [15] (section 1.6.1). Under the stricter rules for extended validation, when a professional has vouched for an applicant's identity documents in person, the CA must check that professional's license and then phone to confirm the vouching. In that call it "MAY rely upon self-reported information" from the professional [22] (section 3.2.2.11.3). Such procedures can fail in ordinary ways. In 2001, VeriSign issued two code-signing certificates in the name "Microsoft Corporation" to someone who falsely claimed to be a Microsoft employee [23]. In 2024, an auditor found that the CA CommScope had validated applicants with third-party web tools that the rules didn't allow [24].

Sometimes the sources are accurate and the result still misleads. A security researcher registered a company called Stripe, Inc in Kentucky and got an extended validation certificate in that name. It was correct, but the well-known payments company is a different Stripe. Comodo CA revoked the certificate in 2018 and then said it had done so "in error", explaining that the decision was made by an employee who was not in senior management but "does have the authority to make these decisions" [25]. Company names are unique only within a register, and no signature can fix that.

## 4. How authorities run themselves

Inside the CA, trust rests on staff, equipment, and records, none of which a verifier can see. The Baseline Requirements say that a CA "SHALL verify the identity and trustworthiness" of the people it hires for certificate work [15] (section 5.3.1). They don't say how. The next section, on background checks, is a heading with no text, and so is the one on what happens when a CA shuts down [15] (sections 5.3.2 and 5.8). Audit criteria and each CA's own policies fill the space. In 2024, an audit found that Sectigo had given two employees access to CA systems "prior to the completion of a full background check" [26].

CAs may also delegate parts of the work. Symantec let partner companies issue under its intermediates, and Mozilla noted that the resulting certificates "were not specifically marked to say that a particular RA had issued them". At one partner, CrossCert, investigators confirmed 127 improper certificates, some of them issued by employees who overrode compliance flags [27].

Hardware moves the question to a different set of people. CA keys must live in modules that an accredited laboratory has validated. In December 2026, the CA Certainly reported that for almost three years its modules had run firmware "not listed on any NIST CMVP certificate". Its annual reviews had looked at the evidence each year and "noted it was unchanged from the prior year" [28]. Validation isn't a guarantee either. In 2017, researchers showed that a widely used chip library generated RSA keys that could be factored, and that the flaw was present in "certified devices since at least the year 2012" [29].

When something goes wrong, the investigation depends on logs, and the logs belong to the CA. DigiNotar, a Dutch CA, was breached in 2011, and forged certificates in its name were used to intercept the traffic of people in Iran. Its investigators found that the logs had been stored on the compromised servers and tampered with, so "the absence of suspicious entries could not be used to conclude that no unauthorized actions took place" [30]. Records can also vanish without an intruder. Microsoft reported in 2019 that it had lost about nine and a half months of archived firewall logs [31], and in 2026 a delegate of the German CA D-Trust lost archived records of identity checks in a migration. "The loss limits the ability to demonstrate historical validation", D-Trust wrote. "It does not establish that validation was omitted" [32].

Two dependencies are tangled together here. Whether a log has been altered is a question that math could answer, by anchoring the log outside the organization that keeps it. The rules require CAs to monitor the integrity of their logging [33] (section 4.1.2), but not to anchor it where others could check. Whether everything was recorded in the first place is a question for people only. In 2026, Certainly found that 5,868 of its certificates had no matching audit entries, and noted: "It is not possible for a third party to identify this issue" [34].

The eMudhra keys were different, because outsiders had what they needed. Anyone with the certificates could have tried the 255 smallest private keys against them. eMudhra observed that "nothing in the ceremony tested CA key strength" [1], and for 18 months nobody else ran the test either. Such checks have limits. They catch keys that are weak in a known way, but no outsider can tell a well-generated key from one whose private half was copied or drawn from a poor source of randomness.

## 5. Whether it's the same party

Most of the questions so far are ones that only people can answer. This one isn't: is this the same party as before?

The question is narrower than it sounds. Here, the same party means whoever controls the same key, or a successor that the key vouched for. It doesn't say who that party is, or whether it's honest. A verifier who first met an impostor will recognize the same impostor tomorrow, and will be right. No authority is needed, only a memory of the earlier encounter. SSH has worked this way for decades. A client remembers a server's key and objects if it changes, though it may have no idea who runs the server [35].

A TLS client doesn't remember. When a certificate is renewed with a new key, nothing in the new certificate ties it to the old one. The two are linked by a name, and by the CA's assertion that whoever holds the name today passed a check. Between the site and the CA there is real continuity, since the ACME protocol gives the site a persistent account key [36]. But the public never sees it.

A name is a poor substitute for that memory, because names change hands. When a domain is sold, the new owner gets a valid certificate, and a returning visitor sees what looks like the same site. When a domain is stolen, the same thing happens. That was the case with google.tg. To clients that relied on the CA alone, the attacker was Google. Chrome "would never have accepted this certificate" [18], but only because it shipped with a list of the keys, mostly those of CAs, that were allowed to vouch for Google's names [37]. That was a second administrative opinion, available to a handful of famous sites. Everyone else had none.

Sites could once give clients a memory of their own. With HTTP public key pinning, a client that had visited a site would refuse any key the site hadn't named, even one certified by a trusted CA, and sites had to name a backup key in advance [38]. It proved fragile. A site that lost its keys locked out its visitors, an attacker with brief control could pin a key of their own, and browsers withdrew it. PKI operators now advise against pinning of any kind. Let's Encrypt chooses among its intermediates at random, in the hope that this "will prevent intermediate key pinning altogether" [39]. Cloudflare warns that pins cause outages when certificates rotate, and tells customers who want a pin to survive renewal that "you must intentionally reuse the same key material" [40].

That advice shows the gap. A site can have a key that clients remember or a key that changes, but its certificates have no standard way to offer both. The idea isn't exotic. A 2013 proposal called TACK would have let a site vouch for its changing TLS keys with a stable key of its own [41]. X.509 has an extension that lets a root certificate commit to its successor in advance [42]. TLS lets a certificate's key delegate to short-lived ones [43]. None of these gives a site's visitors a link from one certificate to the next.

Without a link between keys, even the choice of CA becomes invisible. Cloudflare's documentation for its default certificates says that it "can change the certificate authority without prior notification, and will not send any notification as the change happens" [44]. Nothing improper is going on there. The client simply has no use for the information, because its idea of sameness doesn't involve keys.

Key continuity has limits of its own, and none of them concerns who the party is. If a key is stolen, the thief will be recognized as its owner. If a key is lost with no successor named, the same party returns as a stranger. And a party could show different histories of its keys to different verifiers, so someone has to compare them. In the first two cases, an administrator is the usual way back.

## 6. Taking trust back

A certificate is a statement that may stop being true. Learning that it has stopped involves two dependencies: someone must decide to revoke, and the news must arrive.

The decision is often a judgment call, even where the rules set deadlines. In 2020, Let's Encrypt found that a bug had affected about three million certificates. It revoked 1,711,396 of them by the deadline and held back the rest, having decided that this was "in the best interest of the health of the Internet" [45]. The remainder were gone within three months. In 2021, asked what threshold governs such choices, it answered: "We don't have internal guidance about a specific threshold. The decision is made by the oncall staff and those they bring in for incident response" [46]. Since December 2025, CAs have had to keep a plan for mass revocation with "specific, objective, and measurable thresholds", though a CA "is not required to publicly disclose" it [15] (section 5.7.1.2). CAs can also differ on the same facts. In 2026, asked to revoke certificates for the domains of Russian banks said to be under EU sanctions, the Greek CA HARICA declined to go further without word from "a competent supervisory or law enforcement authority" [47]. Outsiders can influence the decision as well. In July 2024, a customer obtained a court order that barred DigiCert from revoking its certificates while DigiCert was trying to correct a validation error affecting 83,267 of them [48]. These may all have been reasonable choices. A verifier holding one of the certificates had no way to know that a choice was being made.

Then the news has to travel. For years the main channel was the Online Certificate Status Protocol (OCSP), in which the CA signs a statement that a certificate is good, revoked, or unknown. The signature proves who made the statement. The standard warns that "good" doesn't even mean that "the certificate was ever issued" [49] (section 2.2), though the rules for public TLS now forbid most responders from saying it about serial numbers they never assigned [15] (section 4.9.9). An answer can be valid for up to ten days, so a certificate revoked this morning may have a genuine "good" in circulation next week.

Signed answers can also be wrong. In 2016, GlobalSign's service wrongly reported valid intermediates as revoked, and some clients kept the error in their caches after it was fixed [50]. In 2018, DigiCert moved some revoked intermediate certificates to a new OCSP service and "did not recheck the status of OCSP responses thereafter"; the service called them good for seven months [51]. In June 2026, the Romanian CA certSIGN revoked some intermediates and chose to delay publishing the fact, within the time the rules allow, "To give customers time". A workflow error then published half of it. The revocation list said "revoked" while OCSP said "good" [52]. Anyone who compared the two could see the conflict, which is why Table 1 marks this item "math, if someone looks". Researchers who did so in 2018 found that 7 of 1,193 revocation lists disagreed with the same CA's OCSP service [53].

OCSP also had a deeper flaw. A client that got no answer usually went ahead anyway, so an attacker who could block the question could hide the news [54]. OCSP is now on its way out of the public web. Let's Encrypt turned its service off in August 2025 [55], citing privacy first: a CA that answers OCSP queries learns who is visiting which site, and even one that keeps no records "could be legally compelled to collect" them [56]. Chrome relies instead on a list that Google compiles. The code that reads the list "is public, but the process by which they are generated is not" [57]. Mozilla's CRLite has a better property, in that it's built from public revocation lists and public logs and could in principle be rebuilt by anyone [58].

The most effective response has been to need revocation less. "Unfortunately, certificate revocation doesn't work very well", Let's Encrypt wrote in announcing certificates that last six days [59], and by March 2029 no public TLS certificate may last more than 47 [15] (section 6.3.2). Expiry is something a client can check for itself, given a correct clock. The price is that CAs must vouch more often. They may reuse an earlier check of the domain for up to 200 days now, but for only 10 days by 2029 [15] (section 4.2.1). Each new certificate repeats an administrative assertion about a party that, for most sites, hasn't changed.

## 7. When it happened

Signatures don't say when they were made. A verifier who asks whether a contract or a program was signed before the signer's key was stolen has to get the answer from somewhere else [60].

PKI has standard ways to supply it, and each ends in somebody's word. The usual one is a timestamp authority, a "Trusted Third Party" that is required "to use a trustworthy source of time" [61]. The signature on a timestamp proves that the authority said it was noon. Microsoft's documentation explains why more isn't possible: time is "a physical, rather than a mathematical, quantity" [62]. If the authority's own key is compromised, the standard's remedies are an audit trail or a second timestamp from another authority [61] (section 4).

The date on which a key went bad is softer still. X.509 allows a CA to state "the date on which it is known or suspected that the private key was compromised" [63] (section 5.3.2). For code signing, the CA must choose a revocation date "based on its own investigation", and must set it in the past "if deemed appropriate" [64] (section 4.9.1). That date sorts everything the key ever signed into genuine and suspect. The reasoning behind it isn't in the revocation list.

False dates have been a real problem. New certificates that used the weak SHA-1 algorithm were barred from January 1, 2016. Mozilla concluded that WoSign went on issuing them and dated them December 2015. It identified 62, all with valid signatures. Six contained timestamps from independent transparency logs that were days or weeks later than the dates on the certificates, and two more had been obtained by a researcher months afterward. For the rest the evidence was circumstantial, and WoSign maintained that they were issued when they said they were [65]. Software can be fooled in the same way. In 2023, Cisco reported that attackers had loaded thousands of malicious Windows drivers by forging signing dates from before July 29, 2015, when a stricter rule took effect [66].

Table 1 labels time "math could, in part" because hashes can prove the order of records. If one record contains the hash of another, it was made later. So if a signature is recorded in a log before a change of keys is, nobody can later claim that it came after. But a hash can't show how long a signature existed before it was recorded, and it can't give any record a calendar date.

## 8. Who is watching

Certificate Transparency (CT) is the strongest effort so far to move PKI from assurance to evidence. CAs submit certificates to public, append-only logs, which publish signed summaries of their contents. A short proof can show that a certificate is included under a given summary, or that a later summary extends an earlier one without rewriting it. Two conflicting summaries from one log are, in the standard's words, "cryptographic proof of that log's misbehavior" [67] (section 7.3), though somebody has to obtain both.

What a browser usually checks, however, is a receipt called a signed certificate timestamp, or SCT. The standard says what that is: "The SCT is the log's promise to incorporate the certificate in the Merkle Tree within a fixed amount of time" [67] (section 3). Promises get broken. A failed migration in November 2021 left Cloudflare's Nimbus log with about 500,000 submissions that had "received valid SCTs but could not be written to the logs" [68]. They were all added later. A power failure at Cloudflare caused a long lapse in 2023 [69, 70], DigiCert's logs missed their deadlines "by several days" in 2025 [71], and logs run by WoSign and StartCom left out entries without saying so [72, 73]. Chrome now holds newer log designs to a delay of one minute [74], which narrows the window but leaves the receipt a promise.

Evidence is useful only if somebody reads it. "The logs do not themselves detect misissued certificates; they rely instead on interested parties" [67] (section 7.2). In 2024 and 2025, the Croatian CA Fina issued twelve certificates for 1.1.1.1, the address of Cloudflare's public DNS service, without permission. Cloudflare operates logs and offers monitoring to its customers, but it didn't notice. "We failed three times", it wrote, listing a gap in its alerts, a flood of noise, and domains for which alerting had never been turned on [75]. Math could show that the certificates existed, but only Cloudflare could say that it hadn't asked for them. Fina said the private keys had been destroyed. Cloudflare replied: "As we have no way to verify this, we have and continue to take steps to detect malicious use".

Specialized monitors help, but a 2019 study found that "none of the third-party monitors guarantees to return the complete set of valid certificates recorded in the public logs for a domain" [76]. And whatever a monitor finds, the remedy is administrative. Somebody has to persuade a CA to revoke, or a browser vendor to block.

## 9. The verifier's own side

Some of the people a verifier depends on have nothing to do with the certificate. They set up the verifier's own device.

A root added by an employer, a manufacturer, or an antivirus product can vouch for any site, and most users will never see it. The supplier of the verifying software carries the root list, decides which checks are made, and changes both through updates. In December 2020, Let's Encrypt extended its reach to older Android phones by getting a certificate from another CA's root that would outlive the root itself. This worked "because Android intentionally does not enforce the expiration dates of certificates used as trust anchors" [77]. It was a benign and clever fix, but it depended on a vendor's decision not to check a date. Where dates are checked, the clock comes from the device's maker, its owner, or a time server.

One arrangement that looks as if it belongs here doesn't. Cloudflare says that it handles more than 20 percent of global internet request traffic and terminates TLS for millions of domains [16]. For those sites the visitor's encrypted connection ends at Cloudflare, and in one configuration the rest of the trip "uses HTTP" with no encryption [78]. Visitors may be surprised to learn this. But the site owner chose it, and a certificate never promised otherwise, so by the test in section 1 it isn't a failure of PKI. It's a reminder of how little the certificate claims.

## 10. Beyond the web

The web's PKI is the most scrutinized, and probably the best run. The same dependencies turn up in systems that borrow its machinery.

Telephone calls in the United States are signed under a framework called STIR/SHAKEN. It has the usual administrative layers: a governance body sets policy, an administrator decides which carriers may get certificates, and approved CAs issue them. The Federal Communications Commission (FCC) observed in 2026 that, to its knowledge, the governance body "has not suspended or removed any Certification Authorities" [79]. On top of these sits a layer that the web doesn't have. The originating carrier marks each call A, B, or C, where A asserts that it knows the customer and has verified the customer's association with the number. The signature and certificate show which carrier said "A". Whether the "A" was deserved is another matter. The standard says that "Ultimately it is up to service provider policy to decide" what counts as a right to use a number [80] (section 5.2.4), and the profile for the signed token says that such values "simply carry additional information from the signer" [81] (section 9). In January 2024, the carrier Lingo Telecom gave the highest mark to 3,978 calls that carried a faked recording of President Biden's voice [82]. It settled with the FCC for $1 million [83]. In data for the first half of 2025, carriers outside the top tier gave an A to 57 percent of their calls from invalid numbers [79]. No customer can have a verified association with a number that isn't valid.

Internet routing has an infrastructure of its own, the RPKI, in which signed statements say which networks may announce which addresses. An address holder can sign its own, but many let their regional registry hold the key and sign on their behalf [84]. The registry then signs whatever is requested by whoever logs in. In January 2024, an intruder logged in to Orange España's account at its registry with the password "ripeadmin", which was in a public leak, and changed the statements. Many of the carrier's genuine routes became invalid [85]. The weak password was Orange España's own, but the signature that other networks relied on rested on the registry's login process, which had accepted it. Every new statement verified. Networks that rejected invalid routes lost touch with much of the carrier. Networks that ignored RPKI didn't.

Passports are signed by national authorities whose root certificates must somehow reach every border. The International Civil Aviation Organization says that those on its list "have been passed to ICAO through diplomatic channels and are therefore trusted by ICAO" [86]. It's hard to see what else could establish trust between sovereign states.

National identity cards depend on whoever makes them. A legally binding signature in Estonia rests on the premise that only the cardholder has the key. A 2020 study found that, "contrary to the security requirements, the ID card manufacturer has generated private keys outside the chip", and that in several cases the same key had been put in the cards of different people [87]. The author found the duplicates by comparing certificates in a public directory, which anyone could have done. The generation of keys outside the chip was harder to see, and the assurance that it hadn't happened was the manufacturer's.

Private PKIs, which have no root programs or public logs to watch them, may be the most exposed. Many companies run Microsoft's Active Directory Certificate Services, which researchers found in 2021 to be "surprisingly easy to misconfigure" [88]. The US agencies NSA and CISA list its misconfiguration among the most common weaknesses they find, including templates that let an ordinary user request a certificate in an administrator's name [89].

Finally, every PKI depends on people to retire algorithms. In February 2016, weeks after the ban on SHA-1, Mozilla agreed to let Symantec issue more SHA-1 certificates "to support a large number of outdated devices", which were payment terminals served by Worldpay [90]. The exception was a human weighing of harms, made in public and with conditions. Post-quantum migration will bring many more such decisions. NIST has observed that for some devices "it is not feasible to update the code that performs the signature verification" after manufacture [91]. Such devices are an engineering problem, but how long everyone else goes on accepting their signatures will be an administrative one.

## 11. What the math does establish

A fair inventory has another column. By computation alone, a verifier can establish that a certificate was signed by the holder of a particular CA key and hasn't been altered since, and that the party at the other end holds the matching private key right now. Given a correct clock, it can tell that a certificate has expired. Given a proof and a log's signed summary, it can tell that a certificate was published. These are considerable achievements, and the direction of travel is good. CT and CRLite turn assurances into evidence. Checks from multiple network locations make a CA harder to fool, and six-day certificates limit the damage when one is. A design now being tested, Merkle Tree Certificates, would make publication a condition of a certificate's existence [92].

What remains falls under the three labels. For the items marked "people only", administration isn't a defect. Someone has to say which company this is, whether a caller may use a number, and whether a CA still deserves to be believed. The useful questions there are about quality: who is speaking, on what evidence, and who would know if they were wrong.

For the items marked "math, if someone looks", the evidence exists and the weak point is attention. The remedy is to make the check automatic, and to be clear about whose job it is.

The items marked "math could" are different, and the largest of them is sameness. PKI has no way for a returning party to say "it's me again" to the public. It offers a name and a fresh assertion about the name. So a failure upstream of the CA, at a registry or on a network, can put a stranger in the place of a party that the verifier already knows.

Systems have been built on the other premise, with identifiers derived from keys and a verifiable record of each key's successor. KERI (which I contribute to) is one [5]. They still need administrators to say who a party is in the world of names and laws. They have dependencies of their own, too. A verifier has to learn of a key's latest successor and of any conflicting history, and may rely on others to watch for both, which is math, if someone looks. A party whose keys, including the committed successors, are lost or stolen must start again by administrative means. What such systems don't need is an administrator to say that this is the same party as yesterday.

## References
[1] Mozilla. 2026. Bug 2083449: eMudhra: Private key compromise of Intermediate Certificates. Mozilla Bugzilla, comment 82 (eMudhra, full incident report, November 10, 2026). https://bugzilla.mozilla.org/show_bug.cgi?id=2083449#c82

[2] Mozilla. 2026. Bug 2083449: eMudhra: Private key compromise of Intermediate Certificates. Mozilla Bugzilla, comment 5 (D. Jackson, key analysis, October 18, 2026). https://bugzilla.mozilla.org/show_bug.cgi?id=2083449#c5

[3] Mozilla. 2026. Bug 2083449: eMudhra: Private key compromise of Intermediate Certificates. Mozilla Bugzilla, comment 44 (October 25, 2026). https://bugzilla.mozilla.org/show_bug.cgi?id=2083449#c44

[4] Smith, S. M. 2019. Key Event Receipt Infrastructure (KERI) Design. arXiv:1907.02143. https://arxiv.org/abs/1907.02143

[5] Smith, S. M. Key Event Receipt Infrastructure (KERI) Specification. Trust Over IP Foundation, living draft. Retrieved December 31, 2026 from https://trustoverip.github.io/kswg-keri-specification/

[6] Hardman, D. 2026. Faces and Name Tags: Two Kinds of Trust. Codecraft Papers. https://dhh1128.github.io/papers/faces-nametags.html

[7] Ellison, C. and Schneier, B. 2000. Ten Risks of PKI: What You're Not Being Told about Public Key Infrastructure. Computer Security Journal 16, 1 (2000), 1-7. https://www.schneier.com/academic/archives/2000/01/ten_risks_of_pki_wha.html

[8] Clark, J. and van Oorschot, P. C. 2013. SoK: SSL and HTTPS: Revisiting Past Challenges and Evaluating Certificate Trust Model Enhancements. In 2013 IEEE Symposium on Security and Privacy. IEEE, 511-525. DOI: https://doi.org/10.1109/SP.2013.41

[9] Mozilla. 2026. Mozilla Root Store Policy. Version 3.1, July 1, 2026. https://github.com/mozilla/pkipolicy/blob/e9ea0883af38/rootstore/policy.md

[10] Google. 2026. Chrome Root Program Policy. Version 1.8, February 5, 2026. https://googlechrome.github.io/chromerootprogram/crp/policy/

[11] Mozilla. 2019. Protecting our Users in Kazakhstan. Mozilla Security Blog, August 21, 2019. https://blog.mozilla.org/security/2019/08/21/protecting-our-users-in-kazakhstan/

[12] European Union. 2024. Regulation (EU) No 910/2014 on electronic identification and trust services for electronic transactions in the internal market (eIDAS), consolidated text of October 18, 2024, including the amendments of Regulation (EU) 2024/1183. https://eur-lex.europa.eu/eli/reg/2014/910/2024-10-18

[13] Google. 2017. Chrome's Plan to Distrust Symantec Certificates. Google Security Blog, September 11, 2017. https://security.googleblog.com/2017/09/chromes-plan-to-distrust-symantec.html

[14] Google. 2024. Sustaining Digital Certificate Security - Entrust Certificate Distrust. Google Security Blog, June 27, 2024. https://security.googleblog.com/2024/06/sustaining-digital-certificate-security.html

[15] CA/Browser Forum. 2026. Baseline Requirements for the Issuance and Management of Publicly-Trusted TLS Server Certificates. Version 2.3.2, December 3, 2026. https://github.com/cabforum/servercert/blob/516bc788f226/docs/BR.md

[16] Cloudflare. 2026. Building a certificate authority for the whole Internet. The Cloudflare Blog, September 29, 2026. https://blog.cloudflare.com/cloudflare-certificate-authority/

[17] Mozilla. 2016. CA:WoSign Issues, Issue R. MozillaWiki. https://wiki.mozilla.org/CA/WoSign_Issues

[18] Mozilla. 2017. Bug 1414039: Let's Encrypt: Attacker-controlled google.tg certificate being used in the wild. Mozilla Bugzilla, comments 0, 19, and 25. https://bugzilla.mozilla.org/show_bug.cgi?id=1414039

[19] Cisco Talos. 2019. DNS Hijacking Abuses Trust In Core Internet Service. April 17, 2019. https://blog.talosintelligence.com/seaturtle/

[20] Birge-Lee, H., Sun, Y., Edmundson, A., Rexford, J., and Mittal, P. 2018. Bamboozling Certificate Authorities with BGP. In Proceedings of the 27th USENIX Security Symposium. USENIX. https://www.cs.princeton.edu/~jrex/papers/bamboozle18.pdf

[21] Center for Information Technology Policy, Princeton University. 2022. Attackers exploit fundamental flaw in the web's security to steal $2 million in cryptocurrency. CITP Blog. https://blog.citp.princeton.edu/?p=16422

[22] CA/Browser Forum. 2026. Guidelines for the Issuance and Management of Extended Validation Certificates. Version 2.0.5, December 3, 2026. https://github.com/cabforum/servercert/blob/516bc788f226/docs/EVG.md

[23] Microsoft. 2001. Security Bulletin MS01-017: Erroneous VeriSign-Issued Digital Certificates Pose Spoofing Hazard. https://learn.microsoft.com/en-us/security-updates/securitybulletins/2001/ms01-017

[24] Mozilla. 2024. Bug 1901578: CommScope: Certificates were issued in which third-party web-based tools were used during validation. Mozilla Bugzilla, comment 1. https://bugzilla.mozilla.org/show_bug.cgi?id=1901578

[25] Comodo CA. 2018. On Comodo CA's Recent Revocation of an SSL Certificate for Kentucky-based Stripe, Inc. https://www.sectigo.com/resource-library/on-comodo-cas-recent-revocation-of-an-ssl-certificate-for-kentucky-based-stripe-inc

[26] Mozilla. 2024. Bug 1902310: Sectigo: Trusted Role Access provided prior to completion of onboarding process. Mozilla Bugzilla, comment 0. https://bugzilla.mozilla.org/show_bug.cgi?id=1902310

[27] Mozilla. 2017. CA:Symantec Issues, Issue T. MozillaWiki. https://wiki.mozilla.org/CA/Symantec_Issues

[28] Mozilla. 2026. Bug 2104691: Certainly: Issuing CA HSMs ran firmware not covered by a FIPS 140 validation. Mozilla Bugzilla, comment 0 (Certainly, preliminary incident report, December 11, 2026). https://bugzilla.mozilla.org/show_bug.cgi?id=2104691

[29] Nemec, M., Sys, M., Svenda, P., Klinec, D., and Matyas, V. 2017. The Return of Coppersmith's Attack: Practical Factorization of Widely Used RSA Moduli. In Proceedings of the 2017 ACM SIGSAC Conference on Computer and Communications Security (CCS '17). ACM. https://crocs.fi.muni.cz/public/papers/rsa_ccs17

[30] Fox-IT. 2012. Black Tulip: Report of the investigation into the DigiNotar Certificate Authority breach. August 13, 2012. https://zoek.officielebekendmakingen.nl/blg-191225.pdf

[31] Mozilla. 2019. Bug 1602999: Microsoft PKI Services: Loss of Archived Firewall logs from Retention Store. Mozilla Bugzilla, comment 0. https://bugzilla.mozilla.org/show_bug.cgi?id=1602999

[32] Mozilla. 2026. Bug 2085547: D-Trust: Loss of archived RA records for S/MIME certificates at E.ON SE RA. Mozilla Bugzilla, comment 2 (D-Trust, November 5, 2026). https://bugzilla.mozilla.org/show_bug.cgi?id=2085547

[33] CA/Browser Forum. 2026. Network and Certificate System Security Requirements. Version 2.0.6, November 13, 2026. https://github.com/cabforum/netsec/blob/17e2b624edf5/docs/NSR.md

[34] Mozilla. 2026. Bug 2052085: Certainly: Missing audit log entries for certificates issued during capacity testing. Mozilla Bugzilla, comment 2. https://bugzilla.mozilla.org/show_bug.cgi?id=2052085

[35] Ylonen, T. and Lonvick, C. (Ed.). 2006. The Secure Shell (SSH) Protocol Architecture. RFC 4251, section 4.1. IETF. DOI: https://doi.org/10.17487/RFC4251

[36] Barnes, R., Hoffman-Andrews, J., McCarney, D., and Kasten, J. 2019. Automatic Certificate Management Environment (ACME). RFC 8555. IETF. DOI: https://doi.org/10.17487/RFC8555

[37] The Chromium Projects. 2017. transport_security_state_static.json, Chromium 62 (entries for google.tg and the pin set "google"). https://chromium.googlesource.com/chromium/src/+/62.0.3202.62/net/http/transport_security_state_static.json

[38] Evans, C., Palmer, C., and Sleevi, R. 2015. Public Key Pinning Extension for HTTP. RFC 7469, section 4.3. IETF. DOI: https://doi.org/10.17487/RFC7469

[39] Let's Encrypt. 2024. New Intermediate Certificates. March 19, 2024. https://letsencrypt.org/2024/03/19/new-intermediate-certificates

[40] Cloudflare. Certificate pinning. Cloudflare Docs. Retrieved December 31, 2026 from https://developers.cloudflare.com/ssl/reference/certificate-pinning/

[41] Marlinspike, M. and Perrin, T. 2013. Trust Assertions for Certificate Keys. Internet-Draft draft-perrin-tls-tack-02 (expired). IETF. https://datatracker.ietf.org/doc/html/draft-perrin-tls-tack-02

[42] Housley, R. 2019. Hash Of Root Key Certificate Extension. RFC 8649. IETF. DOI: https://doi.org/10.17487/RFC8649

[43] Barnes, R., Iyengar, S., Sullivan, N., and Rescorla, E. 2023. Delegated Credentials for TLS and DTLS. RFC 9345. IETF. DOI: https://doi.org/10.17487/RFC9345

[44] Cloudflare. Universal SSL: Limitations. Cloudflare Docs. Retrieved December 31, 2026 from https://developers.cloudflare.com/ssl/edge-certificates/universal-ssl/limitations/

[45] Mozilla. 2020. Bug 1619179: Let's Encrypt: Incomplete revocation for CAA rechecking bug. Mozilla Bugzilla, comments 3, 7, and 19. https://bugzilla.mozilla.org/show_bug.cgi?id=1619179

[46] Mozilla. 2021. Bug 1715672: Let's Encrypt: Failure to revoke for Certificate Lifetime Incident. Mozilla Bugzilla, comment 10 (June 25, 2021). https://bugzilla.mozilla.org/show_bug.cgi?id=1715672#c10

[47] Mozilla. 2026. Bug 2049237: HARICA: Continued issuance and refusal to revoke TLS certificates for EU-sanctioned blocked entities. Mozilla Bugzilla, comment 0 (reporter, quoting HARICA). https://bugzilla.mozilla.org/show_bug.cgi?id=2049237

[48] Mozilla. 2024. Bug 1910805: DigiCert: Delayed revocation of 1910322. Mozilla Bugzilla, comments 0 and 8. https://bugzilla.mozilla.org/show_bug.cgi?id=1910805

[49] Santesson, S., Myers, M., Ankney, R., Malpani, A., Galperin, S., and Adams, C. 2013. X.509 Internet Public Key Infrastructure Online Certificate Status Protocol - OCSP. RFC 6960. IETF. DOI: https://doi.org/10.17487/RFC6960

[50] Fastly. 2016. GlobalSign TLS certificate revocation errors. Fastly Blog. https://www.fastly.com/blog/globalsign-tls-certificate-revocation-errors

[51] Mozilla. 2019. Bug 1523676: DigiCert: Good OCSP Responses for Revoked Intermediates. Mozilla Bugzilla, comment 2. https://bugzilla.mozilla.org/show_bug.cgi?id=1523676#c2

[52] Mozilla. 2026. Bug 2046230: certSIGN: Inconsistent revocation status (CRL "revoked" vs OCSP "good") for intermediate CA "certSIGN Web CA". Mozilla Bugzilla, comment 2 (certSIGN, June 11, 2026). https://bugzilla.mozilla.org/show_bug.cgi?id=2046230#c2

[53] Chung, T., Lok, J., Chandrasekaran, B., Choffnes, D., Levin, D., Maggs, B. M., Mislove, A., Rula, J., Sullivan, N., and Wilson, C. 2018. Is the Web Ready for OCSP Must-Staple? In Proceedings of the Internet Measurement Conference 2018 (IMC '18). ACM. https://mislove.org/publications/OCSP-IMC.pdf

[54] Langley, A. 2012. Revocation checking and Chrome's CRL. ImperialViolet, February 5, 2012. https://www.imperialviolet.org/2012/02/05/crlsets.html

[55] Let's Encrypt. 2025. OCSP Service Has Reached End of Life. August 6, 2025. https://letsencrypt.org/2025/08/06/ocsp-service-has-reached-end-of-life

[56] Let's Encrypt. 2024. Ending OCSP Support in 2025. December 5, 2024. https://letsencrypt.org/2024/12/05/ending-ocsp

[57] The Chromium Projects. CRLSets. Retrieved December 31, 2026 from https://www.chromium.org/Home/chromium-security/crlsets/

[58] Mozilla. 2025. CRLite: Fast, private, and comprehensive certificate revocation checking in Firefox. Mozilla Hacks, August 19, 2025. https://hacks.mozilla.org/2025/08/crlite-fast-private-and-comprehensive-certificate-revocation-checking-in-firefox/

[59] Let's Encrypt. 2025. Announcing Six Day and IP Address Certificate Options in 2025. January 16, 2025. https://letsencrypt.org/2025/01/16/6-day-and-ip-certs

[60] Hardman, D. 2025. Why Anchored Signatures? Codecraft Papers. https://dhh1128.github.io/papers/was.html

[61] Adams, C., Cain, P., Pinkas, D., and Zuccherato, R. 2001. Internet X.509 Public Key Infrastructure Time-Stamp Protocol (TSP). RFC 3161. IETF. DOI: https://doi.org/10.17487/RFC3161

[62] Microsoft. Time Stamping Authenticode Signatures. Microsoft Learn. Retrieved December 31, 2026 from https://learn.microsoft.com/en-us/windows/win32/seccrypto/time-stamping-authenticode-signatures

[63] Cooper, D., Santesson, S., Farrell, S., Boeyen, S., Housley, R., and Polk, W. 2008. Internet X.509 Public Key Infrastructure Certificate and Certificate Revocation List (CRL) Profile. RFC 5280. IETF. DOI: https://doi.org/10.17487/RFC5280

[64] CA/Browser Forum. 2026. Baseline Requirements for the Issuance and Management of Publicly-Trusted Code Signing Certificates. Version 3.12.0, December 15, 2026. https://github.com/cabforum/code-signing/blob/c5ab309116a5/docs/CSBR.md

[65] Mozilla. 2016. WoSign and StartCom. https://docs.google.com/document/d/1C6BlmbeQfn4a9zydVi2UvjBGv6szuSB4sMYUcVrR8vQ

[66] Cisco Talos. 2023. Old certificate, new signature: Open-source tools forge signature timestamps on Windows drivers. July 11, 2023. https://blog.talosintelligence.com/old-certificate-new-signature/

[67] Laurie, B., Langley, A., and Kasper, E. 2013. Certificate Transparency. RFC 6962. IETF. DOI: https://doi.org/10.17487/RFC6962

[68] Certificate Transparency Policy group. 2021. Sustained Nimbus outage (includes Cloudflare's postmortem). https://groups.google.com/a/chromium.org/g/ct-policy/c/ohBZzpg7gLA

[69] Cloudflare. 2025. A next-generation Certificate Transparency log built on Cloudflare Workers. The Cloudflare Blog, April 11, 2025. https://blog.cloudflare.com/azul-certificate-transparency-log/

[70] Certificate Transparency Policy group. 2023. Cloudflare Nimbus outage. November 2023. https://groups.google.com/a/chromium.org/g/ct-policy/c/eUGfneBSwls

[71] Certificate Transparency Policy group. 2025. DigiCert working to address log issues. March 2025. https://groups.google.com/a/chromium.org/g/ct-policy/c/aR6gKzCANVs

[72] Certificate Transparency Policy group. 2017. Upcoming CT Log Removal: WoSign. December 2017. https://groups.google.com/a/chromium.org/g/ct-policy/c/UcCqlxuz_1c

[73] Certificate Transparency Policy group. 2017. Upcoming CT Log Removal: StartCom. December 2017. https://groups.google.com/a/chromium.org/g/ct-policy/c/W1Ty2gO0JNA

[74] Google. Chrome Certificate Transparency Log Policy. Retrieved December 31, 2026 from https://googlechrome.github.io/CertificateTransparency/log_policy.html

[75] Cloudflare. 2025. Addressing the unauthorized issuance of multiple TLS certificates for 1.1.1.1. The Cloudflare Blog, September 4, 2025. https://blog.cloudflare.com/unauthorized-issuance-of-certificates-for-1-1-1-1/

[76] Li, B., Lin, J., Li, F., Wang, Q., Li, Q., Jing, J., and Wang, C. 2019. Certificate Transparency in the Wild: Exploring the Reliability of Monitors. In Proceedings of the 2019 ACM SIGSAC Conference on Computer and Communications Security (CCS '19). ACM. https://ittc.ku.edu/~fli/papers/2019_ccs_CT.pdf

[77] Let's Encrypt. 2020. Extending Android Device Compatibility for Let's Encrypt Certificates. December 21, 2020. https://letsencrypt.org/2020/12/21/extending-android-compatibility

[78] Cloudflare. Flexible: SSL/TLS encryption modes. Cloudflare Docs. Retrieved December 31, 2026 from https://developers.cloudflare.com/ssl/origin-configuration/ssl-modes/flexible/

[79] Federal Communications Commission. 2026. Call Authentication Trust Anchor. Further Notice of Proposed Rulemaking. FCC 26-32, May 21, 2026, paragraph 55 (quoting Transaction Network Services). https://docs.fcc.gov/public/attachments/FCC-26-32A1.pdf

[80] ATIS. Signature-based Handling of Asserted information using toKENs (SHAKEN). ATIS-1000074.v003. https://cstga.ca/wp-content/uploads/2025/11/ATIS-1000074.v003-SHAKEN.pdf

[81] Wendt, C. and Barnes, M. 2019. Personal Assertion Token (PaSSporT) Extension for Signature-based Handling of Asserted information using toKENs (SHAKEN). RFC 8588. IETF. DOI: https://doi.org/10.17487/RFC8588

[82] Federal Communications Commission. 2024. In the Matter of Lingo Telecom, LLC. Notice of Apparent Liability for Forfeiture. FCC 24-60, May 28, 2024. https://docs.fcc.gov/public/attachments/FCC-24-60A1.pdf

[83] Federal Communications Commission. 2024. In the Matter of Lingo Telecom, LLC. Order and Consent Decree. DA 24-790, August 21, 2024. https://docs.fcc.gov/public/attachments/DA-24-790A1.pdf

[84] NLnet Labs. RPKI Documentation: Implementation Models. Retrieved December 31, 2026 from https://rpki.readthedocs.io/en/latest/rpki/implementation-models.html

[85] Madory, D. 2024. Digging into the Orange España Hack. APNIC Blog, January 26, 2024. https://blog.apnic.net/2024/01/26/digging-into-the-orange-espana-hack/

[86] International Civil Aviation Organization. ICAO Master List. Retrieved December 31, 2026 from https://www.icao.int/icao-pkd/icao-master-list

[87] Parsovs, A. 2020. Estonian Electronic Identity Card: Security Flaws in Key Management. In Proceedings of the 29th USENIX Security Symposium. USENIX. https://www.usenix.org/system/files/sec20summer_parsovs_prepub.pdf

[88] Schroeder, W. and Christensen, L. 2021. Certified Pre-Owned. SpecterOps, June 17, 2021. https://specterops.io/blog/2021/06/17/certified-pre-owned/

[89] NSA and CISA. 2023. NSA and CISA Red and Blue Teams Share Top Ten Cybersecurity Misconfigurations. Cybersecurity Advisory AA23-278A, October 5, 2023. https://www.cisa.gov/news-events/cybersecurity-advisories/aa23-278a

[90] Mozilla. 2016. Payment Processors Still Using Weak Crypto. Mozilla Security Blog, February 24, 2016. https://blog.mozilla.org/security/2016/02/24/payment-processors-still-using-weak-crypto/

[91] National Institute of Standards and Technology. 2026. Transition to Post-Quantum Cryptography Standards. NIST IR 8547, section 3.1.1. https://nvlpubs.nist.gov/nistpubs/ir/2026/NIST.IR.8547.pdf

[92] Let's Encrypt. 2026. A Post-Quantum Future for Let's Encrypt. June 3, 2026. https://letsencrypt.org/2026/06/03/pq-certs
