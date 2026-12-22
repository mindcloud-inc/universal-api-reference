# <img src="https://images.mindcloud.co/apps/icons/captura-de-tela-2026-05-01-as-10_1777641598346.png" alt="Shields.io logo" width="28" height="28"> Shields.io: Universal API

Generate static, dynamic, and endpoint-backed badges through the public Shields.io badge image service.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/shieldsio/latest
- **Category:** IT Operations / Developer Tools
- **Actions:** 7
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://shields.io/
- **Vendor API docs:** https://shields.io/docs/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Generate Static Badge](actions/generate-static-badge.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/shieldsio/actions/generate-static-badge/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "badgeContent": "build-passing-brightgreen"
  }
}'
```

## Actions (7)

### Badge Image

| Action | Operation | Description |
| --- | --- | --- |
| [Generate Dynamic JSON Badge](actions/generate-dynamic-json-badge.md) | read | Retrieves a badge image from JSON data in Shields.io. |
| [Generate Dynamic Regex Badge](actions/generate-dynamic-regex-badge.md) | read | Retrieves a badge image from regex-matched text in Shields.io. |
| [Generate Dynamic TOML Badge](actions/generate-dynamic-toml-badge.md) | read | Retrieves a badge image from TOML data in Shields.io. |
| [Generate Dynamic XML Badge](actions/generate-dynamic-xml-badge.md) | read | Retrieves a badge image from XML data in Shields.io. |
| [Generate Dynamic YAML Badge](actions/generate-dynamic-yaml-badge.md) | read | Retrieves a badge image from YAML data in Shields.io. |
| [Generate Endpoint Badge](actions/generate-endpoint-badge.md) | read | Retrieves a badge image from a JSON endpoint in Shields.io. |
| [Generate Static Badge](actions/generate-static-badge.md) | read | Retrieves a custom static badge image from Shields.io. |

