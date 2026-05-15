---
title: "Mnemicity"
slug: mnemicity
category: concept
aliases: ["criterion of mnemicity", "mnemic criterion"]
sources:
  - raw/articles/2026-05-13-sep-memory.md
confidence: high
created: 2026-05-13
updated: 2026-05-13
summary: "Mnemicity is the set of conditions that make a present episodic representation a memory rather than imagination, marking the epistemic, causal and phenomenological features that constitute remembering and that distinguish veridical recollection from confabulation."
tags: [mnemicity, episodic-memory, philosophy-of-memory, confabulation, memory-trace]
---

# Mnemicity

> Mnemicity is the set of conditions that make a present episodic representation a memory rather than a mere imagination or other form of representation: it marks the epistemic, causal, and phenomenological features that constitute remembering. Philosophical debate centers on which features are constitutive (causal continuity, epistemic status, autonoetic phenomenology, or simulation-generating mechanisms) and how to handle borderline cases (unsuccessful remembering, confabulation, episodic-like memory in nonhumans). Competing theories (empiricist, epistemic, causal, and simulation) trade off demands about traces, source-attribution, phenomenology, and mechanism to account for mnemicity and its failures.

## Definition and scope

- Technical locus: "mnemicity" refers to the criterion or set of criteria that distinguish episodic remembering from other representations of past events (notably episodic imagination, semantic recollection, and confabulation).
- Primary problem: specify conditions C such that for a subject S and episode E, S's current representation R is a memory of E iff C(S, R, E) holds.
- Core phenomena to be explained:
  - Successful remembering (veridical recollection with appropriate sense of pastness)
  - Unsuccessful remembering (false or distorted memories that nevertheless seem to be memories)
  - Mere imagining (vivid reconstructions lacking mnemicity)
  - Confabulation and source-monitoring errors (representations that bear hallmarks of memory but lack proper grounding)
  - Episodic-like memory (animal or developmental cases that meet behavioural criteria but lack human phenomenology)

## Conceptual ingredients frequently appealed to

- First-order content: information about what, where, and when of particular events (what-where-when criterion).
- Second-order content: self-reflexive content that represents the representational relation between the subject and the original episode (e.g., "I experienced E at t'").
- Phenomenology / autonoesis: a subjective feeling of re-experiencing or mentally travelling to the past; a sense of pastness.
- Causal continuity / memory trace: an appropriate causal link between the original experience and the present representation (often implemented via neurobiological or informational traces).
- Epistemic status: the idea that memory confers some epistemic standing (justified belief or knowledge) about the past.
- Generative/simulation mechanisms: the construction process that produces an episodic representation at retrieval time, which may or may not reproduce original content.

## Theories of mnemicity (formalized summaries)

1. Empiricist (trace-based) theory
   - Core claim: remembering consists in reactivating stored perceptual/experiential content (a trace) formed during the original experience.
   - Formal sketch:
     ```
     memory_empiricist(S, R, E) iff ∃T: trace(T) ∧ created_by(T, S, E) ∧ retrieved(T, R)
     ```
   - Pros: straightforward account of continuity and accuracy; aligns with many neuroscience models.
   - Cons: struggles with constructive memory phenomena (reconstructions that incorporate novel content) and with cases where phenomenology persists despite trace impairment.

2. Epistemic theory
   - Core claim: remembering is epistemically characterized; to remember is to possess knowledge or a justified true belief with a source grounded in a particular past experience.
   - Formal sketch:
     ```
     memory_epistemic(S, R, E) iff S has belief B about E, B is justified (or known), and justification traces to S's past experience of E
     ```
   - Pros: connects memory to epistemology and explains memory's justificatory role.
   - Cons: tensions with non-factive concepts of memory (people "remember" false events) and with phenomenological cases that lack clear justification.

3. Causal theory
   - Core claim: remembering requires an appropriate causal history connecting the present representation to the original event; the causal link can be instantiated by traces or by a sequence of preserved causal relations.
   - Variants: simple-trace causal accounts; sequence- or process-based causal accounts that analyze the necessary pattern of causal relations.
   - Formal sketch:
     ```
     memory_causal(S, R, E) iff ∃causal_path P from E to R such that P preserves enough information to ground R as representation of E
     ```
   - Pros: explains reliability and resists conflations with imagination; handles unsuccessful remembering via broke or misleading causal chains.
   - Cons: needs to specify what counts as "appropriate" causal preservation; some false memories challenge naive causal criteria.

4. Simulation (constructive) theory
   - Core claim: remembering is a kind of constructive simulation performed by episodic construction mechanisms; mnemicity is provided by the operation of these mechanisms rather than by strict trace reactivation or epistemic warrant.
   - Formal sketch:
     ```
     memory_simulation(S, R, E) iff R is produced by S's episodic construction mechanism M configured to reconstruct a past episode, and M's operation is appropriately connected to S's prior experiences
     ```
   - Pros: accommodates constructed/false memories, variability, and generative features of remembering documented empirically.
   - Cons: critics argue it risks collapsing memory into imagination unless constrained by additional criteria (e.g., causal links or source-attribution).

## Boundary conditions and problem cases

- Unsuccessful remembering: Subjects can count as remembering while representing false content; good theories explain how mnemicity can obtain without veridicality (e.g., by preserving causal link or by being produced by the episodic mechanism).
- Mere imagining: Vivid episodic imagination can resemble memory phenomenologically; theories must isolate what is lacking (absence of causal connection, absence of source-grasp, absence of autonoetic feeling).
- Confabulation: Behavioural and phenomenological memory markers without appropriate causal or epistemic grounding—important tests of criteria.
- Animals and children: First-order behavioural tests (what-where-when) can detect episodic-like memory; second-order or phenomenological criteria (autonoesis, self-reflexivity) often exclude nonhuman animals and prelinguistic children from being full episodic rememberers.
- External memory: Offloading content to external artifacts raises questions about extended mnemicity—do external records instantiate the causal/epistemic conditions for remembering?

## Empirical constraints

- Constructive memory research: shows remembering often reconstructs rather than faithfully reactivates—pressures on trace-based views.
- Phenomenological reports and neuropsychological dissociations: cases (e.g., preserved performance with altered phenomenology) challenge strong ties between autonoesis and mnemicity.
- Animal cognition studies: use what-where-when paradigms to operationalize episodic-like memory; this compels theories to distinguish behavioural markers from human phenomenology.

## Formal desiderata for a satisfactory account

- Discriminative power: must separate memory from imagination, semantic recollection, and confabulation.
- Empirical fit: compatible with neuroscience and psychology findings about memory construction, traces, and retrieval processes.
- Explanatory scope: handle successful/unseccessful remembering, source-monitoring failures, and developmental/nonhuman cases.
- Philosophical utility: support accounts of memory’s epistemic role (justification, knowledge), while not overcommitting to factivity if counterexamples persist.

## Practical consequences (epistemology & ethics)

- Epistemology: how mnemicity is defined bears on whether memories constitute basic sources of justification or knowledge and how defeaters (e.g., evidence of confabulation) undermine memory-based beliefs.
- Ethics: criteria of mnemicity affect debates about duties to remember (collective memory, mnemonic responsibility) and rights (e.g., right to be forgotten) because they determine when a record or recollection counts as a memory.

## See Also

- [[preservationism-vs-generationism|Preservationism versus generationism in theories of memory]] — Central debate framing mnemicity: preservation versus generation
- [[autonoetic-consciousness|Autonoetic consciousness]] — Relates to autonoesis, core to episodic mnemicity
- [[simulation-theory-of-memory|Simulation theory of remembering]] — Generationist alternative that challenges preservationist accounts
- [[causal-theory-of-memory|Causal theory of memory]] — Preservationist theory linking remembering to causal memory traces
- [[objects-of-memory-direct-vs-indirect-realism|Direct vs. indirect realism about the objects of memory]] — Addresses what memories are, relevant to mnemicity debates

## Sources

- [sep-memory](../../raw/articles/2026-05-13-sep-memory.md) — analytic overview of memory; sections on mnemicity, episodicity, and theories of remembering.

## Key Points

- Mnemicity designates the conditions that make an episodic representation a memory rather than an imagination; competing accounts emphasize causal continuity, epistemic grounding, phenomenology, or generative mechanisms.
- Causal/trace theories capture continuity and reliability; epistemic theories connect memory to justification; simulation theories accommodate constructive and false memories.
- A satisfactory account must discriminate memory from imagination and confabulation, align with empirical findings about constructive retrieval, and handle developmental and nonhuman cases.
