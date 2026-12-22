# <img src="https://images.mindcloud.co/apps/icons/openpm_1778171674031.png" alt="openpm logo" width="28" height="28"> openpm: Universal API

Search, publish, and manage OpenAPI packages

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/openpm/latest
- **Category:** IT Operations / Developer Tools
- **Actions:** 9
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://openpm.ai
- **Vendor API docs:** https://openpm.ai/apis/openpm

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Packages](actions/list-packages.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/openpm/actions/list-packages/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (9)

### Ai Plugin

| Action | Operation | Description |
| --- | --- | --- |
| [Get Package AI Plugin Manifest](actions/get-package-ai-plugin-manifest.md) | read |  |

### Openapi Spec

| Action | Operation | Description |
| --- | --- | --- |
| [Get Package OpenAPI Spec](actions/get-package-openapi-spec.md) | read |  |

### Package

| Action | Operation | Description |
| --- | --- | --- |
| [Create Package](actions/create-package.md) | create |  |
| [Get Package](actions/get-package.md) | read |  |
| [List Connected Packages](actions/list-connected-packages.md) | read |  |
| [List Packages](actions/list-packages.md) | read |  |
| [Lookup Packages](actions/lookup-packages.md) | read |  |
| [Search Packages](actions/search-packages.md) | read |  |
| [Update Package](actions/update-package.md) | update |  |

