# <img src="https://images.mindcloud.co/apps/icons/sipuni-icon_1776693067319.png" alt="Sipuni logo" width="28" height="28"> Sipuni: Universal API

Sipuni exposes telephony statistics exports and recording retrieval for Sipuni cloud PBX accounts.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/sipuni/latest
- **Category:** Support / Contact Center
- **Actions:** 6
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://sipuni.com
- **Vendor API docs:** https://doc.sipuni.com/articles/636--api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Operators](actions/list-operators.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sipuni/actions/list-operators/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (6)

### Attachments

| Action | Operation | Description |
| --- | --- | --- |
| [Get CRM Recording](actions/get-crm-recording.md) | read |  |
| [Get Recording](actions/get-recording.md) | read | Retrieves a call recording audio file from Sipuni. |

### Calls

| Action | Operation | Description |
| --- | --- | --- |
| [Call Number](actions/call-number.md) | create |  |

### Reports

| Action | Operation | Description |
| --- | --- | --- |
| [Export All Statistics](actions/export-all-statistics.md) | read | Exports all call recording entries from Sipuni. |
| [Export Statistics](actions/export-statistics.md) | read | Exports filtered call statistics from Sipuni. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [List Operators](actions/list-operators.md) | read | Retrieves operators and presence statuses from Sipuni. |

