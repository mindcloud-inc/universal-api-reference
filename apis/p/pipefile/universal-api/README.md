# <img src="https://images.mindcloud.co/apps/icons/pipefile_1774464928689.png" alt="Pipefile logo" width="28" height="28"> Pipefile: Universal API

Collect, send, and manage client document requests

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/pipefile/latest
- **Category:** Productivity / Forms & Surveys
- **Actions:** 7
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://pipefile.com

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Contacts](actions/list-contacts.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pipefile/actions/list-contacts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (7)

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact](actions/create-contact.md) | create | Creates a new contact in Pipefile. |
| [List Contacts](actions/list-contacts.md) | read | Finds contacts in Pipefile by optional filters. |

### Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook](actions/create-webhook.md) | create | Creates a new webhook in Pipefile. |
| [Delete Webhook](actions/delete-webhook.md) | delete |  |
| [Get Webhook](actions/get-webhook.md) | read |  |
| [List Webhooks](actions/list-webhooks.md) | read | Retrieves configured webhook endpoints from Pipefile. |
| [Update Webhook](actions/update-webhook.md) | update |  |

