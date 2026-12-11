# ARIA, VERA, and SENTINEL

| System | Role | Current status |
| --- | --- | --- |
| ARIA | Conversational home and environmental intelligence | Local conversation, lighting, and search prototypes. |
| VERA | Leisure intelligence | Conversation, movie logging, and recommendation prototypes. |
| SENTINEL | Perception, monitoring, and security intelligence | Scene-question and environmental-observation prototypes under development. |

## ARIA

ARIA interprets requests through a local-model integration and dispatches supported lighting and search tools. Conversation context exists within the agent implementation; persistent general memory and a unified world state remain planned. Permissioned tool use is a design principle; complete enforcement remains a development goal.

## VERA

VERA has a separate conversational role and tool connections for movie logging and recommendations. The interface includes agent selection, side chat, and a Movie Intelligence panel. See [VERA and Movie Intelligence](vera-and-movie-intelligence.md). The Broader Movie Intelligence was covered in an additional Repo: https://github.com/aidanhasson-del/aurex-movie-intelligence.git

## SENTINEL

SENTINEL's current work goes beyond a future concept: implementations coordinate scene questions, environmental observations, recent history, and event/alert presentation. The vision interface presents scene responses. Broader scene understanding, spatial intelligence, and dependable monitoring still require development and evaluation.

These prototypes do not establish a validated security product. Operational monitoring details and configuration remain private.

## Shared context and presentation

The interface presents the three agents within the same environment and supports side chat while browsing other sections. Shared persistent understanding across all agents remains a development goal. Abstract agent visuals are distinct from the proposed digital-human avatar.

See [current capabilities](current-capabilities.md).
