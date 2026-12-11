# Automation Vision

| Part | Meaning |
| --- | --- |
| WHEN | A defined event occurs. |
| IF | Explicit conditions are satisfied. |
| THEN | Approved actions execute. |

Scheduling, morning alarm/audio/light actions, and generated briefings provide an early foundation. Start/stop and schedule-management paths exist in the implementation, but current operation was not tested. The full lifecycle below remains planned unless separately confirmed.

ARIA may eventually translate natural language into structured drafts. A deterministic engine should validate supported events, conditions, and action boundaries. A preview should explain expected effects, testing should exercise the rule, and the user should approve the validated version before activation.

The engine should execute approved rules rather than allow unrestricted model-improvised actions. Execution records should explain triggers, outcomes, and failures while limiting sensitive context. Changes should produce reviewable versions, with rollback to prior approved definitions where feasible.

Rule rollback does not guarantee reversal of physical actions already taken.

[AIDAN: CONFIRM IMPLEMENTED VALIDATION, PREVIEW, TESTING, APPROVAL, EXECUTION, LOGGING, VERSIONING, AND ROLLBACK STEPS.]
