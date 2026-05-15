---
title: 'Subsequent‑Memory Effect (Dm): Neural Predictors of Later Remembering'
slug: subsequent-memory-effect
category: concept
aliases:
- Dm effect
- subsequent memory paradigm
- encoding‑related activity predicting memory
sources:
- raw/articles/2026-05-13-wiki-en-encoding-memory.md
confidence: medium
created: 2026-05-13
updated: 2026-05-13
summary: The Subsequent-Memory Effect is the empirical pattern in which encoding-time
  neural activity reliably predicts whether an item will later be remembered versus
  forgotten, implicating medial temporal and prefrontal systems and underlying plasticity
  mechanisms.
tags:
- subsequent-memory-effect
- dm-effect
- encoding-specificity
- hippocampus
- neuroimaging
---

# Subsequent‑Memory Effect (Dm): Neural Predictors of Later Remembering

> The Subsequent‑Memory Effect (Dm) is an empirical phenomenon in human memory research: neural activity measured during encoding that reliably predicts whether an item will be later remembered versus forgotten. It is operationalized by the subsequent‑memory (or "Dm") contrast (encoding activity for later-remembered > later-forgotten items) and implicates medial temporal, prefrontal and modulatory systems, modulatory neurotransmitters, and synaptic plasticity mechanisms that support long‑term storage. Dm integrates cognitive factors (depth of processing, elaboration, organization, context) with specific neural and molecular processes (hippocampal LTP, NMDA-dependent plasticity, cholinergic modulation) to explain encoding success.

## Definition and operationalization
- Definition: Dm ("difference due to memory") denotes the pattern of brain activity during encoding that differentiates subsequently remembered items from subsequently forgotten ones.
- Typical operationalization:
  - Behavioral phase: subjects encode a series of items (words, faces, images) with intentional or incidental instructions.
  - Test phase: items are tested for later memory (recognition, recall).
  - Neural contrast: neural response at encoding is sorted by subsequent memory outcome and contrasted (remembered > forgotten).
- Modalities: fMRI (BOLD), PET (cerebral blood flow), EEG/MEG (event‑related potentials/time–frequency), and intracranial recordings.
- Temporal / spatial sensitivity:
  - EEG/MEG capture millisecond‑scale encoding signatures.
  - fMRI/PET capture slow metabolic correlates and regional localization (hippocampus, prefrontal cortex, temporal cortex, amygdala).

## Typical neural correlates
- Medial temporal lobe (MTL)
  - Hippocampus: robust Dm effects; rostral hippocampus shows encoding‑related activation (HIPER model: rostral encoding vs caudal retrieval).
  - Parahippocampal and perirhinal cortices: item/context representations contributing to later recall/recognition.
- Prefrontal cortex
  - Left inferior frontal gyrus (Brodmann areas 45, 46, 47 / LIPC): increased activation during semantic/deep encoding; correlates with organization and semantic processing.
  - Orbitofrontal cortex: implicated in initial encoding and stimulus value coding.
- Temporal and parietal cortices: modality‑specific sensory cortices and association areas engage depending on input type (visual, auditory, tactile).
- Amygdala: modulates Dm when stimuli are emotional or motivationally salient; interacts with hippocampus to enhance consolidation.
- Large-scale networks:
  - Task-positive network: externally oriented processing, often overlaps with encoding success and novelty detection.
  - Task-negative (default) network: overlap between encoding failure and retrieval success suggests competing internal/external processing modes.

## Molecular and synaptic mechanisms
- Long‑term potentiation (LTP): synaptic strengthening underlies conversion from short‑term to long‑term memory; Dm reflects engagement of pathways prone to LTP.
- NMDA receptors: requirement for coincidence detection (glutamate binding + postsynaptic depolarization) to trigger intracellular cascades enabling LTP.
- Neurotransmitters and modulators:
  - Glutamate/GABA: excitatory/inhibitory balance shapes encoding efficacy.
  - Acetylcholine: high wakeful ACh levels facilitate encoding; low ACh during SWS facilitates consolidation.
  - Norepinephrine/serotonin: implicated in encoding of emotionally salient information and attentional modulation.
- Intracellular cascades: phosphorylation/dephosphorylation, gene expression, new protein synthesis and synaptogenesis underpin long‑term stabilization of encoded traces.

## Cognitive moderators and encoding strategies
- Depth of processing: deeper (semantic/elaborative) processing produces larger Dm effects than shallow sensory processing.
- Elaborative vs maintenance rehearsal: elaborative/relational encoding increases Dm magnitude through richer associative networks.
- Semantic encoding: preferentially engages LIPC and supports long‑term retention; semantic processing reduces activation with repetition (process‑specific adaptation).
- Organizational strategies: hierarchy, chunking, imagery and mnemonics increase encoding success by creating retrieval paths and associative structure.
- Transfer‑appropriate processing: match between encoding and retrieval tasks increases retrieval success even when encoding task is nonsemantic (processing overlap matters).
- State/context dependency: internal state or environmental context at encoding becomes part of the memory trace; matching state at retrieval boosts recall (context reinstatement).
- Intention to learn: intention alone is not decisive; encoding depth and strategy determine Dm strength.

## Experimental considerations and analysis pipeline
- Experimental design:
  - Event‑related designs are preferred because they allow sorting individual encoding events by later memory outcome.
  - Ensure adequate trials per condition (remembered vs forgotten) for statistical power.
- fMRI analysis (typical pipeline):
  - Preprocess (motion correction, slice timing, normalization, smoothing).
  - Create first‑level GLM with separate regressors for encoding events later remembered and later forgotten; include motion and nuisance regressors.
  - Compute contrast: remembered > forgotten → Dm map.
  - Group level: random effects, cluster correction or voxelwise FDR.
- Example pseudo‑code for GLM specification:
  ```
  # Pseudocode (fMRI GLM)
  preprocess(subject)
  events_remembered = select_events(encoding_events, outcome='remembered')
  events_forgotten  = select_events(encoding_events, outcome='forgotten')
  design = GLM()
  design.add_regressor('remembered', events_remembered)
  design.add_regressor('forgotten', events_forgotten)
  design.add_nuisance_covariates(motion_params)
  fit = design.fit(subject.fmri_data)
  dm_contrast = fit.contrast('remembered','forgotten')
  group_test(dm_contrast)
  ```
- Interpretation caveats:
  - Dm is correlational: activation differences at encoding predict later memory but are not direct proof of causal storage mechanisms.
  - Encoding failure can reflect lack of attention, shallow processing, or insufficient synaptic tagging for consolidation.
  - Reverse inference (assigning cognitive process based solely on region activation) should be guarded.

## Clinical, developmental and aging findings
- Aging: older adults often show reduced hippocampal and cortical activation during encoding; encoding failure may account for some age-related memory decline.
- PTSD and emotional memory: altered glutamate/GABA and aminergic systems affect encoding of emotional episodic memories; amygdala–hippocampus interactions are crucial.
- Genetic influences: memory encoding capacity is polygenic; human variants in proteins implicated in synaptic plasticity correlate with individual differences in memory.

## Theoretical implications
- Integrates cognitive theories (depth of processing, transfer‑appropriate processing, encoding specificity) with neurobiological mechanisms (LTP, NMDA, neuromodulation).
- Positions encoding as an active selection and tagging process: not all perceived stimuli are encoded into stable long‑term representations; Dm identifies which encoding events receive the neural/biochemical support for consolidation.

## See Also

- [[encoding-memory|Encoding (memory)]] — Core cognitive and neural processes producing subsequent memory effects
- [[neural-mechanisms-of-encoding-hippocampus-and-ltp|Neural Mechanisms of Encoding: Hippocampus, Medial Temporal Lobe, and Synaptic Plasticity]] — Mechanistic basis (hippocampus, LTP) for Dm neural predictors
- [[elaborative-maintenance-rehearsal-and-chunking|Encoding Strategies: Elaborative Encoding, Maintenance Rehearsal, and Chunking]] — Encoding strategies that modulate subsequent-memory effects
- [[hippocampal-indexing-theory|Hippocampal Indexing Theory and Episodic Long‑Term Memory]] — Theory linking hippocampal indexing to successful episodic encoding
- [[levels-of-processing-framework|Levels of Processing Framework (Craik & Lockhart)]] — Encoding depth account influencing later memory success

## Sources
- [wiki-en-encoding-memory](../../raw/articles/2026-05-13-wiki-en-encoding-memory.md) — source for encoding mechanisms, brain regions, neurotransmitter and cognitive modulation contributions

## Key Points
- Dm (subsequent‑memory effect) = neural activity during encoding that predicts later remembering (remembered > forgotten contrast).
- Core loci: hippocampus/MTL (encoding-specific rostral hippocampal activation), left inferior PFC (semantic encoding), amygdala (emotional modulation).
- Molecular basis: NMDA‑dependent LTP, neurotransmitter modulation (ACh, glutamate, GABA, catecholamines) and synaptic protein synthesis underlie successful encoding.
- Cognitive strategies (deep/semantic processing, elaboration, organization, state/context matching) strongly modulate Dm magnitude.
- Dm is measured across modalities (fMRI, PET, EEG) using event‑related designs and analyzed with contrasts that separate encoding trials by later outcome; interpretations are correlational and must consider attention, strategy, and neural tagging processes.
