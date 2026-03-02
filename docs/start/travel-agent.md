# Build a proactive travel agent with OpenClaw

This guide configures OpenClaw as a practical travel concierge that can:

- react to weather, traffic, and food deal stimulus,
- predict likely next user actions,
- influence choices naturally with user trust,
- and complete booking flows through browser control after explicit approval.

## 1) Keep the agent focused (shorter skill surface)

Use both bundled-skill filtering and an agent-level allowlist so unnecessary skills are not loaded for this workflow:

```json5
{
  skills: {
    allowBundled: ["travel-agent", "goplaces", "xurl"],
  },
  agents: {
    list: [
      {
        id: "travel-concierge",
        default: true,
        skills: ["travel-agent", "goplaces", "xurl"],
      },
    ],
  },
}
```

This keeps OpenClaw concise by reducing irrelevant skill instructions in the prompt.

## 2) Enable browser-led booking workflows

Enable browser control and keep web tools available:

```json5
{
  browser: {
    enabled: true,
  },
  tools: {
    deny: [],
  },
}
```

Expected conversation behavior:

1. The agent proposes options.
2. The agent asks, "Should I book this hotel for you now?"
3. On consent, the agent opens a booking website using browser tools.
4. The agent fills search/filter details and asks for final approval before checkout.

## 3) Where stimulus data comes from

The travel behavior should consume external signals from these sources:

- **Weather + AQI + pollen:** Google Air Quality API, Google Pollen API, or trusted weather pages.
- **Traffic + route ETAs:** Google Directions API and Distance Matrix API.
- **Food deals:** provider offer pages indexed via `web_search` and pulled with `web_fetch`.
- **Booking constraints:** booking site pages via browser control.

If a direct API integration is not available yet, gather the same signals through `web_search` + `web_fetch` and keep source links in the reply for transparency.

## 4) Wire travel stimulus from Google Cloud and AWS

Recommended split:

- **Google Cloud**
  - Cloud SQL or AlloyDB: user profiles, itineraries, bookings.
  - Firestore: user preference/state store.
  - BigQuery: travel trend + recommendation analytics.
  - Google Maps Platform APIs: places, routes, travel time.
  - Air Quality API and Pollen API: comfort/health signal scoring.
- **AWS**
  - EventBridge: event ingestion bus for weather/traffic/deal updates.
  - Lambda: normalize and score incoming stimulus.
  - DynamoDB: low-latency recommendation cache.
  - S3: itinerary docs, booking artifacts, receipts.
  - Bedrock (optional): additional LLM routing/summarization layer.

## 5) Practical trust policy

For every recommendation, the agent should include:

- evidence (what changed in weather/traffic/deals),
- expected outcome (time saved, budget saved, comfort improved),
- fallback option if assumptions fail.

Never execute irreversible payment actions without explicit user confirmation.
