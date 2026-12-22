# <img src="https://images.mindcloud.co/apps/icons/hookdeck_1776181681662.png" alt="Hookdeck logo" width="28" height="28"> Hookdeck: Universal API

Manage Hookdeck event gateway resources including connections, sources, destinations, events, requests, issues, metrics, and transformations.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/hookdeck/latest
- **Category:** IT Operations / Developer Tools
- **Actions:** 27
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://hookdeck.com
- **Vendor API docs:** https://hookdeck.com/docs/api.md

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Connections](actions/get-connections.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hookdeck/actions/get-connections/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (27)

### Connections

| Action | Operation | Description |
| --- | --- | --- |
| [Create Connection](actions/create-connection.md) | create | Creates a new connection in Hookdeck. |
| [Delete Connection](actions/delete-connection.md) | delete | Deletes an existing connection from Hookdeck. |
| [Get Connection](actions/get-connection.md) | read | Retrieves a connection from Hookdeck. |
| [Get Connections](actions/get-connections.md) | read | Retrieves connections from Hookdeck. |
| [Pause Connection](actions/pause-connection.md) | update | Pauses a connection in Hookdeck. |
| [Unpause Connection](actions/unpause-connection.md) | update | Unpauses a connection in Hookdeck. |
| [Update Connection](actions/update-connection.md) | update | Updates an existing connection in Hookdeck. |

### Destination

| Action | Operation | Description |
| --- | --- | --- |
| [Create Destination](actions/create-destination.md) | create | Creates a new destination in Hookdeck. |
| [Delete Destination](actions/delete-destination.md) | delete | Deletes an existing destination from Hookdeck. |
| [Get Destination](actions/get-destination.md) | read | Retrieves a destination from Hookdeck. |
| [Get Destinations](actions/get-destinations.md) | read | Retrieves destinations from Hookdeck. |
| [Update Destination](actions/update-destination.md) | update | Updates an existing destination in Hookdeck. |

### Events

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Event](actions/cancel-event.md) | update | Cancels a pending event in Hookdeck. |
| [Get Event](actions/get-event.md) | read | Retrieves an event from Hookdeck. |
| [Get Events](actions/get-events.md) | read | Retrieves events from Hookdeck. |
| [Get Request Events](actions/get-request-events.md) | read | Retrieves events for a request in Hookdeck. |
| [Retry Event](actions/retry-event.md) | update | Retries an event in Hookdeck. |

### Issues

| Action | Operation | Description |
| --- | --- | --- |
| [Get Issue](actions/get-issue.md) | read | Retrieves an issue from Hookdeck. |
| [Get Issues](actions/get-issues.md) | read | Retrieves issues from Hookdeck. |

### Request

| Action | Operation | Description |
| --- | --- | --- |
| [Get Request](actions/get-request.md) | read | Retrieves a request from Hookdeck. |
| [Get Requests](actions/get-requests.md) | read | Retrieves requests from Hookdeck. |
| [Retry Request](actions/retry-request.md) | update | Retries a request in Hookdeck. |

### Source

| Action | Operation | Description |
| --- | --- | --- |
| [Create Source](actions/create-source.md) | create | Creates a new source in Hookdeck. |
| [Delete Source](actions/delete-source.md) | delete | Deletes an existing source from Hookdeck. |
| [Get Source](actions/get-source.md) | read | Retrieves a source from Hookdeck. |
| [Get Sources](actions/get-sources.md) | read | Retrieves sources from Hookdeck. |
| [Update Source](actions/update-source.md) | update | Updates an existing source in Hookdeck. |

