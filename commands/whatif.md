---
name: whatif
description: Model the impact of scope, timeline, or resource changes. Answers "What if we delay/add/cut X?"
---

Run the PM33 scenario modeling workflow:

1. Call `pm33_analyze_scenario` with the user's proposed change to model the impact against the current plan

Ask the user to describe the change if they haven't already — adding scope, cutting a feature, delaying a milestone, changing team size, etc.

Present the scenario results: delivery date shifts, cost impact, risk score changes, and downstream effects on dependent work. Compare the proposed scenario against the baseline plan. If the change looks favorable, suggest scheduling (`/pm33:schedule`) to see how it fits across team lanes.
