# VERA and Movie Intelligence

VERA is AUREX's leisure-focused conversational intelligence. Alongside ARIA's home-interaction role and SENTINEL's perception role, VERA provides a distinct interface for entertainment exploration and movie recommendations.

## Additional GitHub Repo

The movie intelligence is discussed in further detail in an additional repository: https://github.com/aidanhasson-del/aurex-movie-intelligence.git

## Existing prototype scope

VERA connects conversation with movie logging and recommendation tools. A separate Movie Intelligence interface presents recommendations, viewing history, and preference predictions. Supporting work includes metadata retrieval, local record storage, feature processing, a model-training path, rating prediction, and candidate ranking.

VERA and Movie Intelligence form an integrated prototype. End-to-end reliability remains an area for development.

| Responsibility | Prototype direction |
| --- | --- |
| Conversation | Discuss viewing choices and request recommendations. |
| Viewing records | Record movies and user-provided reviews or ratings locally. |
| Recommendation model | Estimate preference and rank candidate movies using learned features. |
| Interface | Present recommendation cards, history, and accessible side chat. |

Predicted ratings are model outputs, not measured recommendation accuracy. No benchmark, training-set size, or evaluation result is claimed. This preference model is distinct from the planned environmental world-model research.

## Local and online boundaries

Local storage and model prediction form part of the prototype. Movie metadata retrieval can require an external service. Viewing history, ratings, and raw training records remain private; public descriptions should explain the workflow without publishing those records.


See [current capabilities](current-capabilities.md) and [local-first privacy](local-first-privacy.md).
