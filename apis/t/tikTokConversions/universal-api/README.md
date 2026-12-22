# <img src="https://images.mindcloud.co/apps/icons/tik-tok-conversions_1773863943378.png" alt="TikTok Conversions logo" width="28" height="28"> TikTok Conversions: Universal API

Track TikTok conversion events and customer match data

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/tikTokConversions/latest
- **Category:** Marketing / Advertising
- **Actions:** 14
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://business.tiktok.com/
- **Vendor API docs:** https://business-api.tiktok.com/portal/docs?id=1740963089558529

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Batch Offline Events](actions/batch-offline-events.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tikTokConversions/actions/batch-offline-events/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "event_set_id": "string",
    "batch[].event": "string",
    "batch[].timestamp": 1
  }
}'
```

## Actions (14)

### Crm Event Set

| Action | Operation | Description |
| --- | --- | --- |
| [Create CRM Event Set](actions/create-crm-event-set.md) | create |  |

### Event

| Action | Operation | Description |
| --- | --- | --- |
| [Track Event](actions/track-event.md) | create | Reports a web event to TikTok Conversions. |

### Offline Event

| Action | Operation | Description |
| --- | --- | --- |
| [Batch Offline Events](actions/batch-offline-events.md) | create | Reports offline events in bulk to TikTok Conversions. |
| [Track Offline Event](actions/track-offline-event.md) | create | Reports an offline event to TikTok Conversions. |

### Offline Event Set

| Action | Operation | Description |
| --- | --- | --- |
| [Create Offline Event Set](actions/create-offline-event-set.md) | create | Creates a new Offline Event set in TikTok Conversions. |
| [Delete Offline Event Set](actions/delete-offline-event-set.md) | delete | Deletes an existing Offline Event set from TikTok Conversions. |
| [Update Offline Event Set](actions/update-offline-event-set.md) | update | Updates an existing Offline Event set in TikTok Conversions. |

### Pixel

| Action | Operation | Description |
| --- | --- | --- |
| [Create Pixel](actions/create-pixel.md) | create | Creates a new Pixel in TikTok Conversions. |
| [Update Pixel](actions/update-pixel.md) | update | Updates an existing Pixel in TikTok Conversions. |

### Pixel Event

| Action | Operation | Description |
| --- | --- | --- |
| [Batch Pixel Events](actions/batch-pixel-events.md) | create | Tracks Pixel events in bulk in TikTok Conversions. |
| [Create Pixel Event](actions/create-pixel-event.md) | create | Creates a Pixel event definition in TikTok Conversions. |
| [Delete Pixel Event](actions/delete-pixel-event.md) | delete | Deletes an existing Pixel event from TikTok Conversions. |
| [Track Pixel Event](actions/track-pixel-event.md) | create | Tracks a Pixel event in TikTok Conversions. |
| [Update Pixel Event](actions/update-pixel-event.md) | update | Updates a Pixel event definition in TikTok Conversions. |

