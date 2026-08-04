# SmartChainAI Demo Script (2-3 Minutes)

## Goal
Show live shipment tracing with Folium maps, AI-driven delay prediction, risk visualization, and automatic route notifications.

## Duration
~2 minutes 30 seconds

## Pre-Demo Setup (before presenting)
- Backend running on port `5000`
- AI service running on port `8000`
- Frontend running on port `5173`
- Login with demo operator account
- Open Shipments page with at least one shipment visible

## Script

### 0:00 - 0:20 | Opening
"This is SmartChainAI, an end-to-end logistics intelligence platform. In under three minutes, I will show shipment tracing, AI-based delay prediction, risk trends, and route notifications in one workflow."

### 0:20 - 0:45 | Trace a Shipment
Action:
- In Shipment Inventory, click `Trace location` for a shipment.

Narration:
"When I enable trace, the system opens live route context for this shipment. We see origin, current location, and destination in one path."

### 0:45 - 1:15 | Folium Map View
Action:
- Scroll to `Map Trace` card.
- Point to `Folium map active` badge.
- Optionally click `Open interactive map`.

Narration:
"The map card is powered by Folium through the AI microservice. If Folium is available, the interactive route is embedded directly; otherwise, the app safely falls back to static map rendering."

### 1:15 - 1:55 | AI Prediction + Risk Panel
Action:
- In `Prediction and Route Notify` card, highlight:
  - `Live AI` or `Fallback Mode` badge
  - Prediction text (`Expected delay ... hour(s)`)
  - Risk level and percentage
  - `Prediction Trends` bar chart

Narration:
"This panel shows model-driven delay prediction. The source badge tells operators whether this is coming from live AI or fallback estimation. We also visualize delay risk versus on-time chance in the trend chart for faster decision-making."

### 1:55 - 2:25 | Automatic Notify on Trace
Action:
- Point to `Auto notify on trace` toggle (enabled).
- Click trace on another shipment.
- Show confirmation message in UI.

Narration:
"When Auto notify on trace is enabled, SmartChainAI sends a route notification automatically as soon as tracing is active. Operators can disable it at any time using this toggle and still send manual notifications with the Notify button."

### 2:25 - 2:45 | Close
"So in one flow, SmartChainAI gives us route visibility, AI delay intelligence, actionable risk context, and automated operator notifications. This reduces reaction time and improves shipment reliability."

## Optional Backup Line (if AI is unavailable)
"The platform remains operational in fallback mode, clearly labeled to users, so operations continue even if the AI service is temporarily unavailable."