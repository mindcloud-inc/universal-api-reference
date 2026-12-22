# <img src="https://images.mindcloud.co/apps/icons/formbricks_1774541733806.png" alt="Formbricks logo" width="28" height="28"> Formbricks: Universal API

Manage Formbricks surveys, responses, contacts, and webhooks

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/formbricks/latest
- **Category:** Productivity / Forms & Surveys
- **Actions:** 8
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://formbricks.com
- **Vendor API docs:** https://formbricks.com/docs/api-v2-reference/introduction

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Me](actions/get-me.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/formbricks/actions/get-me/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (8)

### Response

| Action | Operation | Description |
| --- | --- | --- |
| [Create Client Response](actions/create-client-response.md) | create | Creates a new client response in Formbricks. |
| [Get Response](actions/get-response.md) | read | Retrieves a response from Formbricks. |
| [Get Responses](actions/get-responses.md) | read | Retrieves responses from Formbricks. |
| [Update Client Response](actions/update-client-response.md) | update | Updates an existing client response in Formbricks. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get Me](actions/get-me.md) | read | Retrieves the current user from Formbricks. |

### Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook](actions/create-webhook.md) | create | Creates a new webhook in Formbricks. |
| [Get Webhook](actions/get-webhook.md) | read | Retrieves a webhook from Formbricks. |
| [Get Webhooks](actions/get-webhooks.md) | read | Retrieves webhooks from Formbricks. |

