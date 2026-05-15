---
title: Skinner's Radical Behaviorism
slug: skinner-radical-behaviorism
category: concept
aliases:
- radical behaviorism
- Skinnerian behaviorism
- selectionist account of behavior
sources:
- raw/articles/2026-05-13-sep-behaviorism.md
confidence: high
created: 2026-05-13
updated: 2026-05-13
summary: Skinner's radical behaviorism treats psychology as an empirical science of
  individual behavior, explains behavior via environmental contingencies and selection-by-consequences,
  and regards private events as behavior analyzable by the same functional vocabulary.
tags:
- behaviorism-critique
- skinner
- operant-conditioning
- philosophy-of-mind
---

# Skinner's Radical Behaviorism

> Skinner's radical behaviorism is a unified doctrine and research program that locates psychology in the empirical study of behavior, explains behavior in terms of relations between external stimuli, responses, and histories of reinforcement, and treats private (covert) events as behavior subject to the same analysis. It combines methodological, psychological and (to a limited extent) analytical behaviorist claims: psychology is the science of behavior, behavioral descriptions can replace mentalistic explanations, and when mental vocabulary is used it must be paraphrased behaviorally. It undergirds operant-conditioning theory (discriminative stimuli, responses, reinforcers, schedules) and extends to applied practices and a selection-by-consequences metaphysics of behavior.

## Definition and core commitments

- Radical behaviorism (Skinnerian) is a cluster of interrelated positions:
  - Psychology should be an objective, experimental science of observable behavior (methodological commitment).
  - Behavior can be described and explained without ultimate appeal to internal mental causes; causes of behavior are primarily environmental contingencies and histories (psychological/ontological commitment).
  - Mental terminology, if retained, ought to be eliminated or translated into behavioral-functional language (analytical commitment, applied loosely).
- Distinguishing emphases:
  - Private events (thoughts, feelings, imaginings) exist but are treated as types of behavior occurring "within the skin" and therefore analyzable by the same concepts used for overt behavior.
  - Explanation must avoid regressive circularity: explaining behavior by citing internal behaviors that are themselves unexplained is illegitimate; appeal to environmental contingencies provides non-behavioral explanans.
- Additional clarifications from the Stanford Encyclopedia of Philosophy (SEP):
  - Behaviorism, strictly construed, comprises three central claims: psychology is the science of behavior; behavior can be explained without ultimate reference to internal processes; and mental terminology ought to be eliminated or paraphrased into behavioral terms. Skinner's radical behaviorism combines methodological, psychological, and (to a degree) analytical forms of behaviorism.
  - The focus of behaviorism is the behavior of individual organisms (persons and animals), not social groups or cultures.

## Historical roots and classification

- Three types of behaviorism (useful for situating Skinner):
  - Methodological behaviorism — normative claim about what psychology should study (public, observable behavior).
  - Psychological (or Rey's "radical") behaviorism — theoretical/research program explaining behavior in terms of stimuli, responses, and learning histories (Skinner's work on schedules is the paradigmatic example).
  - Analytical (logical) behaviorism — philosophical thesis that mental concepts are translatable into behavioral descriptions (Ryle, Wittgenstein influences).
- Skinner's position historically synthesizes elements of all three: methodological (science of behavior), psychological (operant conditioning and reinforcement histories), and analytical (attempts to paraphrase mentalistic vocabulary, e.g., Verbal Behavior; in About Behaviorism he argued that mental terminology can be "translated into behavior").
- Roots: Skinner's program draws on classical associationism (Locke, Hume), Pavlovian conditioning, Thorndike's law of effect, and the positivist impulse to unify psychology with the natural sciences.

## Theoretical apparatus: operant conditioning and selection by consequences

- Core technical concepts:
  - Discriminative stimulus (SD): contextual cue that signals the availability of reinforcement for a response.
  - Response (R): the operant behavior whose probability is under study.
  - Reinforcer (SR): an event whose contingent presentation increases future probability of the response under similar conditions.
  - Contingency: the functional relation SD → R → SR (often elaborated as contingency specifying probability/time relations).
  - Schedule of reinforcement: temporal/probabilistic rule that governs how and when responses are reinforced (e.g., fixed-ratio, variable-ratio, fixed-interval, variable-interval).
- Selectionist metaphor and formalization:
  - Skinner conceptualized behavior change as selection by consequences (analogous to natural selection): behaviors that produce advantageous consequences are strengthened in future occurrences.
  - Operant conditioning focuses on response classes and their history of consequences rather than discrete internal rule-following processes.
- Example contingency notation (informal):
  - SD: light_on
  - R: press_lever
  - SR: food
  - Functional relation: if SD(light_on) and R(press_lever) then SR(food) ⇒ P(R | SD) increases
- Pseudocode (selection-by-consequences sketch):
  ```
  for each trial:
      perceive(context) -> SD
      choose response R according to current propensity p(R|SD)
      if consequence == reinforcement:
          p(R|SD) += learning_rate * (1 - p(R|SD))
      else:
          p(R|SD) -= learning_rate * p(R|SD)
  ```
  - This sketch captures the trialwise update idea: reinforcement changes propensity; schedules and discriminative stimuli shape which responses are reinforced.

## Private events, explanation, and methodology

- Private events:
  - Skinner accepts private events but denies their privileged explanatory status; they are additional data to be analyzed functionally.
  - Introspection and verbal reports are treated as behavior subject to the same conditioning and reinforcement histories as overt actions.
- Explanation and anti-homunculus stance:
  - Skinner objects to explanations that import inner agents, homunculi, or contra-causal free will because they lead to explanatory regress (explaining behavior by positing unexplained internal behavior).
  - A proper functional analysis identifies environmental variables and contingencies that control behavior.
- Relation to analytical behaviorism:
  - Skinner attempted to paraphrase certain mentalistic terms behaviorally (e.g., in Verbal Behavior), but he typically did not insist on strict token-by-token elimination of mental vocabulary; the demand was pragmatic — make mental terms functionally meaningful in behavioral terms.
- SEP emphasis and nuance:
  - SEP highlights that Skinner's aversion to innerness is motivated by the concern that allowing inner-process explanations invites dualism and homuncular accounts; however, Skinner is not a denialist about inner events — he treats them as subject to the same behavioral concepts as public actions.
  - SEP also notes Skinner gave relatively little detail about precisely how covert private events (thinking, classifying) are to be described in the same terms as overt behavior; Skinner's claim is that the same vocabulary (stimulus, response, reinforcement, conditioning) can be applied, but operational details are scarce.

## Applications and social vision

- Experimental and applied domains:
  - Experimental analysis of behavior: rigorous laboratory research on schedules, stimulus control, and operant functions.
  - Applied behavior analysis (ABA) and behavior therapy: clinical/practical technologies (token economies, reinforcement-based interventions for autism and institutional management).
  - Behavioral engineering and education: designing contingencies to shape desirable behavior.
- Social and ethical extension:
  - Walden Two and other writings present a prescriptive social program: designing societies by engineering controlling environments to promote health, cooperation, and reduced aversive control.
  - Skinner argued that environmental design removes the need for appeals to autonomy/free will and can improve social outcomes if guided by scientific principles.
- SEP-sourced observations:
  - Skinner is unique among behaviorists in developing a sustained socio-political vision grounded in behaviorist principles (e.g., Walden Two); critics find the program underspecified as a full social theory and worry about implications for autonomy and freedom.

## Criticisms, limits, and historical context

- Philosophical and empirical objections:
  - The reinforcer-identification problem: defining reinforcers by their effect (increase in response rate) is circular; some criticisms (e.g., Gallistel) point to memory, timing, and cognitive processes mediating reinforcement effects.
  - Analytical paraphrase problem: behavioral paraphrases of mental vocabulary often presuppose other mental terms (incomplete elimination), so translation is difficult or impossible term-by-term.
  - Chomsky's critique (and the cognitive revolution): Skinner's account of language and generativity (esp. Verbal Behavior) was argued to be inadequate — leading to ascendancy of cognitive explanations positing internal representations and structure-sensitive operations.
- Moderation within behaviorist community:
  - Many behaviorists accepted Skinner’s experimental findings while disputing his stronger metaphysical or social claims; variants (Tolman, Hull, Guthrie, contemporary behavior analysts) diverge on explanatory permissiveness regarding internal states.
  - SEP notes Skinner himself was sometimes inconsistent about how strongly to reject inner-process explanations, and many behaviorists (e.g., Guthrie, Tolman, Hull) rejected some of Skinner's strongest anti-inner claims.
- Methodological and theoretical developments prompted by critiques:
  - Empirical challenges (Gallistel and others) led to investigations of roles for memory, timing, and short-term processes in reinforcement effects; some work (Killeen 1994 and others) explores short-term memory contributions and trajectory models of behavior.
  - Connectionist and PDP models in cognitive science share some anti-nativist affinities with behaviorism (learning as response-oriented rather than rule-governed), though whether they are behaviorist depends on definitions of 'innate' structure.
- Legacy:
  - Radical behaviorism strongly influenced applied interventions, experimental paradigms, and anti-nativist approaches to learning; it also catalyzed debates that stimulated cognitive science and more integrative approaches (e.g., behavior analysis incorporating mediating variables like short-term memory).

## Additional themes and clarifications from SEP

- Why be a behaviorist? (SEP outlines three motivations)
  1. Epistemic/evidential: Behavioral criteria ground warranted attributions of mental states; if two purported mental states yield no behavioral difference, they may be epistemically indistinguishable.
  2. Anti-nativism: Behaviorism resists nativist explanations that posit innate procedures or rules; Skinner emphasized that rules are derived from contingencies and that organisms learn through interaction with the environment.
  3. Avoiding circular explanations: Behaviorism seeks non-regressive explanations that do not account for public behavior by appealing to unexplained private processes.
- Popularity and institutional legacy:
  - Behaviorism was a dominant research program in mid-20th-century psychology, spawning journals and societies (e.g., Journal of the Experimental Analysis of Behavior; Journal of Applied Behavior Analysis; Society for the Advancement of Behavior Analysis).
  - Behaviorist methods produced effective therapies (behavior therapy, token economies, behavior management for autism), although some theoretical claims were contested.
- SEP bibliography and revision history:
  - The SEP entry has been updated over time (initial 2000 publication with substantive revisions, latest major revision noted 2023) and provides a comprehensive philosophical assessment of behaviorism and Skinner's influence.

## See Also
- [[behaviorism-private-events-and-public-observables|Private Events and Public Observables in Behaviorism]] — Examines Skinner's radical view of private events
- [[behaviorist-experimental-methods-and-paradigms|Behaviorist Experimental Methods and Paradigms]] — Details experimental methods used in Skinnerian behaviorism
- [[operant-conditioning-and-reinforcement-schedules|Operant Conditioning and Reinforcement Schedules]] — Core operant principles central to Skinner's theory
- [[key-primary-sources-in-behaviorism|Key Primary Sources in Behaviorism]] — Annotated guide to Skinner's canonical primary texts
- [[decline-of-behaviorism-and-criticism-leading-to-cognitivism|Critiques and the Decline of Behaviorism Leading to Cognitivism]] — Context: critiques and decline of Skinnerian dominance
- [[chomsky-1959-critique-of-behaviorism|Chomsky's 1959 Critique of Behaviorism]] ([Chomsky's 1959 Critique of Behaviorism](chomsky-1959-critique-of-behaviorism.md)) — auto-added back-link
- [[classical-conditioning-in-behaviorist-research|Classical (Pavlovian) Conditioning in Behaviorist Research]] ([Classical (Pavlovian) Conditioning in Behaviorist Research](classical-conditioning-in-behaviorist-research.md)) — auto-added back-link
- [[functionalism-as-survival-of-behaviorist-themes|Functionalism as a survival of behaviorist themes in philosophy of mind]] ([Functionalism as a survival of behaviorist themes in philosophy of mind](functionalism-as-survival-of-behaviorist-themes.md)) — auto-added back-link
- [[logical-behaviorism|Logical Behaviorism]] ([Logical Behaviorism](logical-behaviorism.md)) — auto-added back-link
- [[qualia-and-the-phenomenal-critique-of-behaviorism|Qualia and the phenomenal critique of behaviorism]] ([Qualia and the phenomenal critique of behaviorism](qualia-and-the-phenomenal-critique-of-behaviorism.md)) — auto-added back-link
- [[tolman-cognitive-maps-and-purposive-behaviorism|Tolman's Cognitive Maps and Purposive Behaviorism]] ([Tolman's Cognitive Maps and Purposive Behaviorism](tolman-cognitive-maps-and-purposive-behaviorism.md)) — auto-added back-link
- [[unconscious-initiation-of-action-and-free-will-debates|Unconscious Initiation of Action and Free‑Will Debates]] ([Unconscious Initiation of Action and Free‑Will Debates](unconscious-initiation-of-action-and-free-will-debates.md)) — auto-added back-link
- [[watson-methodological-behaviorism|Watson's Methodological Behaviorism]] ([Watson's Methodological Behaviorism](watson-methodological-behaviorism.md)) — auto-added back-link

## Sources

- [sep-behaviorism](../../raw/articles/2026-05-13-sep-behaviorism.md) — SEP entry on behaviorism (overview of Skinner's positions and historical context).
- [sep-behaviorism](../../raw/articles/2026-05-13-sep-behaviorism.md) — contributed classification of three types of behaviorism, motivations for behaviorism (epistemic, anti-nativist, anti-innerness), institutional and historical context, and elaboration of criticisms (reinforcer problem, paraphrase difficulties, memory/timing concerns).

## Key Points

- Radical behaviorism: psychology as the science of individual behavior; causal explanations should appeal to environmental contingencies and histories of reinforcement rather than unexplained inner causes.
- Operant-conditioning toolkit: discriminative stimuli, responses, reinforcers, contingencies, and schedules form the technical core for explaining behavior change.
- Private events are treated as behaviorally analyzable, not as privileged inner causes; Skinner aimed to translate mentalistic talk into functional behavioral terms, though operationalizing covert behavior remains under-specified.
- Major criticisms focus on circularity in defining reinforcers, difficulty fully paraphrasing mental vocabulary, empirical challenges from language and cognition research, and the need to account for memory and timing processes mediating reinforcement.
- SEP adds that behaviorism is motivated by epistemic, anti-nativist, and anti-regress considerations, that it focuses on individuals (not groups/cultures), and that it spawned influential journals, therapies, and debates that shaped cognitive science.

---
