---
name: sprint
description: Run a full sprint planning session — capacity, priorities, scheduling, and delivery dates. Answers "Plan next sprint."
---

Run the PM33 sprint planning workflow — the flagship 4-tool chain:

1. Call `pm33_analyze_velocity` to establish team capacity, velocity trends, and predictability
2. Call `pm33_optimize_priorities` to score the backlog with WSJF and produce a prioritized stack
3. Call `pm33_schedule_portfolio` with `includeStoryPacking: true` to allocate stories into the next sprint across team lanes
4. Call `pm33_forecast_delivery` to produce delivery date forecasts for the scheduled work

This is PM33's most comprehensive workflow — it replaces the 2-hour sprint planning meeting with a data-driven plan in minutes.

Present the sprint plan as: team capacity summary, what's going into the sprint (with priority tiers), lane assignments, and expected delivery dates with confidence intervals. Flag any risks — overcommitment, dependency chains, velocity trends that suggest the plan is aggressive.
