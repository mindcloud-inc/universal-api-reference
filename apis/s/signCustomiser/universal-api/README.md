# <img src="https://images.mindcloud.co/apps/icons/favicon-9_1775148427280.png" alt="Sign Customiser logo" width="28" height="28"> Sign Customiser: Universal API

Design custom signs, sync orders, and manage integration webhooks

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/signCustomiser/latest
- **Category:** Commerce
- **Actions:** 5
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.signcustomiser.com/
- **Vendor API docs:** https://www.signcustomiser.com/help/api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Webhooks](actions/list-webhooks.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/signCustomiser/actions/list-webhooks/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (5)

### Webhook Endpoints

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook](actions/create-webhook.md) | create | Creates a new webhook subscription in Sign Customiser. |
| [Delete Webhook](actions/delete-webhook.md) | delete | Deletes an existing webhook subscription from Sign Customiser. |
| [Get Webhook](actions/get-webhook.md) | read | Retrieves a webhook subscription from Sign Customiser. |
| [List Webhooks](actions/list-webhooks.md) | read | Retrieves all webhook subscriptions from Sign Customiser. |
| [Update Webhook](actions/update-webhook.md) | update | Updates an existing webhook subscription in Sign Customiser. |

