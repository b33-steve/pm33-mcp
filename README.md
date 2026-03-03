# PM33 MCP Server

PM33 is an AI-powered product management platform. The PM33 MCP server connects Claude to your team's backlog, velocity, competitive intelligence, strategic objectives, and scheduling engine.

## Skills

### PM33 Product Manager

**File:** [`pm33-product-manager.md`](pm33-product-manager.md)

Teaches Claude to act as a product manager using PM33's 9 MCP tools. Guides multi-tool chaining for 8 core workflows:

| User Question | Tool Chain |
|---|---|
| "What should we build next?" | query_backlog → optimize_priorities → score_alignment |
| "When will X ship?" | analyze_velocity → forecast_delivery |
| "Write a PRD for this feature" | query_backlog → score_alignment → generate_prd |
| "What are competitors doing?" | competitive_threats |
| "How should we respond to Competitor X?" | competitive_threats → score_alignment → analyze_scenario |
| "What if we delay X?" | analyze_scenario |
| "Schedule our roadmap" | optimize_priorities → schedule_portfolio |
| "Plan next sprint" | analyze_velocity → optimize_priorities → schedule_portfolio → forecast_delivery |

## MCP Server

- **Server URL:** `https://pm-33.io/mcp`
- **Transport:** Streamable HTTP
- **Auth:** OAuth 2.0 (PKCE) or API key
- **Tools:** 9 tools covering backlog, prioritization, forecasting, competitive intel, PRD generation, scheduling, and scenario analysis
- **Resources:** 5 data resources + 4 interactive MCP App views
- **Documentation:** [https://pm-33.io/docs/mcp](https://pm-33.io/docs/mcp)

## License

MIT
