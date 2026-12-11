# Architecture Overview

AUREX combines local conversational agents, connected tools, an expressive interface, and environmental prototypes. The table distinguishes implementation evidence from the broader architecture being explored.

| Layer | Responsibility | Current scope |
| --- | --- | --- |
| Interface | Conversation, controls, agent visuals, themes, and side chat | Implemented interface/prototype paths and supplied screenshots. |
| ARIA | Home interaction and tool selection | Local-model conversation with lighting/search tools. |
| VERA / Movie Intelligence | Leisure conversation and preference recommendations | Movie records, metadata, training/prediction paths, ranking, and interface integration. |
| SENTINEL | Environmental perception | Scene questions, observation processing/history, and event presentation under development. |
| Local speech | Spoken responses | Local synthesis implementation and agent integrations; browser-dependent speech input. |
| Memory | Retain relevant context | Conversation buffers and narrow observation history exist; general persistent memory unverified. |
| World state | Represent environmental understanding | Limited observation context exists; unified spatial world state remains a goal. |
| Tools/integrations | Bounded device and information actions | Lighting, search, metadata, and health-connection work; live operation varies and needs confirmation. |
| Automation | Deterministic rules | Morning/scheduling actions exist; the complete reviewed lifecycle remains planned. |
| Avatar | Communicate attention and behavior | Abstract visual presence exists; digital-human embodiment and Unity remain unverified directions. |

## Interaction flow

User input → AUREX interface → ARIA reasoning → permissioned tool selection → local system or approved online service → environmental action → state update → interface, voice, or avatar response.

This is the conceptual home-action flow. VERA handles leisure requests, while SENTINEL handles perception questions and observations. A unified cross-agent context and complete permission pipeline are not established by this review.

## Existing prototypes and future coordination

The movie-preference model is a current prototype area, distinct from the planned environmental world-model work. Observation storage is a narrower form of retained environmental context, distinct from persistent general assistant memory.

The intended automation architecture separates model-proposed drafts from deterministic validation and approved execution. Existing scheduled actions do not establish the entire target control model.

See [capability evidence](current-capabilities.md), [VERA](vera-and-movie-intelligence.md), [privacy](local-first-privacy.md), and [automation vision](automation-vision.md).
