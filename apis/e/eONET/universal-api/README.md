# <img src="https://images.mindcloud.co/apps/icons/79770758-2725-480d-b6f2-e887886c4332-2_1777581996224.png" alt="EONET logo" width="28" height="28"> EONET: Universal API

Track near real-time natural events and related imagery metadata from NASA's EONET API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/eONET/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 12
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://eonet.gsfc.nasa.gov
- **Vendor API docs:** https://eonet.gsfc.nasa.gov/docs/v3

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Events](actions/list-events.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/eONET/actions/list-events/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (12)

### Atom Event Feed Item

| Action | Operation | Description |
| --- | --- | --- |
| [List Atom Event Feed Items](actions/list-atom-event-feed-items.md) | read | Retrieves Atom event feed items from EONET. |

### Categories

| Action | Operation | Description |
| --- | --- | --- |
| [List Categories](actions/list-categories.md) | read | Retrieves categories from EONET. |

### Events

| Action | Operation | Description |
| --- | --- | --- |
| [Get Event](actions/get-event.md) | read | Retrieves an event from EONET. |
| [List Events](actions/list-events.md) | read | Retrieves events from EONET. |
| [List Events for Category](actions/list-events-for-category.md) | read | Retrieves events for a category from EONET. |

### Geojson Event Feature

| Action | Operation | Description |
| --- | --- | --- |
| [List GeoJSON Event Features](actions/list-geojson-event-features.md) | read | Retrieves GeoJSON event features from EONET. |
| [List GeoJSON Event Features for Event](actions/list-geojson-event-features-for-event.md) | read | Retrieves GeoJSON event features for an event from EONET. |

### Layer Category

| Action | Operation | Description |
| --- | --- | --- |
| [List Layers](actions/list-layers.md) | read | Retrieves layers from EONET. |
| [List Layers for Category](actions/list-layers-for-category.md) | read | Retrieves layers for a category from EONET. |

### Magnitude

| Action | Operation | Description |
| --- | --- | --- |
| [List Magnitudes](actions/list-magnitudes.md) | read | Retrieves magnitudes from EONET. |

### Rss Event Feed Item

| Action | Operation | Description |
| --- | --- | --- |
| [List RSS Event Feed Items](actions/list-rss-event-feed-items.md) | read | Retrieves RSS event feed items from EONET. |

### Source

| Action | Operation | Description |
| --- | --- | --- |
| [List Sources](actions/list-sources.md) | read | Retrieves sources from EONET. |

