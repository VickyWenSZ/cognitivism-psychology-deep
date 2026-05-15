---
title: Sternberg's Memory‑Scan Model (Serial Exhaustive Search)
slug: sternberg-memory-scan-model
category: concept
aliases:
- Sternberg 1966
- memory scan
sources:
- raw/articles/2026-05-13-wiki-en-cognitive-science.md
- raw/articles/2026-05-13-wiki-en-psychology.md
confidence: high
created: 2026-05-13
updated: 2026-05-13
summary: A cognitive‑psychological model proposing that short‑term memory is scanned
  item-by-item in a serial, exhaustive fashion, inferred from linear increases in
  reaction time with memory set size.
tags:
- short-term-memory
- reaction time
- memory search
- cognitive model
---

# Sternberg's Memory‑Scan Model (Serial Exhaustive Search)

> The Sternberg memory‑scan model is an experimental and theoretical account of how people determine whether a probe item belongs to a small short‑term memory set. It rests on reaction‑time (RT) logic: when RT grows linearly with the number of items to be searched, this indicates serial processing. Sternberg argued the search is exhaustive (every stored item is checked) rather than self‑terminating, a conclusion drawn from equal RT slopes for positive and negative responses in his paradigm.

## Abstract / overview
> In the typical Sternberg paradigm participants study a small memory set, then see a probe and make a yes/no judgment whether the probe was in the set; mean reaction times are measured as a function of set size. The central empirical finding is a strong, approximately linear increase in RT with set size and similar slopes for "yes" and "no" decisions — interpreted as evidence that the memory set is scanned serially and exhaustively. This RT‑based inference is a canonical example of using behavioral chronometry to distinguish serial versus parallel processing in cognitive science.

## Background: logic of reaction‑time inference
The Sternberg approach is an application of psychophysical/behavioral chronometry logic: measured reaction times can be diagnostic of internal processing architectures when tasks are designed so that different architectures make different RT predictions. In search tasks, three broad architectures are often contrasted:
- Parallel processing: all items are inspected simultaneously; RT is insensitive (or only weakly sensitive) to set size (except for capacity/attentional limits).
- Serial self‑terminating: items are inspected one at a time and the search stops when a match is found; mean RT for positive responses should grow with set size, but on average less steeply than for negative responses (because positive searches terminate sooner).
- Serial exhaustive: items are inspected one at a time, and inspection continues through the whole set regardless of when a match is found; mean RT increases linearly with set size and positive and negative response slopes are equal.

This logic — that RT patterns distinguish processing architectures — is described in the cognitive‑science and psychology literature as a standard method for inferring algorithmic structure from behavior.

## The Sternberg paradigm (task design and inference)
- Task structure: On each trial, a small set of items (digits, letters, or simple symbols) is briefly presented and retained in short‑term memory. After a retention interval a single probe item is shown; the participant makes a binary decision indicating whether the probe was a member of the memorized set. Mean RTs are recorded across set sizes and response types.
- Key empirical signature: mean RTs increase approximately linearly with the number of items in the memory set. Critically, Sternberg reported that the slope of the RT × set‑size function was essentially the same for positive (probe present) and negative (probe absent) responses.
- Inferential step: equality of slopes for yes/no responses is inconsistent with a serial self‑terminating search (which predicts faster yes responses on average because many yes trials terminate early) and inconsistent with a simple parallel search that predicts little dependence of RT on set size. Therefore the parsimonious interpretation is a serial exhaustive scan of the stored set.

## Formal predictions (qualitative)
- Serial exhaustive: RT ≈ a + b·N, with b > 0 and identical b for yes and no responses (N = set size).
- Serial self‑terminating: RT_positive ≈ a + b·(expected stopping position), RT_negative ≈ a + b·N; on average RT_positive grows with N but with a smaller slope than RT_negative.
- Parallel: RT shows much weaker dependence on N, or dependence that scales with capacity/parallel efficiency rather than linearly item‑by‑item.

The RT slopes (b) provide an estimate of per‑item processing time under serial assumptions; the intercept (a) reflects fixed components (perceptual/motor latencies, decision setup).

## Empirical status and implications
- The Sternberg finding is a prototypical demonstration that RT×set‑size relationships can reveal algorithmic properties of cognitive processes, and it has been widely cited in discussions about working‑memory scanning and serial processing.
- The conclusion that scanning is serial and exhaustive led to modeling short‑term memory retrieval as a sequential, algorithmic operation rather than an instantaneous parallel readout. This influenced theoretical accounts of short‑term memory and the representation–algorithm distinction in cognitive science.

> Both provided sources corroborate the use of reaction‑time logic (linear RT with set size indicates serial processing) and situate Sternberg‑style paradigms within experimental cognitive psychology; confidence in these general inferential relationships is high.

## Alternatives and qualifications
- Alternative accounts can produce RT×set‑size functions similar to serial exhaustive predictions (e.g., certain parallel models with variable item activation, or strategic/attentional factors that make termination less likely), so the RT pattern alone does not logically force a unique mechanistic interpretation without additional constraints.
- Empirical follow‑ups often probe processing by manipulating stimulus quality, instructing different strategies, measuring distributions of RTs (not only means), using concurrent neurophysiological measures, or applying model‑based analyses to adjudicate serial vs. parallel implementations.
- The RT‑based inference is robust as a diagnostic tool in experimental cognitive psychology but must be combined with converging methods (e.g., error patterns, RT distributions, imaging) to constrain mechanistic theories.

## Methodological note
The Sternberg paradigm exemplifies the experimental‑psychology tradition (psychophysics, chronometry) in which careful task design and measurement of RTs are used to infer internal cognitive algorithms — a methodological approach emphasized across cognitive‑science and psychology resources.

## See Also
- [[reaction-time-methodology-donders-sternberg|Reaction‑Time Methodology and Stages‑of‑Processing (Donders, Sternberg)]] — Reaction-time paradigm underlying Sternberg's memory-scan inference
- [[short-term-memory-and-the-transition-to-working-memory|Short‑Term Memory and the Transition to Working Memory]] — Addresses STM processes and span relevant to Sternberg tasks
- [[baddeley-1974-working-memory-model|Baddeley & Hitch Working Memory Model (1974)]] — Alternative working-memory architecture contrasting serial-scan assumptions
- [[atkinson-shiffrin-multi-store-model|Atkinson–Shiffrin Multi‑Store Model (Modal Model)]] — Modal model posits short-term store used in Sternberg tasks
- [[serial-position-effects-and-memory-span-paradigms|Serial‑Position Effects, Primacy/Recency, and Memory‑Span Paradigms]] — Memory-span and list-length effects relevant to Sternberg's findings
- [[sequence-memory-theories-associative-chaining-and-positional-coding|Sequence Memory: Associative Chaining and Positional Coding]] ([Sequence Memory: Associative Chaining and Positional Coding](sequence-memory-theories-associative-chaining-and-positional-coding.md)) — auto-added back-link

## Sources
- [wiki-en-cognitive-science](../../raw/articles/2026-05-13-wiki-en-cognitive-science.md) — reaction‑time logic and role of RT×set‑size in distinguishing serial vs parallel processing
- [wiki-en-psychology](../../raw/articles/2026-05-13-wiki-en-psychology.md) — experimental psychophysics and historical/methodological context for memory and RT studies

## Key Points
- Sternberg's memory‑scan model uses reaction‑time increases with memory set size to infer a serial search process through short‑term memory.
- The diagnostic observation is equal RT slopes for present/absent probes, interpreted as a serial exhaustive search (scan all items regardless of match).
- RT chronometry paradigms like Sternberg's are classic examples of inferring internal algorithms from behavioral data but require complementary evidence to rule out alternative mechanistic accounts.
- The model highlights the representational/algorithmic level of analysis central to cognitive science and experimental psychology.
