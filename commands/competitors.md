---
name: competitors
description: Surface competitive intelligence alerts with recommended actions. Answers "What are competitors doing?"
---

Run the PM33 competitive intelligence workflow:

1. Call `pm33_competitive_threats` to retrieve competitive intelligence alerts with recommended actions

This is a standalone tool — no chaining needed for a competitive landscape overview. The tool is tenant-scoped (no workspaceId required).

Present the competitive landscape with threat levels, recent moves, and recommended actions. If the user wants to go deeper on a specific competitor, suggest the response workflow (`/pm33:respond`) which models the impact of responding to a specific threat.
