---
title: "Content\u2011Determination Theories in Cognitivism"
slug: content-determination-theories
category: concept
aliases: ["theories of mental content", "causal and functional theories of content"]
sources:
  - raw/articles/2026-05-13-sep-mental-representation.md
confidence: high
created: 2026-05-13
updated: 2026-05-13
summary: "Content-determination theories explain how mental representations acquire semantic properties through causal-informational, teleosemantic, conceptual-role or computational mechanisms, addressing technical problems like misrepresentation, compositionality and the disjunction problem."
tags: [mental-content, teleosemantics, naturalisation-of-content, conceptual-role, intentionality]
---

# Content‑Determination Theories in Cognitivism

> Content-determination theories in cognitivism attempt to explain how mental states and their internal vehicles (neural or computational structures) acquire semantic properties (content, reference, truth-conditions) in naturalistic terms. Competing families—causal/informational, teleosemantic, functional/conceptual-role, computational/syntactic—offer different mechanisms (external causal relations, evolutionary/teleological functions, inferential role, or computation) and distinct solutions to technical problems such as misrepresentation, compositionality, and the disjunction problem. Contemporary approaches often combine elements (two-factor accounts, narrow/wide splits) to satisfy both explanatory constraints from cognitive science and philosophical desiderata (naturalization, normativity, compositionality).

## Overview

- Problem statement: given a theory that treats mental states as representations (computational or classical RTM), we require an account of how those internal vehicles come to have specific semantic contents (what they are about).
- Constraints on successful theories:
  - Naturalistic fit: content must be explainable in scientifically respectable terms (causal histories, functions, computational roles).
  - Compositionality: complex contents must be built from constituent contents systematically.
  - Misrepresentation: the theory must allow representations to be false or misrepresent.
  - Determinacy: avoid wide indeterminacy (e.g., disjunction problem).
  - Multiple realizability: content assignment should be robust across different physical substrates.
  - Normativity: explain why some content attributions are correct and others incorrect.

## Major families of theories

### Causal-Informational Theories
- Core idea: a representation R has content referring to property P because occurrences of P reliably (statistically, lawfully) cause tokenings of R.
- Typical formulation (informal):
  - content(R) = {P | P covaries regularly with tokenings of R under relevant conditions}
- Strengths:
  - Simple naturalistic grounding in empirical causal regularities.
  - Fits perception and sensorimotor representations where covariance is evident.
- Problems:
  - Disjunction problem: if R is caused by P and Q, covariance alone can license content "P or Q" rather than P specifically.
  - Misrepresentation: covariance accounts struggle to explain systematically incorrect representations.
- Notable proponents and variants: Dretske-style informational semantics; modifications add reliability, salience, or counterfactual constraints.

### Teleosemantics (Evolutionary/Function Theories)
- Core idea: content is determined by the selected/derived biological function of the representational mechanism—what it was selected to indicate in evolutionary history.
- Formalized idea:
  - content(R) = the property that R's evolutionary function (or etiological history) was to track/indicate
- Strengths:
  - Provides a non-arbitrary fix on reference via selection history; can solve some disjunction cases by appeal to historical error conditions.
  - Explains normativity: malfunctioning (misrepresentation) is intelligible as a failure to perform the selected function.
- Problems:
  - Applicability to artefacts, recent learning, and culturally derived representations (e.g., beliefs, concepts acquired ontogenetically).
  - Developmental/learning gap: how to assign function to newly acquired internal tokens without evolutionary history.
- Notable proponents: Millikan and successors; hybrid teleosemantic accounts extend to epistemic/learned functions.

### Functional / Conceptual‑Role Semantics (Inferential Role)
- Core idea: a mental item's content is its role in a network of inferences (conceptual role); its meaning is given by its relations to other mental states and to inputs/outputs.
- Form:
  - content(R) is individuated by R's position in the system of inferential and dispositional relations.
- Strengths:
  - Explains compositionality and conceptual interdependence; fits propositional attitudes and belief networks.
  - Internalist-friendly: content determined by an organism's internal state.
- Problems:
  - Circularity: appealing to content-laden inferential relations to define content seems regress-prone.
  - Externalist counterexamples (Twin Earth) show identical inferential roles can correspond to different referents.
  - Hard to capture indexicals and causal perceptual reference without external anchors.

### Computational / Syntactic Theories
- Core idea: content arises from computational role and systematic mapping between syntactic vehicles and semantic values within a cognitive architecture (language of thought).
- Mechanism:
  - Representational systems are tokened and manipulated according to syntactic rules; semantics is mapped via assigned interpretation functions, often constrained by learning and use.
- Strengths:
  - Directly connects to cognitive-scientific models (symbol systems, architectures).
  - Supports compositionality and systematic cognitive capacities.
- Problems:
  - Grounding problem (symbol grounding): symbols need non-arbitrary connections to the world to avoid mere formal manipulation.
  - Does not by itself determine reference; needs externalist supplementation (causal/history) or teleological account.

### Hybrid and Two‑Factor Accounts
- Two-factor structure: narrow (vehicle-internal) content + wide (external relations) content.
- Examples:
  - Narrow content determined by functional/phenomenal profile (explains cognitive architecture and rationality); wide content fixed by causal/environmental relations (explains reference and truth-conditions).
- Advantage: preserves role of internal processing for explanation while respecting externalist intuitions and empirical constraints.

## Formal and pseudo‑formal schemas

- Causal/informational (simplified):
  - If P reliably causes R across relevant counterfactuals and absence of confounders, assign content(R) = P.
- Teleosemantic:
  - content(R) = argmax_P fitness_contribution(P | history(R)), where history(R) is etiological function determined by selection/learning.
- Functional/inferential:
  - content(R) ≡ set of inferential transitions {R → S | S is inferentially entailed given the system's dispositions}.
- Combined two-factor:
  - narrow(R) = internal-functional-profile(R)
  - wide(R) = external-causal-history(R)
  - content(R) = function(narrow(R), wide(R)) where narrow supplies cognitive individuation and wide supplies referential anchoring.

## Key technical problems and canonical responses

- Disjunction problem (causal theories):
  - Response strategies: add background causal/history constraints, require specificity via counterfactual manipulation, or invoke teleological functions that disambiguate.
- Compositionality:
  - Computational/syntactic accounts naturally provide structure; causal/teleosemantic accounts must show how vehicle-level composition yields compositional content (e.g., compositional teleosemantics, role-based composition).
- Misrepresentation:
  - Teleosemantic and probabilistic informational accounts can model false positives as normal error modes; inferential role models allow inconsistencies but need external checks.
- Multiple realizability:
  - Functionalist and computational accounts are naturally robust; teleosemantics requires function assignment independent of substrate.
- Normativity and correctness:
  - Teleosemantics appeals to function-norms; inferential-role appeals to rational norms; causal theories need additional epistemic/functional norms.

## Empirical constraints and implications for cognitive science
- Architecture constraints:
  - Any content theory must be compatible with observed neural coding, plasticity, and learning mechanisms.
- Development and learning:
  - Ontogenetic accounts: content determination must account for how infants and neural systems acquire correct content via reinforcement, statistical learning, or cultural transmission.
- Experimental predictions:
  - Causal/informational models predict strong stimulus-response covariance effects; inferential-role models predict dependence on network reorganization.
- Computational modeling:
  - Symbolic systems require grounding modules (perception/action links); connectionist models require mapping from distributed patterns to content—often via functional role plus environmental coupling.

## Proposed hybrid solutions and research directions
- Teleosemantics + learning: assign proto-functions via development/cultural selection to extend teleosemantic reach to ontogenetic representations.
- Two-factor theories: use narrow content for cognitive architecture and wide content for truth-conditions; instrumental for modular modeling.
- Predictive-coding and enactivist supplements: treat content as dynamically constituted by organism–environment loops, integrating causal relations and functional roles.
- Formalizing compositional teleosemantics: define rules where vehicle structure plus function/history yields compositional content.

## Practical consequences for AI and computational modeling
- Symbol grounding: must implement mechanisms that link symbolic tokens to sensorimotor/categorical regularities (e.g., learned classifiers with causal conditioning).
- Robustness and misrepresentation: models should allow false beliefs and systematic error modes, explicable in terms of representational function or statistical estimation.
- Architecture design: adopt hybrid architectures that separate representational vehicles (narrow internals) from reference-anchoring subsystems (perceptual/causal interaction modules).

## See Also
- [[internalism-and-externalism-in-mental-content|Internalism and Externalism about Mental Content]] — central framework for content‑determination debates
- [[psychosemantics-fodor-1987|Psychosemantics (Fodor, 1987)]] — a naturalistic theory assigning content via causal–historical relations
- [[language-of-thought-hypothesis|Language of Thought Hypothesis (Fodor)]] — mentalese framework linking syntactic symbols to semantic content
- [[representationalism-and-the-cognitive-turn|Representational Theory of Mind (RTM)]] — theory treating mental states as content‑bearing representations
- [[computational-theory-of-mind|Computational Theory of Mind]] — computational account where content is carried by information structures
- [[conceptual-vs-nonconceptual-representation|Conceptual versus Non‑Conceptual Representation]] ([Conceptual versus Non‑Conceptual Representation](conceptual-vs-nonconceptual-representation.md)) — auto-added back-link
- [[lexical-concepts-and-polysemy-debate|Lexical Concepts and the Polysemy/Decomposition Debate]] ([Lexical Concepts and the Polysemy/Decomposition Debate](lexical-concepts-and-polysemy-debate.md)) — auto-added back-link
- [[phenomenal-intentionality-research-program|Phenomenal Intentionality Research Program]] ([Phenomenal Intentionality Research Program](phenomenal-intentionality-research-program.md)) — auto-added back-link

## Sources

- [sep-mental-representation](../../raw/articles/2026-05-13-sep-mental-representation.md) — overview and taxonomy of representational theories and the section on content determination.

## Key Points

- Content determination asks how internal vehicles acquire aboutness; main proposals are causal/informational, teleosemantic, functional (conceptual-role), and computational/syntactic theories.
- No single theory solves all constraints; hybrid two-factor projects (narrow internal individuation + wide external anchoring) are prominent in current theorizing.
- Technical challenges include the disjunction problem, compositionality, misrepresentation, and accounting for developmental acquisition of content; empirical cognitive science constrains theoretical choices.
