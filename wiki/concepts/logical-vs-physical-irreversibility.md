---
title: "Logical versus Physical Irreversibility in Computation"
slug: logical-vs-physical-irreversibility
category: concept
aliases: ["logical irreversibility", "physical irreversibility", "logical vs thermodynamic irreversibility"]
sources:
  - raw/articles/2026-05-13-sep-information-entropy.md
confidence: high
created: 2026-05-13
updated: 2026-05-13
summary: "Logical irreversibility describes many-to-one abstract maps on logical states while physical irreversibility describes entropy-producing implementations, with Landauer's principle linking them by tying the minimum heat cost of erasure to logical reset operations."
tags: [irreversibility, landauer-principle, thermodynamics-of-computation, entropy, reversible-computation]
---

# Logical versus Physical Irreversibility in Computation

> Logical irreversibility is a property of an abstract map from input logical states to output logical states (many-to-one); physical irreversibility is a statement about thermodynamic state-space volume and entropy production in an implemented physical process. Landauer's principle links the two by asserting a minimum heat cost (kT ln 2 per erased bit) for physical implementations of certain logically irreversible operations (notably reset/erasure), but the relationship is subtle: logically reversible computations can be implemented without required entropy increase, yet physical implementations can still dissipate heat if they compress phase-space or couple to a bath; conversely, information-destroying operations can sometimes avoid work expenditure if they do not implement deterministic resetting. Foundations from Liouville's theorem, Boltzmann/Gibbs entropies, and models like the Szilard engine clarify when and why thermodynamic costs arise.

## Body

### Definitions — logical vs physical irreversibility
- Logical irreversibility: A deterministic computational map f: X → Y is logically irreversible if f is not injective — multiple inputs map to the same output. Example:
  - reset: {0,1} → {0} (maps both inputs to 0) — irreversible.
  - AND: {(0,0),(0,1),(1,0),(1,1)} → {0,1} with preimage of 0 having cardinality 3 — irreversible.
  - NOT: {0,1} → {0,1} with bijection — logically reversible.
- Physical irreversibility: A physical process is thermodynamically irreversible if it increases the thermodynamic/statistical entropy of the universe (or environment) in a non-recoverable way; formally, entropy production ΔS_env ≥ 0, with equality only for ideal reversible processes.

### Formal connection: Landauer's formulation
- Landauer's claim: Any physical implementation of a logically irreversible operation that maps multiple logical states into one must compress the space of physical microstates representing those logical states and, by conservation of phase-space volume under reversible microdynamics (Liouville/unitarity), this compression requires transferring entropy to the environment as heat.
- Quantitative statement (canonical form):
  - Erasure (resetting one bit to a standard state) implies a minimum dissipation:
    - ΔQ_min ≥ k T ln 2
  - In entropy terms:
    - ΔS_env ≥ k ln 2 (for erasing 1 bit at temperature T, converted to heat ΔQ = T ΔS_env)
- Underlying model: Szilard-type one-particle-in-a-box analysis yields work extracted or required equal to kT ln 2 per bit for partition insertion/expansion processes; the same model underpins the bound for erasure.

Code block (logical map + Landauer bound):
```
# Logical reset (irreversible)
f(0) = 0
f(1) = 0

# Landauer bound for deterministic reset of one bit:
ΔQ_min = k * T * ln(2)
```

### Statistical-mechanical justification (phase-space perspective)
- Hamiltonian (unitary) dynamics conserve phase-space volume (Liouville's theorem). A many-to-one logical map implemented physically must move an extended set of microstates corresponding to different inputs into a smaller region representing the single output macrostate.
- Because Hamiltonian evolution alone cannot decrease phase-space volume, the physical implementation must couple to an environment (bath) to expand the joint system+environment volume while compressing the system's marginal. That coupling typically produces heat and increases environmental entropy.
- Entropy notions:
  - Boltzmann entropy: S_B = k ln W — depends on macrostate volume W in phase space.
  - Gibbs entropy: S_G = −k ∫ p ln p dx — depends on probability distribution over microstates.
  - Von Neumann entropy in quantum systems is the analogous measure for density matrices; unitary evolution preserves it.

### Important distinctions and caveats
- Erasure versus destruction: "Destroying" information by randomization (e.g., allow thermalization and forget correlations) is not the same as deterministic reset. Randomization can increase system entropy without work cost, whereas deterministic reset to a known state requires an entropy export to the environment.
- Logical irreversibility ≠ inevitable dissipation:
  - A logically irreversible abstract operation need not force dissipation if implemented as part of a larger logically reversible embedding (Bennett's reversible computation): you can compute reversibly by preserving inputs or storing sufficient ancilla so that the global map is bijective, then uncompute garbage.
  - However, eventually some bits (garbage, ancilla) must be returned to a standard state to reuse memory; that deterministic erasure will incur the Landauer cost unless avoided by other means (e.g., recycling information or using extremely cold reservoirs).
- Measurement and reversibility:
  - Earlier claims (Brillouin, von Neumann) held that measurement must dissipate kT ln2 per bit; Landauer and Bennett showed that measurement, if physically implemented reversibly (e.g., unitary coupling that correlates system and memory), need not produce that minimal dissipation — the entropy cost lies in the eventual erasure of the measurement record if it is deterministically reset.
- Quantum considerations:
  - Unitary evolution preserves von Neumann entropy; projective measurement (collapse) can increase entropy (for ensembles). Quantum Szilard analyses and quantum Maxwell demon literature consider whether decoherence or measurement-induced stochasticity is the source of entropy increase rather than logical irreversibility per se.
  - Doubly stochastic (non-unitary) transitions can increase state-space volume analogues but cannot decrease them.

### Prototypical models and thought experiments
- Szilard engine: single-particle box with insertion/removal of partition, measurement of particle side, and isothermal expansion — yields extractable work kT ln2 when one bit of information (which side) is used, illustrating the link between information and thermodynamic work.
- Reset (erasure) model: start with partitioned box encoding 0/1, remove partition and compress isothermally to one side — requires at least kT ln2 work dissipated as heat to the bath.
- Smoluchowski trapdoor: mechanical device showing how thermal fluctuations and internal dynamics of the device prevent perpetual violation; underlines importance of including the demon's memory/device degrees of freedom in entropy accounting.

### Theoretical refinements and bounds
- Penrose and statistical entropy: for macroscopically indeterministic processes, average Boltzmann entropy can decrease; introduce statistical entropy S_P = Σ_i p_i (S_Bi − k ln p_i) which is non-decreasing under appropriate conditions — clarifies how probability mixtures and coarse-graining matter.
- Clausius/Gibbs perspective: thermodynamic entropy S_Θ defined via reversible heats; statistical mechanical entropies connect to S_Θ when appropriate coarse-graining and equilibrium assumptions hold.
- Practical lower bounds vs achievable dissipation:
  - Landauer bound is a lower bound achievable only in the quasi-static, thermodynamically reversible limit (infinitely slow protocols).
  - Finite-time implementations incur additional dissipative overhead beyond kT ln2.

### Practical and engineering implications
- Reversible computing: designing logically reversible gates and reversible algorithms can, in principle, reduce the minimum heat generation per operation below that of irreversible counterparts; cost shifts to memory overhead and complexity to manage ancilla and uncomputations.
- Memory management: long-term memory reuse requires erasure or physical relocation; system-level thermodynamic costs arise when reclaiming memory deterministically.
- Low-power computing: as device energy scales approach kT per bit (thermal energy), Landauer considerations become practically significant; however, real devices typically dissipate many orders of magnitude more per logic operation than the Landauer limit due to switching losses, leakage, and non-idealities.

## See Also
- [[landauer-principle|Landauer's Principle (thermodynamic cost of information erasure)]] — Thermodynamic cost of information erasure central to irreversibility
- [[reversible-computation-and-bennett|Reversible Computation and Bennett's Exorcism]] — Bennett's reversible computation shows logical reversibility avoids dissipation
- [[maxwells-demon-and-szilard-engine|Maxwell's Demon, Szilard Engine, and Information-processing Resolutions]] — Informational thought experiments motivating thermodynamic irreversibility analyses
- [[stochastic-thermodynamics-and-fluctuation-theorems|Stochastic Thermodynamics and Fluctuation Theorems in Information Processing]] — Trajectory-level thermodynamics refining bounds on work, heat, and entropy
- [[debates-and-criticism-of-landauer-and-demon-explanations|Philosophical and Technical Debates over Landauer's Principle and Demon Explanations]] — Philosophical and technical critiques of Landauer's principle and demon arguments
- [[shannon-vs-thermodynamic-entropy|Shannon Information versus Thermodynamic Entropy]] ([Shannon Information versus Thermodynamic Entropy](shannon-vs-thermodynamic-entropy.md)) — auto-added back-link

## Sources

- [sep-information-entropy](../../raw/articles/2026-05-13-sep-information-entropy.md) — background on Szilard, Landauer, Maxwell's demon, and entropy distinctions.

## Key Points

- Logical irreversibility is a property of the mapping (many-to-one); physical irreversibility is entropy increase in physical implementation.
- Landauer's principle: deterministic erasure of one bit has a minimum thermodynamic cost ΔQ ≥ k T ln 2 (achieved only quasi-statically).
- Logical reversibility allows, in principle, thermodynamically reversible implementations, but managing garbage/ancilla and reusing memory usually forces some erasure cost.
- Phase-space conservation (Liouville/unitarity) requires entropy export to an environment when compressing system microstates, grounding the Landauer bound.
- Distinguish deterministic reset from mere information destruction by randomization — only the former is constrained by Landauer's kT ln2 bound.
