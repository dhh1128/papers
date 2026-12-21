---
title: "Opaque Identifier Aliases"
author: "Daniel Hardman"
thanks: "daniel.hardman@gmail.com"
date: 2026-07-09
category: Primers
citations: acm
item_id: CC-PRI-260702
language: "en"
version: "0.12"
revision_date: 2026-12-21
ed_review_on: 2026-12-21
ed_review_version: "0.11"
ed_review_depth: rigorous
pdf_url: https://dhh1128.github.io/papers/oia.pdf
abstract: |
  Cryptographic identifiers, such as public keys, DIDs, and autonomic identifiers, anchor digital identity, but people can't remember them, compare them, or choose between them. This primer, a companion to Zooko and Houdini and to the COIA naming convention, is about the tool that makes them usable: the alias, a friendly local label a person attaches to an opaque string. It argues that an alias is best understood as a private nickname. It isn't unique, it can change, it means something only to the person who made it, and it must never be mistaken for the identifier itself. The primer looks at the properties that follow, at why a shared naming convention beats ad hoc labels, and at the most dangerous mistake in the design: confusing what you've *proved* about the party behind an identifier with what you've only *guessed*. It closes by showing how good aliases let software choose the right identifier for a person most of the time without asking, ask a sensible question when it can't, and connect people to one another one facet at a time.
keywords: "aliases, opaque identifiers, decentralized identifiers, DIDs, autonomic identifiers, AIDs, petnames, naming, human-friendly identifiers, man-in-the-middle, verification, self-sovereign identity, COIA, Zooko's triangle"
description: "Cryptographic identifiers, such as public keys, DIDs, and autonomic identifiers, anchor digital identity, but people can't remember them, compare them, or choose between them. This primer, a companion to Zooko and Houdini and to the COIA naming convention, is about the tool that makes them usable: the alias, a friendly local label a person attaches to an opaque string. It argues that an alias is best understood as a private nickname. It isn't unique, it can change, it means something only to the person who made it, and it must never be mistaken for the identifier itself. The primer looks at the properties that follow, at why a shared naming convention beats ad hoc labels, and at the most dangerous mistake in the design: confusing what you've *proved* about the party behind an identifier with what you've only *guessed*. It closes by showing how good aliases let software choose the right identifier for a person most of the time without asking, ask a sensible question when it can't, and connect people to one another one facet at a time."
image: /assets/cards/oia.png
---

*A friendly name helps you find an identifier. It doesn't tell you who's behind it.*

> "What's in a name? That which we call a rose / By any other name would smell as sweet." — William Shakespeare, *Romeo and Juliet*, Act II, Scene 2

## A promised essay

I wrote Zooko and Houdini [1] as a parable about *Zooko's Triangle*, the old observation that an identifier can have at most two of three properties: secure, decentralized, and human-friendly. It argued that a friendly name lives in the eye of the beholder, so the same person can be "Mom" to one contact and "Regina Q. Public" to another without any conflict. It ended with a promise that a convention for choosing such names "is the subject of a different essay". This is a companion to that essay. The convention itself, COIA (Conventions for Opaque Identifier Aliases) [2], is a precise recipe, published separately. This piece is about the reasons behind it, and about some things a recipe can't say.

A friendly name solves a specific problem. A modern digital identity is anchored by an *opaque identifier*, such as a public key, a decentralized identifier (DID), a KERI autonomic identifier (AID), or a payment address. It looks like this:

`did:example:EMyYnLzlJDJskqojipIMivAKHWeZofhWiYjB79uszynS`

Computers handle this string easily. People can't remember it, can't read it aloud without mistakes, can't tell it apart from a near-twin at a glance, and can't pick the right one out of a list of hundreds. And there will be a list of hundreds. As I argued in Identity Facets [3], a person acts through many facets (employee, officer, parent, patient, citizen), and good practice gives each facet its own identifier, so that trust and security don't bleed across the boundaries between them. Doing identity well multiplies the opaque strings, and friendly names keep that from overwhelming the user.

When I wrote this, I was CTO at Provenant. I was also its CISO, a member of the vLEI Technical Advisory Board, and a contributor to several open source communities. And I was a QAR, a QVI Authorized Representative, which is a role that acts for Provenant in its capacity as a Qualified vLEI Issuer in GLEIF's vLEI ecosystem. Each of those is a facet, and keeping their identifiers straight is part of my job.

## What an alias is

The friendly name has a technical name of its own: an *alias*, which older papers call a *petname*. An alias isn't an identifier, though. It's a nickname you attach, privately, to an identifier so you can find it again. Think of the contacts on your phone. You have an entry called "Mom". It works perfectly for you and means nothing to anyone else. Your friend's phone has a different "Mom", and neither of you ever gets confused, because each of you only looks up "Mom" in your own list.

Several properties go with that, and software that ignores any of them goes wrong.

- An alias is local. It belongs to the person who made it and only means something in that person's world. It isn't published or shared, and it isn't a public handle.
- An alias isn't unique. Two people can label the same identifier differently, and one person can use the same label, such as "the accountant", for two different identifiers over the years. The identifier underneath is what has to be unique.
- An alias can change. You might rename a contact tomorrow on a whim. The identifier doesn't change when you do; only your label moves.
- Nobody but its creator should read meaning into an alias. If my software reads your alias and concludes something about the party behind it, it's treating a private note as data, and trusting something it had no business trusting. Bugs that come from this are hard to see.

If you get the category wrong, the logic breaks. Treat an alias as an identifier and you get collisions. Cache it as if it were stable and it goes stale. Parse a stranger's alias for meaning and you've opened an attack surface.

![Two friendly names, one identifier underneath: each contact list labels the same identifier for its own use.](assets/oia/aliases.png)

## Why a convention

If aliases are private and personal, why standardize them at all? Because a good convention can teach.

People left to invent their own labels make a mess: inconsistent, half-forgotten schemes that drift over time and confuse their own authors a year later. A naive labeler also rarely learns the distinctions that keep them safe. A convention helps with both, by example rather than by rules. Give someone a handful of well-formed examples, and they tend to pick up, without a lecture, that the identity they're labeling has a *who*, a *role*, and a *scope*, and that those are what matter when choosing which identifier to use. For example, `cecilia-ceo-acme` names who (Cecilia), in what role (CEO), and in what scope (Acme).

Those three questions (who is this, acting as what, in what context) are at the center of COIA [2], which gives the full algorithm. But the same three answers that make a good name also capture the meaning a system has to track anyway. The label is for a person, in one language, at a glance. The structured who, role, and scope behind it are for software, for other languages, and for the day the label turns out to be too thin.

## Proved versus guessed

When your system shows you an alias for a remote party, such as "Cecilia as CEO at Acme", the name asserts something: that the identifier belongs to Cecilia, and that Cecilia is Acme's CEO. How does your system know that? There are two very different answers, and they must never be confused.

Either you've proved it, by confirming over a trusted channel that the party you think controls the identifier really does, or you've guessed it, by accepting a claim that came with the identifier and hasn't been checked. A *man-in-the-middle* attacker lives in the gap between the two. The attacker secretly gets between you and the party you mean to reach, and hands you an identifier with a plausible name. If your software shows that guess with the same confidence as a proof, it has invited you to trust an impostor.

A good convention keeps the two apart. COIA adds a flag, `0`, after a comma at the end of an alias, to mean "unverified": nobody has yet resolved the doubt about what the alias asserts, so there may be a man in the middle. An alias for a remote party carries it until someone deliberately clears the doubt. An unproved contact reads `cecilia-ceo-acme,0`. When the doubt is cleared, the flag comes off, and the alias becomes `cecilia-ceo-acme`. The name still helps you find the contact, but it doesn't vouch for them.

Clearing the doubt means comparing identifiers, which is a problem of its own, because it asks a person to confirm that two copies of an opaque string are the same. People are bad at comparing long strings character by character [4]. It should work better to change the task from reading to recognizing: render the identifier as a picture, so that a substituted key produces a visibly different image. I designed entviz [4] to do that. I've estimated its perceptual limits [5], but they haven't yet been measured on people. So the alias carries the `0` while the identifier is unproved. The two parties compare their identifiers by eye over a trusted channel, such as a video call where they can see each other or an in-person QR scan.

That comparison proves control: the identifier really belongs to the party you're dealing with. It doesn't prove that Cecilia is Acme's CEO. That needs its own evidence, such as a vLEI credential for an official organizational role. COIA's flag covers who, role, and scope together, so it shouldn't come off until all three have been checked.

## Choosing for the user

With these pieces in place, software can usually pick the right identifier for a person without asking.

It can do that because it usually knows the context. When a workflow needs an officer of a company to sign, the system knows which facet the moment calls for, and so which identifier and which alias. It doesn't need to quiz the user about cryptography; it just uses the right key.

It can also catch the user's mistakes. More than once, I logged into my Provenant wallet and started to do something as CTO that I needed to do as a QAR. The alias system in the wallet caught the mistake and helped me do the right thing instead.

Sometimes the context doesn't settle it. Cecilia might sign a loan as a private person or as Acme's officer. Those are two different acts, done from two different facets, with different consequences; Identity Facets [3] goes into this. Here the system can't guess and mustn't try. But because the choice is real, it's one a person can answer easily: "Are you signing this as yourself, or as CEO of Acme?" That's a question about her own life rather than about cryptography, and the aliases make the options clear. If the system asks only when it has to, and asks in the user's terms, the occasional question should reassure people more than it confuses them.

## Introducing versus proving

Because each facet has its own identifier and its own alias, software connects people facet to facet. When a reporter interviews Cecilia as CEO, the reporter gets Cecilia-the-CEO's identifier and nothing else, so no shared identifier connects the reporter to Cecilia-the-patient or Cecilia-the-parent.

That lets software take on *introductions*. It can introduce colleagues who need to work together, giving each the other's facet-appropriate identifier and alias, and spare everyone the work of keeping contact lists by hand.

But introducing isn't proving. To introduce is to say "here's an identifier you'll probably want". Proving takes evidence that no man in the middle is behind the identifier, such as a challenge answered over a trusted channel, a high-assurance credential produced on demand, or two copies of an identifier rendered as pictures and found identical. A machine can and should do much of the gathering. It's mechanical work, and the less of it the user does, the better. What a machine mustn't do is take the last step, where someone weighs the evidence and decides it's good enough to trust this party, for this purpose, now. That decision is what turns guessed into proved, and it belongs to a person.

It doesn't always have to be made on the spot, though. A person can decide ahead of time, in a policy: for example, "treat a counterparty as proved if they answer a challenge with the key named in a role credential from an issuer I trust." When software applies that policy, the decision to trust is still the person's. They made it when they wrote the policy, and the software only checks whether its conditions hold, which spares them a new question every time. COIA allows for this: clearing its `0` flag "records that a person, or software acting under that person's policy, judged the remaining risk not worth tracking" [2]. What software mustn't do is trust where no person decided to, either in the moment or in advance.

So automate the introduction. Automate the gathering of evidence where you can. But never automate the decision to trust it.

## What the user sees

Done well, none of this shows. The user sees a friendly name at the right moment, gets asked a sensible question when one is needed, and never has to look at the opaque strings. Underneath, two tools answer two different questions. The alias answers "Which identifier is this?" It's a private nickname, written to a convention and flagged while it's unproved. Comparison answers "Is this the same identifier?", using a picture a person can check. The first helps a person with many facets keep them apart, and the second confirms that an identifier is the one you saw before. People need both before they can live with hundreds of unreadable strings.

## References

[1] Hardman, D. 2024. Zooko and Houdini: A Flatland Parable. Codecraft Papers. Retrieved from https://dhh1128.github.io/papers/zh.html

[2] Hardman, D. 2026. Conventions for Opaque Identifier Aliases (COIA) 2.0. Retrieved from https://dhh1128.github.io/coia

[3] Hardman, D. 2026. Identity Facets. Codecraft Papers. Retrieved from https://dhh1128.github.io/papers/if.html

[4] Hardman, D. 2026. Amplifying Difference: Perceptual Design and Verification of Human-Centric Entropy Visualizations. Codecraft Papers. Retrieved from https://dhh1128.github.io/papers/amp-diff.html (SSRN DOI: https://doi.org/10.2139/ssrn.6979798)

[5] Hardman, D. 2026. Measuring the Glance: An Adversarial Estimate of Habituated Perceptual Entropy in entviz and SSH Randomart. Codecraft Papers. Retrieved from https://dhh1128.github.io/papers/m-glance.html (SSRN DOI: https://doi.org/10.2139/ssrn.6979878)
