# AUREX

**A local-first embodied AI platform for home intelligence, automation, and physical-world interaction.**

AUREX is a personal AI systems engineering project exploring how locally operated intelligence can understand its surroundings, interact with connected tools, and communicate through a persistent digital presence. It brings together conversational AI, environmental context, home automation, and embodied interaction within an evolving platform.

**Status:** Active research and prototype development. This repository is a public showcase and documentation space; the implementation remains private.

## Watch the AUREX Demo

[Watch the AUREX Demo on YouTube](https://youtu.be/W6T3E5689eA)

The recording offers a visual introduction to the project. Features described as planned below represent future direction, rather than claims about what appears in the video.

## Documentation

- [Architecture overview](docs/architecture-overview.md)
- [Capabilities and evidence](docs/current-capabilities.md)
- [Roadmap](docs/roadmap.md)
- [Local-first privacy](docs/local-first-privacy.md)
- [ARIA and SENTINEL](docs/aria-and-sentinel.md)
- [Automation vision](docs/automation-vision.md)
- [Embodied intelligence](docs/embodied-intelligence.md)
- [Changelog](CHANGELOG.md) and [ownership notice](LICENSE.md).

## What Is AUREX?

AUREX explores a persistent local intelligence that can become part of a physical space. Its long-term purpose is to develop an interface for environmental understanding, ambient automations, and a design for future real world implementation of AI.

The platform's direction includes:

- Maintaining useful context about the environment over time.
- Interacting with lighting, devices, and other connected systems.
- Supporting natural interaction through conversation and voice.
- Expressing attention and system state through an embodied digital presence.
- Turning user intent into understandable, controlled automations.

These are engineering objectives at different stages of development, rather than a completed product specification.

## Why AUREX Exists

In today's world, AI interaction takes many forms: chat, ML models that recommend or classify, prediction algorithms, self-driving cars, and enterprise automations. So much of AI is based on accomplishing tasks and automating workflows. This project looks to explore the part of AI that is integrated into our everyday lives. 
What happens when Artificial Intelligence is no longer just a responsive chat interface or agentic tool calling but an environmental intelligence that functions in our physical world? How can AI actually improve the spaces we live and operate within? Can AI learn to predict our environments?

These are questions I look to explore in the project of AUREX as an evolving environmental and reactive intelligence system. AUREX is a vision of what I believe the future to be for AI beyond enterprise solutions, where it is embedded into our environments, operating to make our lives more efficient and create an interactive experience we envisioned in film. 

## Core Systems

### ARIA

ARIA is the primary conversational and environmental intelligence within AUREX. Its work combines local language-model interaction with structured tool selection and connected devices. ARIA currently supports a chat interface, device control, multimodal intelligence, and AUREX intelligence. The intended direction includes persistent context and assistance with creating automations.

ARIA's visual presence is intended to reflect system state and make interaction feel continuous within the environment.

### SENTINEL

SENTINEL is the perception, monitoring, and security intelligence under development. Existing computer-vision and perception experiments provide a starting point for locally processing environmental information. Broader scene understanding and dependable monitoring remain development goals; these prototypes should not be interpreted as a validated security product in their current state, particularly given vision-language-model processing delays. 

### VERA

VERA is the movie recommendation head and activity intelligence within AUREX. Its work combines local language-model interaction with structured tools and a connection to the movie recommendation model and pipeline. VERA supports a chat interface and multimodal intelligence. The intended direction includes fitness integration, avatar guidance for workouts, and integration into a VR interactive simulation world. 

### Movie Intelligence

Movie Intelligence connects VERA conversation with a personalized recommendation model and a local viewing library. It supports movie logging, metadata retrieval, preference prediction, candidate ranking, and recommendation cards in a dedicated interface. Predicted ratings express estimated preferences rather than measured model accuracy.

See [VERA and Movie Intelligence](docs/vera-and-movie-intelligence.md) for the workflow and its current scope.

### Morning Briefings

ARIA is integrated into a scheduled morning routine that prepares a web-informed update and delivers it through generated speech alongside alarm audio and lighting actions. This provides a concrete example of conversation, information retrieval, voice, and connected-device tools working together in a daily routine.

### AUREX Interface

The interface provides a unified visual workspace for AI interaction, lighting, devices, health information, automations, and system status. Multiple visual themes support different presentations of the same core experience. ARIA, SENTINEL, and VERA occupy the AI portion of the interface.

### Environmental Intelligence

Environmental Intelligence is the future state of AUREX interaction and AI enablement. As the project progresses, integrations and model development will allow for a fully interactive system that will make decisions on its own and process environmental triggers to react. 

### Automation Platform

Scheduling and action experiments provide an early foundation. The longer-term platform will separate natural-language assistance from validated, deterministic automation execution, with review and approval before activation.

### Embodied Avatar

A persistent digital-human or android representation is a research direction for AUREX. Planned exploration includes model-driven behavior, attention, facial expression, blinking, visemes, and head movement. Unity integration is a possible development path. These avatar capabilities are not presented here as verified implementations.

## Current Capabilities

The available project materials support the following areas of implementation and prototype work. Their presence in the private project does not establish production readiness or independently verified runtime behavior.

| Area | Evidence-supported scope |
| --- | --- |
| Local AI | Ollama-based language-model integration and conversational ARIA, VERA work. |
| VERA and Movie Intelligence | Leisure conversation, movie logging, personalized preference predictions, and ranked recommendations in a dedicated interface. |
| Morning briefings | Scheduled web-informed updates delivered through ARIA speech as part of the morning alarm routine. |
| Tool interaction | Structured tool-selection logic and dedicated tool integrations. |
| Lighting | Govee lighting-control integration experiments. |
| Internet tools | A search-tool integration for externally sourced information. |
| Voice | Voice-output model that generates audio from text produced by the three agents. |
| Interface | A web interface with multiple visual themes and sections for connected experiences. |
| Backend | FastAPI-based application communication. |
| Automations | Scheduling and action prototypes; the full automation platform remains in development. |
| Perception | Computer-vision and SENTINEL-related development prototypes. |

## System Concept

The intended interaction cycle connects user intent to an observable response:

**User input → AUREX interface → ARIA reasoning → permissioned tool selection → local system or approved online service → environmental action → state update → interface, voice, or avatar response.**

This is a conceptual flow rather than a description of a fully implemented control pipeline. Each action should have a defined scope, and the interface should make the result understandable to the user.

## Local-First Architecture

AUREX is designed to keep intelligence and sensitive context close to the user. Local-first is an architectural goal, not a claim that every integration operates offline or that every listed safeguard is complete.

| Component | Local or online | Intended purpose |
| --- | --- | --- |
| Language model | Local | Run core conversational inference on user-controlled hardware. |
| Memory and personal context | Local by design | Retain relevant context without routinely sending it to external services. |
| Automation execution | Local by design | Evaluate conditions and run approved actions under explicit rules. |
| Environmental state | Local by design | Maintain a persistent understanding of relevant environmental conditions. |
| Voice processing | Local where possible | Support speech recognition and synthesis while limiting external audio processing. |
| Computer vision | Local by design | Interpret camera and environmental observations within the user's environment. |
| Smart-device control | Local or online, depending on integration | Operate connected devices through the interfaces they support. |
| Internet tools | Explicit online access | Retrieve information such as search results or weather when requested. |
| Streaming and wearable integrations | May require online services | Access provider-dependent features or synchronization when approved. |

The intended policy is to send only the information required for an approved external request. Permissioned tool use, modular integrations, privacy, and user ownership guide the design. Streaming, wearable support, and other examples in this table describe possible connectivity needs rather than verified integrations.

## Automation Vision

The planned automation model has three understandable parts:

| Part | Meaning |
| --- | --- |
| WHEN | An event occurs. |
| IF | Defined conditions are true. |
| THEN | Approved actions execute. |

ARIA will eventually translate natural-language requests into structured automation drafts. A deterministic automation engine is intended to validate those drafts, preview their effects, support testing and user approval, and then execute, log, and version approved automations.

The model will propose intent and structure. Activation and execution will depend on validated rules and approval, rather than unrestricted execution of model-generated logic. This complete workflow remains a development objective.

## Embodied Intelligence

The long-term research direction connects perception, world state, attention, reasoning, behavior, facial expression, voice, and physical actions. An embodied presence could communicate when the system is listening, considering a request, taking an action, or waiting for input.

The intended avatar would respond through models and behavior systems rather than function as a prerecorded video. Achieving coherent behavior across these layers remains an engineering challenge and an area for experimentation.

## Project Status

Status labels describe the available evidence conservatively. This overview does not report runtime testing, benchmark results, or independent validation.

| Status | Scope | Qualification |
| --- | --- | --- |
| Recorded demonstration | Linked AUREX video | A creator-supplied recording is available above. |
| Prototype | ARIA conversation, local inference, tool selection, lighting, search, voice output, interface themes, and scheduling | Implementation materials support describing these as prototype work; completeness and reliability vary. |
| Creator-confirmed working | VERA movie logging/recommendations and ARIA morning briefings | Confirmed in project status notes; not independently runtime-tested during documentation review. |
| In development | SENTINEL and environmental perception | Vision-related experiments exist; broader monitoring and spatial intelligence remain unfinished. |
| Planned / not verified | Persistent memory and unified environmental state | Design goals; a complete end-to-end implementation is not established by this review. |
| Planned | Natural-language automation drafting with validation, approval, logging, and versioning | The full automation lifecycle is a future platform goal. |
| Planned / exploratory | Embodied avatar and Unity integration | A development direction, not a verified current capability. |
| Planned | Predictive and adaptive world models | Long-term research direction without claimed results. |

## Technology Areas

The private project materials support work with **Python, FastAPI, Ollama, SQLite, local language models, web technologies, Govee integration, computer vision, and voice-output experiments**.

**Unity-based embodiment** is a proposed direction. Persistent memory, richer environmental models, and a deterministic automation lifecycle will require further engineering. Naming a technology or research area here does not imply a completed integration.

## Roadmap

Stages organize direction, with no assigned dates or implication that earlier stages are complete.

| Stage | Intended outcome |
| --- | --- |
| 1. Local intelligence and tool control | Strengthen local conversation and bounded connected actions. |
| 2. Voice and persistent memory | Enhance voice interaction and user-controlled contextual memory. |
| 3. Automation engine | Validate, preview, test, approve, execute, and record deterministic rules. |
| 4. AI-generated automations | Turn natural-language requests into reviewable drafts with versioning and rollback. |
| 5. Environmental perception | Connect observations to useful environmental state. |
| 6. Embodied avatar | Coordinate attention, expression, voice, and behavior. |
| 7. SENTINEL | Develop contextual monitoring and spatial understanding. |
| 8. Predictive and adaptive world models | Evaluate narrow research questions about anticipation and adaptation. |

See [current capabilities](docs/current-capabilities.md) for evidence-supported status.

## Repository Purpose

This repository serves as project documentation, a public development journal, a demonstration archive, and a high-level record of system architecture and research direction. The initial content is this overview; additional reviewed updates may be added over time.

Private source code, model files, credentials, home configuration, personal data, and security-sensitive implementation details are intentionally excluded. This is a documentation and showcase repository and does not distribute the AUREX application or grant access to its private implementation.

## Creator

I'm **Aidan Hasson**, the creator of AUREX. This personal project explores local AI systems, embodied interaction, and intelligent environments through ongoing engineering and experimentation.

- **GitHub:** https://github.com/aidanhasson-del
- **LinkedIn:** https://www.linkedin.com/in/aidan-hasson/
- **Contact:** aidanhasson@gmail.com

## Disclaimer

AUREX is an independent personal research and engineering project under active development. Capabilities, interfaces, and priorities may change as the project evolves. Product names and trademarks referenced for integrations belong to their respective owners.