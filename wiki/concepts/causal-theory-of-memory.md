---
title: Causal theory of memory
slug: causal-theory-of-memory
category: concept
aliases:
- causal account of remembering
- Martin & Deutscher causal approach
sources:
- raw/articles/2026-05-13-sep-memory.md
confidence: high
created: 2026-05-13
updated: 2026-05-13
summary: Identifies remembering with an appropriate causal connection (often mediated
  by a trace or representational sequence) to an earlier experience; contemporary
  work emphasises variants, empirical challenges (reconstructive processes, reconsolidation),
  links to episodicity and phenomenology, and whether multiple theories are needed
  across memory kinds.
tags:
- memory-attribution
- episodic-memory
- causal-theory
- traces
- philosophy-of-mind
---

# Causal theory of memory

> The causal theory of memory identifies remembering with the existence of an appropriate causal connection between a past experience (or its encoding) and a current memory representation; typically this connection is mediated by a persistent physical or representational trace and must be the right (non-deviant) kind of causal history that preserves the content of the original episode. The theory is intended as a metaphysical/constitutive account that distinguishes remembering from mere belief, testimony, or imagination by appeal to causal continuity, and it has spawned variants (trace-based, causal-chain, sequence-analysis) and many objections centered on deviant causation, reconstructive memory, and phenomenology. The theory plays a central role in contemporary debates about episodicity, mnemicity, and the ontology of memory traces.

## Body

### Core idea (informal)
- Remembering an episode E consists in now bearing a representation R whose content derives from an earlier perception/experience/encoding of E by virtue of an appropriate causal link running from that earlier episode to the present representation.
- The causal link is typically instantiated by a memory trace (physical/structural change in the brain or an enduring representational state) or by a causal chain of internal states preserving the relevant content over time.
- The causal theory aims to answer: what metaphysically distinguishes remembering from (i) merely true belief about the past (e.g., via testimony or inference) and (ii) imagining or confabulation? Its answer: the presence of the right causal connection to the original episode.
- Context from the Stanford Encyclopedia of Philosophy: contemporary debate situates causal theorising within an interdisciplinary landscape (philosophy, cognitive psychology, neuroscience). Much recent work focuses on episodic remembering (what-where-when, autonoesis) and on whether a single theory of remembering can cover the plurality of memory kinds distinguished in cognitive science (declarative vs nondeclarative, episodic vs semantic).

### Standard conditions (typical formulations)
Most causal-theoretic formulations combine conditions of content correctness with causal-history requirements. A canonical schema:

- Correctness condition: The present memory representation R represents that p (or represents the original event E).
- Causal connection condition: There exists an earlier event/state S (the original experience/encoding of E) and a causal history H such that S caused (directly or via intermediary traces) R.
- Appropriateness/non-deviant condition: H is the right kind of causal history (non-deviant, content-preserving, not involving epistemically deviant routes like lucky guess or testimony that accidentally duplicates the prior content).
- Temporal condition: S precedes R in the subject’s past; the causal link explains how information about S is retained to ground R.

These are often summarized in one-line proposals: "S remembers that p iff S presently has a state representing p that is causally sustained by a memory trace produced in an earlier experience of p."

SEP emphasises that these conditions have to be read in light of the multiplicity of memory kinds: causal conditions may be more or less appropriate depending on whether we are treating episodic, semantic, or nondeclarative forms of memory.

### Formal-style specification (illustrative)
```
Let E be an earlier episode, T a putative memory-trace produced by E,
and M_t the subject's representational state at time t.

S remembers E at t  iff
  (1) content(M_t) = content(E)   // representational correctness
  (2) ∃T such that T was produced by E and T causally mediates between E and M_t
  (3) the causal route E → ... → T → ... → M_t is non-deviant (preserves causal role)
```
This is an abstract template; different authors refine (2)–(3) to require specific kinds of structures (neural engrams, preserved token-identity, sequence of intermediate representations).

### Variants and developments
- Trace-based causal theory: Emphasizes a persisting physical trace (engrams, distributed patterns) produced by the original encoding which later reactivates the memory state. Common in philosophy that seeks alignment with neuroscience.
- Causal-chain / sequence analysis (e.g., Cheng & Werning variant): Frames remembering as a sequence of representational steps that link the original episode to current retrieval; emphasizes continuity of representations rather than a single static trace.
- Minimal causal theory: Requires only some causal dependence of present content on past event (weaker), risk of over-inclusiveness.
- Strengthened (non-deviant) causal theory: Adds robust constraints on the causal route to exclude epistemically deviant cases and lucky true beliefs.
- SEP note: the literature increasingly treats remembering as potentially a family of related phenomena rather than a single uniform natural kind. Cheng & Werning's sequence analysis is presented in SEP as one promising route for capturing episodicity while accommodating empirical details about distributed and dynamic memory systems.

### The role of memory traces
- Memory traces are the canonical mediators in most causal theories. Philosophers use the term to denote any lasting physical or structural modification (not necessarily a localized engram) that preserves information from the original episode.
- Debates:
  - Existence: Are traces required, and if so, what are their metaphysical/functional properties?
  - Role: Are traces mere causal anchors or constitutive of the memory representation?
  - Empirical fit: Reconsolidation, distributed coding, and constructive processes complicate naive trace pictures.
- SEP elaboration: The SEP entry separates two issues—whether there exist traces (ontological/empirical question) and what role traces play in the explanation of remembering (constitutive vs causal). It highlights empirical work on consolidation/reconsolidation and distributed representations as complicating simple engram-style pictures, pushing philosophers to entertain more flexible notions of traces (e.g., distributed, processual, or system-level traces).

### How the causal theory handles key problems
- Distinguishing memory vs belief/testimony: A testimony-based belief about a past event lacks the requisite causal connection to the original event; the causal theory excludes such beliefs from being genuine memories.
- Mnemicity (remembering vs imagining): Imagining lacks causal dependence on an earlier perception of the exact event; remembering requires that dependence.
- Episodicity: The causal theory can be adapted to support episodic memory by requiring the causal link to an experience of the particular personal episode (as opposed to semantic information about it).
- Animals and young children: First-order causal accounts are empirically tractable and allow "episodic-like" memory assignments in non-human animals where phenomenological (autonoetic) criteria are inaccessible. SEP discusses the empirical what-where-when criterion and the notion of "episodic-like" memory as a pragmatic, non-phenomenological way to study episodicity in animals.
- Amnesia and forgetting: Damage that disrupts traces or causal chains explains failures of remembering; retrograde and anterograde amnesia can be modeled as breakage of causal continuity.

> ⚠️ Conflict: Some phenomenological theorists (e.g., proponents of autonoetic accounts) treat subjective reexperiencing as constitutive of episodic remembering; causal theorists often treat phenomenology as contingent. SEP reports ongoing disagreement about whether autonoesis is necessary for episodicity and notes empirical cases that blur the line (e.g., impaired phenomenology with intact behavioural markers), so the metaphysical status of phenomenology relative to causal conditions remains contested.

### Main objections and responses
1. Problem of deviant causal chains:
   - Objection: A true belief may have been caused in a deviant way (e.g., a coincidental causal link) yet still satisfy superficial causal dependence; such cases should not count as genuine memories.
   - Responses: Introduce a non-deviant or content-preserving requirement on causal histories; specify normative/functional constraints that rule out deviant routes.

2. Constructive/reconstructive memory:
   - Objection: Empirical evidence shows memory is constructive and reconstructive (reconsolidation, source-monitoring errors), suggesting no simple preserved trace ensures content fidelity.
   - Responses: Causal theorists refine the mediating mechanisms (distributed traces, dynamic chains, schema-mediated causal histories). They can allow constructive processes downstream of a retained causal anchor; the causal link need not be a frozen copy.
   - SEP emphasis: The reconstructive character of memory is a major empirical pressure point for causal theories—SEP highlights that reconsolidation and schema effects demand more flexible accounts (processual or system-level mediators rather than immutable traces).

3. Over-demandingness for episodicity:
   - Objection: Requiring rich second-order or autonoetic contents (self-reflexivity) conflicts with causal theory’s focus on causal history; causal theory might fail to account for phenomenology.
   - Responses: Treat phenomenology as a separate (contingent) feature that can co-occur with causal relations; or enrich the causal account to require causal links to states that themselves carry self-reflexive content.
   - SEP reports: Second-order content approaches (e.g., Fernández's causal-self-relation formulations) frame episodicity in terms of self-reflexivity—this is compatible with suitably enriched causal accounts but highlights the conceptual cost for ascribing episodic memory to animals or very young children.

4. Factivity and accuracy worries:
   - Objection: Causal link alone might allow inaccurate or distorted memories whose causal ancestry is genuine; should remembering be factive?
   - Responses: Combine causal conditions with accuracy/factivity conditions or distinguish between successful remembering and mere remembering-with-error.
   - SEP discussion: The factivity debate is prominent—SEP separates questions about truth/factivity from questions about origin/causal history and suggests philosophers often combine causal constraints with truth or authenticity conditions to capture ordinary uses of "remember".

5. Multiple realizability and natural kinds:
   - Objection: Memory systems are heterogeneous; a single causal theory may not carve the natural kinds cleanly.
   - Responses: Accept a family of causal accounts tuned to different memory kinds (episodic vs semantic vs procedural) or adopt process/system-level distinctions.
   - SEP observation: There is significant discussion about whether memory (and episodic memory) are natural kinds; some argue for multiple theories matched to different systems, while others (e.g., Cheng & Werning) argue that sequence- or process-based causal analyses can identify natural-kind groupings for episodic memory.

### Relation to other theoretical families
- Epistemic theories: Define remembering in terms of justification or knowledge; causal theory is metaphysical and compatible with many epistemic augmentations (e.g., require causal link plus epistemic warrant).
- Simulation theory: Argues remembering is a form of imagination or constructive simulation without needing causal dependence on the original episode; causal theory disputes that causal independence is sufficient for genuine remembering.
- Phenomenological/autonoetic accounts: Treats subjective reexperiencing as core; causal theory can be agnostic—it provides constitutive conditions without guaranteeing autonoetic phenomenology.
- SEP ties: The entry situates causal theory among empiricist, epistemic, and simulation alternatives, and highlights that cross-disciplinary evidence (psychology, neuroscience) has driven refinements and hybrid proposals.

### Practical and empirical implications
- Empirical criteria for episodic-like memory in animals (what-where-when) are often couched in causal/trace terms because phenomenology is inaccessible.
- Neuroscience: Identifying traces, replay, consolidation/reconsolidation processes, and non-deviant causal pathways are empirical targets to substantiate causal-theoretic claims.
- Clinical: Diagnoses of memory disorders map onto broken causal continuity (trace degradation, retrieval-path disruption).
- SEP adds: taxonomy matters — causal theory is most naturally applied to declarative/episodic memory, whereas nondeclarative forms (procedural, priming) may require different explanatory frameworks; this motivates caution about generalizing a single causal account across all memory phenomena.

## See Also
- [[memory-trace-conceptions-local-vs-distributed|Local versus Distributed Memory‑Trace Conceptions]] — contrasts engram-style traces with distributed representations
- [[consolidation-and-reconsolidation-theories|Systems and Synaptic Consolidation, Reconsolidation, and Sleep‑Dependent Memory Processing]] — reconsolidation challenges causal trace continuity
- [[simulation-theory-of-memory|Simulation theory of remembering]] — constructive alternative to causal/trace theories
- [[objects-of-memory-direct-vs-indirect-realism|Direct vs. indirect realism about the objects of memory]] — relates to causal versus representational memory objects
- [[declarative-and-nondeclarative-memory-systems|Declarative versus Nondeclarative Memory Systems]] — distinguishes memory kinds relevant to multiple theories
- [[causal-epistemic-objections-and-reliability-condition|Reliability condition and causal‑epistemic objections]] ([Reliability condition and causal‑epistemic objections](causal-epistemic-objections-and-reliability-condition.md)) — auto-added back-link
- [[cotemporality-problem-in-memory|The cotemporality problem in direct realism about memory]] ([The cotemporality problem in direct realism about memory](cotemporality-problem-in-memory.md)) — auto-added back-link
- [[epistemic-relevance-of-memory|Epistemic relevance of memory]] ([Epistemic relevance of memory](epistemic-relevance-of-memory.md)) — auto-added back-link
- [[functional-perspectives-on-episodicity|Functional perspectives on episodicity]] ([Functional perspectives on episodicity](functional-perspectives-on-episodicity.md)) — auto-added back-link
- [[metacognitive-accounts-of-autonoesis|Metacognitive accounts of autonoesis]] ([Metacognitive accounts of autonoesis](metacognitive-accounts-of-autonoesis.md)) — auto-added back-link
- [[mnemicity|Mnemicity]] ([Mnemicity](mnemicity.md)) — auto-added back-link
- [[preservationism-vs-generationism|Preservationism versus generationism in theories of memory]] ([Preservationism versus generationism in theories of memory](preservationism-vs-generationism.md)) — auto-added back-link

## Sources
- [sep-memory](../../raw/articles/2026-05-13-sep-memory.md) — background on theories of remembering, episodicity, mnemicity, and trace debates
- [sep-memory](../../raw/articles/2026-05-13-sep-memory.md) — Stanford Encyclopedia of Philosophy entry on Memory: contributed taxonomy (declarative/nondeclarative), emphasis on episodicity (first/second-order content and phenomenology), discussion of episodic-like memory in animals, reconstructive memory and reconsolidation pressures, and the natural-kinds debate.

## Key Points
- The causal theory identifies remembering with the presence of an appropriate causal connection (often mediated by traces) between the original experience and a present memory representation.
- Core constraints: content-correctness, causal mediation by trace/chain, and exclusion of deviant causal histories (non-deviant requirement).
- Variants range from trace-centered formulations to sequence/chain analyses; empirical work on constructive memory and reconsolidation complicates simple trace pictures and motivates more processual or distributed accounts.
- The causal theory is a metaphysical account that can be combined with epistemic/factive or phenomenological conditions but faces persistent objections (deviant causation, reconstructive processes, phenomenology).
- SEP highlights: (i) the interdisciplinary context—philosophy, psychology and neuroscience inform refinements; (ii) the need to attend to different kinds of memory (declarative vs nondeclarative) when applying causal conditions; and (iii) that debates about autonoesis and natural kinds bear directly on how causal accounts are formulated and extended across species and developmental stages.
