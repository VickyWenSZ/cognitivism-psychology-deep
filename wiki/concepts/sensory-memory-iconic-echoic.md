---
title: "Sensory Memory: Iconic and Echoic Stores and the Partial\u2011Report Paradigm"
slug: sensory-memory-iconic-echoic
category: concept
aliases: ["iconic memory", "echoic memory", "sensory registers"]
sources:
  - raw/articles/2026-05-13-sep-memory.md
confidence: high
created: 2026-05-13
updated: 2026-05-13
summary: "Sensory memory denotes modality-specific ultra-short-duration buffers that retain high-fidelity sensory information after stimulus offset, with iconic and echoic stores characterised by rapid decay and the classic partial-report paradigm."
tags: [sensory-memory, iconic-memory, echoic-memory, partial-report, sperling]
---

# Sensory Memory: Iconic and Echoic Stores and the Partial‑Report Paradigm

> Sensory memory denotes modality-specific, ultra-short-duration buffers (sensory registers) that retain high-fidelity sensory information for a brief time after stimulus offset. Iconic (visual) and echoic (auditory) stores differ primarily in temporal persistence and functional constraints; the partial-report paradigm is the classic experimental method that revealed a high-capacity but rapidly decaying iconic store. Sensory memory is functionally positioned as the input buffer into short-term/working memory and is characterized experimentally by masking, rapid decay, and dependence on attention for transfer to longer-lasting stores.

## Body

### Definition and role
- Sensory memory (also: sensory register, ultra short-term memory in the Atkinson & Shiffrin multi-store model) is a modality-specific memory stage that:
  - Encodes raw sensory information with near-veridical fidelity,
  - Retains that information for a very brief time (milliseconds to a few seconds),
  - Supplies transient information to short-term/working memory processes where consolidation or conscious access occurs.
- Functionally, sensory memory:
  - Preserves spatiotemporal detail long enough for feature extraction and early perceptual processes,
  - Supports temporal integration (e.g., linking successive auditory events),
  - Acts as the substrate for selective attention to sample information for further processing.

### Iconic vs. Echoic — core differences
- Iconic memory (visual):
  - Typical signature: very high instantaneous capacity for visual arrays but extremely fast decay.
  - Empirical estimates: whole-report performance typically ~3–5 items for briefly presented arrays; partial-report methods show evidence for much larger momentary availability (estimates often cited in the ~9–12 items range for small arrays); decay time constant on the order of 100–500 ms (dependent on task and stimulus).
  - Vulnerable to visual masking (forward/backward masks erase the iconic trace).
- Echoic memory (auditory):
  - Longer persistence than iconic memory; retains information for seconds rather than milliseconds.
  - Functionally supports temporal sequencing and comprehension (e.g., speech requires integration across hundreds of milliseconds to seconds).
  - Typical persistence estimates: ~1–4 seconds depending on stimulus complexity and measurement method.
- Shared properties:
  - Modality-specific neural substrates (early sensory cortices and thalamocortical circuits).
  - Rapid decay without rehearsal or attention-driven transfer.
  - High-fidelity sensory detail initially preserved.

### Empirical demonstration: the partial-report paradigm (conceptual outline)
- Purpose: distinguish between apparent limited immediate report and the true instantaneous availability of sensory information.
- Typical experimental procedure (visual iconic case, Sperling-style):
  1. Display a brief matrix of items (e.g., 3×3 letters) for a very short duration (e.g., 50 ms).
  2. After display offset, present a cue (auditory tone or visual marker) indicating which row (or spatial subset) the participant should report.
  3. Vary the cue delay relative to display offset.
- Key empirical findings:
  - Whole-report (no cue): participants typically report only a few items (~3–5), limited by report processes and rapid decay.
  - Immediate partial-report (cue immediately after offset): participants can accurately report most items from the cued subset, implying that many items were briefly available.
  - Performance declines as cue delay increases; the rate of decline estimates the decay time of iconic memory.
  - Conclusion: sensory store capacity is large at the instant of offset but information decays before full report can be articulated.
- Interpretational consequences:
  - Demonstrates dissociation between availability of sensory information and ability to report it.
  - Provides operational measures: initial capacity (via immediate partial-report) and temporal persistence (via cue-delay functions).

### Quantitative/operational models
- Exponential decay model (simplified):
  - Memory strength S(t) = S0 * exp(-t/τ)
    - S0 = initial strength (reflects instantaneous availability),
    - τ = time constant (iconic τ ≪ echoic τ).
- Example approximate parameters (task-dependent, order-of-magnitude):
  - Iconic: τ ≈ 0.1–0.5 s
  - Echoic: τ ≈ 1–4 s
- Pseudocode (conceptual simulation of partial-report availability):
  ```python
  # params
  S0 = 1.0            # initial strength
  tau = 0.2           # iconic time constant (s)
  cue_delay = 0.15    # seconds after offset
  threshold = 0.3     # minimal strength for report

  S_at_cue = S0 * exp(-cue_delay / tau)
  reportable = S_at_cue >= threshold
  ```
  - Varying cue_delay and tau reproduces the decline in reportable items in real partial-report experiments.

### Mechanisms and neural correlates (summary)
- Sensory memory is associated with transient sustained activation in early sensory cortices and short-lived synaptic or neural population states that outlast the stimulus.
- Mechanistic hypotheses:
  - Passive persistence of sensory-evoked activity (sensory persistence).
  - Short-term synaptic facilitation or reverberant local circuits in sensory cortex.
- Interaction with attention:
  - Attention selects a subset of the sensory trace for transfer to working memory; without selection, trace decays.
  - Masking interrupts sensory persistence and prevents transfer.

### Relationship to models of memory (from the SEP multi-store perspective)
- Atkinson & Shiffrin multi-store model:
  - Sensory (ultra short-term) memory is the first stage that feeds short-term memory.
  - The SEP source emphasizes this multi-store taxonomy and explicitly names ultra short-term memory as “persistence of modality-specific sensory information for periods of less than one second.”
- Modern refinements:
  - Sensory memory is generally accepted as modality-specific and extremely short-lived, but debate continues about whether it is a distinct "store" or a transient state of the sensory system.
  - Integration into working memory models emphasizes dynamic gating by attention rather than strict buffer readout.

### Experimental caveats and open questions
- Capacity estimates depend on stimulus density, duration, and analysis method; "high capacity" in partial-report does not mean unlimited capacity.
- Iconic persistence interacts with visual persistence phenomena (e.g., motion perception, masking), complicating interpretation.
- The boundary between sensory memory and early perceptual processing is blurred—some critics argue sensory memory is not a separate memory system but a byproduct of perceptual persistence.
- Neural-level mechanisms are not definitively established; multiple mechanisms (electrophysiological persistence, synaptic traces, recurrent processing) may coexist.

## See Also
- [[atkinson-shiffrin-multi-store-model|Atkinson–Shiffrin Multi‑Store Model (Modal Model)]] — Sensory stores feed briefly into short‑term and long‑term memory
- [[baddeley-1974-working-memory-model|Baddeley & Hitch Working Memory Model (1974)]] — Sensory input provides perceptual buffer to working memory
- [[broadbent-1958-filter-model|Donald Broadbent's Filter Model (1958)]] — Attention filter acts after initial sensory registration
- [[canonical-experiments-of-the-cognitive-revolution|Canonical Experiments and Paradigms of the Cognitive Revolution]] — Includes Sperling's partial‑report iconic memory experiments
- [[serial-position-effects-and-memory-span-paradigms|Serial‑Position Effects, Primacy/Recency, and Memory‑Span Paradigms]] — Partial‑report clarifies brief sensory contributions to recency
- [[cherry-1953-cocktail-party-problem|E. Colin Cherry and the Cocktail‑Party Problem (1953)]] ([E. Colin Cherry and the Cocktail‑Party Problem (1953)](cherry-1953-cocktail-party-problem.md)) — auto-added back-link
- [[forms-of-encoding-semantic-visual-auditory|Forms and Modalities of Encoding: Semantic, Visual, and Auditory]] ([Forms and Modalities of Encoding: Semantic, Visual, and Auditory](forms-of-encoding-semantic-visual-auditory.md)) — auto-added back-link
- [[priming-and-subliminal-perception|Priming and Subliminal Perception]] ([Priming and Subliminal Perception](priming-and-subliminal-perception.md)) — auto-added back-link

## Sources
- [sep-memory](../../raw/articles/2026-05-13-sep-memory.md) — overview of memory taxonomies and the Atkinson & Shiffrin multi-store model (ultra short-term/sensory memory).

## Key Points
- Sensory memory = modality-specific, high-fidelity, ultra-short-duration buffer that preserves sensory input briefly for downstream processing.
- Iconic (visual) store: very short persistence (tens to a few hundred milliseconds) with high instantaneous capacity; vulnerable to masking.
- Echoic (auditory) store: longer persistence (up to a few seconds), supports temporal integration required for sounds and speech.
- Partial-report paradigms (e.g., cued recall after brief arrays) provide critical evidence: large momentary availability combined with rapid decay.
- Sensory memory functions as the input stage feeding short-term/working memory; attention and masking determine what information is transferred before decay.
