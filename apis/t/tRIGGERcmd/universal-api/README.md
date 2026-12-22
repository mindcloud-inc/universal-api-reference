# <img src="https://images.mindcloud.co/apps/icons/t-riggercmd_1775822725359.png" alt="TRIGGERcmd logo" width="28" height="28"> TRIGGERcmd: Universal API

Run commands remotely on your computers

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/tRIGGERcmd/latest
- **Category:** IT Operations / Integration & Automation
- **Actions:** 2
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.triggercmd.com/en/
- **Vendor API docs:** https://docs.triggercmd.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Commands](actions/list-commands.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tRIGGERcmd/actions/list-commands/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (2)

### Command

| Action | Operation | Description |
| --- | --- | --- |
| [List Commands](actions/list-commands.md) | read | Retrieves a list of commands from TRIGGERcmd. |
| [Trigger Command](actions/trigger-command.md) | create | Triggers a command on a computer in TRIGGERcmd. |

