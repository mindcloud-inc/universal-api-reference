# <img src="https://images.mindcloud.co/apps/icons/favicon-developers-arcgis-com-48x48_1776285979169.png" alt="ESRI logo" width="28" height="28"> ESRI: Universal API

ESRI wraps ArcGIS location services for geocoding, places, routing, and portal metadata workflows with an ArcGIS API key.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/eSRI/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 1
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.esri.com/
- **Vendor API docs:** https://developers.arcgis.com/rest/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Portal Self](actions/portal-self.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/eSRI/actions/portal-self/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (1)

### Workspaces

| Action | Operation | Description |
| --- | --- | --- |
| [Portal Self](actions/portal-self.md) | read | Retrieves the current ArcGIS portal view. |

