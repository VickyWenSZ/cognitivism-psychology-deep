---
title: Mental Imagery Debate (Kosslyn vs Pylyshyn)
slug: mental-imagery-debate-kosslyn-vs-pylyshyn
category: concept
aliases:
- Pictorial vs. propositional imagery
- Kosslyn–Pylyshyn imagery debate
sources:
- raw/articles/2026-05-13-sep-mental-representation.md
confidence: high
created: 2026-05-13
updated: 2026-05-13
summary: Debate over whether mental imagery uses spatially structured, quasi-pictorial
  vehicles or propositional/symbolic representations, extended by philosophical analysis
  of representationalism, conceptual vs nonconceptual content, and the analog/digital
  distinction; contemporary views favor hybrid or multi-format accounts informed by
  neuroscience and formal modeling.
tags:
- imagery
- representation
- cognition
- philosophy-of-biology
- neuroscience
---

# Mental Imagery Debate (Kosslyn vs Pylyshyn)

> The Mental Imagery Debate contrasts two accounts of how the mind represents and manipulates images: Kosslyn’s pictorial (analog/quasi-pictorial) view, which treats mental images as spatially structured representations preserving geometric relations and supporting spatial operations, and Pylyshyn’s propositional (discursive) view, which treats imagery effects as the product of language-like, symbolic representations and cognitive operations over them. The debate arose from 1970s behavioral experiments (mental scanning, mental rotation) and focuses on whether empirical effects require image-like vehicles or can be reduced to propositional descriptions plus processing strategies.

## Body

### Background and empirical origins
- Key empirical observations (1970s–1980s):
  - Mental scanning: response time proportional to imagined distance between pictured locations (Kosslyn).
  - Mental rotation: time to decide object equivalence grows linearly with angular difference (Shepard & Metzler; also used by proponents of analog imagery).
- Central empirical claim motivating pictorial interpretation: task latencies and error patterns correlate with spatial metrics (size, distance, orientation), suggesting internal representations that preserve metric relations.

### Philosophical and theoretical context (added from SEP)
- Place in the broader philosophy of mind and cognitive science:
  - The imagery debate is embedded in the Representational Theory of Mind (RTM) and the Computational Theory of Mind: mental states are taken as relations to internal information-bearing structures whose transformations constitute thinking.
  - Imagery issues connect to classic philosophical distinctions: conceptual vs nonconceptual content, and representationalism vs phenomenalism about perceptual phenomenology.
- Propositional attitudes and methodological stakes:
  - The dispute touches on whether cognitive descriptions should invoke sentence-like (propositional) states (beliefs, thoughts) and whether such states can be naturalistically explained (intentional realism vs eliminativism).
  - Figures relevant to adjacent debates include Fodor and Dretske (intentional realists), Churchland (eliminativist critique of folk psychology), Dennett (intentional stance), and Stich (syntactic emphasis).
- Conceptual vs nonconceptual representation:
  - Imagery is often treated as a candidate for nonconceptual representation (states that represent without conceptual content), which has consequences for what kinds of content perceptual/imagistic states can carry.
  - SEP emphasizes that debates about imagery bear on the possibility and nature of nonconceptual content and on whether phenomenal properties reduce to representational content (representationalism) or are intrinsic (phenomenalism).
- Phenomenology and representational formats:
  - Philosophers have asked whether pictorial formats are best characterized by their phenomenal character (what it’s like to imagine) or by structural/functional properties of their vehicles; SEP highlights that the pictorial/discursive distinction can be formulated without committing to phenomenology.

### Theoretical contrast — high-level summary
- Kosslyn (pictorial/quasi-pictorial/analog):
  - Mental representations are image-like vehicles with spatial structure: parts of the representation map to parts of the represented object and relative distances are preserved functionally.
  - Imagery operations (scanning, rotation, zoom) operate over spatially structured formats.
  - Uses the term "quasi‑pictorial" to avoid literal "picture-in-the-head" claims; emphasizes functional preservation of spatial relations.
- Pylyshyn (propositional/discursive/digital):
  - Mental imagery effects are produced by language-of-thought style symbolic representations and computations over them.
  - Apparent analog behavior arises from tacit knowledge, strategic simulation, or procedural descriptions, not from analog vehicles.
  - Emphasizes that explanatory models should reference discrete, combinatorial syntactic structures (sentences in a mental language) and rule-based processes.

### Formal distinctions and definitions
- Analog vs. digital (typical construal):
  - Analog: continuous-valued vehicle properties where gradations matter (e.g., varying brightness, continuous location coordinates).
  - Digital: discrete, combinatorial symbols where properties are categorical (a token either has a symbol or it does not).
  - SEP notes multiple precisifications of this distinction; a common one treats analog as continuous and digital as discrete in vehicle properties.
- Quasi-pictorial (Kosslyn): functional mapping such that each representational "part" corresponds to a part of the object and relative distances among parts are preserved in representation-defined terms (can be spatially or computationally interpreted).
  - SEP emphasizes that Kosslyn's "quasi‑pictorial" distances can be defined functionally (e.g., number of computational steps) rather than strictly spatially, a point Pylyshyn and others exploit.
- Propositional/discursive: structured symbolic descriptions (predicates, argument structures) that support inferential and algorithmic processes.
- Relationship to phenomenal content:
  - The pictorial/discursive distinction is not coterminous with having phenomenal character: there can be non‑phenomenal continuous representations and phenomenal experiences not obviously pictorial.

### Mechanistic models (conceptual sketches)
- Pictorial-like vehicle (array model):
  - representation: 2D/3D array of cells; cell coordinates map to viewer-centered locations; values encode features (intensity, color, presence).
  - operations: scan(distance) implemented as sequential traversal across array coordinates; rotate(angle) implemented as transformation on coordinate mapping.
- Propositional vehicle (symbolic model):
  - representation: set of propositions/triples e.g., {object(A), part(A,p1), relative(p1,p2,0.3)}.
  - operations: apply rules that compute derived relations or simulate procedural placements; compute predicted response times from serial rule application or retrieval cost.
- Hybrid and interpretive models:
  - Tye’s "labeled interpreted symbol-filled arrays" (discussed in SEP) — arrays whose cells contain symbols; symbolic content plus array layout combine to yield representational and inferential power.
  - SEP and subsequent literature treat hybrid architectures as plausible ways to reconcile behavioral, computational, and phenomenological constraints.

Example pseudocode contrasting retrieval strategies:

```pseudo
// Quasi-pictorial scan: cost proportional to metric distance
function pictorial_scan(representation, from_coord, to_coord):
    path = geodesic_between(from_coord, to_coord)
    return time_cost = traverse_cost_per_unit * path.length

// Propositional scan: cost proportional to symbolic steps inferred
function propositional_scan(knowledge_base, from_label, to_label):
    path = infer_relation_chain(knowledge_base, from_label, to_label)
    return time_cost = sum(retrieval_cost(step) for step in path)
```

### Core arguments and counterarguments
- Kosslyn’s supporting arguments:
  - Quantitative mapping between behavioral latencies and spatial metrics is straightforward on an image-like format.
  - Neurophysiological evidence: overlap between visual perception areas and imagery activation (functional imaging) consistent with shared spatial-format processes.
- Pylyshyn’s objections:
  - Behavioral correlations can be produced by tacit knowledge or algorithmic strategies applied to propositional content — the mapping from task structure to response times is not diagnostic of vehicle format.
  - Philosophical and computational caution: avoid conflating representational vehicles with phenomenal reports; favor explanations in terms of discrete computational primitives.
- Responses and refinements:
  - Hybrid models: imagery may have both pictorial and propositional components (Tye: labeled interpreted symbol-filled arrays; other accounts posit interactions between symbolic descriptions and spatial arrays).
  - Methodological escalation: using converging neuroscientific, developmental, and computational evidence rather than behavioral RT alone to adjudicate.
  - SEP notes that debates over mental imagery overlap with broader disputes about whether semantic/intentional explanations can be reduced to syntactic/structural descriptions and whether phenomenal properties are themselves representational.

### Consequences and conceptual stakes
- For theories of mental representation:
  - Debate bears on broader questions of whether cognition deploys multiple representation formats (image-like and language-like) and how format choice constrains computational architecture.
  - Implicates debates about the nature of propositional attitudes, the viability of the language-of-thought hypothesis, and the naturalization of intentionality.
- For theories of perception and consciousness:
  - Imagery format influences how phenomenology, non-conceptual content, and representational vehicles are theorized (e.g., analogicity vs. compositionality).
  - SEP highlights representationalist vs phenomenalist accounts of phenomenal content: whether phenomenology reduces to representational properties or is intrinsic.
- For cognitive modeling:
  - Practical modeling choice impacts algorithm design: geometric transforms vs symbolic inference procedures yield different predictions and implementation constraints.
  - Hybrid implementations may be required to capture both behavioral and phenomenological data.

### Philosophers, positions, and adjacent debates (new summary from SEP)
- Relevant figures and positions:
  - Intentional realists: Fodor, Dretske — defend propositional attitudes and aim to naturalize them.
  - Eliminativist/critics: Churchland — skeptical of folk psychological posits.
  - Methodological/instrumental stance: Dennett — intentional stance as a pragmatic explanatory tool.
  - Syntactic emphasis: Stich — focus on causal-explanatory syntactic properties.
  - Imagery/hybrid proponents: Tye, Kosslyn.
  - Phenomenology and nonconceptual content: Block, Chalmers, Peacocke — explore phenomenal character and its relation to content.
- Methodological lessons from SEP:
  - Philosophical analysis sharpens the representational and semantic issues underlying imagery experiments, e.g., clarifying what counts as a vehicle property vs a strategy or procedure.
  - Philosophical taxonomy (conceptual vs nonconceptual; representationalist vs phenomenalist) helps frame empirical predictions and interpret neuroscientific results.

### Current perspective (synthesis)
- The debate pushed the field from behavioral observation to formal modeling and multi-method adjudication.
- Consensus: simple behavioral metrics alone are insufficient; most contemporary views accept mixed-format or functionally distinct representations (image-like substrates interacting with propositional structures) depending on task demands.
- Open issues: precise computational primitives of quasi‑pictorial vehicles, the mapping from neural activations to representational format, and rigorous criteria for distinguishing vehicle-format explanations from strategic/procedural accounts.
- SEP contribution: places the imagery debate within broader issues about mental representation, clarifies that analog/digital distinctions admit multiple interpretations, and emphasizes the philosophical stakes about phenomenal content and the naturalization of propositional attitudes.

## See Also
- [[computational-theory-of-mind|Computational Theory of Mind]] — Models cognition as computation over internal representations.
- [[representationalism-and-the-cognitive-turn|Representational Theory of Mind (RTM)]] — Theoretical context for representational accounts of imagery.
- [[conceptual-vs-nonconceptual-representation|Conceptual versus Non‑Conceptual Representation]] — Debate over whether imagery content requires concepts.
- [[symbolic-cognitivism-and-the-physical-symbol-system|Symbolic Cognitivism and the Physical‑Symbol System]] — Symbolic/propositional camp (Pylyshyn) opposed to pictorial imagery.
- [[marr-levels-of-analysis-1982|Marr's Levels of Analysis (1982)]] — Levels framework informing modeling and implementation of imagery.
- [[forms-of-encoding-semantic-visual-auditory|Forms and Modalities of Encoding: Semantic, Visual, and Auditory]] ([Forms and Modalities of Encoding: Semantic, Visual, and Auditory](forms-of-encoding-semantic-visual-auditory.md)) — auto-added back-link

## Sources

- [sep-mental-representation](../../raw/articles/2026-05-13-sep-mental-representation.md) — overview and source material on Kosslyn's and Pylyshyn's positions and empirical roots of the debate.
- [sep-mental-representation](../../raw/articles/2026-05-13-sep-mental-representation.md) — philosophical framing of imagery: representationalism vs phenomenalism, conceptual/nonconceptual content, and the analog/digital distinction (contributed historical and conceptual context).

## Key Points

- Kosslyn: imagery uses spatially structured, quasi-pictorial vehicles; task latencies map to metric properties.
- Pylyshyn: imagery effects can be explained by propositional (language-like) representations and algorithmic processes; apparent analog behavior is not decisive.
- Philosophical context (from SEP): the debate ties into representationalism vs phenomenalism, conceptual vs nonconceptual representation, and the general project of naturalizing propositional attitudes.
- The analog/digital (pictorial/propositional) distinction is functional and methodological; multiple precisifications exist (continuous vs discrete vehicle properties; functional vs phenomenal criteria).
- Modern consensus favors hybrid or multi-format architectures: imagery likely involves interactions between image-like substrates and symbolic, discursive structures; neuroscientific and formal-model constraints are crucial for adjudication.

---
