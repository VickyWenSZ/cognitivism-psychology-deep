---
title: "Human\u2013Computer and Human\u2013Information Interaction"
slug: human-computer-and-human-information-interaction
category: concept
aliases: ["HCI", "human\u2013computer interaction", "human\u2013information interaction"]
sources:
  - raw/articles/2026-05-13-wiki-en-personal-information-management.md
confidence: medium
created: 2026-05-13
updated: 2026-05-13
summary: "Human-computer and human-information interaction studies how people work with computational systems and personal information artefacts, addressing memory-aware design, finding and keeping behaviours, metadata structures and socio-technical trade-offs around privacy and attention."
tags: [hci, human-information-interaction, personal-information-management, interaction-design, metadata]
---

# Human–Computer and Human–Information Interaction

> Human–Computer and Human–Information Interaction is the joint study and design area concerned with how people interact with computational systems and with information artifacts, especially those that are personal in scope. It covers cognitive behaviors (how people remember, find, keep, and reuse information), the structures and metadata that support those behaviors (files, folders, tags, search indices), and the socio-technical trade-offs (privacy, attention, information overload, preservation) that arise when technology mediates everyday information work. Practical design and research issues include reducing fragmentation, supporting re-finding, automating routine keeping, and providing privacy and archival guarantees.

## Body

### Definitions and scope
- Human–Computer Interaction (HCI) traditionally examines interfaces and interaction techniques between users and computational devices.
- Human–Information Interaction (HII) focuses specifically on interactions with information artifacts (documents, email, photos, web pages), including acquisition, storage, organization, retrieval, and reuse.
- Personal Information Management (PIM) is the intrapersonal subset of HII that studies how an individual acquires/creates, stores, organizes, maintains, retrieves, and uses personal information items to satisfy tasks and roles over time.

Scope includes:
- types of information: physical/paper, digital files, email, social media posts, photos, sensor logs, web bookmarks.
- activities: finding/re-finding, keeping, organizing/maintaining, privacy management, evaluation/measurement, sense-making/use.
- contexts: single-device and multi-device environments, cloud services, social/third-party stores (health, credit), lifelogging devices.

### Six senses of personal information
Information can be "personal" in multiple distinct ways; design and policy implications differ for each:
1. Owned by "me" — locally stored files, emails, physical documents (impacts archiving and digital preservation).
2. About "me" — records held by others (privacy, data access, reputation).
3. Directed toward "me" — incoming notifications, ads, messages (attention management, filtering).
4. Sent/Posted by "me" — authored content (persistence, social impression).
5. Experienced by "me" — logs, photos, lifelogs, sensor streams (quantified self, personal analytics).
6. Relevant to "me" — external items that ought to be known (recommenders, social discovery).

Each sense imposes different requirements for access control, retention, discoverability, and presentation.

### Personal Space of Information (PSI) and Personal Information Collections (PICs)
- PSI: the individual's complete information environment spanning devices, cloud stores, physical artifacts, and social memories.
- PICs: discrete collections within PSI (photo albums, email folders, file-system directories, playlists).
- PSI properties: heterogeneity of formats, dispersed storage, overlapping semantics across collections, temporal dynamics (creation/decay).

Design objective: facilitate mapping between information and needs (support both "find" and "keep" tasks) while minimizing maintenance costs and cognitive load.

### Core PIM activities (interaction primitives)
1. Finding / Re-finding
   - Finding: locate information needed for a current, possibly new, task.
   - Re-finding: locate previously encountered items using partial contextual cues (location, sender, task context).
   - Behavior: people often use iterative, stepwise search ("berry-picking") and favor navigation (folder traversal) for files; search dominates for emails and web.
   - Cognitive process: interplay of recall and recognition; remembering to look is a prerequisite.
2. Keeping
   - Decisions and actions when encountering information: file, pile, tag, archive, or discard.
   - Trade-offs: misses (failing to keep needed items) vs false positives (keeping unused clutter).
   - Practices: piling (temporary holding) vs filing (formal organization) vs tagging; automated keeping via photos or system logs.
3. Meta-level activities
   - Maintain/organize: clean-up, format migration, backups.
   - Privacy/flow management: subscriptions, filters, privacy settings.
   - Measure & evaluate: assess time spent and effectiveness of PIM practices.
4. Sense-making & exploitation
   - Aggregation and interpretation of collections for decisions (e.g., health trends from fitness logs).

### Information forms, transformation, and fragmentation
- Information appears in many forms (paper, image, text, structured records, social posts); items can be transformed (scan → OCR → text).
- Fragmentation: the same information scattered across devices, formats, and services; primary PIM problem.
- Fragmentation raises cross-cutting issues:
  - Re-finding cost increases when items live in different stores.
  - Meta-level maintenance multiplies with each silo.
  - Grouping related items across formats is nontrivial (e.g., project folder containing emails, documents, meeting notes).

### Tools, patterns, and interaction techniques
- Hierarchical file systems and folders: support spatial navigation; favored for primary exposure.
- Search (full-text indexing): essential for rapid retrieval; efficacy depends on metadata and index coverage.
- Tags/labels: flexible multi-classification; mixed adoption—users often prefer folders or single-label use.
- PIM applications: calendars, email clients, personal information managers, virtual assistants, cloud-hosted file services.
- Mobile devices and lifeloggers: continuous, time-stamped keeping; create large, passive personal datasets.
- Recommender and filtering systems: surface potentially relevant items but risk filter bubbles and missed information.

Example conceptual data model for a PSI collection (JSON schema snippet):

```json
{
  "item_id": "uuid",
  "types": ["email","doc","photo"],
  "locations": [
    {"store":"drive","path":"/projects/alpha/report.docx"},
    {"store":"email","message_id":"<...>"}
  ],
  "metadata": {
    "created": "2024-10-10T12:34:00Z",
    "authors": ["alice@example.com"],
    "tags": ["project-alpha","draft"],
    "context": ["meeting-2024-10-09"]
  }
}
```

Pseudocode: re-find using contextual cues

```
function refind(query_cues):
  candidates = []
  for store in PSI.stores:
    candidates += store.search(cues_to_query(query_cues, store.schema))
  rank(candidates, by=match_strength + recency + usage_frequency)
  return top_k(candidates)
```

### Cognitive and behavioral findings relevant to interface design
- Navigation preference persists for files due to initial exposure and cognitive mapping (primacy effect).
- Re-finding uses partial and contextual cues (who, when, where, task); systems should expose and preserve such context.
- Stepwise search reduces cognitive burden; interfaces that support incremental narrowing (breadcrumbs, path highlighting) align with user behavior.
- People trade effort: they reduce filing cost by piling or leaving in inbox—interfaces that lower the cost of filing (suggested folders, drag-and-drop shortcuts, automated classification) improve organization.

### Design implications and best practices
- Reduce fragmentation: provide unified views or cross-store indices; surface items by project or task rather than by store.
- Preserve contextual cues: record provenance, task association, location, and temporal metadata.
- Support both navigation and search: maintain folder metaphors while offering robust full-text and fielded search; show navigation paths leading to items.
- Automate low-value keeping: capture images, logs, and backups automatically but provide lightweight surfacing and retention controls.
- Provide privacy controls per sense-of-personal: fine-grained access for "owned", "about", and "directed" categories.
- Design for long-term preservation: export/format-migration, personal archiving workflows, and legacy handoff mechanisms.
- Careful filtering: recommender systems should expose reasoning and offer diversity controls to avoid reinforcing biases.

### Research history and directions
- Roots in cognitive psychology and early hypertext work (hypertext systems, Engelbart's augmentation concept).
- PIM recognized as a research topic in the 1980s and matured with the personal computing and PDA eras; formal community organized around early 2000s CHI/NSF events.
- Current research themes: automated organization, cross-device PSI unification, privacy-preserving lifelogging, long-term personal archiving, personality/emotion impacts on PIM practices.

### Risks and trade-offs
- Information overload vs missed signal: aggressive keeping or automated capture increases noise and maintenance cost.
- Privacy vs utility: collecting contextual metadata improves retrieval but increases exposure risk.
- Automation vs control: automated tagging and classification reduce effort but may misclassify and erode trust.
- Preservation vs ephemerality: retaining everything increases archival burden and legacy obligations.

## See Also

- [[personal-information-management-core-tasks|PIM Core Tasks: Acquisition, Organization, Retrieval, Sharing, Disposition]] — Defines five PIM core tasks relevant to HCI design
- [[personal-space-of-information-psi|Personal Space of Information (PSI) and Personal Information Collections (PICs)]] — Model of an individual's personal information ecosystem relevant to HCI
- [[personal-search-and-retrieval-strategies|Personal Search and Retrieval Strategies]] — Search and re-finding practices central to human-information interaction
- [[personal-organization-structures-folders-vs-tags-and-naming|Personal Organization Structures: Folders, Tags, Taxonomies and Naming]] — Trade-offs in folders, tags and naming for information organization
- [[privacy-security-and-governance-in-pim|Privacy, Security and Data‑Governance Issues in PIM]] — Privacy, security, and governance concerns for personal information management

## Sources

- [wiki-en-personal-information-management](../../raw/articles/2026-05-13-wiki-en-personal-information-management.md) — primary source on personal information management concepts, activities, history, and research findings.

## Key Points

- Human–Computer and Human–Information Interaction focuses on how people acquire, store, organize, retrieve, and use information, with Personal Information Management (PIM) as the intrapersonal subdomain.
- Six senses of personal information (owned, about, directed, sent, experienced, relevant) require different design, privacy, and preservation strategies.
- Core activities are finding/re-finding, keeping, and meta-level maintenance; systems should support both navigation and search and preserve contextual cues to aid re-finding.
- Information fragmentation across formats, devices, and services is the primary practical problem; unified indices, cross-store views, and automated but controllable organization are key mitigations.
- Design must balance automation, privacy, long-term preservation, and the user's cognitive costs to avoid overload and preserve utility.
