---
title: Senses of Personal Information (the six types)
slug: senses-of-personal-information
category: concept
aliases:
- six senses of personal information
- personal information senses
- personal data senses
sources:
- raw/articles/2026-05-13-wiki-en-personal-information-management.md
confidence: high
created: 2026-05-13
updated: 2026-05-13
summary: The six-senses framework classifies personal information by relation — owned
  by me, about me, directed toward me, sent by me, experienced by me, and relevant
  to me — each imposing distinct storage, retrieval, privacy and preservation requirements.
tags:
- personal-information-management
- personal-space-of-information
- metadata
- primacy
- information-architecture
---

# Senses of Personal Information (the six types)

> The "six senses" framework classifies information that is personal to an individual into six distinct relations: owned by me, about me, directed toward me, sent/posted by me, experienced by me, and relevant to me. Each sense imposes different requirements on storage, retrieval, privacy, attention, provenance, and long-term preservation, and together they form a person's Personal Space of Information (PSI). Effective personal information management (PIM) systems must recognise these distinct relations to provide appropriate metadata, access control, discovery, and lifecycle behaviors.

## Body

### Definitions and purpose
- "Personal information" in PIM is any informational item that has a personal relation to an individual (the "me" in PIM).
- The six senses are orthogonal ways an item can be personal; an item may satisfy multiple senses simultaneously (e.g., a personal photo you took that you also posted).
- The classification is primarily normative: it guides what PIM activities (finding, keeping, organizing, archiving, privacy management, attention control) are appropriate for an item.

### The six senses (canonical list and characteristics)
1. Owned by "me"
   - Definition: Items physically or logically under a person's control: paper documents, local files, personal cloud storage, personal email accounts.
   - Technical concerns: backup, redundancy, format migration, metadata for provenance, local access control.
   - Long-term issues: personal archiving, digital preservation, legacy access, data portability.

2. About "me"
   - Definition: Information created and stored by others that describes the person (records, health files, credit reports, aggregated logs).
   - Technical concerns: access rights, accuracy/errata handling, consent, auditability, reputation management.
   - Regulatory and privacy implications: GDPR-like subject rights, data minimization, right to correction/deletion.

3. Directed toward "me"
   - Definition: Items whose primary intent is to recruit or inform the person (email, phone calls, notifications, ads, in-person interruptions).
   - Technical concerns: attention management, prioritization, filtering, delivery channels and latency.
   - Behavioral issues: distraction cost, interruption latency, push vs pull tradeoffs.

4. Sent/Posted by "me"
   - Definition: Outbound content originating from the person: emails, social posts, blog entries, published reports.
   - Technical concerns: provenance, discoverability, reputation and social inference, replication/retention on third-party platforms.
   - Social/legal issues: defamation risk, right to be forgotten, evidence in audits/legal discovery.

5. Experienced by "me"
   - Definition: Records of events or states the person has lived through: browsing history, photos taken by or of the person, lifelogs, biometric/time-stamped sensor records.
   - Technical concerns: timestamping, sensor fusion, storage volume, personal timeline construction, contextual metadata.
   - Usage: journaling, quantified-self analytics, reconstructive memory support, behavioral inference.

6. Relevant to "me"
   - Definition: Items not owned/created/targeted but judged potentially useful—must-know or ought-to-know information discovered by recommendation or social networks.
   - Technical concerns: recommender systems, personalization, serendipity vs filter bubble tradeoffs, relevance scoring.
   - Epistemic role: expands the PSI beyond items already encountered or controlled.

### Mapping to PIM activities
- Finding / Re-finding
  - Senses affect cues used for retrieval: owned items rely on location/metadata; experienced items use temporal cues; about-me items may require authenticated access and provenance attributes.
  - Retrieval strategies: navigation (folders, location-based cues) vs search (full-text, faceted, fielded search). Preference patterns: navigation persists for files; search dominates email with full-text indexing.
- Keeping (deciding to store)
  - Signal detection framing: false negatives (missed items) vs false positives (clutter).
  - For "directed toward me" and "relevant to me", keeping policies require low-friction triage (e.g., flags, labels, inbox triage).
  - For "owned by me" and "experienced by me", automated capture (photos, sensor logs) reduces manual cost but increases preservation and privacy burdens.
- Meta-level activities (organize, archive, privacy)
  - Organization approaches: hierarchical folders vs tagging/labels. Empirical findings: users often prefer folders and single-tag usage; inconsistent tagging degrades retrieval.
  - Privacy and flow: managing sharing settings, subscription and spam filtering, disclosure controls for "about me" and "sent by me" categories.
  - Preservation: format migration, backups, long-term retention policies for owned/experienced items.

### Technical requirements and design implications
- Metadata models: each sense needs different core metadata fields:
  - Owned: storage location, owner-id, checksum, version.
  - About: source-id, authoritative flag, consent/usage restrictions.
  - Directed: channel, priority, expiry, action-item markers.
  - Sent: recipients, visibility, copy-of-record, audience.
  - Experienced: timestamp, geolocation, device sensor IDs, activity labels.
  - Relevant: relevance-score, provenance, recommendation rationale.
- Access control and consent models: fine-grained ACLs, opaque/transparent sharing, revocation semantics (esp. for about-me and sent-by-me).
- Search & retrieval: combined index that incorporates cross-store metadata; support for faceted queries by "sense" and hybrid navigation+search UI patterns.
- Automation: classifiers to infer sense (e.g., detect incoming vs outgoing, sensor-originated), automated keeping rules (e.g., capture all heart-rate data), and summarization (e.g., timeline extraction).
- Attention management: throttling, batching, priority queues, and filters; risk of filter reinforcement and echo chambers.

### Personal Space of Information (PSI) and fragmentation
- PSI: the union of all personal information items across senses, devices, applications and time; conceptual unit for PIM.
- Personal Information Collections (PICs): structured subsets of PSI (photo albums, email folders, document repositories).
- Fragmentation: information scattered by format, device, account and organization. Consequences:
  - Increased cost for meta-level maintenance (multiple backups, format conversions).
  - Harder re-finding when items are distributed across stores.
  - Need for PSI-level services: global indexing, cross-store search, unified metadata, connectors to cloud/local stores.

### Risks, trade-offs, and behavioral notes
- Privacy vs utility: richer experienced/owned capture increases utility for recall and analytics but increases disclosure risk.
- Automation vs user control: automatic keeping and filtering reduce manual effort but can store irrelevant data (clutter) and obscure provenance.
- Filtering/recommenders: improve relevance for "directed toward me" and "relevant to me", but induce bias (filter bubble) and potential missed exposures.
- Navigation preference: users show stable preference for navigation where initial exposure used folder hierarchies; design should preserve location cues.

### Compact representation (example)
```json
{
  "senses": [
    {"id":"owned","properties":["owner_id","storage_location","retention_policy"]},
    {"id":"about","properties":["source","consent","accuracy_flags"]},
    {"id":"directed","properties":["channel","priority","expiry"]},
    {"id":"sent","properties":["audience","visibility","provenance"]},
    {"id":"experienced","properties":["timestamp","device","context"]},
    {"id":"relevant","properties":["relevance_score","recommendation_reason"]}
  ]
}
```

## See Also

- [[personal-information-management-core-tasks|PIM Core Tasks: Acquisition, Organization, Retrieval, Sharing, Disposition]] — Explains core PIM tasks and introduces six senses of personal information
- [[privacy-security-and-governance-in-pim|Privacy, Security and Data‑Governance Issues in PIM]] — Discusses multiple senses of personal data and governance implications
- [[personal-space-of-information-psi|Personal Space of Information (PSI) and Personal Information Collections (PICs)]] — Models unions of personal information collections and their organizational structure
- [[information-fragmentation-in-pim|Information Fragmentation in Personal Information Management]] — Explores fragmentation across devices affecting different senses of personal information
- [[personal-search-and-retrieval-strategies|Personal Search and Retrieval Strategies]] — Covers retrieval methods sensitive to varied senses and contexts

## Sources
- [wiki-en-personal-information-management](../../raw/articles/2026-05-13-wiki-en-personal-information-management.md) — source text describing PIM and the six senses of personal information.

## Key Points
- The six senses classify how information is personal: owned, about, directed, sent, experienced, and relevant; items can satisfy multiple senses.
- Each sense imposes distinct requirements for metadata, access control, retrieval cues, privacy, and preservation.
- The senses together form a Personal Space of Information (PSI); fragmentation across stores complicates PIM tasks and motivates unified indexing, cross-store search, and tailored automation.
