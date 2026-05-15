---
title: Jerry Fodor
slug: jerry-fodor
category: concept
aliases:
- J. A. Fodor
- Fodor
sources:
- raw/articles/2026-05-13-wiki-en-jerry-fodor.md
confidence: high
created: 2026-05-13
updated: 2026-05-13
summary: Jerry A. Fodor (1935–2017) was an American analytic philosopher best known
  for the language-of-thought hypothesis (Mentalese), his modularity account of perception
  and language, a computational/functional view of cognition, and his asymmetric causal
  theory of mental content.
tags:
- philosophy-of-biology
- cognitive-science
- representation
- modularity
---

# Jerry Fodor

> Jerry A. Fodor (1935–2017) was an American analytic philosopher whose work shaped contemporary philosophy of mind and cognitive science. He promoted the language-of-thought hypothesis (Mentalese), defended a computational/functional architecture for cognition, and developed a modular account of perceptual and linguistic systems while arguing against holistic and reductive accounts of mental content.

## Biography — short professional synopsis
- Born April 22, 1935 (New York City); died November 29, 2017 (New York City; died at home in Manhattan).
- Of Jewish descent.
- Education: BA Columbia University (1956, summa cum laude), PhD Princeton University (1960). Dissertation: The Uses of "Use": A Study in the Philosophy of Language; doctoral advisor Hilary Putnam; other influential teacher Sidney Morgenbesser.
- Academic appointments: MIT faculty 1959–1986; CUNY Graduate Center professor 1986–1988; Rutgers University State of New Jersey Professor of Philosophy and Cognitive Science 1988–2016 (Emeritus thereafter).
- Personal life: First marriage to applied psychologist Iris Goldstein (one son); after divorce, married linguist Janet Dean (one daughter). Lived in Manhattan and followed opera; regularly wrote columns for the London Review of Books on opera and other topics.
- Awards/honors:
  - Jean Nicod Prize (1993) — inaugural winner.
  - Mind & Brain Prize (2005).
  - Member of the American Academy of Arts and Sciences.
  - Guggenheim and Fulbright fellowships; Fulbright included study at the University of Oxford.
  - New York State Regent's Fellowship; Woodrow Wilson Fellowship; Chancellor Greene Fellow (Princeton); Fellow at the Center for Advanced Study in the Behavioral Sciences.
  - John Locke Lectures (1996–1997): "Concepts: Where Cognitive Science Went Wrong" (published 1998).
  - Jean Nicod Prize lectures published as The Elm and the Expert: Mentalese and Its Semantics (1995).
  - Patrick Romanell Lecture on Philosophical Naturalism (2004).
  - Royce Lecture on Philosophy of Mind (2002).
  - President, American Philosophical Association (Eastern Division), 2005–2006.

## Core philosophical contributions (overview)
Fodor's corpus centers on: (1) the reality of mental representations instantiated in a language of thought (LOT / "Mentalese"); (2) the computational/functionalist nature of cognitive processes; (3) modularity of specific cognitive systems (informational encapsulation and domain specificity); (4) anti-holism and a causal theory of content (including the asymmetric causal theory); and (5) sustained critiques of reductionism, connectionist attempts to explain systematicity, and some neo-Darwinian accounts of mind.

## Language of Thought (LOT / Mentalese)
- Thesis: Mental states (beliefs, desires, etc.) are relations between persons and mental representations; those representations are structured sentences in a syntactic/semantic system — Mentalese — physically realized in the brain.
- Consequences:
  - Compositionality and productivity of thought: complex thoughts are built from constituents; an unbounded combinatorial capacity (productivity) requires compositional structure.
  - Systematicity: the ability to endorse one structured thought implies ability to endorse systematically related thoughts (e.g., understanding "John loves Mary" entails capacity to understand "Mary loves John"); Fodor argues systematicity is best explained by structured symbolic representations.
- Relation to computation: Fodor ties LOT to the computational theory of mind: cognitive processes are syntactic operations on Mentalese symbols; semantics is mediated by syntax in computational explanation.

## Representational realism and the structure of mental states
- Fodor defends "intentional realism": mental contents are real and explanatory entities; mental states are usefully modeled as three-place relations:
  - Attitude(subject, representation, propositional_content)
  - Example formalization (informal):
    - Bel(x, R, p) where R is the internal representation token and p is the propositional content it expresses.
- This three-place view attempts to reconcile Fregean/Carnapian debates by inserting internal representations as distinct relata.
- Fodor held across his career that intentionality and propositional attitudes remain relational, and that mental representations are both the objects of attitudes and the vehicles over which mental processes operate.

## Functional architecture and modularity
- Modularity hypothesis (The Modularity of Mind, 1983): many cognitive systems (perception, certain linguistic sub-systems) are modules with properties:
  - Domain specificity
  - Informational encapsulation (limited access to background beliefs)
  - Fast, automatic processing, characteristic breakdown patterns
- Fodor's modules are functionally defined (causal/functional roles), not necessarily strictly localized neuroanatomically.
- He used perceptual phenomena (e.g., Müller-Lyer illusion) as empirical motivation: perceptual modules process information independently from central cognition (hence persistent illusions despite knowledge).
- Fodor followed Chomsky in emphasizing psychological nativism: many cognitive functions and concepts are innate or developmentally constrained.
- Adoption and disagreement:
  - Fodor's notions of modularity were taken up and extended by cognitive scientists (e.g., Zenon Pylyshyn) and evolutionary psychologists (e.g., Steven Pinker, Henry Plotkin), who argued for broader or "massive" modularity.
  - Fodor resisted "massive modularity" claims: he argued central cognition is global, abductive, and not modular; he criticized evolutionary psychologists for extending modularity too far and stressed the frame problem for computational models of global cognition.

## Functionalism and multiple realizability
- Adopted functionalism to preserve psychological explanation without type-identity reduction to neurobiology.
- Multiple realizability: the same functional state can be implemented by different physical substrates — supports token materialism and resists reductive identity theories.
- Functionalism underpins his computational stance: mental states are functional/causal roles realized by syntactic symbol manipulation.

## Content, anti-holism, and the asymmetric causal theory
- Anti-holism: Fodor opposed semantic holism (the idea that a concept's identity depends on the entire web of a subject's beliefs). He argued holism undermines the possibility of shared intentional states and generalizations in psychology.
- Causal theory of content — motivation:
  - Crude causal view: symbol S means property P iff occurrences of S are lawfully caused by P — leads to problems (error cases and disjunction).
  - Problem of disjunction: false tokening (e.g., mistaking a cow for a horse) would force a disjunctive content (horse OR cow) under crude causal theory.
- Asymmetric causal theory (Fodor's refinement):
  - Break symmetry by exploiting an ontological asymmetry between true and error-caused occurrences: true-tokening occurrences (horses → "horse") are ontologically prior; false-tokening occurrences (cows → "horse") are ontologically dependent on the true cases.
  - Intuitive constraint: the possibility of error presupposes the existence of the correct causal basis; semantics must reflect an asymmetry that rules out forced disjunctive contents.
- Fodor sought a naturalized, atomistic account of content grounded in causal connections plus asymmetry constraints rather than inferential-role semantics.

## Formalizing key intuitions (illustrative code-like notation)
- Three-place mental attitude:
  - Bel(subject, repr_token, proposition)
- Crude causal theory (informal):
  - Meaning(symbol) = {P | occurrences(symbol) are caused by instances of P}
- Disjunction problem:
  - If cows sometimes cause occurrences of "horse" then crude theory yields Meaning("horse") = HORSE ∨ COW
- Asymmetric causal refinement (schema):
  - Meaning(symbol) = the property P such that:
    - occurrences caused by P are explanatorily primitive/independent,
    - occurrences caused by other properties only happen contingently because of the P-caused occurrences.

## Criticisms and debates
- Infinite regress / grasping objection (Simon Blackburn): LOT invites regress about how mental symbols are interpreted; Fodor responded that Mentalese does not require denotation in the problematic sense.
- Dennett (instrumentalism): argues attributing propositional attitudes can be useful without positing internal representations; Fodor held that instrumentalism fails to explain why folk-psychological predictions work.
- Connectionism: Fodor argued classic connectionist models struggle to account for systematicity/productivity; connectionists proposed architectures to emulate compositionality — ongoing debate.
- Concept nativism and lexical semantics critics (Kent Bach, Fiona Cowie): challenged Fodor's extreme nativism and claim that many concepts are primitive; Fodor defended a middle position and insisted on the explanatory necessity of many primitive lexical concepts.
- Evolutionary critique (with Massimo Piattelli-Palmarini, What Darwin Got Wrong, 2010): Fodor attacked certain neo-Darwinian explanations of mind as underestimating endogenous constraints; this provoked significant pushback from evolutionary biologists (e.g., Jerry Coyne called the book "profoundly misguided") and drew both praise (Mary Midgley) and strong criticism.
- Other professional honors and lectures sometimes became focal points for debate on his later views about naturalization and semantics (e.g., John Locke Lectures culminating in Concepts).

## Influence and legacy
- Fodor's work established central research programs: LOT research, modularity debates, anti-holism, and rigorous treatments of mental content and computation.
- His positions generated fruitful empirical and theoretical responses across cognitive science, linguistics, philosophy, and evolutionary theory—shaping questions about representation, computation, and the architecture of mind.
- He also influenced public intellectual discourse via essays and reviews (e.g., on opera in the London Review of Books) and his polemical style in books such as What Darwin Got Wrong.

## See Also
- [[language-of-thought-hypothesis|Language of Thought Hypothesis (Fodor)]] — Fodor's core Mentalese / language-of-thought theory
- [[modularity-of-mind-fodor-1983|Modularity of Mind (Fodor, 1983)]] — Fodor's modularity account of perception and language
- [[psychosemantics-fodor-1987|Psychosemantics (Fodor, 1987)]] — Fodor's asymmetric causal theory of mental content
- [[computational-theory-of-mind|Computational Theory of Mind]] — Frames Fodor's computational/functional view of cognition
- [[fodor-innateness-and-concept-nativism|Fodor on Innateness and Concept Nativism]] — Explains Fodor's concept nativism and innateness arguments
- [[connectionism-as-alternative-to-symbolic-cognitivism|Fodor's Critique of Connectionism]] ([Fodor's Critique of Connectionism](connectionism-as-alternative-to-symbolic-cognitivism.md)) — auto-added back-link
- [[dennett-1981-critique-of-language-of-thought|Daniel Dennett (1981) — Behavioral Argument against the Language‑of‑Thought]] ([Daniel Dennett (1981) — Behavioral Argument against the Language‑of‑Thought](dennett-1981-critique-of-language-of-thought.md)) — auto-added back-link
- [[fiona-cowie-1999-critique-and-fodor-reply|Fiona Cowie (1999) versus Fodor: Empiricism, Nativism and the Reply]] ([Fiona Cowie (1999) versus Fodor: Empiricism, Nativism and the Reply](fiona-cowie-1999-critique-and-fodor-reply.md)) — auto-added back-link
- [[fodor-critique-of-massive-modularity|Fodor's Critique of 'Massive Modularity' and the New Synthesis]] ([Fodor's Critique of 'Massive Modularity' and the New Synthesis](fodor-critique-of-massive-modularity.md)) — auto-added back-link
- [[fodor-functionalism-and-multiple-realizability|Fodor on Functionalism and Multiple Realizability]] ([Fodor on Functionalism and Multiple Realizability](fodor-functionalism-and-multiple-realizability.md)) — auto-added back-link
- [[internalism-and-externalism-in-mental-content|Internalism and Externalism about Mental Content]] ([Internalism and Externalism about Mental Content](internalism-and-externalism-in-mental-content.md)) — auto-added back-link
- [[jerry-fodor-key-works-and-primary-sources|Jerry Fodor: Key Works and Primary Sources]] ([Jerry Fodor: Key Works and Primary Sources](jerry-fodor-key-works-and-primary-sources.md)) — auto-added back-link
- [[kent-bach-critique-of-fodor-nativism|Kent Bach's Critique of Fodor's Concept Nativism]] ([Kent Bach's Critique of Fodor's Concept Nativism](kent-bach-critique-of-fodor-nativism.md)) — auto-added back-link
- [[symbolic-cognitivism-and-the-physical-symbol-system|Symbolic Cognitivism and the Physical‑Symbol System]] ([Symbolic Cognitivism and the Physical‑Symbol System](symbolic-cognitivism-and-the-physical-symbol-system.md)) — auto-added back-link
- [[what-darwin-got-wrong-fodor-2010|What Darwin Got Wrong (Fodor & Piattelli‑Palmarini, 2010)]] ([What Darwin Got Wrong (Fodor & Piattelli‑Palmarini, 2010)](what-darwin-got-wrong-fodor-2010.md)) — auto-added back-link

## Sources
- [wiki-en-jerry-fodor](../../raw/articles/2026-05-13-wiki-en-jerry-fodor.md) — source article used for biographical and conceptual synthesis.
- [wiki-en-jerry-fodor](../../raw/articles/2026-05-13-wiki-en-jerry-fodor.md) — Wikipedia: contributed expanded biographical detail (personal life, Jewish descent, opera writing), lecture titles and dates (John Locke Lectures; Jean Nicod Prize lecture publication), awards, and documented critical responses to What Darwin Got Wrong.

## Key Points
- Fodor defended the reality of internal symbolic representations (Mentalese) and argued cognition is computational over structured Mentalese symbols.
- He proposed modularity (encapsulated, domain-specific systems) for perception and language but denied massive modularity for central cognition.
- He developed an asymmetric causal theory of content to avoid disjunction problems and rejected semantic holism to preserve shared psychological laws.
- Fodor combined functionalism and multiple realizability to argue against reductionist identity theories.
- He was an outspoken critic of many connectionist and neo-Darwinian claims about the mind, coauthoring What Darwin Got Wrong and provoking extensive debate.

---
