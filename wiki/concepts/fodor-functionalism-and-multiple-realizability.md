---
title: Fodor on Functionalism and Multiple Realizability
slug: fodor-functionalism-and-multiple-realizability
category: concept
aliases:
- Fodorian functionalism
- multiple realizability (Fodor)
sources:
- raw/articles/2026-05-13-wiki-en-jerry-fodor.md
confidence: high
created: 2026-05-13
updated: 2026-05-13
summary: Fodor defended a functionalism that individuates mental states by their causal
  roles and used multiple realizability to block type-identity reduction of psychology
  to neuroscience, placing the Language of Thought at the centre of explanation.
tags:
- fodor-critique
- functionalism
- multiple-realizability
- language-of-thought
- anti-reductionism
---

# Fodor on Functionalism and Multiple Realizability

> Jerry Fodor defended a species of functionalism that treats mental states as functional/causal roles implemented by physical systems (token materialism) and argued that the same mental kinds can be instantiated by diverse physical substrates — the multiple realizability thesis. He placed representational structures (the Language of Thought) and computations over those structures at the center of psychological explanation and used multiple realizability to block reduction of psychological laws to neuroscientific microphysics.

## Overview

- Functionalism (Fodor's variant): Mental states are individuated by their functional/causal roles within a system of inputs, internal states, and outputs; what matters is the role, not the physical substrate that fills it.
- Multiple realizability: A core empirical and conceptual claim that a single psychological kind (type) can be realized by multiple distinct physical types (neuronal configurations, silicon substrates, alien anatomies).
- Consequence: Because mental kinds are multiply realizable, Fodor argues that reductionist type-identity theories (identifying mental types with specific physical types) fail and that psychology retains autonomous explanatory laws (non-reducible special sciences).

## Motivation: problems with earlier theories

- Rejected views:
  - Logical behaviorism: cannot account for internal causation between mental states required for psychological explanation.
  - Type identity theory: fails to accommodate cross-species and inter-individual neural diversity (different physical realizers for the same mental state).
- Empirical basis: neuroscience shows substantial microphysical variability across brains; functional equivalence without physical identity is plausible (and observed in artificial systems).
- Philosophical rationale: identifying mental types with narrow physical types is anthropocentric and incompatible with evident token-level diversity.

## Fodor's functionalism: technical commitments

- Token materialism: endorses materialism about individual token mental states but denies identity of mental types with particular physical types.
- Functional individuation:
  - A mental state M is characterized by its causal relations to:
    - sensory inputs,
    - other mental states,
    - behavioural outputs.
  - These causal/functional relations are the explanatorily salient properties of M.
- Mental states and representation:
  - Mental states are relations between subjects and internal representations; Fodor models these with a three-place relation: Attitude(subject, representation, propositional-content).
  - Representations are structured symbols (Mentalese); mental processes compute over the syntax of these representations (computational theory of mind).
- Architecture: modular perceptual/linguistic subsystems + a non-modular central system; computations operate over symbol structures and thereby realize functional states.

## Formal sketch of multiple realizability (informal pseudocode)

```
# Types:
MentalType M
PhysicalTypes = {P_a, P_b, P_c, ...}

# Realization relation:
Realizes(P_x, M)  # P_x tokens can instantiate tokens of M

# Multiple realizability condition:
|{ P_x : Realizes(P_x, M) }| > 1

# Consequence:
¬∃ single physical-type P* such that ∀M-token t, t is identical to some token of P*
```

- Interpretation: There exist at least two distinct physical types P_a and P_b such that each can, under appropriate system-level organization, realize the same mental type M.

## Argument structure for anti-reductionism

1. Empirical premise: mental types (as used in psychological generalizations) are realized by multiple distinct physical types.
2. Theoretical consequence: there is no single physical type that can serve as a type-identity base for a given psychological type.
3. Epistemic upshot: psychological generalizations (laws at the psychological level) cannot be explicated, in principle, by reductive laws exclusively couched in microphysical vocabulary.
4. Methodological consequence: psychology and cognitive science are autonomous special sciences with legitimate generalizations and laws.

## Relation to the Language of Thought (LOT) and computation

- LOT hypothesis: mental representations have combinatorial syntax and semantics (a "language" of mentalese); productivity and systematicity of thought require compositional internal representations.
- Computational theory link: processes are computations on syntactic structures; functional roles are thereby implemented through computational operations on representations.
- Multiple realizability fits: the same computational architecture or functional specification (algorithms over mentalese) can be instantiated on diverse physical substrates (biological neurons, silicon circuits).

## Modularity and implementation

- Modularity (Fodor): perceptual and linguistic systems are modular — domain-specific, informationally encapsulated subsystems — which supply representations and inputs to central processes.
- Modules realize functional roles in relatively substrate-insensitive ways: the module's function can be instantiated by different anatomical realizers while preserving its functional contribution to cognition.

## Aspects of Fodor's defense and limitations

- Defense:
  - Systematicity and productivity of thought motivate structured internal representations and computations, which are functional specifications rather than molecular neural descriptions.
  - The possibility of error, learning, and cross-token variance supports a causal/functional account of content and individuation.
- Limits:
  - Fodor resisted the "massively modular" program advanced by some evolutionary psychologists; he held that central cognition is global and context-sensitive.
  - He emphasized that multiple realizability does not imply mystical independence of psychology; mental tokens are still physically instantiated (token materialism).

## Responses and criticisms (selected, per source)

- Dennett: questions whether explicit internal representations are necessary for explaining propositional attitudes — some attributed attitudes are convenient explanatory devices for system behavior.
- Blackburn and others: raise regress and compositionality objections about LOT (e.g., how mental symbols acquire interpretation without inducing infinite regress).
- Kent Bach, Fiona Cowie and others: dispute extreme concept nativism and challenge empirical plausibility of many primitive, innate concepts posited by Fodor.
- Fodor's replies: defensive moves include treating LOT symbols as non-denoting, insisting on representational realism, and arguing that semantic holism undermines the possibility of intentional psychology.

## Scientific-philosophical consequences

- Special sciences autonomy: psychology retains laws that are explanatorily irreducible to microphysics because of multiple realizability and the functional/causal nature of mental kinds.
- Methodology: cognitive science should target functional specifications, representational content, and computational architecture rather than attempt brute-force microphysical reductions.
- Programmatic constraints: any account that wishes to reduce psychological kinds must either (a) show narrow physical uniformity where Fodor claimed diversity, or (b) reconceptualize psychological kinds in microphysical terms — both are empirically and philosophically contested.

## See Also
- [[jerry-fodor|Jerry Fodor]] — Author of functionalism and multiple realizability arguments
- [[fodor-special-sciences-and-autonomy|Fodor on Special Sciences and the Autonomy of Psychology]] — Links multiple realizability to psychology's methodological autonomy
- [[modularity-of-mind-fodor-1983|Modularity of Mind (Fodor, 1983)]] — Argues for functional modules, informing functionalism debates
- [[language-of-thought-hypothesis|Language of Thought Hypothesis (Fodor)]] — Fodor's computational-functional proposal for mental representation
- [[psychosemantics-fodor-1987|Psychosemantics (Fodor, 1987)]] — Naturalizes content for mental symbols in functional framework
- [[functionalism-as-survival-of-behaviorist-themes|Functionalism as a survival of behaviorist themes in philosophy of mind]] ([Functionalism as a survival of behaviorist themes in philosophy of mind](functionalism-as-survival-of-behaviorist-themes.md)) — auto-added back-link

## Sources

- [wiki-en-jerry-fodor](../../raw/articles/2026-05-13-wiki-en-jerry-fodor.md) — what this source contributed (one short clause).

## Key Points

- Fodor's functionalism: mental states are individuated by causal/functional roles and are substrate-insensitive at the type level (token materialism).
- Multiple realizability: a single mental kind can be implemented by diverse physical kinds; this is central to Fodor's anti-reductionism.
- LOT and computation: structured internal representations and computations ground Fodor's functional individuation and explain systematicity and productivity.
- Consequence for reduction: psychological laws and generalizations resist reduction to neuroscience because of implementation heterogeneity.
- Limits and disputes: Fodor accepts representational realism but resists massive modularization; his views generated sustained criticism on LOT, nativism, and the scope of modularity.
