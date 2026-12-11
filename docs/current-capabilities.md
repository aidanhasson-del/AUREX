# Current Capabilities

The categories below distinguish visible results, implementation evidence, and future goals. This review inspected implementation structure and supplied screenshots without running AUREX, activating devices, opening personal databases, or testing integrations.

## Demonstrated in supplied media

| Capability | Evidence | Limit |
| --- | --- | --- |
| ARIA, VERA, and SENTINEL interface presentations | Supplied screenshots show distinct agent selections and visual states. | Presentation does not prove agent autonomy, device operation, or digital-human animation. |
| Persistent side-chat interface | Supplied screenshot shows VERA conversation alongside another panel. | The conversation requires publication approval. |
| Movie recommendation presentation | Supplied screenshot shows recommendation cards and predicted-preference labels. | Predictions are not accuracy measurements; personal viewing data must be reviewed. |
| Scene-question response presentation | Supplied vision screenshot shows a response and recent observation entries. | This supports a captured UI result, not recognition accuracy or security reliability. |
| Recorded project presentation | [AUREX demo](https://youtu.be/W6T3E5689eA). | Video contents were not independently reviewed; feature timestamps remain unconfirmed. |

## Prototype implementation

| Capability | Evidence | Remaining confirmation |
| --- | --- | --- |
| ARIA conversation and tools | Local-model calls, conversation history, and lighting/search dispatch. | Current runtime operation and approval boundaries. |
| VERA leisure intelligence | Separate conversational agent connected to movie logging and recommendations. | Current end-to-end behavior. |
| Movie Intelligence | Metadata retrieval, viewing/review persistence, feature processing, model training, preference prediction, ranking, backend routes, and frontend requests. | Evaluation results, data quality, and reliability. |
| Individual and grouped lighting controls | Device requests and frontend controls for power, color, brightness, and grouped actions. | Successful device execution; displayed controls alone are insufficient. |
| Internet search | Structured search tool and request implementation. | Current external-service operation. |
| Local speech synthesis | Kokoro-based synthesis and agent-specific speech integration. | Audio quality, available runtime assets, and end-to-end operation. |
| Browser speech input | Browser recognition hooks, result handling, and recognition startup. | Browser support and processing locality; local inference does not prove local recognition. |
| Themed interface and side chat | Theme state, agent selection, and floating-chat implementation. | All browser/device combinations. |
| Morning routines | Scheduled alarm/audio/light actions, briefing generation, and interface controls. | Current scheduling, audio playback, and briefing behavior. |
| Backend communication | FastAPI applications, integration handlers, and frontend requests. | Live operation was not tested during review. |

## In development

| Capability | Evidence | Limit |
| --- | --- | --- |
| SENTINEL scene questions and observations | Camera/vision coordination, model calls, observation queue, and question handling. | No monitoring, accuracy, or reliability guarantee. |
| Recent environmental context | Observation persistence and recent-history retrieval for vision reasoning. | A limited observation history is not a unified spatial world model. |
| Event and alert presentation | Event/history and alert-related implementation. | Operational rules and security configuration remain private. |
| Health-service integrations | Connection, refresh, retrieval, and disconnect implementations for WHOOP and Withings; interface connection controls. | Supplied interface shows disconnected services; successful synchronization is unconfirmed. |

## Planned or not verified

| Capability | Evidence | Status |
| --- | --- | --- |
| Persistent general assistant memory | Conversation buffers and observation storage exist, but do not establish this feature. | End-to-end persistent personal memory unverified. |
| Unified world state and spatial intelligence | Project direction and narrower observation prototypes. | Broader integration remains a research/development goal. |
| Complete automation engine | Existing scheduling/actions are an early foundation. | Full validation, preview, testing, approval, logging, versioning, and rollback unverified. |
| AI-generated automation drafts | Project vision. | Planned. |
| Digital-human avatar, expressions, visemes, and Unity | Project direction; supplied media shows abstract agent visuals. | Current implementation unverified; future embodiment direction. |
| Predictive/adaptive environmental world models | Long-term research direction. | Planned; distinct from existing movie-preference predictions. |

