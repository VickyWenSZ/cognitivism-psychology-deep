---
title: "Shannon Information versus Thermodynamic Entropy"
slug: shannon-vs-thermodynamic-entropy
category: concept
aliases: ["information entropy vs thermodynamic entropy", "Shannon entropy and physical entropy", "statistical vs informational entropy"]
sources:
  - raw/articles/2026-05-13-sep-information-entropy.md
confidence: high
created: 2026-05-13
updated: 2026-05-13
summary: "Shannon information and thermodynamic entropy share formal expressions but differ in semantics, units and physical constraints, with their connection mediated by Gibbs entropy and operationalised through Maxwell's demon, the Szilard engine and Landauer's principle."
tags: [shannon-entropy, thermodynamic-entropy, gibbs-entropy, information-thermodynamics, landauer-principle]
---

# Shannon Information versus Thermodynamic Entropy

> Shannon information (an abstract measure of uncertainty in a probability distribution) and thermodynamic entropy (a physical state function associated with heat, irreversibility and phase-space volume) share formal mathematical expressions but differ in semantics, units, and physical constraints. They are related quantitatively for physical implementations (Gibbs entropy = k × Shannon in nats), and linked operationally by thought experiments (Maxwell's demon, Szilard engine) and Landauer's principle, which tie logical irreversibility to minimal thermodynamic cost under specific assumptions. Understanding their relation requires distinguishing ensemble vs microstate descriptions, coarse-graining, and the role of physical implementation details (baths, quasi-static protocols, and measurement/erasure semantics).

## Body

### Definitions and formal expressions
- Shannon entropy (discrete distribution):
  H_b(P) = - Σ_i p_i log_b p_i
  - base b = 2 gives units "bits"; base e gives "nats".
  - interpretation: expected information (surprisal) per sample; measure of uncertainty or compressibility.
- Gibbs entropy (classical ensemble over phase space Γ):
  S_G = -k ∫_Γ p(X) ln p(X) dΓ
  - p(X) is the ensemble probability density on microstates X; k is Boltzmann's constant.
  - If H is computed in nats, S_G = k × H (i.e., S_G = k × H_nats = k ln 2 × H_bits).
- Boltzmann entropy (macrostate volume):
  S_B = k ln W
  - W = phase-space volume (or count) of the macrostate region containing the microstate.
  - S_B is assigned to an individual microstate by reference to the macrostate partition.
- Thermodynamic (Clausius) entropy S_Θ:
  Defined operationally by reversible heat integrals:
  ΔS_Θ = ∫ dQ_rev / T
  - Applicable to thermodynamic state variables and quasistatic processes.

Key formal relations:
- Conversion between Shannon bits and thermodynamic entropy:
  S = k ln 2 × H_bits = k × H_nats
- Gibbs entropy under Hamiltonian (unitary) isolated evolution is invariant; increases only via coarse-graining, open-system coupling, or stochastic (doubly stochastic) transitions.

### Distinctions (semantics, domain, and units)
- Domain:
  - Shannon H: abstract probability distributions (messages, ensembles, model uncertainty).
  - Thermodynamic S: physical systems, heat baths, work, state variables and (for S_B) phase-space geometry.
- Units and constants:
  - Shannon is unitless (or bits/nats); thermodynamic entropy carries energy/temperature units via factor k.
- Interpretive differences:
  - H quantifies information/uncertainty and sets limits on coding/compression.
  - S quantifies constraints on energy extraction, feasible adiabatic transformations, and second-law-type statements.
- Operational difference:
  - H can decrease by learning (conditioning) without immediate thermodynamic implication.
  - S decreases in an isolated physical system are constrained by Liouville's theorem and require work or low-probability fluctuations.

### Information-processing thought experiments connecting the two
- Maxwell's demon: selective measurement/control of microstates can apparently create macroscopic gradients (violating Clausius/Kelvin forms) unless the demon's information processing has a compensating thermodynamic cost.
- Szilard engine (single-molecule box):
  - Measurement of which side the molecule occupies + feedback allows extraction of at most W_max = kT ln 2 per one-bit outcome (for symmetric binary partition).
  - This identifies a work potential per bit of "which-side" information when exploited reversibly.
- Landauer's principle:
  - Logical irreversibility (many-to-one maps; e.g., reset/erase) implies minimal heat dissipation when implemented physically.
  - Erasing one bit in contact with a heat bath at temperature T requires at least ΔQ ≥ kT ln 2 dissipated to the bath (for an ideal quasi-static erasure implementing logical reset).
  - Derivation sketch: implement reset as a controlled quasi-static compression of the physical state space representing both logical values into a single logical state; the work cost equals the decrease in accessible phase-space volume → heat to bath.
- Bennett's argument and reversible computation:
  - Computational sequences can be made logically reversible to avoid the fundamental erasure cost; heat dissipation then is avoidable in principle but practical reversible schemes re-use ancilla bits which ultimately must be reset (and that reset carries the kT ln 2 cost).

### Statistical-mechanical subtleties required to relate H and S
- Liouville's Theorem (classical) / unitary evolution (quantum) conserve fine-grained phase-space volume → fine-grained Gibbs entropy is constant for isolated systems.
- Entropy increase arises from:
  - Coarse-graining (grouping microstates into macrostates → S_B and effective non-decreasing statistical entropies).
  - Coupling to baths / stochastic dynamics (non-Hamiltonian effective dynamics; open-system entropy flows).
- Ensemble vs individual microstate:
  - Gibbs S_G is an ensemble measure (over an observer's probability distribution). S_B is assigned to an individual microstate via macrostate membership. Equating them requires assuming typicality or that the ensemble distribution concentrates on macrostates.
- Penrose / statistical entropy:
  - For probabilistic mixtures over macrostates, modified entropy S_P = Σ_i p_i (S_Bi - k ln p_i) accounts for both macrostate volumes and distribution uncertainty; S_P relates to Gibbs in coarse-grained models.
- Fluctuations and probabilities:
  - Small-probability entropy-decreasing trajectories are allowed by microdynamics (Poincaré recurrence, Loschmidt reversibility) but exponentially suppressed by e^{−ΔS/k} (Einstein fluctuation formula) under typical assumptions linking probability to phase-space volume.

### Quantitative formulas (compact)
```
Shannon (discrete):    H = -Σ_i p_i log_b p_i
Gibbs (continuous):    S_G = -k ∫ p(x) ln p(x) dx
Boltzmann (macro):     S_B = k ln W
Conversion (bits):     S = k ln 2 × H_bits
Szilard work per bit:  W_max = k T ln 2
Landauer bound:         ΔQ_min ≥ k T ln 2  (for erasure of one bit, quasistatic)
```

### Caveats, assumptions, and controversies
- Landauer's principle is contingent on the operation being a logical reset implemented by a physical process that compresses phase-space volume and on coupling to a heat bath at temperature T with a quasistatic protocol. Alternative definitions of "erasure" (e.g., erasure-by-destruction, randomization) can destroy information without the same thermodynamic cost.
- Debate centers on whether measurement itself must dissipate kT ln2 (Brillouin/von Neumann argument) or whether measurement can be implemented reversibly with dissipation postponed to erasure/reset (Bennett).
- Quantum considerations: unitary measurement models, decoherence, and quantum feedback complicate the mapping; minimal dissipation bounds can change when using quantum correlations, entanglement, or non-thermal reservoirs.
- Practical limits: finite-time (non-quasistatic) protocols produce extra dissipation beyond kT ln2; real devices have friction, finite-time irreversibility, and imperfect isolation.

### Practical and conceptual implications
- Information-theoretic lower bounds constrain energy-efficient computation: kT ln2 gives a thermodynamic scale (tiny at room temperature, but meaningful for low-energy devices).
- Experiments have demonstrated information-to-work conversions and empirical approaches to Landauer limits; these clarify the role of control, feedback, and finite-time dissipation.
- Conceptually, the comparison forces explicit modeling choices: which entropy (Gibbs vs Boltzmann vs Clausius) is being invoked, what constitutes a "bit" physically, and where coarse-graining or external baths enter the description.

## See Also
- [[landauer-principle|Landauer's Principle (thermodynamic cost of information erasure)]] — Thermodynamic cost of information erasure, central to entropy-information debate
- [[maxwells-demon-and-szilard-engine|Maxwell's Demon, Szilard Engine, and Information-processing Resolutions]] — Thought experiments linking information processing and thermodynamic entropy
- [[algorithmic-information-theory-and-thermodynamics|Algorithmic Information Theory and Thermodynamic Entropy]] — Kolmogorov complexity connections to thermodynamic entropy and microstate descriptions
- [[stochastic-thermodynamics-and-fluctuation-theorems|Stochastic Thermodynamics and Fluctuation Theorems in Information Processing]] — Trajectory-level fluctuation theorems refining Landauer-style bounds
- [[logical-vs-physical-irreversibility|Logical versus Physical Irreversibility in Computation]] — Clarifies distinction between logical and physical irreversibility in computation
- [[shannon-information-theory-in-cognitive-psychology|Shannon Information Theory in Early Cognitive Psychology]] ([Shannon Information Theory in Early Cognitive Psychology](shannon-information-theory-in-cognitive-psychology.md)) — auto-added back-link

## Sources

- [sep-information-entropy](../../raw/articles/2026-05-13-sep-information-entropy.md) — analysis of Maxwell's demon, Szilard engine, Landauer's principle, and entropy distinctions.

## Key Points

- Mathematically Shannon and Gibbs entropies are the same form; thermodynamic entropy differs by the physical constant k and by interpretation (S = k × H_nats).
- Szilard engine and Landauer's principle operationalize the information ↔ thermodynamics link: one bit can correspond to kT ln2 of extractable work or required dissipation under specific protocols.
- The identification requires careful specification of ensembles, coarse-graining, and physical implementation (baths, quasi-static limits); naive identification can lead to misconceptions.
- Logical reversibility avoids mandatory dissipation in principle, but practical computation typically requires eventual erasure or disposal of information which invokes thermodynamic costs.
