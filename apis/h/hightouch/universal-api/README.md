# <img src="https://images.mindcloud.co/apps/icons/hightouch_1776886606866.png" alt="Hightouch logo" width="28" height="28"> Hightouch: Universal API

Manage Hightouch sources, models, syncs, and event contracts

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/hightouch/latest
- **Category:** IT Operations / Integration & Automation
- **Actions:** 36
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://hightouch.com
- **Vendor API docs:** https://hightouch.com/docs/developer-tools/api-guide

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Destinations](actions/list-destinations.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hightouch/actions/list-destinations/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (36)

### Decision Engine Flow

| Action | Operation | Description |
| --- | --- | --- |
| [Get Decision Engine Flow](actions/get-decision-engine-flow.md) | read | Retrieves a decision engine flow from Hightouch. |
| [List Decision Engine Flows](actions/list-decision-engine-flows.md) | read | Retrieves decision engine flows from Hightouch. |

### Decision Engine Flow Run

| Action | Operation | Description |
| --- | --- | --- |
| [Trigger Decision Engine Flow Run](actions/trigger-decision-engine-flow-run.md) | create | Triggers a decision engine flow run in Hightouch. |

### Decision Engine Message

| Action | Operation | Description |
| --- | --- | --- |
| [Create Decision Engine Message](actions/create-decision-engine-message.md) | create | Creates a decision engine message in Hightouch. |
| [Get Decision Engine Message](actions/get-decision-engine-message.md) | read | Retrieves a decision engine message from Hightouch. |
| [List Decision Engine Messages](actions/list-decision-engine-messages.md) | read | Retrieves decision engine messages from Hightouch. |
| [Update Decision Engine Message](actions/update-decision-engine-message.md) | update | Updates a decision engine message in Hightouch. |

### Destination

| Action | Operation | Description |
| --- | --- | --- |
| [Create Destination](actions/create-destination.md) | create | Creates a new destination in Hightouch. |
| [Get Destination](actions/get-destination.md) | read | Retrieves a destination from Hightouch. |
| [List Destinations](actions/list-destinations.md) | read | Retrieves destinations from Hightouch. |
| [Update Destination](actions/update-destination.md) | update | Updates an existing destination in Hightouch. |

### Event Contract

| Action | Operation | Description |
| --- | --- | --- |
| [Create Event Contract](actions/create-event-contract.md) | create | Creates a new event contract in Hightouch. |
| [Get Event Contract](actions/get-event-contract.md) | read | Retrieves an event contract from Hightouch. |
| [List Event Contracts](actions/list-event-contracts.md) | read | Retrieves event contracts from Hightouch. |
| [Update Event Contract](actions/update-event-contract.md) | update | Updates an event contract in Hightouch. |

### Idr Reprocessing Request

| Action | Operation | Description |
| --- | --- | --- |
| [Get IDR Reprocess Status](actions/get-idr-reprocess-status.md) | read | Retrieves IDR reprocessing status from Hightouch. |
| [Queue IDR Identifiers For Reprocessing](actions/queue-idr-identifiers-for-reprocessing.md) | create | Queues IDR identifiers for reprocessing in Hightouch. |

### Idr Run

| Action | Operation | Description |
| --- | --- | --- |
| [List IDR Runs](actions/list-idr-runs.md) | read | Retrieves IDR runs from Hightouch. |
| [Trigger IDR Run](actions/trigger-idr-run.md) | create | Triggers an IDR run in Hightouch. |

### Model

| Action | Operation | Description |
| --- | --- | --- |
| [Create Model](actions/create-model.md) | create | Creates a new model in Hightouch. |
| [Get Model](actions/get-model.md) | read | Retrieves a model from Hightouch. |
| [List Models](actions/list-models.md) | read | Retrieves models from Hightouch. |
| [Update Model](actions/update-model.md) | update | Updates an existing model in Hightouch. |

### Source

| Action | Operation | Description |
| --- | --- | --- |
| [Create Source](actions/create-source.md) | create | Creates a new source in Hightouch. |
| [Get Source](actions/get-source.md) | read | Retrieves a source from Hightouch. |
| [List Sources](actions/list-sources.md) | read | Retrieves sources from Hightouch. |
| [Update Source](actions/update-source.md) | update | Updates an existing source in Hightouch. |

### Sync

| Action | Operation | Description |
| --- | --- | --- |
| [Create Sync](actions/create-sync.md) | create | Creates a new sync in Hightouch. |
| [Get Sync](actions/get-sync.md) | read | Retrieves a sync from Hightouch. |
| [List Syncs](actions/list-syncs.md) | read | Retrieves syncs from Hightouch. |
| [Update Sync](actions/update-sync.md) | update | Updates an existing sync in Hightouch. |

### Sync Run

| Action | Operation | Description |
| --- | --- | --- |
| [List Sync Runs](actions/list-sync-runs.md) | read | Retrieves sync runs from Hightouch. |
| [Trigger Sync](actions/trigger-sync.md) | create | Triggers a sync run in Hightouch. |
| [Trigger Sync From ID or Slug](actions/trigger-sync-from-id-or-slug.md) | create | Triggers a sync run in Hightouch by ID or slug. |

### Sync Sequence Run

| Action | Operation | Description |
| --- | --- | --- |
| [Get Sync Sequence Run](actions/get-sync-sequence-run.md) | read | Retrieves a sync sequence run from Hightouch. |
| [Trigger Sync Sequence](actions/trigger-sync-sequence.md) | create | Triggers a sync sequence in Hightouch. |

