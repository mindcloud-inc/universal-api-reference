# <img src="https://images.mindcloud.co/apps/icons/waze-deep-links_1775959422323.png" alt="Waze Deep Links logo" width="28" height="28"> Waze Deep Links: Universal API

Generate documented Waze deep link URLs for search, map display, favorites, and navigation.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/wazeDeepLinks/latest
- **Actions:** 6
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.waze.com
- **Vendor API docs:** https://developers.google.com/waze/deeplinks

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Search Address](actions/search-address.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/wazeDeepLinks/actions/search-address/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "q": "66 Acacia Avenue"
  }
}'
```

## Actions (6)

### Locations

| Action | Operation | Description |
| --- | --- | --- |
| [Navigate To Coordinates](actions/navigate-to-coordinates.md) | read | Generates a Waze navigation URL for map coordinates. |
| [Navigate To Favorite](actions/navigate-to-favorite.md) | read | Generates a Waze navigation URL to a saved favorite. |
| [Search Address](actions/search-address.md) | read | Generates a Waze deep link URL to search an address. |
| [Search And Navigate](actions/search-and-navigate.md) | read | Generates a Waze navigation URL from a search query. |
| [Show Location On Map](actions/show-location-on-map.md) | read | Generates a Waze map URL for coordinates and zoom. |
| [Show Map At Zoom Level](actions/show-map-at-zoom-level.md) | read | Generates a Waze map URL for a zoom level. |

