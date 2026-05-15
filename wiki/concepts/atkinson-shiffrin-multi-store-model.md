---
title: "Atkinson\u2013Shiffrin Multi\u2011Store Model (Modal Model)"
slug: atkinson-shiffrin-multi-store-model
category: concept
aliases: ["modal model", "multi\u2011store model", "Atkinson and Shiffrin model"]
sources:
  - raw/articles/2026-05-13-wiki-en-long-term-memory.md
confidence: high
created: 2026-05-13
updated: 2026-05-13
summary: "The Atkinson-Shiffrin modal model partitions memory into sensory, short-term and long-term stores linked by attention and rehearsal, predicting primacy/recency effects and motivating later working-memory and consolidation theories."
tags: [multi-store-model, short-term-memory, long-term-memory, rehearsal, modal-model]
---

# Atkinson–Shiffrin Multi‑Store Model (Modal Model)

> The Atkinson–Shiffrin modal (multi‑store) model is a three‑component architecture for human memory proposing distinct sensory, short‑term, and long‑term stores linked by transfer processes such as attention and rehearsal. It characterises stores by capacity, retention duration, and encoding format (sensory traces → limited-capacity buffer → large-capacity long-term store), predicts dissociable effects on recall (primacy/recency), and motivated subsequent work on working memory and consolidation mechanisms. The model is influential as a conceptual scaffold but has been refined and contested by unitary-memory alternatives and process-based accounts (e.g., Baddeley’s working memory, contextual‑retrieval models).

## Body

### Formal description (model components)
- Core claim: memory processing proceeds through three serial (but interacting) stores:
  - Sensory memory (SM)
    - Very large capacity for modality-specific input (e.g., iconic, echoic).
    - Extremely short retention (milliseconds to a few hundred ms).
    - Function: retain high-fidelity sensory trace long enough for selective attention.
  - Short‑term memory (STM) / buffer
    - Limited capacity (classical estimates ~4–7 chunks; modern estimates ~4).
    - Retention on the order of seconds (commonly cited 18–30 s without rehearsal).
    - Encoding: predominantly acoustic/phonological for verbal material; vulnerable to displacement.
    - Function: temporary storage, manipulation, and rehearsal; gateway to long‑term consolidation.
  - Long‑term memory (LTM)
    - Very large or effectively unlimited capacity; can persist from minutes to decades.
    - Encoding: primarily semantic (meaning-based) for declarative material.
    - Function: durable storage; retrieval requires reactivation into STM/working memory.

### Transfer mechanisms and dynamics
- Attention: selects items from SM into STM.
- Rehearsal (maintenance rehearsal): active repetition in STM increases probability of transfer to LTM (strengthening associations).
- Consolidation: post‑encoding processes (synaptic and systems consolidation) stabilize traces into LTM over minutes → hours → days.
- Displacement and decay: in STM new inputs can displace older items; passive decay reduces trace strength without rehearsal.

### Process schematic (pseudocode)
```
for each stimulus presented:
    sensory_trace = capture_sensory_input(stimulus)
    if attention_allocated(sensory_trace):
        stm_buffer.append(sensory_trace)
        while in_stm_buffer and rehearsal_on:
            strengthen(ltm_association(stimulus))
    if consolidation_window_open:
        synaptic_consolidation(ltm_association(stimulus))
```

### Empirical evidence supporting the model
- Double dissociation patterns:
  - Anterograde amnesia (e.g., patient HM): preserved short-term retention but impaired formation of new long-term memories → suggests functional separation between STM and LTM.
- Serial position effects:
  - Primacy: superior recall for early list items (attributed to increased rehearsal and transfer to LTM).
  - Recency: superior recall for last items (attributed to items remaining in STM).
- Selective manipulations:
  - Distractor/rehearsal disruption selectively impairs recency (STM-dependent) while leaving primacy (LTM-dependent) intact.
  - Semantic similarity effects influence early/list items (LTM encoding) but not immediate recency items (STM).

### Contradictory findings and competing models
- Unitary / activation models
  - Proposal: STM is temporary activation of LTM representations rather than a separate store; memory strengths vary continuously across timescales.
  - Empirical support: continuous recall probability versus latency curves without discontinuities (e.g., flat straight-line relations from 6s to 600s reported by Tarnow); contiguity effects that resemble immediate and delayed recall patterns.
- Continuous distractor / recency paradox
  - Bjork & Whitten (1974), Tzeng (1973) and related work: when distractor tasks are interleaved continually, recency effects sometimes persist — challenging a buffer-displacement account.
  - Adaptation hypotheses (Koppenaal & Glanzer) and counter‑evidence (Thapar & Greene) produced mixed results.
  - Contextual/distinctiveness accounts: recency emerges from similarity of processing context and distinctiveness of end items rather than buffer residency. When contexts match (distractors before/after each item) recency can be reinstated.

### Relation to Baddeley’s working memory and refinements
- Baddeley & Hitch (1974) proposed working memory as a multi-component system (central executive + phonological loop + visuo-spatial sketchpad; later episodic buffer) replacing the simple STM buffer with functionally specialised subsystems.
- Empirical and theoretical refinements: capacity constraints, modality-specific storage, and executive control processes provide more detailed mechanism accounts than the original modal model.

### Biological consolidation and encoding (bridging cognitive stores and neurobiology)
- Encoding specificity: LTM favors semantic encoding; visual information requires access to visual working memory before LTM encoding.
- Synaptic consolidation: minutes-to-hours process where synaptic changes (LTP) stabilize the engram; involves protein synthesis and structural synaptic changes (boutons, spines, PSD proteins).
- Molecular players:
  - NMDA receptor–dependent Ca2+ signaling triggers transcription/translation.
  - CREB: transcription factor implicated in consolidation.
  - PKMζ: implicated in maintenance of synaptic potentiation (inhibition can erase established LTM without affecting short-term memory).
  - BDNF: supports persistence of LTM.
  - Epigenetic changes: DNA methylation/demethylation patterns change after intense learning events, correlated with long-term storage redistribution (hippocampus → cortex).
- Systems consolidation and sleep:
  - Sleep (NREM spindles, slow oscillations) promotes hippocampo‑neocortical transfer and reactivation of declarative memories; sleep deprivation impairs consolidation.

### Applications and implications
- Educational practice: rehearsal, spaced repetition, and retrieval practice (testing effect) exploit STM→LTM transfer principles.
- Clinical neuropsychology: dissociations (anterograde amnesia, Alzheimer's) inform localization and process accounts (hippocampal dependence for declarative LTM).
- Computational modeling: modal model provides a simple architecture for modeling serial-position phenomena and rehearsal dynamics; modern models incorporate context drift and activation decay parameters.

### Limitations and unresolved issues
- Ambiguity of "store" ontology: whether stores are distinct physical subsystems or functional states of a unitary memory remains unresolved.
- Mechanistic underspecification: original model lacks explicit mechanisms for attention allocation, consolidation dynamics, and retrieval cues — later work supplies these.
- Mixed experimental evidence: continuous distractor paradigms, recency persistence, and latency–recall curves challenge strict dual‑store predictions.
- Neural mapping: coarse mapping of STM/LTM to brain structures (e.g., hippocampus for encoding; cortex for storage) is supported, but many-to-many mappings and network dynamics complicate simple localization.

## See Also
- [[sensory-memory-iconic-echoic|Sensory Memory: Iconic and Echoic Stores and the Partial‑Report Paradigm]] — Sensory store component; partial-report evidence supporting modal model
- [[short-term-memory-and-the-transition-to-working-memory|Short‑Term Memory and the Transition to Working Memory]] — Short‑term store and issues transitioning to working memory
- [[baddeley-1974-working-memory-model|Baddeley & Hitch Working Memory Model (1974)]] — Influential alternative to modal model, elaborates short-term processing subsystems
- [[serial-position-effects-and-memory-span-paradigms|Serial‑Position Effects, Primacy/Recency, and Memory‑Span Paradigms]] — Serial-position data motivating separate store interpretation
- [[miller-1956-magical-number-seven|Miller (1956): The Magical Number Seven, Plus or Minus Two]] — Classic capacity limit findings for short-term store
- [[levels-of-processing-framework|Levels of Processing Framework (Craik & Lockhart)]] ([Levels of Processing Framework (Craik & Lockhart)](levels-of-processing-framework.md)) — auto-added back-link
- [[sternberg-memory-scan-model|Sternberg's Memory‑Scan Model (Serial Exhaustive Search)]] ([Sternberg's Memory‑Scan Model (Serial Exhaustive Search)](sternberg-memory-scan-model.md)) — auto-added back-link
- [[unitary-model-of-memory|Unitary Model of Memory (activated long‑term representations)]] ([Unitary Model of Memory (activated long‑term representations)](unitary-model-of-memory.md)) — auto-added back-link

## Sources

- [wiki-en-long-term-memory](../../raw/articles/2026-05-13-wiki-en-long-term-memory.md) — history, model description, empirical findings, and consolidation biology

## Key Points

- The Atkinson–Shiffrin modal model posits three linked stores (sensory → short‑term → long‑term) differentiated by capacity, duration, and encoding.
- Rehearsal and attention mediate transfer from STM to LTM; serial position (primacy/recency) effects historically supported the model.
- Contradictory experimental results spawned alternatives (unitary/activation models) and process‑based accounts (contextual retrieval, Baddeley’s working memory).
- Biological consolidation (LTP, CREB, PKMζ, BDNF, epigenetic changes) underlies the transition from short‑lived traces to durable LTM.
- The model is a foundational conceptual scaffold but requires mechanistic refinements to accommodate continuous dynamics and neural data.
