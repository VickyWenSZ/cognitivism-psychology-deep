---
title: "Kent Bach's Critique of Fodor's Concept Nativism"
slug: kent-bach-critique-of-fodor-nativism
category: concept
aliases: ["Bach on Fodor", "Kent Bach critique of nativism", "criticism of Fodor's lexical atomism"]
sources:
  - raw/articles/2026-05-13-wiki-en-jerry-fodor.md
confidence: high
created: 2026-05-13
updated: 2026-05-13
summary: "Kent Bach challenges Fodor's lexical atomism by arguing that many concepts Fodor treats as primitive are compositional or polysemous and contextually disambiguated by lexical semantics and pragmatics, undermining the one-to-one word-to-concept mapping."
tags: [kent-bach, concept-nativism, fodor-critique, polysemy, lexical-semantics]
---

# Kent Bach's Critique of Fodor's Concept Nativism

> Kent Bach challenges Jerry Fodor's "extreme" concept nativism and lexical atomism by arguing that many lexical concepts Fodor treats as primitive are plausibly analyzable into component concepts or are contextually disambiguated via lexical semantics and pragmatics. Bach's critique targets Fodor's one-to-one word→concept mapping, showing that it fails to capture systematic semantic variation (polysemy, sense composition) observable across syntactic environments. The dispute has consequences for the inventory of innate concepts, theories of concept acquisition, and the structure of Mentalese/LOT.

## Overview

- Core dispute: Fodor claims a large class of lexical concepts are innate, primitive, and unanalyzable ("lexical concepts" as atomic items in Mentalese); Bach argues that many apparent primitives are in fact compositional or polysemous, and that Fodor's framework cannot account for systematic sense variation without proliferating primitives or mischaracterizing lexical semantics.
- Stakes: size and structure of the innate concept inventory; format of Mentalese (atomic symbols vs structured compounds); explanatory resources required for lexical interpretation and language acquisition (nativist vs decomposition/pragmatic accounts).

## Fodor's position (condensed)

- Concept nativism / lexical atomism:
  - Many concepts corresponding to single words are primitive (e.g., EFFECT, ISLAND, TRAPEZOID, WEEK, FAST, KEEP).
  - Mentalese contains symbols (concepts) that are the vehicles of thought; these symbols can be atomic constituents of larger propositional attitudes.
- One-to-one mapping hypothesis (simplified):
  - For many lexical items w, there is a single Mentalese concept C such that:
    - word_to_concept(w) = C
  - Fodor often capitalizes concept labels (KEEP) to mark atomic concepts distinct from linguistic expressions.
- Motivation:
  - To ground intentional content in stable, atomistic representations; to avoid semantic holism; to support an innate basis for language and cognition consistent with his modularity/nativism commitments.

## Bach's main criticisms

- Failure to capture systematic sense variation:
  - Empirical observation: the same lexical form yields systematically different contributions in different syntactic/semantic contexts.
  - Examples:
    - "keep your clothes on" vs "keep your receipt" vs "keep washing your hands" — do these all plausibly share a single primitive KEEP concept?
    - "fast car", "fast driver", "fast track", "fast time" — the modifier FAST appears to contribute distinct properties across noun phrases.
- Compositional analysis plausibility:
  - Many apparent lexical primitives are decomposable:
    - VIXEN ≈ FEMALE + FOX; BACHELOR ≈ MALE + UNMARRIED.
  - If decomposable, they need not be counted among innate atomic concepts.
- Polysemy vs pragmatics:
  - Bach presses the question whether differing interpretations are semantic (distinct lexical senses or decompositions) or pragmatic/context-driven inferences; he argues semantic analyses often suffice and are preferable to postulating vast numbers of primitive, unanalyzable concepts.
- Misfit with lexical semantics evidence:
  - Cross-linguistic and morphological data often show composed meanings or derivational patterns inconsistent with strict lexical atomism.
- Theoretical cost:
  - If Fodor preserves one atomic concept per surface word and then must license all surface sense variation by positing many additional primitives, the result is an implausibly large innate inventory and explanatory overreach.

## Representative examples (technical)

- KEEP case:
  - Fodor (atomic view):
    - word_to_concept("keep") = KEEP
    - KEEP is a single Mentalese predicate; context variation is a matter of external "locking" or different argument types.
  - Bach (decompositional/semantic senses):
    - "keep your receipt" → RETAIN(receipt)
    - "keep washing your hands" → CONTINUE(wash(hands))
    - "keep your clothes on" → AVOID_UNDRESSING(person, clothes)
  - Problem: a single atomic KEEP cannot uniformly contribute these distinct predicate structures without additional machinery or supplementary primitive predicates.
- FAST case:
  - FAST + N → contribution varies (speed of object, speed of agent, accelerated schedule, short duration).
  - Two explanatory strategies:
    - Fodor: posit different atomic FAST-related concepts or appeal to external factors.
    - Bach: analyze as distinct lexical senses or as a scalar/measure predicate whose argument type is resolved compositionally.

## Formal illustration (pseudo-code)

- Fodor-style atomic mapping (simplified):
  ```
  lexical_entry("keep") := KEEP   // primitive concept
  interpretation(KEEP, context) -> apply_special_rules(context)
  ```
  - Requires ad hoc context-sensitive rules or many additional primitives to yield observed senses.
- Bach-style decompositional mapping:
  ```
  lexical_entry("keep") := {RETAIN, CONTINUE, PRESERVE} // lexical family
  parse("keep your receipt") -> RETAIN(receipt)
  parse("keep washing your hands") -> CONTINUE(wash(hands))
  ```
  - Either multiple lexical senses or systematic compositional templates; aligns with lexical semantics tradition.

## Theoretical implications

- Inventory of innate concepts:
  - Fodor: large inventory of innate primitives; concept acquisition largely involves lexical mapping to pre-existing Mentalese concepts.
  - Bach: if many lexical concepts are decomposable or derived, the innate inventory can be smaller and learning/composition explains lexical meanings.
- Mentalese structure:
  - Atomic-LOT versus structured-LOT debate: Bach's critique supports models where Mentalese contains composite representations built from more basic primitives.
- Acquisition and learning:
  - Decompositional accounts allow bootstrapping via perceptual/conceptual primitives and combinatorial learning.
- Computational modeling:
  - Atomic approach simplifies symbolic mapping but needs mechanisms for sense resolution.
  - Decompositional approach aligns with distributed or structured-symbolic representations that permit productive combination.

## Responses and ongoing debate

- Fodor's replies:
  - Fodor resists labeling many uses as ambiguity; sometimes he argues differences track differences in concepts (example discussed: uses of "exist").
  - He defends the intuition that some lexical items do not analyze naturally into smaller concepts without explanatory loss.
- Middle positions:
  - Hybrid accounts grant some lexical atoms and some decomposable concepts; they attempt to balance innate structure with learned composition.
- Unresolved empirical questions:
  - Distinguishing genuine lexical decomposition from pragmatic disambiguation requires fine-grained psycholinguistic, cross-linguistic, and developmental evidence (e.g., processing signatures, acquisition trajectories, productivity tests).

## Practical research consequences

- Empirical tests:
  - Acquire developmental timelines: do children show compositional competence for putative primitives?
  - Processing measures: are different uses of a word processed as distinct senses or as contextual modulations?
  - Cross-linguistic morphology: are “primitive” concepts decomposable in other languages or via morphological evidence?
- Conceptual engineering:
  - The choice between atomism and decomposition affects how one models semantic representation in cognitive architectures, computational lexica, and theories of concept learning.

## See Also

- [[fodor-innateness-and-concept-nativism|Fodor on Innateness and Concept Nativism]] — Directly discusses Fodor's concept nativism
- [[language-of-thought-hypothesis|Language of Thought Hypothesis (Fodor)]] — Foundational thesis underlying Fodor's concept nativism
- [[psychosemantics-fodor-1987|Psychosemantics (Fodor, 1987)]] — Fodor's causal theory of content relevant to debates
- [[fiona-cowie-1999-critique-and-fodor-reply|Fiona Cowie (1999) versus Fodor: Empiricism, Nativism and the Reply]] — Parallel empiricist critique and Fodor's reply
- [[jerry-fodor|Jerry Fodor]] — Background on Fodor's life and core positions

## Sources

- [wiki-en-jerry-fodor](../../raw/articles/2026-05-13-wiki-en-jerry-fodor.md) - background on Fodor's positions and the summary mention of Kent Bach's critique.

## Key Points

- Kent Bach criticizes Fodor's "extreme" concept nativism by arguing many lexical items Fodor treats as primitive are analyzable or polysemous, undermining a one-word→one-concept mapping.
- Empirical cases (keep, fast, vixen, bachelor) illustrate systematic semantic variation that atomic lexical concepts struggle to capture without proliferating primitives.
- The debate influences the assumed size of the innate concept inventory, the internal structure of Mentalese/LOT, and models of concept acquisition and lexical semantics.
