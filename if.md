---
title: "Identity Facets"
author: "Daniel Hardman"
thanks: "daniel.hardman@gmail.com"
date: 2026-07-09
category: Primers
citations: acm
item_id: CC-PRI-260701
language: "en"
version: "0.13"
revision_date: 2026-12-21
ed_review_on: 2026-12-20
ed_review_version: "0.12"
ed_review_depth: rigorous
pdf_url: https://dhh1128.github.io/papers/if.pdf
abstract: |
  A single person is a parent, a CEO, a patient, and a citizen at once, and the law expects those roles to stay separate. This primer argues that identity is about *sameness*, and that a person's sameness runs in two directions: across time, and across the *facets* of a life. Sameness across facets should be visible only to its owner, who decides, one relationship at a time, whether to reveal that two facets are the same person. Facets come from relationships, and most of our formal relationships are with organizations; every entry in a password manager is one. Those relationships carry formal *capacity*, the difference between signing as a citizen and signing as a CEO, and capacity decides who pays when something goes wrong. That's why credentials tend to have an *affinity* for one facet, though some legitimately span several. It's also why the opaque identifiers behind each facet need two kinds of help before people can live with them: a way to name them, and a way to check by eye that one is the same as another.
keywords: "identity, facets, digital identity, relationships, organizational identity, capacity, personas, pseudonyms, self-sovereign identity, decentralized identifiers, privacy, correlation, credentials, accountability"
description: "A single person is a parent, a CEO, a patient, and a citizen at once, and the law expects those roles to stay separate. This primer argues that identity is about *sameness*, and that a person's sameness runs in two directions: across time, and across the *facets* of a life. Sameness across facets should be visible only to its owner, who decides, one relationship at a time, whether to reveal that two facets are the same person. Facets come from relationships, and most of our formal relationships are with organizations; every entry in a password manager is one. Those relationships carry formal *capacity*, the difference between signing as a citizen and signing as a CEO, and capacity decides who pays when something goes wrong. That's why credentials tend to have an *affinity* for one facet, though some legitimately span several. It's also why the opaque identifiers behind each facet need two kinds of help before people can live with them: a way to name them, and a way to check by eye that one is the same as another."
image: /assets/cards/if.png
---

*One person, many facets, and why software should keep them apart.*

> "Do I contradict myself? / Very well then I contradict myself, / (I am large, I contain multitudes.)" — Walt Whitman, *Song of Myself*, from *Leaves of Grass* (1891–92)

## Three signatures

One day, a woman I'll call Cecilia signs three documents. In the morning, it's a permission slip so her daughter can go on a school trip. At noon, it's an invoice for €100,000, on behalf of the company she runs. In the evening, it's a lease on an apartment she's renting for herself.

The three signatures look the same, since the same hand made them with the same pen. But the law doesn't read them the same way. The permission slip binds Cecilia as a parent. The invoice binds Acme, the company she's CEO of, and Acme owes the money, not Cecilia. The lease binds Cecilia as a private tenant. If you mix these up, and let the company answer for the apartment or the parent answer for the invoice, you get fraud or nonsense.

We sort this out every day without thinking about it. When we move it into software, somebody has to think about it, and the mistakes get expensive.

## What identity is

Strip away the politics and the paperwork, and identity is a plain idea: *sameness*. It's what lets us take what we know about a thing at one moment and match it to the same thing at another.

Other fields use the word the same way. In mathematics, an *identity* is an equation that holds for any value you choose, such as `a² − b² = (a − b)(a + b)`. In accounting, `Assets = Liabilities + Owner's Equity` is called an identity because it always balances. These usages don't prove anything about people, but in each, the word names a guarantee of sameness.

Human identity is that idea applied to people. Cecilia's children see the same mother from one bedtime to the next. Her company sees the same executive from one board meeting to the next.

## Two directions

Cecilia's sameness runs in two directions at once.

One is *time*. She's the same mother today as yesterday. This is what most people picture when they hear the word "identity", and it's what authentication systems are built to check.

The other is *facet*. At any moment, Cecilia is a mother, a CEO, a patient, a citizen, and a tenant. She doesn't pass through these one after another; she's all of them at once.

Think of a cut gemstone. It's one stone with many facets, and each facet catches the light differently depending on how you hold it. Turn the gem and a different facet flashes. The stone hasn't changed, but what you see has. Both the mother and the CEO are really Cecilia, and each shows something different to a different observer. In this picture, identity is the whole stone, and a facet is one side of it.

![One stone: each observer sees only the facet turned toward them.](assets/if/gem.png)

## Who sees the whole stone

Cecilia does. She knows that Cecilia-the-CEO, Cecilia-the-patient, and Cecilia-the-cellist are one person, because she is that person. The people she deals with don't know that, and in a well-designed system they can't find out. Her doctor sees a patient, and has no way to tell that this patient is the executive who signed an invoice across town. Her string quartet sees a cellist. Each of them holds the gem at a fixed angle.

So the two kinds of sameness behave differently. Sameness across time should be visible to the other party; Cecilia's employer needs to recognize the same employee from one day to the next, or there's no relationship. Sameness across facets should be visible to Cecilia and nobody else. That makes a facet, before anything else, a unit of isolation.

That doesn't mean Cecilia can never connect her facets. She might mention to a colleague that she plays cello in a quartet on weekends, linking her work facet to her musical one, for that person, on that occasion. That's her choice to make, one relationship at a time, and a good identity system should let her make it. It shouldn't link her facets by default, or let a stranger work out the link, or leak it behind her back.

There's one important exception. When something goes wrong, a court can compel Cecilia to reveal that two of her facets are the same person, just as it can compel other disclosures. That's how accountability survives isolation. But the link is made through due process, one case at a time, and not by default.

## Privacy

The most familiar benefit of that isolation is privacy.

Cecilia's doctor shouldn't be able to connect Cecilia-the-patient to Cecilia-the-employee; if he could, he might let a diagnosis slip to someone who knows her firm. When she buys dog food online with a one-click login, she shouldn't have to give the pet-food vendor her full legal name, her age, and her phone number. Facets keep information from leaking between contexts that have no business being joined. When nobody manages them, the leaks feed the surveillance economy.

I've made this case before and won't repeat it here. Different people should see different facets of us, and collapsing everyone's view into one universal "you" is a privacy disaster. Jason Law and I argued that in Three Dimensions of Identity [1], and I came back to it in Security, Silos, and Sovereignty [2] and in The Dangerous Half-Truth of "We'll Be Correlated Anyway" [3].

![Two facets that must not touch: linking the patient to the employee across the boundary is forbidden.](assets/if/boundary.png)

Privacy is a good reason to keep facets apart, but it only explains why we might *choose* to. It doesn't explain where most facets come from, and mostly we don't choose them.

## Where facets come from

Most of Cecilia's facets aren't ones she carved out for privacy. They pile up, one per relationship, as she lives and works and buys things.

We're known differently by every party we deal with [1]. Her bank knows a borrower, her clinic knows a patient, and a shopping site knows an account it met once at checkout. Each relationship gives her another facet. A password manager is the easiest place to see this. Every entry in mine is a relationship with some organization, and so a facet of me, with its own login and its own slice of my life. Mine has nearly a thousand entries. Few people would call them facets, but that's what they are.

Organizations show up a lot here, but there's nothing special about an organization. Organizations are just where most of our formal relationships come from, the kind that need a login or a signature. Joining a company brings a cluster of new relationships at once: payroll, the badge office, the pension fund, colleagues, a manager. When I started a new job recently, my password manager grew by a lot.

Organizational relationships also come with formal duties, authority, and accountability, which raises the stakes. The day Cecilia was hired, Cecilia-the-employee came into being, with duties she didn't have the day before. When she was promoted, Cecilia-the-CEO appeared, able to bind the company in ways an ordinary employee can't. Each of these facets acts in its own capacity, and the capacity decides who is bound.

That's why the law cares so much about *capacity*. In one legal sense, capacity is about competence: whether a person is old enough and of sound mind to act at all [4]. The sense I mean is different. It's the *standing* in which a person acts, personal or representative [5]. In this primer, capacity and facet go together. The facet says who is acting, the capacity says in what standing, and each facet acts in one capacity. Capacity answers a question with money attached: *when this goes wrong, who pays?*

Go back to Cecilia's three signatures. When she signs the lease, she acts in her capacity as a private individual, and she alone is on the hook. When she signs the €100,000 invoice, she acts as CEO, and the company is on the hook; she's only its hand. For negotiable instruments, the law spells this out: a signature made plainly in a representative capacity binds the represented company and not the signer [5]. Some things can be done from more than one facet. Cecilia could sign a loan as a private person or as Acme's officer, but those are really two different acts: signing for herself and signing for Acme. Each is done from its own facet, in its own capacity, and the choice decides who has to repay. You can't tell which by looking at the signature.

![One hand, three signatures: the same signature binds a different party depending on the capacity it was made in.](assets/if/signatures.png)

If you blur capacity, you get the corporate-law version of fraud or nonsense: a personal debt charged to a company, or a company's obligation pinned on an individual.

## Credentials and facets

Once you think of facets as the things that carry accountability, you can see a pattern in credentials. A credential tends to have an *affinity* for one facet.

Cecilia's employee badge belongs to Cecilia-the-employee. If she quits, the badge goes back, because it was never hers as a private individual. Her authority to sign that invoice belongs with Cecilia-the-CEO, and would be worthless attached to Cecilia-the-parent or Cecilia-the-patient. Often the pull is this strong, and a good system should respect it. Attach a credential to the wrong facet and it's either useless or dangerous. If Cecilia's authority to sign for Acme were attached to her private facet, her personal affairs could start binding the company, which is the confusion of capacity the law tries to prevent. Any model of *delegated authority* has to start from which facet may perform which act, and whom it binds. The one I've proposed [6] pairs every act with the facet that performs it and the capacity it's performed in.

I say *affinity* rather than *ownership* because the pull is a tendency, and some credentials resist it.

Some cross facets. Suppose a notary attests that I signed a document in their presence on a certain day. Which facet does that attestation belong to? It records an act rather than a role. It goes with whatever capacity I signed in, and it might be just as at home in several. Pinning it to one facet by fiat would throw away information the credential never committed to.

It's also a mistake to think a credential belongs to whoever issued it, or to the one context the issuer had in mind. Utah's State-Endorsed Digital Identity (SEDI) is a good example. The identity is *created and controlled by the individual*, and the state only *endorses* certain verified attributes, such as name, birth date, and residence. The holder then carries those into contexts that have nothing to do with each other, from forming a company to seeing a doctor [7]. If the state withdraws its endorsement, the identity still exists, because the citizen holds the key. A credential like that has affinities, but its issuer doesn't own it, and no single facet holds it captive.

So a good identity system models a person as a set of facets rather than a single bucket of credentials. It keeps each credential with the facet it has an affinity for, and it allows for the ones that belong to several.

## A note on names

I'm calling this concept a *facet*, but it goes by several names, and the choice matters because the words aren't interchangeable.

Some people in decentralized identity call it a *persona*. Anonyome Labs built its MySudo product around this idea: separate partitions for different activities, such as work, selling things, and social life, each with its own keys and credentials [8]. The W3C's Decentralized Identifiers specification mentions, in passing, "separation of identities, personas, and interactions" [9]. So "persona" is defensible, and it's intuitive. We already talk about the persona we wear at work versus the one at home.

I avoid it anyway. In agentic AI, "persona" already means something else: an agent's behavioral character, meaning its tone, its priorities, and the way it talks, rather than a partition of its identity [10]. A term meant to cover people, organizations, and software agents can't mean "identity partition" in one room and "personality" in the next. Also, in ordinary usage a persona sounds like a mask put on for an audience, and facets aren't masks. Cecilia-the-CEO isn't a performance. She really is the CEO.

*Pseudonym* is a related term. The European Union's digital identity framework uses it for a deliberately unlinkable partition: a separate handle for each party you deal with, so that even services that collude can't stitch your dealings back together [11]. A pseudonym is finer-grained than a facet, since you might present the same CEO facet to many counterparties, but the two are close relatives.

I prefer *facet* because it's neutral. It works the same way for a person, a company, or a machine. The word doesn't suggest a performance, and it doesn't already mean something else in a neighboring field.

## Living with the anchors

In a digital system, each facet needs its own anchor, something a computer can check. A single identifier shared across facets would be the correlation handle that isolation is supposed to deny: any two parties holding it could compare notes and put the facets back together into one person. So the anchor is per-facet, and it's an opaque, high-entropy identifier, such as a decentralized identifier, a self-certifying identifier of the kind KERI calls autonomic, or a public key. A string like `did:example:EMyYnLzlJDJskqojipIMivAKHWeZofhWiYjB79uszynS` is what a machine needs, and it's miserable for a human. Give a person one facet per relationship and you've given them hundreds of these, each one unreadable, impossible to remember, and easy to confuse with the next.

Two tools help, and they answer different questions.

The first question is "Which one is this?" That's a problem of picking the right identifier and finding it again. The answer is a local *alias*, a label the owner attaches to the opaque string, so that `me-as-ceo-at-acme` stands in for the 44-character key. Aliases are the subject of a companion piece, Opaque Identifier Aliases [12], and of a naming convention, COIA [13], that generates them consistently.

The second question is "Is this the same one?" That's a problem of verification, and especially of catching an impostor who swaps in a look-alike key. Here the trick is to change the sense the task relies on, its *modality*. SSH's randomart, which turns a key fingerprint into a small grid of characters, is an older example. Render the identifier as a picture a person can compare at a glance, and a substituted key stands out. Check two 44-character strings letter by letter, and a single altered character hides. Rendering identifiers as pictures is the job of entviz [14], and I've estimated its perceptual limits elsewhere [15].

Naming helps with facets, because it tells you which facet you're dealing with. Visual comparison helps with sameness, because it lets a person confirm that an identifier is the one they saw before, which is the definition of identity this primer started with.

## Keeping facets straight

It's tempting to treat all of this as complexity to hide: the facets, the capacities, the credentials tied to facets. We could wish for one simple "you" that everyone sees. I think that wish is a mistake. A single universal "you" would trade the complexity for privacy hazards, legal ambiguity, and gaps in accountability. The complexity comes from the way real lives are shaped.

What we should do instead is model identity as it is, one whole with many facets, each acting in its own capacity. Then we should build software that does the bookkeeping, so people get the benefit without the chores. The companion pieces explain how. This one makes a narrower claim, which the others depend on. A person is legitimately many. Most of the many come from relationships, and most of the formal ones are with organizations. Keeping them straight isn't a burden an identity system imposes on us; it's the first thing the system owes us.

## References
[1] Hardman, D. and Law, J. 2019. Three Dimensions of Identity. Codecraft Papers. Retrieved from https://dhh1128.github.io/papers/3dim.html

[2] Hardman, D. 2021. Security, Silos, and Sovereignty. Codecraft Papers. Retrieved from https://dhh1128.github.io/papers/sss.html

[3] Hardman, D. 2020. The Dangerous Half-Truth of "We'll Be Correlated Anyway". Codecraft Papers. Retrieved from https://dhh1128.github.io/papers/wbca.html

[4] Legal Information Institute. n.d. Capacity. Wex, Cornell Law School. Retrieved July 9, 2026 from https://www.law.cornell.edu/wex/capacity

[5] Uniform Commercial Code. 2002. § 3-402. Signature by Representative. Legal Information Institute, Cornell Law School. Retrieved July 9, 2026 from https://www.law.cornell.edu/ucc/3/3-402

[6] Hardman, D. 2026. The Shape of Delegated Authority. Codecraft Papers. Retrieved from https://dhh1128.github.io/papers/sda.html

[7] State of Utah, Department of Government Operations. 2026. State-Endorsed Digital Identity (SEDI). Utah Code Title 63A, Chapter 20 (effective May 6, 2026). Retrieved July 9, 2026 from https://sedi.utah.gov

[8] Anonyome Labs, Inc. 2022. U.S. Patent No. 11,507,943 B1. U.S. Patent and Trademark Office (granted November 22, 2022). Retrieved from https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/11507943

[9] World Wide Web Consortium (W3C). 2022. Decentralized Identifiers (DIDs) v1.0. W3C Recommendation (July 19, 2022). Retrieved from https://www.w3.org/TR/did-1.0/

[10] Amin, D., Salminen, J., and Jansen, B. J. 2026. How to Model AI Agents as Personas?: Applying the Persona Ecosystem Playground to 41,300 Posts on Moltbook for Behavioral Insights. arXiv:2603.03140. Retrieved from https://arxiv.org/abs/2603.03140

[11] European Commission. 2024. EU Digital Identity Wallet Architecture and Reference Framework — Topic E (Pseudonyms and User Authentication). Retrieved from https://github.com/eu-digital-identity-wallet/eudi-doc-architecture-and-reference-framework/discussions/375

[12] Hardman, D. 2026. Opaque Identifier Aliases. Codecraft Papers. Retrieved from https://dhh1128.github.io/papers/oia.html

[13] Hardman, D. 2025. Conventions for Opaque Identifier Aliases (COIA). Retrieved from https://dhh1128.github.io/coia

[14] Hardman, D. 2026. Amplifying Difference: Perceptual Design and Verification of Human-Centric Entropy Visualizations. Codecraft Papers. Retrieved from https://dhh1128.github.io/papers/amp-diff.html (SSRN DOI: https://doi.org/10.2139/ssrn.6979798)

[15] Hardman, D. 2026. Measuring the Glance: An Adversarial Estimate of Habituated Perceptual Entropy in entviz and SSH Randomart. Codecraft Papers. Retrieved from https://dhh1128.github.io/papers/m-glance.html (SSRN DOI: https://doi.org/10.2139/ssrn.6979878)
