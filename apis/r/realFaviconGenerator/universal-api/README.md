# <img src="https://images.mindcloud.co/apps/icons/real-favicon-generator_1777482221448.png" alt="RealFaviconGenerator logo" width="28" height="28"> RealFaviconGenerator: Universal API

RealFaviconGenerator creates favicon packages, HTML markup, and update metadata for browser and platform favicon support.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/realFaviconGenerator/latest
- **Actions:** 3
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://realfavicongenerator.net/
- **Vendor API docs:** https://realfavicongenerator.net/developers

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List change log](actions/list-change-log.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/realFaviconGenerator/actions/list-change-log/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (3)

### Change Log Entry

| Action | Operation | Description |
| --- | --- | --- |
| [List change log](actions/list-change-log.md) | read |  |

### Favicon Generation Session

| Action | Operation | Description |
| --- | --- | --- |
| [Start favicon generation](actions/start-favicon-generation.md) | create |  |

### Version

| Action | Operation | Description |
| --- | --- | --- |
| [List versions](actions/list-versions.md) | read |  |

