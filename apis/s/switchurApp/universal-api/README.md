# <img src="https://images.mindcloud.co/apps/icons/images-10_1776697744552.jpeg" alt="Switchur App logo" width="28" height="28"> Switchur App: Universal API

Interact with a Switchur Switchboard item using credential-backed secure URLs to read the current value or turn the switch on, off, or toggle it.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/switchurApp/latest
- **Category:** IT Operations / Integration & Automation
- **Actions:** 5
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://switchur.com/
- **Vendor API docs:** https://support.switchur.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Switchboard Item Value](actions/get-switchboard-item-value.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/switchurApp/actions/get-switchboard-item-value/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (5)

### Statuses

| Action | Operation | Description |
| --- | --- | --- |
| [Set Switchboard Item Value](actions/set-switchboard-item-value.md) | update |  |

### Switchboard Item

| Action | Operation | Description |
| --- | --- | --- |
| [Get Switchboard Item Value](actions/get-switchboard-item-value.md) | read |  |
| [Toggle Switch](actions/toggle-switch.md) | update |  |
| [Turn Switch Off](actions/turn-switch-off.md) | update |  |
| [Turn Switch On](actions/turn-switch-on.md) | update |  |

