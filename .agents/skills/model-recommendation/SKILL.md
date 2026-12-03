---
name: model-recommendation
description: "Recommend the lowest-resource available Codex model and reasoning level that can robustly handle a proposed software engineering task; ask for approval before implementation."
---

# Model Recommendation

Before beginning a proposed coding task, recommend a model and reasoning level that are sufficient for robust completion while keeping usage low. Apply this skill to repository coding requests, including requests to resume from a status bookmark. Do not use it for unrelated conversation or non-coding tasks.

## Workflow

1. Read the task request and any context already provided. If the user asks to resume work, read the repository's status bookmark and inspect only the files needed to identify the next concrete task. Keep this assessment lightweight; do not begin implementation or broad investigation.
2. Check the models and reasoning levels actually available in the current model picker/session. Do not assume a model name, availability, relative price, or capability from an old list. If the available catalog cannot be observed, say so and make a clearly labeled best-effort recommendation using known model families rather than claiming the picker was checked.
3. Select the least resource-intensive available combination that still has enough coding, reasoning, and tool-use capability for the task's complexity and risk. Consider ambiguity, number of affected layers/files, security or data-integrity consequences, verification burden, repository context, and the cost of a mistake. Prefer lower reasoning effort when the task is clear and bounded; raise it when the task needs investigation, careful design, or broad verification.
4. Present a concise recommendation with: model, reasoning level (if selectable), confidence, one-sentence rationale, and a brief fallback/escalation condition if the task proves harder than expected. Then ask the user to approve, choose another model, or decline. Do not start implementation, run tests, or make changes until the user responds with approval. Read-only inspection needed to make the recommendation is allowed.
5. Respect the user's choice. If they choose another available model or explicitly ask to proceed with the current model, accept it without arguing. If they approve a model different from the one active, explain that Codex cannot change the active model from skill instructions; ask them to select it in the model picker and then continue when they confirm. Never claim a model switch occurred unless the environment confirms it.
6. After approval, continue the original task without repeating the recommendation. If new evidence materially changes the required capability, pause and make a revised recommendation before proceeding beyond the already approved scope.

## Calibration

Use current product/model-selection guidance only when it is readily available; do not spend substantial context or time researching model catalogs for a routine task. As a general starting point, efficient models suit narrow, explicit edits and triage; the everyday capable coding model suits ordinary bug fixes and multi-file implementation; the strongest model is reserved for genuinely ambiguous, novel, high-impact, or deeply coupled work. These are starting points, not fixed name mappings. Prefer a stronger reasoning setting on an efficient model when that is sufficient, rather than jumping to a stronger model by default.

Do not describe token savings as guaranteed. Explain that the recommendation is a judgment about the smallest suitable model/effort, and that higher capability may be appropriate if investigation reveals unexpected complexity.
