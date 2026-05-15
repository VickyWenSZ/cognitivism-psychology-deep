---
title: "Metacognitive accounts of autonoesis"
slug: metacognitive-accounts-of-autonoesis
category: concept
aliases: ["autonoesis as metamemory", "autonoetic metacognition"]
sources:
  - raw/articles/2026-05-13-sep-memory.md
confidence: medium
created: 2026-05-13
updated: 2026-05-13
summary: "Metacognitive accounts of autonoesis explain the phenomenology of episodic remembering as the output of higher-order monitoring processes that evaluate first-order memory representations, generating the subjective feeling of pastness and mental time travel."
tags: [metacognition, autonoesis, episodic-memory, feeling-of-knowing, source-monitoring]
---

# Metacognitive accounts of autonoesis

> Metacognitive accounts of autonoesis explain the phenomenology of episodic remembering—autonoetic consciousness or the sense of mentally re‑experiencing the past—as arising from higher‑order monitoring and evaluation processes (metamemory) applied to first‑order memory representations. They treat the feeling of pastness, source/reality attributions, and episodic feeling-of-knowing as metacognitive outputs that integrate signals (trace strength, context cues, processing fluency) and thereby generate the subjective experience of "mental time travel." These accounts contrast with views that locate autonoesis in first‑order content or in intrinsic phenomenology and have specific empirical, developmental, and neural predictions.

## Body

### Concept and scope
- Autonoesis: Tulving's term for the conscious subjective reexperience of personal past events—"self in subjective time" or mental time travel to past episodes.
- Metacognitive accounts: propose autonoesis is not a primitive first‑order property of memory traces but an emergent product of metacognitive processes (monitoring, control, attribution) that evaluate first‑order representations and produce higher‑order content (e.g., "this representation originates in my past experience").
- Targets: explains episodic feeling-of-knowing (Dokic), feelings of pastness/familiarity, source monitoring judgments, remember/know phenomenology, and the distinction between remembering and imagining.

### Core components (process architecture)
1. First‑order memory retrieval (Type‑1)
   - Recover contextualized content: perceptual fragments, spatial/temporal tags, associated semantic information.
   - Generate objective signals: memory strength, contextual congruence, retrieval latency, sensory detail.
2. Metacognitive monitoring (Type‑2)
   - Aggregate signals (strength, fluency, contextual fit) into diagnostic variables.
   - Compute confidence, source attribution, and a "pastness" score.
3. Metacognitive interpretation/control
   - Produce higher‑order representations (HO) that ascribe origin (past vs. imagined), self‑relation (experienced-by-me), and temporal location.
   - Guide attentional allocation, reporting (verbal report, remember/know), and behavioral decisions (testimony, planning).
- Output of these Type‑2 processes is the phenomenology labelled autonoesis: a felt sense of re‑experiencing or mental time travel.

### Mechanistic cues and computations
- Evidence sources (non‑exhaustive):
  - Trace strength / retrieval fluency (faster, more fluent retrieval → stronger feeling-of-pastness).
  - Availability of perceptual/episodic detail (sensory vividness, multimodal congruence).
  - Contextual consistency (what‑where‑when coherence).
  - Source diagnostic cues (internal vs. external origin).
  - Metacognitive priors / beliefs about memory reliability.
- Integration:
  - Weighted combination or Bayesian integration of cue evidence produces metacognitive posterior over "did I experience X?"
  - The posterior threshold crossing yields an autonoetic judgment and the accompanying feeling.
- Neurocomputational correlates:
  - First‑order signals: hippocampus and medial temporal lobe supporting pattern completion and contextual reinstatement.
  - Metacognitive evaluation: lateral and medial prefrontal cortex (right PFC implicated in source monitoring and reality monitoring), anterior cingulate for conflict/error signals, and angular gyrus for subjective vividness/integration.

### Formal/computational framing (sketch)
- Two‑level signal detection / Bayesian model:
  - Type‑1: P(signal | event) produces memory evidence e.
  - Type‑2: P(experiential_origin = past | e, cues, priors) = σ( w1*strength + w2*context_fit + w3*fluency + ... ).
  - If P(...) > θ → autonoetic output = true; phenomenology gradable by magnitude of posterior.
- Pseudocode (conceptual)
```
# Type-1 retrieval
evidence = retrieve(memory_cue)
strength = compute_strength(evidence)
context_fit = assess_context(evidence, current_context)
fluency = measure_retrieval_fluency(evidence)

# Type-2 metacognition
pastness_score = w1*strength + w2*context_fit + w3*fluency + bias
p_past = sigmoid(pastness_score)

if p_past > threshold:
    autonoesis = generate_higher_order_representation(evidence, p_past)
else:
    autonoesis = none_or_weak
```

### Empirical predictions and evidence
- Predictions unique or emphasized by metacognitive accounts:
  - Manipulating metacognitive cues (fluency, beliefs, expectation) should modulate autonoetic reports without necessarily changing first‑order content.
  - Neural dissociation: impair metacognitive circuitry (PFC) and autonoetic reports decline even if hippocampal pattern completion remains intact.
  - Developmental trajectory: metacognitive maturation (PFC development) predicts emergence of robust autonoesis in children even when first‑order memory exists earlier.
  - Animal research: episodic‑like behavior (what/where/when) can be present absent autonoesis if metacognitive capacities are lacking.
- Supporting empirical findings (summarized from literature and SEP synthesis):
  - Remember/know and feeling‑of‑knowing judgments correlate with PFC activation; damage to frontal regions impairs source attributions and subjective temporal judgments.
  - Manipulations of processing fluency alter subjective feelings of remembering vs. knowing.
  - Cases of preserved objective episodic content but reduced subjective reliving (e.g., some hippocampal or default network disruptions) support separability.

### Relations to other theoretical approaches
- Vs. first‑order content accounts:
  - First‑order accounts locate autonoesis in the content of memory itself (e.g., richly contextualized what‑where‑when traces). Metacognitive accounts instead place autonoesis in higher‑order evaluations of those contents.
- Vs. second‑order content approaches:
  - Both assign a self‑referential component to episodicity, but metacognitive accounts emphasize monitoring/control operations and their outputs as mechanistic generators of autonoesis; second‑order content accounts may treat self‑representations as part of memory content rather than as an evaluative monitoring product.
- Vs. phenomenological essentialism:
  - Metacognitive accounts can accommodate phenomonology but explain it as interpretative output, allowing for cases where phenomenology is diminished despite preserved content or vice versa.
- Functional alignments:
  - Metacognitive accounts link autonoesis to adaptive functions (assessment of testimonial reliability, planning, counterfactual reasoning) by making episodic experience available for higher‑level cognition.

### Advantages and explanatory scope
- Explains dissociations between objective memory performance and subjective reliving.
- Accounts for developmental and cross‑species differences in episodic experience.
- Provides tractable experimental manipulations (fluency, beliefs, PFC perturbation).
- Integrates with computational metacognition frameworks (type‑1/2 signal detection, Bayesian metacognitive inference).

### Criticisms and open problems
- Circularity concern: if autonoesis is defined by metacognitive report, explaining it by metacognition may be tautological; proponents must specify mechanistic content‑independent markers of autonoesis.
- Demands on cognitive architecture: requires organisms to possess sophisticated metacognitive machinery; exact minimal requirements remain debated.
- Phenomenal adequacy: some argue purely metacognitive outputs cannot fully capture the rich re‑experiential phenomenology reported in autonoetic memory.
- Empirical challenges: teasing apart first‑order and second‑order contributions in neuroimaging and lesion studies is methodologically hard.
- Specification of weights/priors: models must account for how cues are weighted and how priors (beliefs about memory reliability) develop and vary.

## See Also
- [[autonoetic-consciousness|Autonoetic consciousness]] — Core concept: subjective reliving in episodic memory
- [[preservationism-vs-generationism|Preservationism versus generationism in theories of memory]] — Contrasts trace-based and constructive theories of episodic remembering
- [[simulation-theory-of-memory|Simulation theory of remembering]] — Constructive simulation alternative to causal and metacognitive accounts
- [[causal-theory-of-memory|Causal theory of memory]] — Preservationist alternative identifying remembering with causal connections
- [[source-and-process-monitoring|Source monitoring and process monitoring]] — Metacognitive monitoring processes implicated in autonoetic judgments and errors
- [[episodic-feeling-of-knowing|Episodic feeling of knowing]] ([Episodic feeling of knowing](episodic-feeling-of-knowing.md)) — auto-added back-link
- [[noetic-and-anoetic-consciousness|Noetic and anoetic consciousness]] ([Noetic and anoetic consciousness](noetic-and-anoetic-consciousness.md)) — auto-added back-link

## Sources

- [sep-memory](../../raw/articles/2026-05-13-sep-memory.md) — background on episodic memory, autonoesis, phenomenology, and metacognitive proposals.

## Key Points

- Metacognitive accounts treat autonoesis as an emergent higher‑order output: feelings of pastness arise from monitoring and interpreting first‑order memory signals.
- Mechanisms integrate cues (strength, fluency, context, source diagnostics) via PFC‑mediated metacognitive computations that yield episodic phenomenology and reportability.
- The framework explains dissociations (objective memory vs. subjective reliving), predicts developmental and neural dissociations, but faces challenges about circularity and fully capturing re‑experiential phenomenology.
