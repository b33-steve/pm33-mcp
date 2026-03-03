---
name: forecast
description: Forecast when a feature or epic will ship with confidence intervals. Answers "When will X ship?"
---

Run the PM33 delivery forecast workflow:

1. Call `pm33_analyze_velocity` to establish the team's current delivery capacity, trends, and predictability score
2. Call `pm33_forecast_delivery` to run PM33's multimodal optimization engine and produce probabilistic completion date forecasts

If the user specified a feature or epic name, filter the forecast to that item. If not, forecast the top items in the backlog.

Present results with confidence intervals (P50, P75, P90, P95). Explain what drives the range — velocity variance, scope uncertainty, dependency risks. Suggest scenario modeling (`/pm33:whatif`) if the user wants to explore how changes affect the timeline.
