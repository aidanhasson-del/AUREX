# Local-First Privacy

AUREX aims to keep intelligence and sensitive context on user-controlled systems. These principles describe design intent, not a security assessment or assurance that every prototype implements them.

| Category | Intended boundary |
| --- | --- |
| Language inference | Prefer local model execution. |
| Memory and personal context | Keep local with user control over retention. |
| Environmental state | Process and retain relevant observations locally. |
| Voice and computer vision | Prefer local processing; verify each component before claiming offline operation. |
| Automations | Evaluate and execute approved rules locally where integrations permit. |
| External services | Send only task-specific information needed for an approved request. |

Search, weather, cloud-dependent devices, streaming, or wearable synchronization may require online services. These examples explain possible connectivity needs and do not claim completed integrations.

## Permission boundaries

The target design limits each tool's purpose and separates proposed actions from execution authorization. New automations should be previewed and approved under defined rules. External requests should use minimal relevant inputs rather than unrestricted personal context.

Local processing does not establish complete privacy or security. Operational security configuration and personal records remain excluded from public documentation.
