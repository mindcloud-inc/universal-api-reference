# <img src="https://images.mindcloud.co/apps/icons/ticketmaster-icon_1776692144421.png" alt="Ticketmaster logo" width="28" height="28"> Ticketmaster: Universal API

Search Ticketmaster Discovery API v2 for events, attractions, venues, classifications, and suggestions.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/ticketmaster/latest
- **Category:** Support / Ticketing
- **Actions:** 13
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://developer.ticketmaster.com/
- **Vendor API docs:** https://developer.ticketmaster.com/products-and-docs/apis/discovery-api/v2/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Events](actions/list-events.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ticketmaster/actions/list-events/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (13)

### Attraction

| Action | Operation | Description |
| --- | --- | --- |
| [Get Attraction](actions/get-attraction.md) | read | Retrieves details for a specific attraction from Ticketmaster. |
| [List Attractions](actions/list-attractions.md) | read | Finds attractions in Ticketmaster by name and related filters. |

### Classification

| Action | Operation | Description |
| --- | --- | --- |
| [Get Classification](actions/get-classification.md) | read | Retrieves details for a specific classification from Ticketmaster. |
| [List Classifications](actions/list-classifications.md) | read | Finds classifications in Ticketmaster by name and related filters. |

### Event

| Action | Operation | Description |
| --- | --- | --- |
| [Get Event Images](actions/get-event-images.md) | read | Retrieves images for a specific event from Ticketmaster. |

### Events

| Action | Operation | Description |
| --- | --- | --- |
| [Get Event](actions/get-event.md) | read | Retrieves details for a specific event from Ticketmaster. |
| [List Events](actions/list-events.md) | read | Finds events in Ticketmaster by location, date, and availability. |

### Genre

| Action | Operation | Description |
| --- | --- | --- |
| [Get Genre](actions/get-genre.md) | read | Retrieves details for a specific genre from Ticketmaster. |

### Segments

| Action | Operation | Description |
| --- | --- | --- |
| [Get Segment](actions/get-segment.md) | read | Retrieves details for a specific segment from Ticketmaster. |

### Sub Genre

| Action | Operation | Description |
| --- | --- | --- |
| [Get Sub-Genre](actions/get-sub-genre.md) | read | Retrieves details for a specific sub-genre from Ticketmaster. |

### Suggest

| Action | Operation | Description |
| --- | --- | --- |
| [Find Suggest](actions/find-suggest.md) | read | Finds search suggestions in Ticketmaster by keyword and filters. |

### Venue

| Action | Operation | Description |
| --- | --- | --- |
| [Get Venue](actions/get-venue.md) | read | Retrieves details for a specific venue from Ticketmaster. |
| [List Venues](actions/list-venues.md) | read | Finds venues in Ticketmaster by name and related filters. |

