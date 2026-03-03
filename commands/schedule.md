---
name: schedule
description: Schedule epics across team lanes respecting velocity and dependencies. Answers "Schedule our roadmap."
---

Run the PM33 portfolio scheduling workflow:

1. Call `pm33_optimize_priorities` to establish the prioritized stack using WSJF scoring
2. Call `pm33_schedule_portfolio` to allocate epics across team lanes using PM33's TieredScheduler, respecting velocity, skills, and dependencies

If the user wants sprint-level assignments (not just epic-level), enable `includeStoryPacking: true` in the schedule call.

Present the schedule as a lane-by-lane allocation showing what each team works on and when. Highlight any capacity conflicts, dependency bottlenecks, or scheduling trade-offs. Suggest delivery forecasting (`/pm33:forecast`) for specific epics the user wants confidence intervals on.
