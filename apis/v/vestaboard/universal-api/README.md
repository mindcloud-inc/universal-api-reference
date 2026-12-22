# <img src="https://images.mindcloud.co/apps/icons/vestaboard_1774450627218.png" alt="Vestaboard logo" width="28" height="28"> Vestaboard: Universal API

Read and send messages on Vestaboard displays through the Vestaboard Cloud API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/vestaboard/latest
- **Actions:** 4
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.vestaboard.com
- **Vendor API docs:** https://docs.vestaboard.com/docs/read-write-api/introduction/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Read Current Message](actions/read-current-message.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/vestaboard/actions/read-current-message/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (4)

### Message

| Action | Operation | Description |
| --- | --- | --- |
| [Read Current Message](actions/read-current-message.md) | read | Retrieves the current message from Vestaboard. |
| [Send Message](actions/send-message.md) | create | Sends a new message to Vestaboard. |

### Transition

| Action | Operation | Description |
| --- | --- | --- |
| [Get Transition](actions/get-transition.md) | read | Retrieves transition settings from Vestaboard. |
| [Set Transition](actions/set-transition.md) | update | Updates transition settings in Vestaboard. |

