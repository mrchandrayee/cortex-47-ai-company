# Cortex — 47 AI Agents Company Brain

Runnable screen-based reconstruction of the supplied 38.5-second vertical video.

## Screens/features reconstructed
- Cortex shell with Map, Chats, Dashboards and Files tabs.
- Company Brain graph with 47-agent department clusters.
- Agent list, live activity and cross-team workflow list.
- Chat interface with selectable model names and local demo conversation behavior.
- Dashboards for Paid Ads, Pipeline, Finance, Content, Delivery and Hiring.
- Outstanding invoice/client list.
- Files view with email/call/document counts and recent documents.
- Responsive desktop/mobile navigation.

## Run
Requires Node.js 18+.
```bash
npm install
npm run dev
```
Open http://localhost:5173.

## Build
```bash
npm run build
npm run preview
```

## Important source fidelity notes
This is a screen-based reconstruction, not the original application's source code. The video visibly identifies Cortex, Map/Chats/Dashboards/Files, 47 AI agents, example task names, model choices and selected dashboard metrics. The actual source does not expose API contracts, prompts, credentials, database schema, model-provider configuration or backend execution. Agent counts by cluster and graph node positions are visual approximations. Chat, agent run and pause controls are local demo interactions; they do not invoke real AI models or send messages/calls.
