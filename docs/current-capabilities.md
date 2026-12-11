# Current Capabilities

AUREX is under active development. The sections below describe capabilities as Working, Prototype, In Development, or Planned, with their current scope and limitations.

## Working interface features

| Capability | Current scope | Limitations |
| --- | --- | --- |
| ARIA, VERA, and SENTINEL interface presentations | Working: distinct agent selections and visual states. | Agent visuals are separate from autonomy, device operation, and digital-human animation. |
| Persistent side-chat interface | Working: VERA conversation alongside another panel. | Conversations are private unless approved for publication. |
| Movie recommendation presentation | Working: recommendation cards and predicted-preference labels. | Predictions are not accuracy measurements; personal viewing data remains private. |
| Scene-question response presentation | Prototype: scene responses and recent observation entries. | Recognition accuracy and security reliability remain development challenges. |
| Recorded project presentation | Prototype: [AUREX demo](https://youtu.be/W6T3E5689eA). | The recording introduces the project; planned capabilities remain future work. |

## Prototype implementation

| Capability | Current scope | Limitations |
| --- | --- | --- |
| ARIA conversation and tools | Prototype: local-model calls, conversation history, and lighting/search dispatch. | Runtime reliability and complete approval controls remain development goals. |
| VERA leisure intelligence | Working: separate conversational agent connected to movie logging and recommendations. | Part of an evolving prototype platform. |
| Movie Intelligence | Working: metadata retrieval, viewing/review persistence, feature processing, model training, preference prediction, ranking, backend routes, and frontend requests. | Model evaluation, data quality, and reliability remain development areas. |
| Individual and grouped lighting controls | Prototype: device requests and frontend controls for power, color, brightness, and grouped actions. | Device execution depends on integration support; interface controls alone do not ensure success. |
| Internet search | Prototype: structured search tool and requests. | Depends on external-service availability. |
| Local speech synthesis | Prototype: Kokoro-based synthesis and agent-specific speech integration. | Audio quality and end-to-end operation depend on available runtime assets. |
| Browser speech input | Prototype: browser recognition hooks, result handling, and recognition startup. | Browser support and processing locality vary; local inference does not make recognition local. |
| Themed interface and side chat | Prototype: theme state, agent selection, and floating chat. | Browser and device compatibility may vary. |
| Morning routines | Working: scheduled alarm/audio/light actions, briefing generation, and interface controls. | Part of an evolving prototype platform. |
| Backend communication | Prototype: FastAPI applications, integration handlers, and frontend requests. | End-to-end reliability remains a development goal. |

## In Development

| Capability | Current scope | Limitations |
| --- | --- | --- |
| SENTINEL scene questions and observations | In Development: camera/vision coordination, model calls, observation queue, and question handling. | No monitoring, accuracy, or reliability guarantee. |
| Recent environmental context | In Development: observation persistence and recent-history retrieval for vision reasoning. | A limited observation history is not a unified spatial world model. |
| Event and alert presentation | In Development: event/history and alert-related functionality. | Operational rules and security configuration remain private. |
| Health-service integrations | In Development: connection, refresh, retrieval, and disconnect paths for WHOOP and Withings; interface connection controls. | Successful synchronization remains a development goal. |

## Planned

| Capability | Current scope | Status |
| --- | --- | --- |
| Persistent general assistant memory | Conversation buffers and observation storage provide a narrower foundation. | Planned: end-to-end persistent personal memory. |
| Unified world state and spatial intelligence | Project direction building on narrower observation prototypes. | Planned: broader environmental integration. |
| Complete automation engine | Existing scheduling/actions are an early foundation. | Planned: full validation, preview, testing, approval, logging, versioning, and rollback. |
| AI-generated automation drafts | Natural-language automation drafting. | Planned. |
| Digital-human avatar, expressions, visemes, and Unity | Future embodiment beyond current abstract agent visuals. | Planned: exploratory avatar development. |
| Predictive/adaptive environmental world models | Long-term research direction. | Planned; distinct from existing movie-preference predictions. |

