---
title: "Reversible Computation and Bennett's Exorcism"
slug: reversible-computation-and-bennett
category: concept
aliases: ["reversible computing", "Bennett reversible computation", "reversible Turing machines"]
sources:
  - raw/articles/2026-05-13-sep-information-entropy.md
confidence: high
created: 2026-05-13
updated: 2026-05-13
summary: "Reversible computation designs bijective logical maps that can in principle be implemented without phase-space compression, and Bennett's exorcism showed the Maxwell-demon thermodynamic cost can be relocated from measurement and computation to explicit erasure."
tags: [reversible-computation, bennett, landauer-principle, thermodynamics-of-computation, maxwells-demon]
---

# Reversible Computation and Bennett's Exorcism

> Reversible computation is the design and analysis of information-processing maps that are bijections on logical states so they can, in principle, be implemented without compressing physical state-space and therefore without mandatory heat dissipation. Bennett's "exorcism" (1973, 1982) showed that the thermodynamic cost attributed to measurement in Maxwell–Szilard type arguments can be avoided by making measurements and computation logically reversible; the unavoidable kT ln 2 cost arises only when information is irreversibly reset (erasure). Practically this requires extra memory (history) and additional time to uncompute garbage; thermodynamic cost can be relocated from computation to explicit erasure steps or avoided at the expense of space/time tradeoffs.

## Body

### Definitions and physical background
- Logical reversibility: a logical operation f : X → Y is reversible iff f is bijective; knowledge of the output uniquely determines the input.
  - Examples: NOT is reversible; AND is not.
- Physical reversibility: a physical process is (thermodynamically) reversible when it can be executed quasistatically so that entropy generation is arbitrarily small; in microscopically Hamiltonian/unitary models this corresponds to volume-preserving (Liouville) classical flows or unitary evolution.
- Landauer's principle (operational form): any physically realized logically irreversible operation that merges distinct logical states (e.g., reset/erase) must be accompanied by a minimal entropy increase in the environment of at least k log 2 per lost bit (commonly written kT ln 2 of heat when operating at temperature T), as illustrated by the Szilard engine model.
- Szilard engine / Maxwell demon context: Szilard mapped one bit of positional information about a single-molecule box to extract kT ln 2 work; Landauer located the compensating entropy cost in the reset (erasure) of the demon's memory rather than in measurement or manipulation per se.

### Bennett's argument ("exorcism")
- Core claim: Measurement and general computation need not be thermodynamically costly if implemented as logically reversible operations; the entropy bookkeeping that rescues the second law can be satisfied by locating irreversibility only in explicit erasure steps.
- Mechanism: implement computation reversibly by preserving enough information about intermediate states (a history or ancilla bits) so the forward computation is bijective; when one needs a compact output without garbage, copy the useful output reversibly, then reversibly invert (uncompute) the forward computation to return ancilla/history to their initial blank states, leaving only the copied output — no net logical irreversibility occurred.
- Consequence: the minimal kT ln 2 heat cost applies to the irreversible reset of memory (erasure) and not necessarily to the operations of measurement or logic that are made bijective.

### Reversible implementation pattern (Bennett's trick)
- Standard reversible simulation of an irreversible computation C that maps input x → output y in time T:
  1. Start with registers: Input |x>, ancilla initialized to |0^m>.
  2. Run reversible simulation of C forward, producing (x, y, g) where g is garbage (history) of size ≈ T.
  3. Copy y reversibly into a clean output register (this copy must be logically reversible; e.g., controlled-NOT/CNOT or classical reversible copy that preserves inputs).
  4. Run the reversible simulation of C backward (apply inverse), which maps (x, y, g) back to (x, 0^m), thereby erasing g without dissipation.
  5. Result: (x, 0^m, y_copy) — garbage removed, output retained, ancilla reset to blank.
- Pseudocode (conceptual):
  ```
  // Registers: input x, scratch g=0^m, out=0^k
  ForwardCompute(x, g)            // reversible simulation -> (x, y, g)
  ReversibleCopy(y -> out)        // copy y to out without erasing y
  InverseCompute(x, g)            // uncompute: (x, y, g) -> (x, 0^m)
  // Now out contains y; g reset; no irreversible erasure performed
  ```
- Resource cost: time ≈ 2T + (copy time), space ≈ T (to store history). The procedure trades additional time and space to avoid thermodynamic dissipation associated with erasure.

### Reversible gates and universal reversible computation
- Reversible classical gates:
  - Toffoli gate (CCNOT): universal for reversible classical computation (3-bit gate: controls two bits to flip target bit).
  - Fredkin gate: controlled-swap, also universal.
- These gates implement bijective Boolean maps, avoid logical compression, and can form reversible circuits that realize Bennett's forward/uncompute pattern.
- In the quantum setting, all quantum gates are unitary (hence reversible), but irreversible measurement collapses and decoherence reintroduce entropy considerations; Bennett's classical argument generalizes conceptually: reversible unitary computation doesn't force dissipation; measurement/erasure does.

### Entropy bookkeeping: Boltzmann, Gibbs, Liouville
- Liouville's theorem: Hamiltonian flows preserve phase-space volume — physical reversibility preserves microscopic state-space volume; therefore, a logically reversible map can in principle be embedded in a physical reversible dynamics without compressing phase-space and without requiring compensating environment entropy increases.
- Boltzmann entropy decreases are possible for individual microstates; statistical treatment and Gibbs entropy (distribution-based) are used for ensemble reasoning. Bennett's approach reconciles Maxwell/Szilard paradox by showing measurement need not cause entropy increase if it is implemented reversibly; the increase arises when logical many-to-one maps are enforced (erasure).
- Distinction between "erasure-by-destruction" (randomization) and "reset": randomizing a system (letting it thermalize) destroys information but does not correspond to the specific logical reset operation Landauer analyzed; Landauer's bound applies to deterministic reset to a known logical state.

### Practical and conceptual caveats
- Thermodynamic lower bounds are asymptotic and ideal: implementing logically reversible operations without dissipation requires arbitrarily slow quasistatic control and negligible coupling to noise; real devices have friction, leakage, and error-correction costs that can dominate.
- Reversible computation reduces fundamental minimal dissipation due to logical irreversibility but typically increases overheads: space (history), time (uncomputing), circuit complexity, and engineering complexity (precision, control).
- The debate: earlier authors (Brillouin, von Neumann) assigned measurement the thermodynamic cost; Bennett shifted the focus to erasure. Subsequent literature examines special cases (quantum measurements, physical models with noise, and finite-time thermodynamics) where additional costs may appear for measurement or fault-tolerance.

### Summary of algorithmic/thermodynamic mapping
- Logical irreversibility (many-to-one map) ↔ necessary phase-space compression ↔ minimal environmental entropy increase (k ln 2 per bit erased).
- Logical reversibility (one-to-one map) ↔ implementable by reversible dynamics ↔ no mandatory minimal entropy production for that map alone.
- Erasure (reset to a standard state) is the primitive operation that enforces logical irreversibility; Landauer's bound targets this primitive.

## See Also
- [[landauer-principle|Landauer's Principle (thermodynamic cost of information erasure)]] — Thermodynamic cost of erasure central to Bennett's argument
- [[logical-vs-physical-irreversibility|Logical versus Physical Irreversibility in Computation]] — Distinguishes logical and physical irreversibility, key to Bennett's exorcism
- [[maxwells-demon-and-szilard-engine|Maxwell's Demon, Szilard Engine, and Information-processing Resolutions]] — Contextual thought experiments Bennett resolves via reversible computation
- [[algorithmic-information-theory-and-thermodynamics|Algorithmic Information Theory and Thermodynamic Entropy]] — Links algorithmic complexity to thermodynamic entropy, informing reversibility
- [[debates-and-criticism-of-landauer-and-demon-explanations|Philosophical and Technical Debates over Landauer's Principle and Demon Explanations]] — Surveys technical and philosophical responses to Bennett's claims
- [[experimental-tests-of-landauer|Experimental Tests of Landauer's Bound]] ([Experimental Tests of Landauer's Bound](experimental-tests-of-landauer.md)) — auto-added back-link
- [[stochastic-thermodynamics-and-fluctuation-theorems|Stochastic Thermodynamics and Fluctuation Theorems in Information Processing]] ([Stochastic Thermodynamics and Fluctuation Theorems in Information Processing](stochastic-thermodynamics-and-fluctuation-theorems.md)) — auto-added back-link

## Sources

- [sep-information-entropy](../../raw/articles/2026-05-13-sep-information-entropy.md) — historical and conceptual account of Maxwell's demon, Szilard engine, Landauer's principle, and Bennett's reversible-computation arguments.

## Key Points

- Logical reversibility (bijective maps) allows, in principle, computation and measurement without mandatory heat dissipation; irreversibility (state merging) requires entropy export to environment.
- Bennett's exorcism: measurement can be performed reversibly; the thermodynamic cost appears when memory is irreversibly reset (erasure), quantified by Landauer's bound kT ln 2 per erased bit.
- Reversible simulation uses history storage and an uncompute step: compute → copy output → inverse compute to clear garbage; this trades space/time for avoiding erasure.
- Physical realization without dissipation requires quasistatic, low-noise control; practical devices face engineering costs (speed, error correction, friction) beyond Landauer's ideal bound.
