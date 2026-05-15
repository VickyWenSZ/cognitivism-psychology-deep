---
title: "Landauer's Principle (thermodynamic cost of information erasure)"
slug: landauer-principle
category: concept
aliases: ["Landauer limit", "Landauer bound", "Landauer's law"]
sources:
  - raw/articles/2026-05-13-sep-information-entropy.md
confidence: high
created: 2026-05-13
updated: 2026-05-13
summary: "Landauer's principle gives a model-independent lower bound (kT ln 2 per erased bit) on the heat that must be dumped into a thermal reservoir when information-bearing degrees of freedom are irreversibly erased, derived from unitary system-bath evolution and convexity."
tags: [landauer-principle, information-thermodynamics, erasure, entropy, philosophy-of-physics]
---

# Landauer's Principle (thermodynamic cost of information erasure)

> Landauer's principle gives a model-independent lower bound on the heat that must be dumped into a thermal reservoir when information-bearing degrees of freedom are irreversibly erased: at temperature T the minimal average heat per erased bit is kT ln 2 under the standard assumptions. The bound follows from unitary (Hamiltonian) evolution of system + heat bath, a canonical distribution for the bath and convexity (Jensen) applied to a path-dependent fluctuation functional; generalisations and critiques relax or attack those assumptions, leading to refined inequalities and contested low-temperature quantum exceptions.

## Body

### Statement and canonical derivation (concise)
- Consider a system S (logical states) coupled to a heat bath B at inverse temperature β = 1/(kT). Let the bath eigenenergies change from E_m to E_n during a process and let the system transition from logical input state i to output state f.
- Define the path-dependent functional
  ```text
  Γ(i,f,m,n) = ln p_i - ln p_f - β (E_n - E_m)
  ```
  where p_i and p_f are the occupation probabilities (prior to the operation) of the input state i and the final state f respectively.
- For any physically allowed unitary (or Hamiltonian) evolution of the combined system+ bath that is independent of the input logical state, one can show the exact identity
  ```text
  ⟨ e^{-Γ} ⟩ = 1
  ```
  where the expectation is over the stochastic ensemble of microscopic transitions consistent with the initial ensemble.
- By convexity/Jensen: since exp is convex,
  ```text
  1 = ⟨ e^{-Γ} ⟩ ≥ e^{-⟨Γ⟩}  ⇒  ⟨Γ⟩ ≥ 0.
  ```
- Substitute βQ = β(E_n - E_m) = ln p_i - ln p_f - Γ and take expectations:
  ```text
  β ⟨Q⟩ = ⟨ ln p_i - ln p_f ⟩ - ⟨Γ⟩  ≤  ⟨ ln p_i - ln p_f ⟩.
  ```
  Rearranging and converting the logarithm base yields the standard Landauer bound:
  ```text
  ⟨Q⟩ ≥ - k T ΔH · ln 2
  ```
  where
  ```text
  ΔH = Σ_i p_i log_2 p_i  -  Σ_f p_f log_2 p_f
  ```
  is the change in Shannon information (bits) of the system. For erasure to a definite output state from two equiprobable input states, ΔH = −1 and hence the familiar minimal average heat release is
  ```text
  ⟨Q⟩ ≥ k T ln 2.
  ```

### Key assumptions behind the derivation
- Bath initially in canonical (Gibbs) distribution at inverse temperature β.
- Combined dynamics of system+ bath is unitary and governed by a single Hamiltonian independent of the input logical state (no conditional Hamiltonians tailored to particular logical values).
- Interaction energy between system and bath can be neglected at the initial and final times (so bath energies E_m, E_n are well‑defined free-bath eigenenergies).
- Logical states are represented by physical states (microstates or macrostates) with well-defined occupation probabilities; Bayes/ensemble averaging over logical inputs is legitimate for the bound.
- Convexity/Jensen inequality is used to convert the exact exponential identity into an inequality for the mean.

### Equality conditions and generalisations
- Equality (saturation of the bound) requires Γ to be deterministic and zero almost surely across the ensemble — i.e., processes that map ensembles in a very constrained way can, in principle, reach the bound.
- Piechocinska (2000) provided a quantum version of the fluctuation functional argument for erasure (uses pure-state logical representations in quantum case and canonical bath).
- Maroney (2009) generalised the method to macrostates (logical states represented by ensembles with variable mean internal energies, entropies and temperatures) and to more general logical operations than simple reset. He showed a similar informational lower bound with explicit dependence on internal-energy and entropy differences.
- Turgut (2009), using Gibbs microcanonical considerations and building on Penrose, derived related but stronger constraints without explicit reliance on input-state probability distributions in some formulations.

### Phenomenological and operational arguments
- Groisman, Ladyman, Short & Presnell (2007) offered a phenomenological proof: adopt a modification of the second law that forbids cyclic processes whose sole result is to convert heat into work with strictly positive expectation; from that they deduce that logically irreversible operations must generate heat. Their approach avoids model-specific assumptions about reset devices (but assumes a form of the second law).
- Bennett's resolution of Maxwell's demon: logically reversible computation can avoid the erasure cost by avoiding accumulation of irreversibly discarded degrees of freedom; the thermodynamic cost appears only when memory is reset (erased) — consistent with Landauer's principle when the memory is treated as a physical system.

### Counter-arguments, qualifications and exceptions
- Gibbs vs Boltzmann entropy debate: Norton and Shenker object that using Gibbs entropies over probability distributions spanning macroscopically distinct, non-interaccessible regions is illegitimate for thermodynamic entropy. If logical-state regions are not interaccessible for single microstates, equating −Σ p log p with thermodynamic entropy can be challenged.
- Piechocinska-style proofs avoid directly identifying Gibbs entropy as thermodynamic entropy; their core assumptions are canonical bath distributions and input-independent unitary dynamics — Norton concedes these structural assumptions but challenges generality.
- Allahverdyan & Nieuwenhuizen (2001): low-temperature quantum-regime counterexample — if interaction energies between system and bath are comparable to kT (so cannot be neglected), the bath cannot be treated as an independent canonical reservoir; under these conditions they claim processes may achieve erasure with lower heat cost than kT ln 2. This identifies a regime where standard derivations break down.
- Non-Hamiltonian dynamics: Zhang & Zhang (1992) constructed mechanical demons with noninvariant phase volume (non-Hamiltonian flows), demonstrating that violations of the second law (and hence Landauer's bound) are possible when Hamiltonian/Liouville structure is abandoned.
- Quantum computing caveat: while classical reversible computing can in principle avoid erasure cost, the quantum analogue has further constraints. Some reversible techniques (e.g., Bennett's garbage-recycling) cannot be applied naively to arbitrary quantum operations due to no-cloning and linearity; this complicates proofs that quantum computations can saturate the analogous lower bounds. Additionally, low-temperature quantum exceptions (interaction energies, entanglement with bath) remain areas of active study.

### Role of quantum measurement, collapse and correlations
- Quantum measurement complicates the relation between information and thermodynamic entropy. A projective measurement increases the Gibbs–von Neumann entropy of the ensemble density matrix (unless the observable commutes with the pre-measurement state), but subensemble states corresponding to particular outcomes can have lower entropy.
- Zurek (1986) argued that coherence (superposition across logical regions) prevents extraction of work until a measurement collapses the state; post-extraction, the demon's memory is a statistical mixture and must be reset at thermodynamic cost, invoked via Landauer.
- Interpretational issues (collapse vs no-collapse interpretations) and whether the demon should be treated as a physical Hamiltonian system or an external agent affect how Landauer’s principle is applied conceptually.

### Practical and conceptual takeaways
- Landauer's bound is a lower bound on average heat dumped to a thermal reservoir for logically irreversible transformations of information-bearing degrees of freedom under the stated assumptions; it does not by itself specify the optimal protocol or timescale.
- The bound is robust within the standard canonical-bath + unitary dynamics framework but sensitive to violations of those assumptions (non-canonical baths, strong system-bath coupling at low T, non-Hamiltonian dynamics).
- Connections to Maxwell's demon and Szilard engine: consistent resolution requires treating information storage and erasure as physical processes; the thermodynamic bookkeeping must include the demon's memory.

## See Also
- [[algorithmic-information-theory-and-thermodynamics|Algorithmic Information Theory and Thermodynamic Entropy]] — Relates algorithmic complexity to thermodynamic entropy and Landauer's principle
- [[maxwells-demon-and-szilard_engine|Maxwell's Demon, Szilard Engine, and Information-processing Resolutions]] — Analyzes Maxwell's demon, Szilard engine, and Landauer-style resolutions
- [[stochastic-thermodynamics-and-fluctuation-theorems|Stochastic Thermodynamics and Fluctuation Theorems in Information Processing]] — Refines Landauer bounds using stochastic thermodynamics and fluctuation theorems
- [[experimental-tests-of-landauer|Experimental Tests of Landauer's Bound]] — Reports empirical tests and measurements of Landauer's bound
- [[shannon-vs-thermodynamic-entropy|Shannon Information versus Thermodynamic Entropy]] — Clarifies differences between Shannon information and thermodynamic entropy
- [[debates-and-criticism-of-landauer-and-demon-explanations|Philosophical and Technical Debates over Landauer's Principle and Demon Explanations]] ([Philosophical and Technical Debates over Landauer's Principle and Demon Explanations](debates-and-criticism-of-landauer-and-demon-explanations.md)) — auto-added back-link
- [[logical-vs-physical-irreversibility|Logical versus Physical Irreversibility in Computation]] ([Logical versus Physical Irreversibility in Computation](logical-vs-physical-irreversibility.md)) — auto-added back-link
- [[maxwells-demon-and-szilard-engine|Maxwell's Demon, Szilard Engine, and Information-processing Resolutions]] ([Maxwell's Demon, Szilard Engine, and Information-processing Resolutions](maxwells-demon-and-szilard-engine.md)) — auto-added back-link
- [[reversible-computation-and-bennett|Reversible Computation and Bennett's Exorcism]] ([Reversible Computation and Bennett's Exorcism](reversible-computation-and-bennett.md)) — auto-added back-link

## Sources

- [sep-information-entropy](../../raw/articles/2026-05-13-sep-information-entropy.md) — historical survey, proofs, generalisations and critiques of Landauer's principle; source of derivation and debates.

## Key Points

- Landauer's principle: erasing one bit in a canonical heat bath at temperature T requires at least kT ln 2 of average heat dissipation under standard assumptions.
- The bound follows from the exact identity ⟨e^{-Γ}⟩ = 1 and Jensen's inequality, with Γ = ln p_i − ln p_f − βΔE_bath.
- Core assumptions: canonical bath, unitary/Hamiltonian dynamics independent of input, negligible interaction energy at endpoints; relaxing them can invalidate the bound.
- Generalisations (Maroney, Turgut) extend the inequality to macrostates and differing thermodynamic parameters; counterexamples (Allahverdyan & Nieuwenhuizen, Zhang & Zhang) expose regimes where the bound may be violated.
- Conceptually central to resolving Maxwell's demon: information storage and erasure are physical and must be included in thermodynamic accounting.
