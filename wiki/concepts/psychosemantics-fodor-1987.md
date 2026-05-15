---
title: "Psychosemantics (Fodor, 1987)"
slug: psychosemantics-fodor-1987
category: concept
aliases: ["Fodor Psychosemantics", "Psychosemantics: The Problem of Meaning in the Philosophy of Mind"]
sources:
  - raw/articles/2026-05-13-wiki-en-jerry-fodor.md
confidence: high
created: 2026-05-13
updated: 2026-05-13
summary: "Fodor's psychosemantics attempts to naturalize mental content by giving non-intentional, causal–historical conditions (the asymmetric causal theory) for the meanings of primitive mental symbols within his Language of Thought and computational-functional framework."
tags: [philosophy-of-mind, psychosemantics, language-of-thought, causal-theory]
---

# Psychosemantics (Fodor, 1987)

> Psychosemantics (Fodor) is the program to naturalize mental content: to give non-intentional, empirically tractable conditions that determine what mental representations mean. Fodor rejects inferential-role (holistic) semantics and develops an atomistic, causal–historical account (the asymmetric causal theory) situated within his Language of Thought and computational-functional framework. The project aims to secure objective content individuation required for psychological explanation while solving problems such as error, disjunction, and multiple realizability.

## Overview

- Domain: philosophy of mind / philosophy of language / cognitive science.
- Central aim: provide sufficient, non-semantic (non-intentional) conditions that individuate the content of mental symbols so that psychology can be a naturalistic science.
- Background commitments:
  - Representational realism: mental states are relations to representations (three-place relation: subject, representation token/type, propositional content). Fodor consistently defends a three-place relational conception of propositional attitudes (individual, representation, propositional content).
  - Language of Thought (LOT): mental representations have combinatorial syntax; mental processes are computational operations on those representations.
  - Functionalism / multiple realizability: psychological kinds are individuated by roles, not specific neural substrates.
  - Rejection of global semantic holism and of inferential-role semantics (IRS).
  - Modularity and nativism: Fodor's views about modularity (informational encapsulation and domain specificity) and psychological nativism inform why certain representational vehicles and their causal histories can ground content.

## Core problems addressed

- Naturalization of content: how to give objective, non-circular conditions for the contents of primitive mental symbols.
- The problem of error: any account must allow that a representation can be produced in false-tokening conditions (misidentifications).
- The problem of disjunction: naive causal theories make contents disjunctive (A or B) when non-A causes sometimes trigger the same tokening as A.
- Systematicity and productivity: if thought is combinatorial (systematic), contents must be compositional and individuable; Fodor builds on Chomskian ideas about productivity and compositionality to argue for LOT.
- The frame problem / holism: if content depends on a broad inferential web, psychological generalizations become unworkable.
- Relation to psychological architecture: modularity (e.g., perceptual modules) provides empirical motivation for atomistic content individuation because encapsulated modules can sustain causal relations to the environment that ground content.

## Fodor's general strategy

1. Reject inferential-role semantics because of its holism and the ensuing failure to individuate shared intentional states across subjects and over time.
2. Adopt a causal-historical (externalist) stance: occurrences of a symbol type are related causally to states of the world.
3. Repair the naive causal theory by imposing an asymmetry of dependence between true tokening conditions and mistaken tokening conditions to avoid disjunction problems.
4. Embed the content theory within LOT and the computational theory of mind so that syntax mediates between causal role and semantic content.
5. Appeal to the success of intentional psychology as a defeasible reason for realism about representations: predictive/explanatory success supports the realist interpretation of intentional attributions.

## Causal theories of content

### Crude Causal Theory (initial formulation)
- Intuition: a mental symbol S means property P iff occurrences of S are caused by P (law-like relation).
- Formal sketch:
  - For symbol type S and property P,
    S expresses P ↔ (for all/most occurrences o: o(S) is caused by instances of P).
- Failures:
  - False negatives: some P-instances fail to cause S (visibility, distance).
  - False positives: non-P instances (B) can cause S in atypical conditions → leads to disjunctive content (P ∨ B).

### Problem of Disjunction
- If cows sometimes cause the same internal tokening as horses, the crude causal theory makes the content of "horse" roughly (horse ∨ cow).
- This makes error non-accidental: the theory cannot distinguish proper extension from accidental causes.

### Asymmetric Causal Theory (Fodor's repair)
- Core move: exploit an asymmetry of ontological dependence between true-base causes and spurious causes.
  - True cause instances (A) can exist without spurious causes (B), but spurious causes only occur because true causes exist and produce generalization/learning that allows mistakes.
- Semantic rule (informal):
  - The content of S is the property P such that occurrences of S are typically caused by P, and any other causes that sometimes produce S are ontologically dependent on P-occurrences (they are parasitic/misclassification).
- Consequence:
  - Content is non-disjunctive because the presence of mistaken causes does not ontologically ground the correct content; the asymmetry distinguishes genuine referents from occasional confounders.

### Pseudocode formalization (illustrative)
```
Given: symbol type S, set of observed causes C = {c1, c2, ...}
Find P ⊆ C such that:
  1. P causes most S-tokenings (statistical/law-like relation)
  2. For any b ∈ C \ P, occurrences of b causing S are ontologically dependent on occurrences of members of P
Return: Content(S) = property denoted by P
```
- Note: Fodor deploys a mixture of causal, nomological, and counterfactual considerations; the above is schematic, not his formal text.

## Atomism and anti-holism

- Fodor defends atomistic content individuation: many concepts are primitive and individuated without appeal to an entire inferential network.
- Argument against semantic holism:
  - If content depends on the totality of epistemic relations, then two agents will rarely share the same content; generalizations across agents (necessary for psychology) fail.
- Psychological consequence: an atomistic, causally grounded semantics is required for successful psychological laws and multiple-subject generalizations.
- Connection with modularity: empirical facts about perceptual errors (e.g., the Müller-Lyer illusion) and informational encapsulation motivate modular processing, which in turn supports causal individuation of content for many perceptual concepts.

## Relation to LOT and the computational theory

- LOT supplies the vehicles (symbol tokens/types) whose contents need naturalization.
- Computation on syntactic structures allows mental processes to be characterized without appeal to content in the process description — but successful explanation of behavior requires stable content individuation.
- Systematicity/productivity arguments: because thought is productive and systematic, its vehicles must be compositional and their contents atomically determined.
- Syntax as mediator: Fodor emphasizes that syntactic relations can "imitate" semantic/inferential relations; the computational architecture thereby connects causal roles to content without circularity.

## Broader methodological claims

- Content individuation must be compatible with:
  - Naturalistic explanation (connect to neuroscience and causal history).
  - Functional/implementation independence (multiple realizability).
  - Psychological generality (same intentional states across subjects and times).
- Philosophy-of-science stance: successful predictive and explanatory power of intentional psychology provides a defeasible reason to be realist about mental representations.
- Nativism: Fodor's commitment to nativism (innate concepts and faculties) underwrites the idea that many conceptual primitives are not learned inferentially but are built into cognitive architecture.

## Objections and Fodor's responses (expanded with new source material)

- Simon Blackburn (regress): If tokens denote via mental representations, does understanding require further representations ad infinitum? Fodor: LOT does not denote in that problematic way; understanding does not require inspecting those mediating representations.
- Daniel Dennett (instrumentalism): Attributions of beliefs to systems (e.g., programs) do not require literal representations. Fodor: such instrumentalism cannot explain why the intentional strategy works so well; realism is justified by predictive success.
- Kent Bach (lexical structure/ polysemy): Critics argue that many concepts/words show compositional or polysemous structure that conflicts with Fodor's heavy innatism. Fodor replies by invoking primitives at the concept level and denying that all lexical ambiguity requires semantic multiplicity (see Concepts).
- Fiona Cowie (empiricism): Cowie argued for an empiricist alternative to Fodor's innatism; Fodor replied in an article ("Doing Without What's Within") defending a middle path between nativism and empiricism.
- Others: Connectionists, evolutionary psychologists, and some neuroscientists contested aspects of LOT, modularity, or the feasibility of locating the required causal relations in messy biological systems.
- Fodor also critiqued "massive modularity" claims by some evolutionary psychologists (e.g., Pinker, Plotkin), insisting that many cognitive processes are global and abductive, posing a frame problem for purely modular/computational accounts.
- Empirical objections target the coherence and applicability of "ontological dependence" as a reliable discriminator between genuine and parasitic causes.

## Empirical and theoretical status (expanded)

- Historical placement: Fodor developed these ideas across several works and decades — The Language of Thought (1975) set the computational/LOT groundwork; later essays and books (e.g., A Theory of Content and Other Essays, 1990; The Elm and the Expert lecture series 1995; Concepts, 1998) elaborate his psychosemantic positions and responses to critics.
- Influence: Fodor's program shaped debates on mental representation, modularity, computationalism, and the naturalization of content. His ideas pushed philosophers and cognitive scientists to take semantic individuation and the empirical bases of content seriously.
- Recognition: Fodor received awards and honors (e.g., Jean Nicod Prize, Mind & Brain Prize) and delivered major lecture series (John Locke Lectures) where he refined arguments about concepts, semantics, and cognition.
- Controversy: The asymmetric causal theory remains controversial. Critics dispute the clarity and empirical accessibility of the asymmetry condition, and whether a causal-historical account can, in practice, individuate the primitive symbols of LOT across diverse biological realizers.
- Later works and debates: Fodor continued to engage with issues of concepts, nativism, evolutionary explanation (co-authoring What Darwin Got Wrong, 2010), and the limits of computational explanations of mind; these engagements both extended and exposed tensions in his psychosemantic commitments.

## Practical criteria for a successful psychosemantics (Fodorian)
- Non-circular: does not rely on already-intentional notions to explain content.
- Atomistic: individuates tokens/types without holistic dependence on a global inferential web.
- Error-permitting: allows false tokenings without collapsing content to disjunctions.
- Empirically connectable: ties content claims to causal/nomic relations amenable to scientific investigation.
- Compatible with LOT/computation: vehicles are syntactic and support productivity/systematicity.
- Explainable across realizers: supports multiple realizability by grounding content in patterns of causal relations rather than specific physical substrates.

## See Also
- [[language-of-thought-hypothesis|Language of Thought Hypothesis (Fodor)]] — LOT framework underpinning Fodor's psychosemantics
- [[computational-theory-of-mind|Computational Theory of Mind]] — computational-functional framework supporting psychosemantics
- [[jerry-fodor|Jerry Fodor]] — author and developer of psychosemantics and LOT
- [[fodor-innateness-and-concept-nativism|Fodor on Innateness and Concept Nativism]] — nativist commitments linked to Fodor's primitive mental symbols
- [[content-determination-theories|Content‑Determination Theories in Cognitivism]] — theoretical category including Fodor's asymmetric causal theory
- [[conceptual-vs-nonconceptual-representation|Conceptual versus Non‑Conceptual Representation]] ([Conceptual versus Non‑Conceptual Representation](conceptual-vs-nonconceptual-representation.md)) — auto-added back-link
- [[connectionism-as-alternative-to-symbolic-cognitivism|Fodor's Critique of Connectionism]] ([Fodor's Critique of Connectionism](connectionism-as-alternative-to-symbolic-cognitivism.md)) — auto-added back-link
- [[fiona-cowie-1999-critique-and-fodor-reply|Fiona Cowie (1999) versus Fodor: Empiricism, Nativism and the Reply]] ([Fiona Cowie (1999) versus Fodor: Empiricism, Nativism and the Reply](fiona-cowie-1999-critique-and-fodor-reply.md)) — auto-added back-link
- [[fodor-functionalism-and-multiple-realizability|Fodor on Functionalism and Multiple Realizability]] ([Fodor on Functionalism and Multiple Realizability](fodor-functionalism-and-multiple-realizability.md)) — auto-added back-link
- [[fodor-special-sciences-and-autonomy|Fodor on Special Sciences and the Autonomy of Psychology]] ([Fodor on Special Sciences and the Autonomy of Psychology](fodor-special-sciences-and-autonomy.md)) — auto-added back-link
- [[internalism-and-externalism-in-mental-content|Internalism and Externalism about Mental Content]] ([Internalism and Externalism about Mental Content](internalism-and-externalism-in-mental-content.md)) — auto-added back-link
- [[jerry-fodor-key-works-and-primary-sources|Jerry Fodor: Key Works and Primary Sources]] ([Jerry Fodor: Key Works and Primary Sources](jerry-fodor-key-works-and-primary-sources.md)) — auto-added back-link
- [[kent-bach-critique-of-fodor-nativism|Kent Bach's Critique of Fodor's Concept Nativism]] ([Kent Bach's Critique of Fodor's Concept Nativism](kent-bach-critique-of-fodor-nativism.md)) — auto-added back-link
- [[lexical-concepts-and-polysemy-debate|Lexical Concepts and the Polysemy/Decomposition Debate]] ([Lexical Concepts and the Polysemy/Decomposition Debate](lexical-concepts-and-polysemy-debate.md)) — auto-added back-link
- [[propositional-attitudes-debate|Debates over Propositional Attitudes in Early Cognitivism]] ([Debates over Propositional Attitudes in Early Cognitivism](propositional-attitudes-debate.md)) — auto-added back-link
- [[representationalism-and-the-cognitive-turn|Representational Theory of Mind (RTM)]] ([Representational Theory of Mind (RTM)](representationalism-and-the-cognitive-turn.md)) — auto-added back-link

## Sources

- [wiki-en-jerry-fodor](../../raw/articles/2026-05-13-wiki-en-jerry-fodor.md) — background and core arguments on Fodor's semantics and theories
- [wiki-en-jerry-fodor](../../raw/articles/2026-05-13-wiki-en-jerry-fodor.md) — biographical background; elaboration of modularity, LOT, asymmetric causal theory, major works, lectures, awards, and key criticisms

## Key Points

- Psychosemantics aims to naturalize meaning by giving non-intentional (causal–historical) conditions for the contents of mental symbols.
- Fodor rejects holistic inferential-role semantics and develops an asymmetric causal theory to solve disjunction and error problems.
- The program is embedded in Fodor's Language of Thought and computational-functionalism, tying content individuation to psychological explanation and systematicity.
- Fodor's broader philosophical commitments (modularity, nativism, functionalism) provide empirical and theoretical motivation for atomistic, causal accounts of content.
- The asymmetric causal theory and Fodor's strong nativism have been influential but remain subject to ongoing empirical and conceptual criticism.

> ⚠️ Conflict: None identified between the original psychosemantics summary and the newly added biographical and contextual details from the Jerry Fodor article; the new source complements and elaborates the original material without contradiction.
