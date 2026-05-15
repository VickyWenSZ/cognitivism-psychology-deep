---
title: Personal Space of Information (PSI) and Personal Information Collections (PICs)
slug: personal-space-of-information-psi
category: concept
aliases:
- personal information space
- PSI
- personal information collections
- PICs
sources:
- raw/articles/2026-05-13-wiki-en-personal-information-management.md
confidence: high
created: 2026-05-13
updated: 2026-05-13
summary: Concept and model describing the union of an individual's personal information
  items, collections, and tools (PSI) and the sub-collections they organize (PICs),
  together with core PIM activities, fragmentation problems, and design implications.
tags:
- personal-information-management
- information-management
- pim
- collections
- metadata
---

# Personal Space of Information (PSI) and Personal Information Collections (PICs)

> Personal Space of Information (PSI) denotes the complete ecosystem of an individual's personal information: the items (files, emails, photos, logs), the organized sub-sets (personal information collections, PICs), and the tools and metadata used to store, surface, transform, and act on that information. PICs are the coherent subsets inside the PSI (albums, folders, inbox, filing cabinet, playlists) that a person treats as units for keeping and re-finding. Together the PSI/PIC model frames Personal Information Management (PIM) activities (finding/re-finding, keeping, meta-level management) and highlights core problems — information fragmentation, mismatched representations (folders vs tags vs piles), and interactions between human memory cues and tool affordances.

## Definitions and formalization

- PSI (Personal Space of Information): the union of all information items, their metadata, the storage loci, and the tooling that an individual uses or experiences.
  - representational model (set notation):
    - PSI = (I, S, M, T, C) where
      - I = {i1, i2, ...} information items (emails, files, photos, posts, logs)
      - S = {s1, s2, ...} storage loci (devices, cloud services, physical locations)
      - M = metadata and contextual traces (timestamps, sender, geolocation, tags, provenance)
      - T = toolset (email client, file system, photo gallery, search index, assistant)
      - C = personal contexts and cues (projects, social roles, tasks, memory cues)
- PIC (Personal Information Collection): PIC ⊂ I with an associated organizing affordance O and management policy P.
  - O ∈ {hierarchical folders, tag set, timeline/album, playlist, physical folder, pile}
  - P = policies and activities applied to the collection (archive/backup frequency, retention, privacy settings)

- Activities as functions:
  - find: (need, PSI) → subset(I) satisfying need
  - keep: (item, PSI, policy) → PSI' (mutates storage/metadata)
  - maintain: (PIC, policy) → PIC' (reorganize, prune, update formats)
  - sensemaking: aggregate(PIC) → decision/insight

## Components and typical PIC types

- Information items and forms:
  - documents (digital/paper), emails, calendar entries, photos (digital/print), audio/video, social posts, sensor logs (fitness trackers, browser history), bookmarks, scanned receipts.
- Storage and tooling:
  - local file systems, cloud stores (Dropbox, Drive, OneDrive), email systems, social platforms, photo managers, music libraries (iTunes/Apple Music), specialized PIM apps, virtual assistants.
- Common PIC examples:
  - Photo album (virtual or physical) — PIC organized by album, timeline, or event tag.
  - Project folder tree — hierarchical digital documents and supporting emails.
  - Inbox or email folder — time-sorted, sometimes labeled (tags/labels).
  - Financial papers folder (physical hanging folders).
  - Music/playlists — curated ordered collection with metadata.
  - "Pile" or "Read later" holding folder — ephemeral PIC used to defer organization.

## PIM activities (mapped to PSI/PIC)

- Finding and re-finding (retrieve)
  - find: resolve a current information need by searching, navigating, or using contextual cues.
  - re-finding: locate previously encountered items via memory of location/path, sender, time, task context, or search terms.
  - Behavioral findings: users show persistent preference for navigation/location-based retrieval for files, and increasing use of search for email. Re-finding relies strongly on partial contextual cues (where stored, who sent it, task association).
- Keeping (decide + store)
  - decisions: whether to keep, how to classify (folder/tag/pile), and where to store (local vs cloud).
  - errors: misses (not kept but later needed) and false positives (kept but never used) — keeping modeled as a signal-detection task.
  - strategies: filing, piling, tagging, automated capture (photos, timestamps, device logs).
- Meta-level activities (manage/organize/assess)
  - maintain: reorganize PICs, deduplicate, update formats, backups/archives.
  - privacy & flow control: adjust privacy settings, subscription management, spam/junk filtering.
  - measure/evaluate: assess time cost vs benefit (e.g., time spent in email, folder maintenance value).
  - sensemaking/exploitation: aggregate PICs to make decisions (health from tracker logs, project synthesis).

## Information forms, transformations, and fragmentation

- Forms and transformations:
  - Items change form across PSI: paper → photo (scan) → OCR text → stored document → emailed excerpt.
  - Copy/replicate semantics: many items can be copied and distributed; deletion may be partial (copies persist).
- Information fragmentation (core problem):
  - definition: scattering of related information across different devices, formats, services, and tools.
  - impact:
    - increases cognitive and operational cost for finding and maintaining PICs;
    - complicates meta-level activities (backups, archives, format migrations);
    - raises privacy and provenance concerns.
- Fragmentation sources:
  - proliferation of communication channels (email, messaging, social media)
  - multiple device silos and cloud vendor boundaries
  - heterogenous formats and metadata models
  - divergent organization strategies (folders vs tags vs ad hoc piles)

## Organizational paradigms and human behavior implications

- Folders (hierarchical)
  - afford explicit location-based memory cues; favored when initial exposure included placing an item into a folder (primacy effect).
  - limitations: single-parent classification, brittle when items logically belong to multiple categories.
- Tags / labels
  - afford multi-dimensional classification; success depends on consistent application and social/temporal discipline.
  - empirical behavior: users often apply only one tag or default back to folders; inconsistency reduces retrieval effectiveness.
- Piles / inbox-as-heap
  - minimize immediate filing cost; increase later re-finding cost or lead to forgotten items.
- Search vs navigation
  - search benefits from full-text indexing and metadata; users still prefer navigation for file re-finding due to spatial/mental-model analogies and recall-recognition interplay.
- Cognitive model: recall → recognition iterative loop (Lansdale model) — users tend to use partial cues to iterate toward the target item.

## Design and system implications

- Unified index and provenance-aware connectors
  - design goal: expose unified metadata and search across S (local devices) and cloud services while retaining provenance and privacy controls.
- Preserve contextual cues
  - systems should preserve task/project associations, navigation paths, and temporal context to leverage human navigation preferences.
- Support mixed organization models
  - enable both folders and tags, first-class piles, and afford easy migration between paradigms (e.g., convert tags to folders and vice versa).
- Automated assistance
  - proactive capture (time-stamped logs, passive photo capture), smart suggestions for filing, automated deduplication, and relevance-ranking for re-find tasks.
- Privacy, retention, and legacy
  - provide user-visible policies for retention/archival, export for personal archiving, and configurable privacy settings across services.
- Cost-benefit tooling
  - analytics to help users measure time cost of PIM tasks (email, folder maintenance) and recommend optimizations.
- Example pseudocode: retrieval as function of cues and index
  ```
  function reFind(cues, PSI_index):
      candidates = PSI_index.search(cues.fulltext + cues.metadata)
      if candidates.empty:
          candidates = navigate_via_cue_paths(cues.location_hints)
      ranked = rank_by_relevance(candidates, cues)
      return ranked[0..k]
  ```

## Examples and scenarios

- Answering "When is the staff meeting?"
  - find: consult calendar PIC (time-sorted collection) → event metadata provides answer.
- Recovering a paper receipt
  - transformation path: physical receipt → photographed (keeping) → OCR → stored in receipts PIC with date/vendor metadata → re-finding via vendor or date cue.
- Project assembly across devices
  - fragmentation challenge: source documents on laptop, emails on cloud, photos on phone; meta-level activity required to assemble PIC for the project (manual grouping or assisted aggregation).

## See Also
- [[personal-information-management-core-tasks|PIM Core Tasks: Acquisition, Organization, Retrieval, Sharing, Disposition]] — Defines core PIM activities in the PSI model
- [[information-fragmentation-in-pim|Information Fragmentation in Personal Information Management]] — Discusses fragmentation problems across devices and services
- [[personal-organization-structures-folders-vs-tags-and-naming|Personal Organization Structures: Folders, Tags, Taxonomies and Naming]] — Covers PIC organization: folders, tags, taxonomies
- [[personal-search-and-retrieval-strategies|Personal Search and Retrieval Strategies]] — Methods for locating and refinding within PSI/PICs
- [[privacy-security-and-governance-in-pim|Privacy, Security and Data‑Governance Issues in PIM]] — Privacy, security, governance implications for PSI design
- [[automatic-capture-lifelogging-and-sensor-based-pim|Automatic Capture, Lifelogging and Sensor‑Based PIM]] ([Automatic Capture, Lifelogging and Sensor‑Based PIM](automatic-capture-lifelogging-and-sensor-based-pim.md)) — auto-added back-link
- [[distributed-cognition|Distributed Cognition]] ([Distributed Cognition](distributed-cognition.md)) — auto-added back-link
- [[evaluation-methods-and-user-studies-for-pim|Evaluation Methods and User Studies for Personal Information Management]] ([Evaluation Methods and User Studies for Personal Information Management](evaluation-methods-and-user-studies-for-pim.md)) — auto-added back-link
- [[external-memory-and-extended-cognition|External Memory and Extended/Distributed Cognition (Otto, Clark & Chalmers)]] ([External Memory and Extended/Distributed Cognition (Otto, Clark & Chalmers)](external-memory-and-extended-cognition.md)) — auto-added back-link
- [[human-computer-and-human-information-interaction|Human–Computer and Human–Information Interaction]] ([Human–Computer and Human–Information Interaction](human-computer-and-human-information-interaction.md)) — auto-added back-link
- [[semantic-desktop-and-context-aware-pim|Semantic Desktop, Context‑Aware and Activity‑Centric PIM]] ([Semantic Desktop, Context‑Aware and Activity‑Centric PIM](semantic-desktop-and-context-aware-pim.md)) — auto-added back-link
- [[senses-of-personal-information|Senses of Personal Information (the six types)]] ([Senses of Personal Information (the six types)](senses-of-personal-information.md)) — auto-added back-link

## Sources

- [wiki-en-personal-information-management](../../raw/articles/2026-05-13-wiki-en-personal-information-management.md) — definitions, activities, fragmentation problems, behavioral findings, and examples from PIM literature.

## Key Points

- PSI is the user's complete information ecosystem; PICs are the coherent sub-collections within that space (albums, folders, inboxes, piles).
- Core PIM activities are finding/re-finding, keeping, and meta-level maintenance; each is affected by item form, metadata, and fragmentation across tools.
- Information fragmentation (multiple devices, formats, services) is a primary source of cost; design should unify indexing, preserve contextual cues, and support mixed organization paradigms.
- Human behavior favors navigation/location-based retrieval for files and uses tags inconsistently; effective tools should augment, not replace, these cognitive strategies.
- Automated capture, provenance-aware connectors, configurable retention/privacy policies, and tooling to measure PIM cost/benefit are practical system priorities.
