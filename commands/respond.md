---
name: respond
description: Analyze a competitive threat and model the impact of responding. Answers "How should we respond to Competitor X?"
---

Run the PM33 competitive response workflow:

1. Call `pm33_competitive_threats` to get the specific threat details and recommended actions
2. Call `pm33_score_alignment` to check whether the current backlog already covers the competitive gap
3. Call `pm33_analyze_scenario` to model the impact of the recommended response — delivery date shifts, cost impact, and risk score changes

Present the analysis as a decision framework: what's the threat, do we already have coverage, and what happens if we respond vs. don't respond. Include the cost of inaction alongside the cost of action. Suggest prioritization (`/pm33:prioritize`) if the response needs to be weighed against other backlog items.
