---
title: "Reaction\u2011Time Methodology and Stages\u2011of\u2011Processing (Donders, Sternberg)"
slug: reaction-time-methodology-donders-sternberg
category: concept
aliases: ["mental chronometry", "reaction time methods"]
sources:
  - raw/articles/2026-05-13-sep-cognitive-science.md
  - raw/articles/2026-05-13-sep-memory.md
  - raw/articles/2026-05-13-sep-mental-representation.md
  - raw/articles/2026-05-13-wiki-en-cognitive-science.md
  - raw/articles/2026-05-13-wiki-en-encoding-memory.md
  - raw/articles/2026-05-13-wiki-en-long-term-memory.md
  - raw/articles/2026-05-13-wiki-en-mnemonic.md
  - raw/articles/2026-05-13-wiki-en-personal-information-management.md
  - raw/articles/2026-05-13-wiki-en-psychology.md
confidence: high
created: 2026-05-13
updated: 2026-05-13
summary: "Mental-chronometry methodology uses millisecond differences in reaction time across controlled tasks to infer the existence, duration and ordering of internal processing stages, exemplified by Donders' subtractive logic and Sternberg's additive-factors memory-scanning paradigm."
tags: [reaction time, mental chronometry, donders, sternberg]
---

# Reaction‑Time Methodology and Stages‑of‑Processing (Donders, Sternberg)

> Reaction‑time (RT) methodology — mental chronometry — uses millisecond latency differences between well‑controlled tasks to infer the existence, duration, and ordering of internal processing stages. Donders' subtractive logic and Sternberg's additive‑factors / memory‑scanning paradigms formalized how RT differences map to putative stages, but both rest on strong assumptions (stage purity, additivity/independence, seriality) that have generated theoretical and empirical debate. Modern cognitive science treats RT as one among multiple converging measures (behavioral distributions, brain imaging, computational models) for constraining representations and algorithms underlying encoding, short‑term search, and long‑term retrieval.

## Historical background and conceptual framing

- Donders (19th century) introduced the basic mental‑chronometry logic: compare RT in tasks that differ by one cognitive operation to estimate the duration of that operation (the "subtractive method"). This inaugurated an experimental strategy to decompose cognition into stages.
- Sternberg (1960s) operationalized the logic in memory: the memory‑scanning task (vary set size) produced RTs that increased linearly with set size; Sternberg interpreted a linear slope as evidence for a serial (exhaustive) scanning stage and introduced the additive factors logic to test stage separability.
- Cognitive science places RT within a multi‑level inference framework: RT patterns are informative about representations and algorithms only when combined with task analysis, assumptions about processing architecture, and converging evidence (neuroimaging, modeling) (see SEP and cognitive‑science summaries).

Confidence: high where multiple sources (SEP, Wikipedia entries) corroborate the use of RT as a core experimental method in cognitive psychology and cognitive science.

## Reaction‑time tasks and basic measures

- Simple RT: single stimulus → single response; measures sensorimotor latency baseline.
- Choice RT: stimulus mapped to one of several responses; RT increases with number of alternatives (Hick's law observations relate here).
- Go/No‑go and discrimination variations: used to separate detection, decision, and response stages.
- Key empirical quantities: mean RT, RT distributions (shape, variance), slope of RT vs manipulated parameter (e.g., set size), and speed‑accuracy tradeoff.

These task types are the primitives for applying subtractive and additive logic.

## Subtractive method (Donders) — principles and assumptions

- Principle: RT(task with operation A + B) − RT(task with operation A) = duration of operation B.
- Crucial assumptions:
  - Pure insertion: adding/removing an operation does not alter the duration of other operations.
  - Serial, stage‑based organization (or at least separable contributions).
  - Additivity of stage durations into total RT.
- Use: quick, intuitive decompositions when task manipulations can be tightly isolated (e.g., perceptual discrimination added to simple detection).

> ⚠️ Conflict: The subtractive method's pure‑insertion assumption is contested. Cognitive‑science and experimental psychology sources emphasize that inserting a process often changes other processing (interaction, strategic shifts), undermining simple subtraction. This methodological critique reduces confidence in raw subtractive estimates unless additional controls (factor orthogonality, converging measures) are used.

## Additive factors method and Sternberg's contributions

- Additive factors logic: manipulate independent experimental factors hypothesized to affect different processing stages; if factors produce additive effects on mean RT, they are inferred to influence different stages (non‑interaction); interactions suggest shared or overlapping stages.
- Sternberg memory‑scanning task:
  - Procedure: present a memory set (N items), then probe; measure RT to "yes/no" recognition as a function of N.
  - Empirical pattern: RT increased approximately linearly with set size; slopes were similar for "yes" and "no" responses, interpreted as serial exhaustive search (each memory item scanned until all scanned, even if probe matches early).
  - Interpretation depends on: seriality vs parallel access, exhaustive vs self‑terminating search, and whether observed additivity reflects pure stage independence.

## How RT patterns are mapped to stages and representations

- Linear increases (e.g., RT ∝ set size) are consistent with serial processing of discrete items; flat slopes suggest parallel processing or highly efficient indexing.
- Additivity across factors is treated as evidence for stage independence: e.g., if perceptual difficulty increases RT by X ms and memory set size increases RT by Y ms, and the total effect is X+Y, then perceptual and memory stages are treated as separable.
- The mapping assumes that stages are functional operations (e.g., encoding → search → decision → response) operating on mental representations (see SEP on mental representation): the form and accessibility of internal representations determine whether search is serial/exhaustive or parallel/indexed.

Confidence: moderate–high when RT patterns are replicated and when task analysis supports separability; lower when alternative architectures (parallel, interactive) can also account for the same RT pattern.

## Relation to memory models, encoding, and representational format

- RT methods have been used to probe working memory and retrieval processes:
  - Sternberg memory scanning relates to short‑term/working memory scanning and to hypotheses about serial versus parallel access.
  - Encoding depth and transfer‑appropriate processing (encoding studies) modulate retrieval speed and RTs: deeper or more elaborated encoding can change RT slopes by changing the structure of representations (wiki encoding memory).
- Broader memory‑system questions matter for interpreting RT:
  - Dual‑store vs unitary models of memory affect whether an RT pattern is taken as retrieval from a separate short‑term buffer or as activation of long‑term representations transiently active in working memory.

> ⚠️ Conflict: SEP and long‑term memory sources summarize divergent views on memory architecture (dual‑store vs unitary/activation accounts). These theoretical differences imply different interpretations of identical RT data (e.g., is a set‑size slope measuring a short‑term buffer scan or the time to search activated long‑term traces?). This unresolved theoretical conflict must be acknowledged when drawing strong claims from RT alone.

## Methodological caveats and best practices

- Speed‑accuracy tradeoff: participants may trade speed for accuracy; analyze both RT and error rates, or apply models that jointly account for both (signal detection, later modeling).
- Pure insertion failures: use manipulations that ideally affect single cognitive subprocesses, or adopt factorial designs with orthogonal factors and check for interactions.
- Individual differences and strategy shifts: participants can adopt different cognitive strategies across conditions; RT averages can mask mixture distributions — examine RT distributions and conditional accuracy functions.
- Converging evidence: combine RT with other measures (eye tracking, neuroimaging, lesion data) and computational modeling (representational/algorithmic hypotheses) to strengthen inferences — consistent with cognitive‑science emphasis on multi‑level evidence.

## Applications and extensions

- Memory research: distinguishing serial/exhaustive vs parallel/self‑terminating retrieval; quantifying encoding speed and item access time; testing mnemonic strategies (mnemonics reduce effective search time by reorganizing representation).
- Cognitive architecture: testing serial versus parallel processing, modular stage hypotheses, and capacity limitations (e.g., relation to working memory constraints).
- Applied tasks: RT paradigms are used in personal information‑management research to quantify retrieval efficiency (time to re‑find), in user‑interface evaluation, and in testing effects of tools that change representational access.

## When sources corroborate
Multiple sources (SEP entries, Wikipedia summaries on cognitive science and psychology) concur that RT is a foundational experimental method for inferring processing stages and that Donders and Sternberg formalized complementary logic (subtractive and additive) for decomposing cognitive time. When task logic and controls are sound, confidence in stage inferences is high; when assumptions fail, RT must be interpreted with reservations.

## See Also
- [[sternberg-memory-scan-model|Sternberg's Memory‑Scan Model (Serial Exhaustive Search)]] — Classic RT model: serial exhaustive memory‑scan
- [[information-processing-framework|The Information‑Processing Framework in Early Cognitivism]] — Methodological context for reaction‑time experiments and processing stages
- [[serial-position-effects-and-memory-span-paradigms|Serial‑Position Effects, Primacy/Recency, and Memory‑Span Paradigms]] — Memory‑span and serial‑position tasks using RT and interference
- [[miller-1956-magical-number-seven|Miller (1956): The Magical Number Seven, Plus or Minus Two]] — Foundational memory‑span findings informing RT and capacity limits
- [[canonical-experiments-of-the-cognitive-revolution|Canonical Experiments and Paradigms of the Cognitive Revolution]] — Surveys RT paradigms that shaped cognitive experimental methods
- [[decision-making-in-early-cognitivism|Decision Making in Early Cognitivism]] ([Decision Making in Early Cognitivism](decision-making-in-early-cognitivism.md)) — auto-added back-link
- [[signal-detection-task-and-theory|Signal Detection Task and Theory]] ([Signal Detection Task and Theory](signal-detection-task-and-theory.md)) — auto-added back-link
- [[unconscious-initiation-of-action-and-free-will-debates|Unconscious Initiation of Action and Free‑Will Debates]] ([Unconscious Initiation of Action and Free‑Will Debates](unconscious-initiation-of-action-and-free-will-debates.md)) — auto-added back-link

## Sources

- [sep-cognitive-science](../../raw/articles/2026-05-13-sep-cognitive-science.md) — overview of cognitive‑science methods and multi‑level inference
- [sep-memory](../../raw/articles/2026-05-13-sep-memory.md) — taxonomy of memory, episodic/semantic distinctions and issues for memory scanning interpretations
- [sep-mental-representation](../../raw/articles/2026-05-13-sep-mental-representation.md) — role of representations and computational architectures in interpreting RT
- [wiki-en-cognitive-science](../../raw/articles/2026-05-13-wiki-en-cognitive-science.md) — description of reaction time as a method and levels of analysis
- [wiki-en-encoding-memory](../../raw/articles/2026-05-13-wiki-en-encoding-memory.md) — how encoding depth and strategies affect later retrieval speed
- [wiki-en-long-term-memory](../../raw/articles/2026-05-13-wiki-en-long-term-memory.md) — dual‑store and unitary models and implications for RT interpretations
- [wiki-en-mnemonic](../../raw/articles/2026-05-13-wiki-en-mnemonic.md) — mnemonic strategies that change representational structure and can speed retrieval (affect RT)
- [wiki-en-personal-information-management](../../raw/articles/2026-05-13-wiki-en-personal-information-management.md) — applied retrieval tasks (re‑finding) where RT measures operational performance
- [wiki-en-psychology](../../raw/articles/2026-05-13-wiki-en-psychology.md) — historical experimental methods, psychophysics, and the experimental tradition that produced mental chronometry

## Key Points

- Donders' subtractive logic and Sternberg's additive‑factors / memory‑scanning paradigms provide formal ways to infer internal processing stages from RT differences, but both require strong assumptions (pure insertion, stage independence, seriality).
- Linear RT effects (e.g., RT ∝ set size) and additivity patterns are diagnostic but not uniquely diagnostic; alternative architectures (parallel processing, interactive stages) can produce similar patterns.
- RT is most informative when integrated with careful factorial designs, distributional analyses, accuracy measures, representational/task analysis, and converging evidence (neuro, modeling).
- Interpretations of RT in memory research depend on theoretical priors about memory architecture (dual‑store vs unitary activation), so RT evidence should be situated within explicit memory models.
- Practical applications include quantifying retrieval/search efficiency, comparing encoding strategies (including mnemonics), and evaluating human–computer or personal‑information retrieval systems.
