# <img src="https://images.mindcloud.co/apps/icons/favicon-disparo-pro-2025_1775073502019.png" alt="Disparo PRO logo" width="28" height="28"> Disparo PRO: Universal API

Disparo PRO provides an RCS API for creating message templates and sending verified RCS messages through the Disparo Pro platform.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/disparoPRO/latest
- **Category:** Marketing
- **Actions:** 7
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://disparopro.com.br/
- **Vendor API docs:** https://painel.disparopro.com.br/docs/rcs

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Templates](actions/list-templates.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/disparoPRO/actions/list-templates/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (7)

### Message

| Action | Operation | Description |
| --- | --- | --- |
| [Send Basic RCS Message](actions/send-basic-rcs-message.md) | create | Creates a basic RCS message in Disparo PRO. |
| [Send Single RCS Message](actions/send-single-rcs-message.md) | create | Creates a single RCS message in Disparo PRO. |

### Template

| Action | Operation | Description |
| --- | --- | --- |
| [Activate Template](actions/activate-template.md) | update | Updates a template to active in Disparo PRO. |
| [Create Template](actions/create-template.md) | create | Creates a new template in Disparo PRO. |
| [Deactivate Template](actions/deactivate-template.md) | update | Updates a template to inactive in Disparo PRO. |
| [Get Template](actions/get-template.md) | read | Retrieves a template from Disparo PRO. |
| [List Templates](actions/list-templates.md) | read | Retrieves templates from Disparo PRO. |

