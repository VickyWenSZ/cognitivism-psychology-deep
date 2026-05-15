---
title: "Computational Theory of Mind"
slug: computational-theory-of-mind
category: concept
aliases: ["Cognitivist computationalism", "Mind as information processor"]
sources:
  - raw/articles/2026-05-13-sep-mental-representation.md
confidence: high
created: 2026-05-13
updated: 2026-05-13
summary: "The Computational Theory of Mind (CTM) holds that cognitive states and processes are constituted by the storage, manipulation and transformation of information-bearing structures (mental representations) and can be modeled as computations over those structures; CTM is closely related to but distinct from broader representational theories of mind that treat mental items as semantically evaluable objects and that raise additional debates about conceptual vs non-conceptual content, representationalism vs phenomenalism, and the naturalization of intentionality."
tags: [cognition, representation, computation]
---

# Computational Theory of Mind

> The Computational Theory of Mind (CTM) is the view that minds are systems that compute: mental states and processes are constituted by information-bearing structures (representations) and by the algorithmic transformations those structures undergo. CTM treats cognition as symbol-manipulation or algorithmic processing implemented by neural hardware and construes explanations of perception, thought and action in terms of representational vehicles, their semantic contents, and computational operations on those vehicles. CTM is instantiated in several architectures (classical symbol systems, connectionism, hybrid models) and engages deep philosophical issues about semantic content, implementation, consciousness and the empirical adequacy of folk psychology.

The following entry summarizes CTM and integrates broader philosophical work on mental representation (distinguishing CTM from representational theories that are not strictly computational). It highlights debates about propositional attitudes, conceptual vs non-conceptual content, representationalism vs phenomenalism, and empirical debates (imagery, connectionism).

## Definition and core claim
- Core thesis: Cognitive states/processes = computational relations to representations (information-bearing structures) and their transformations.
- Two levels distinguished:
  - Vehicles: physical/structural tokens (neural patterns, symbol tokens, activation vectors).
  - Contents: semantic/intentional properties (propositions, properties, relations) that vehicles bear.
- CTM is entangled with the Representational Theory of Mind (RTM): intentionality of mental states is explained by properties of underlying representations.
  - Note: RTM can be construed more broadly than CTM — RTM simply postulates semantically evaluable mental objects (thoughts, percepts, concepts, images) and so can be developed independently of the computational hypothesis (see Representational Theory of Mind section below).

## Formal sketch (informal algebra)
- Representational state as a tuple:
  - R ::= (V, C, F)
    - V = vehicle (physical/structural token)
    - C = content (semantic value; proposition, property set, sensory content)
    - F = functional role (computational/causal role in the system)
- Computation: a function over representations
  - compute: List<R> × Context → List<R>
  - Example pseudo-specification:
```
# simple inference rule encoded computationally
vehicle_p = V("p")
vehicle_if_p_then_q = V("if p then q")
# compute returns new vehicle for q
compute([vehicle_p, vehicle_if_p_then_q], env) -> V("q")
```

## Representational Theory of Mind (RTM) and its relation to CTM
- RTM: any theory that postulates the existence of semantically evaluable mental objects (thoughts, concepts, percepts, images). RTM predates and extends beyond CTM.
- CTM is a specific naturalistic instantiation of RTM which adds that mental representations are manipulated by computational processes. But RTM can be defended independently of computation (philosophical work on mentalia, phenomenology).
- Philosophical debates in RTM (propositional attitudes, content determination, conceptual vs non-conceptual content, representationalism vs phenomenalism) directly inform and constrain CTM proposals because CTM must account for the semantic properties RTM attributes to mental states.

## Architectural variants
- Classical symbol systems (Fodor, Pylyshyn):
  - Syntax-driven symbol manipulation (language of thought hypothesis).
  - Emphasizes compositionality, productivity, systematicity of thought.
  - Vehicles are discrete, structured, rule-manipulable symbols; semantics assigned to symbol structures.
- Connectionist / subsymbolic models:
  - Distributed activation patterns (vectors, matrices); computations via weighted networks.
  - Vehicles are continuous-valued activation states; content encoded in distributed patterns (analog vs digital debate).
  - Explains gradient/analog aspects of cognition; raises questions about compositionality and systematicity.
- Hybrid models:
  - Combine symbolic and subsymbolic representations (symbolic controllers over neural substrates; symbol grounding via networks).
  - Address empirical strengths of both approaches.

## Semantics and content determination
- Problem: How do vehicles acquire the semantic contents they are said to have?
- Approaches summarized:
  - Teleosemantics (function/selectionist accounts): content derives from evolved or assigned functions of states.
  - Informational/indicator semantics (Dretske): vehicles carry natural information about distal states/events.
  - Causal-historical semantics (externalist variants): content depends on relations between system and environment (Putnam/Burge-style externalism).
  - Functional-role semantics (internal/narrow content): content determined by role within cognitive economy.
  - Syntactic/structural accounts: content correlated with form and combinatorial properties of vehicles.
- Internalism vs externalism:
  - Internalist (narrow content) accounts tie content to intrinsic/functional features of internal states.
  - Externalist (broad content) accounts make content depend on relations to environment or historical causal chains; this raises the challenge of explaining token-level computational explanations in isolation.
- Specific challenges noted in recent philosophical literature:
  - Multiple realizability and indeterminacy of content (how the same computational role could be realized in different media with different environmental histories).
  - Grounding problem: how abstract symbols become meaningful without robust causal/historical/environmental links.
  - Content individuation across levels: distinguishing narrow vs broad content and their explanatory roles.
- Additional distinctions from SEP material:
  - Conceptual vs non-conceptual content: representational states may be conceptual (thoughts composed of concepts) or non-conceptual (sensory/perceptual states that a non-conceptual creature could have). CTM must explain both sorts of content and their role in cognition.
  - Representationalism vs phenomenalism about perceptual content: representationalists reduce phenomenal character to representational content (often via naturalistic semantics), while phenomenalists hold that phenomenal properties are intrinsic and may themselves be the fundamental representational properties.
  - Phenomenal/phenomenal-concept debate: the role of "phenomenal concepts" (or "pure phenomenal concepts") in debates about consciousness, knowledge arguments, and the naturalization of the mental — CTM models must reckon with whether phenomenology is reducible to representational content or requires distinct treatment.

## Propositional attitudes, realism and eliminativism
- Two broad stances:
  - Intentional realists: maintain that folk-psychological states (beliefs, desires) are real and can be modeled (Fodor, Dretske); often optimistic about CTM vindicating folk psychology through computational models.
  - Eliminativists/instrumentalists: challenge the reality or usefulness of folk-psychological taxonomies (Churchland, Stich; Dennett offers a nuanced "intentional stance" pragmatism). CTM proponents must either defend the reality of propositional attitudes or show how cognitive science can best replace or reframe them.
- Stich, Dennett, Churchland: dispute the explanatory role of semantic properties in causal explanations, pushing CTM to articulate the causal/functional basis for semantics.

## Justificatory arguments for CTM
- Explanatory success: cognitive science models (perception, language, reasoning) naturally framed in computational terms.
- Productivity and systematicity of thought:
  - Human cognition can generate/understand indefinitely many expressions; CTM explains this via compositional representations.
- Naturalization project: CTM offers a route to explain intentionality in naturalistic/neuroscientific terms by mapping computational description to neural implementation.
- Folk psychology compatibility:
  - Intentional realists argue folk psychological generalizations track real propositional-attitude states that CTM can model computationally.

## Objections and limits
- Eliminativism and instrumentalism:
  - Churchland/Stich-style eliminativists: folk-psych states (beliefs/desires) may be poor theoretical posits; CTM must justify the ontology of propositional attitudes.
  - Dennett: intentional ascriptions useful but may not correspond to distinct internal entities; intentional stance as methodology.
- Chinese Room / Symbol-grounding:
  - Searle-style critiques: syntactic manipulation alone does not confer semantics; semantics not reducible to computation.
  - Grounding problem: how do abstract symbols become meaningful without causal linkage to world?
- Phenomenology and nonconceptual content:
  - CTM must account for sensory phenomenology (qualia) and non-conceptual content in perception; representationalists vs phenomenalists debate whether phenomenology reduces to representational content.
  - The SEP highlights the debate over whether conceptual/propositional thought has its own proprietary phenomenology (cognitive phenomenology) and whether this affects content determination.
- Connectionist challenges:
  - Explaining compositionality, systematicity, and discrete structure from distributed representations remains contentious.
- Content individuation and externalism:
  - Externalist accounts imply content depends on environment/historical relations, complicating token-level computational explanations.
- Imagery debate:
  - Kosslyn vs Pylyshyn: empirical evidence (e.g., mental rotation response times) has been interpreted both as evidence for pictorial/analog representations and as processes over propositional structures; CTM-compatible models must be able to represent quasi-pictorial formats or explain the same phenomena computationally.

## Relation to other explanatory levels
- Marr-style decomposition:
  - Computational level (what and why — CTM addresses this)
  - Algorithmic/representational level (how in terms of representations and procedures)
  - Implementational level (how physically realized in neural tissue)
- Multiple realizability:
  - CTM typically embraces that computational descriptions can be implemented in diverse physical media (silicon, wetware).
- Role in neuroscience and AI:
  - CTM provides a target-level theory linking cognitive functions to algorithmic models testable by cognitive neuroscience and implementable in AI systems.

## Empirical and theoretical interface
- Cognitive science operationalizes CTM by building models that specify:
  - representation formats (symbolic frames, predicate structures, vectors)
  - transformation rules (production systems, connectionist dynamics, probabilistic inference)
  - learning mechanisms (rule induction, synaptic weight updates, Bayesian updating)
- Benchmarks and diagnostics:
  - Ability to capture behavioral regularities, reaction-time laws (imagery experiments), language competence, inference patterns.
- Imagery debate (Kosslyn vs Pylyshyn):
  - Whether certain cognitive tasks require pictorial/analog vehicles or are explainable by propositional computations.

## Practical formalization patterns
- Typical model components:
  - Representation schema: type definitions for vehicles and contents.
  - Computational primitives: unification, substitution, activation propagation, probabilistic inference.
  - Learning/update rules: weight adjustment, symbol grounding operations, semantic assignment procedures.
- Example primitive operations:
  - unify(symbol_structure_A, symbol_structure_B) -> substitutions
  - propagate_activation(vector_state, weight_matrix) -> vector_state'

## Additional philosophical considerations (from SEP)
- Transparency of experience: support used by representationalists to argue that phenomenal character presents properties as properties of objects (supporting reduction of phenomenal character to representational content).
- Phenomenal concepts and the knowledge argument: the notion of "phenomenal concepts" (including "pure phenomenal concepts") figures in defenses that qualia present special epistemic features and complicate reductive strategies.
- Nonconceptual content and cognitive architecture: the distinction matters empirically (which systems/creatures can have certain contents) and theoretically (how representations are structured and used).
- Historical and methodological note: mental representation is both a theoretical construct in cognitive science and a longstanding philosophical topic; some questions about representation can be addressed without assuming CTM, while others directly constrain computational accounts.

> ⚠️ Conflict: None found between the existing CTM account on this page and the SEP entry; the SEP broadens RTM beyond CTM and emphasizes debates (e.g., representationalism vs phenomenalism, conceptual vs non-conceptual content) that the CTM literature must engage. This page integrates those elaborations.

## See Also
- [[representationalism-and-the-cognitive-turn|Representational Theory of Mind (RTM)]] — Broader representational framework closely related to CTM
- [[language-of-thought-hypothesis|Language of Thought Hypothesis (Fodor)]] — Computationalist hypothesis positing mental symbols and syntax
- [[jerry-fodor|Jerry Fodor]] — Key proponent of CTM and language-of-thought hypothesis
- [[psychosemantics-fodor-1987|Psychosemantics (Fodor, 1987)]] — Naturalization attempt for mental content in CTM framework
- [[symbolic-cognitivism-and-the-physical-symbol-system|Symbolic Cognitivism and the Physical‑Symbol System]] — Symbolic cognitivism and physical-symbol systems underpin CTM models
- [[bechtel-companion-to-cognitive-science-1998|Bechtel & Graham (eds.) 1998: A Companion to Cognitive Science]] ([Bechtel & Graham (eds.) 1998: A Companion to Cognitive Science](bechtel-companion-to-cognitive-science-1998.md)) — auto-added back-link
- [[content-determination-theories|Content‑Determination Theories in Cognitivism]] ([Content‑Determination Theories in Cognitivism](content-determination-theories.md)) — auto-added back-link
- [[critiques-and-alternatives-to-cognitivism|Major Critiques and Alternatives to Early Cognitivism]] ([Major Critiques and Alternatives to Early Cognitivism](critiques-and-alternatives-to-cognitivism.md)) — auto-added back-link
- [[dennett-1981-critique-of-language-of-thought|Daniel Dennett (1981) — Behavioral Argument against the Language‑of‑Thought]] ([Daniel Dennett (1981) — Behavioral Argument against the Language‑of‑Thought](dennett-1981-critique-of-language-of-thought.md)) — auto-added back-link
- [[functionalism-as-survival-of-behaviorist-themes|Functionalism as a survival of behaviorist themes in philosophy of mind]] ([Functionalism as a survival of behaviorist themes in philosophy of mind](functionalism-as-survival-of-behaviorist-themes.md)) — auto-added back-link
- [[information-processing-framework|The Information‑Processing Framework in Early Cognitivism]] ([The Information‑Processing Framework in Early Cognitivism](information-processing-framework.md)) — auto-added back-link
- [[marr-levels-of-analysis-1982|Marr's Levels of Analysis (1982)]] ([Marr's Levels of Analysis (1982)](marr-levels-of-analysis-1982.md)) — auto-added back-link
- [[mental-imagery-debate-kosslyn-vs-pylyshyn|Mental Imagery Debate (Kosslyn vs Pylyshyn)]] ([Mental Imagery Debate (Kosslyn vs Pylyshyn)](mental-imagery-debate-kosslyn-vs-pylyshyn.md)) — auto-added back-link
- [[modularity-of-mind-fodor-1983|Modularity of Mind (Fodor, 1983)]] ([Modularity of Mind (Fodor, 1983)](modularity-of-mind-fodor-1983.md)) — auto-added back-link
- [[neuroscience-and-neuroeconomics-in-the-cognitive-origins|Neuroscience and neuroeconomics in the origin and renewal of cognitivist themes]] ([Neuroscience and neuroeconomics in the origin and renewal of cognitivist themes](neuroscience-and-neuroeconomics-in-the-cognitive-origins.md)) — auto-added back-link
- [[newell-simon-physical-symbol-system-and-human-problem-solving|Newell & Simon: Physical‑Symbol System and Human Problem Solving]] ([Newell & Simon: Physical‑Symbol System and Human Problem Solving](newell-simon-physical-symbol-system-and-human-problem-solving.md)) — auto-added back-link
- [[production-systems-act-r-and-soar|Production‑Rule Architectures: ACT‑R and SOAR]] ([Production‑Rule Architectures: ACT‑R and SOAR](production-systems-act-r-and-soar.md)) — auto-added back-link
- [[propositional-attitudes-debate|Debates over Propositional Attitudes in Early Cognitivism]] ([Debates over Propositional Attitudes in Early Cognitivism](propositional-attitudes-debate.md)) — auto-added back-link
- [[representationalism-vs-phenomenalism|Representationalism versus Phenomenalism about Perceptual Experience]] ([Representationalism versus Phenomenalism about Perceptual Experience](representationalism-vs-phenomenalism.md)) — auto-added back-link
- [[turing-test-and-cognitivism|The Turing Test and its Role in Early Cognitivism]] ([The Turing Test and its Role in Early Cognitivism](turing-test-and-cognitivism.md)) — auto-added back-link

## Sources
- [sep-mental-representation](../../raw/articles/2026-05-13-sep-mental-representation.md) — exposition of representational theories, the relation between representational formats and computational accounts, and debates about content and phenomenology
- [sep-mental-representation](../../raw/articles/2026-05-13-sep-mental-representation.md) — detailed treatment of RTM topics: propositional attitudes (realism vs eliminativism), conceptual vs non-conceptual content, representationalism vs phenomenalism, transparency argument, and imagery research implications for CTM

## Key Points
- CTM: cognition = computation over information-bearing representations (vehicles vs contents).
- RTM vs CTM: RTM is broader (postulates semantically evaluable mental objects) while CTM adds that those objects are manipulated computationally; many philosophical debates about representation (content determination, phenomenology) apply to both.
- Architectural options: classical symbolic systems, connectionist/subsymbolic networks, and hybrids — each with different trade-offs for compositionality and phenomenology.
- Central philosophical problems: content determination (semantic grounding, teleosemantics, externalism), the relation to phenomenology (representationalism vs phenomenalism; cognitive phenomenology), and objections such as the symbol-grounding problem and eliminativism.
- Empirical touchstones: imagery experiments, systematicity/productivity of thought, behavioral regularities, and neurobiological mapping constrain computational models of representation.
- CTM provides a framework for naturalizing mentality by linking algorithmic/computational descriptions to implementational (neural) mechanisms, but substantive open issues remain about how semantics and conscious experience are implemented.
