---
name: prd
description: Generate a PRD with strategic context and competitive landscape. Answers "Write a PRD for this feature."
---

Run the PM33 PRD generation workflow:

1. Call `pm33_query_backlog` to get the work item context for the feature the user wants a PRD for
2. Call `pm33_score_alignment` to enrich with strategic alignment data — this connects the PRD to business objectives
3. Call `pm33_generate_prd` with `includeStrategicContext: true` for full strategic enrichment

Note: Steps 2 and 3 consume AI credits. Mention this to the user before proceeding.

Present the generated PRD with strategic context prominently featured — this is PM33's differentiator. The PRD should connect the feature to business outcomes, not just describe what to build. Suggest follow-up actions like forecasting delivery (`/pm33:forecast`) or scheduling (`/pm33:schedule`).
