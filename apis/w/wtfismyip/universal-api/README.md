# <img src="https://images.mindcloud.co/apps/icons/wtfismyip_1785420607279.png" alt="wtfismyip logo" width="28" height="28"> wtfismyip: Universal API

View the public IP and network context seen by the wtfismyip request runner.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/wtfismyip/latest
- **Actions:** 4
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://wtfismyip.com/
- **Vendor API docs:** https://wtfismyip.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Runner IP as Text](actions/get-runner-ip-as-text.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/wtfismyip/actions/get-runner-ip-as-text/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (4)

### Ip Address

| Action | Operation | Description |
| --- | --- | --- |
| [Get Runner IP as Text](actions/get-runner-ip-as-text.md) | read |  |

### Ip Information

| Action | Operation | Description |
| --- | --- | --- |
| [Get Runner IP Information](actions/get-runner-ip-information.md) | read |  |
| [Get Runner IP Information as XML](actions/get-runner-ip-information-as-xml.md) | read |  |
| [Get Runner IP Information as YAML](actions/get-runner-ip-information-as-yaml.md) | read |  |

