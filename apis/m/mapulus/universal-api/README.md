# <img src="https://images.mindcloud.co/apps/icons/mapulus_1775490926716.png" alt="Mapulus logo" width="28" height="28"> Mapulus: Universal API

Explore, enrich, and query Australian location intelligence data

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/mapulus/latest
- **Category:** Business Intelligence / Analytics & BI
- **Actions:** 7
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.mapulus.com
- **Vendor API docs:** https://developer.mapulus.com/v1/docs

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Maps](actions/list-maps.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mapulus/actions/list-maps/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (7)

### Location

| Action | Operation | Description |
| --- | --- | --- |
| [Create Location](actions/create-location.md) | create | Creates a new location in Mapulus. |
| [Delete Location](actions/delete-location.md) | delete | Deletes an existing location from Mapulus. |
| [Get Location](actions/get-location.md) | read | Retrieves a specific location from Mapulus. |
| [List Locations](actions/list-locations.md) | read | Retrieves locations from your Mapulus account. |
| [Update Location](actions/update-location.md) | update | Updates an existing location in Mapulus. |

### Map

| Action | Operation | Description |
| --- | --- | --- |
| [Get Map](actions/get-map.md) | read | Retrieves a specific map from Mapulus. |
| [List Maps](actions/list-maps.md) | read | Retrieves all maps from your Mapulus account. |

