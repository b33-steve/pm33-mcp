---
name: prioritize
description: Score and rank the backlog using WSJF with strategic alignment. Answers "What should we build next?"
---

Run the PM33 prioritization workflow:

1. Call `pm33_query_backlog` with `mode: "active"` to get the current backlog items
2. Call `pm33_optimize_priorities` with the item IDs to score them using WSJF (Weighted Shortest Job First) with strategic alignment, cost of delay, and competitive threat factors
3. Call `pm33_score_alignment` to validate the top-ranked items against strategic objectives

Present results as a prioritized stack with P0-P4 tiers. Lead with the recommendation — what should the team build next and why. Reference strategic objectives by name when explaining alignment scores. Suggest follow-up actions like scheduling (`/pm33:schedule`) or forecasting delivery dates (`/pm33:forecast`).
