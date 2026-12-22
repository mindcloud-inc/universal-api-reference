# <img src="https://images.mindcloud.co/apps/icons/smartcar_1777305074321.png" alt="Smartcar logo" width="28" height="28"> Smartcar: Universal API

Access connected vehicle data, connections, and remote commands across supported OEM brands.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/smartcar/latest
- **Actions:** 11
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://smartcar.com/
- **Vendor API docs:** https://smartcar.com/docs/api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Connections](actions/list-connections.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/smartcar/actions/list-connections/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (11)

### Connection

| Action | Operation | Description |
| --- | --- | --- |
| [List Connections](actions/list-connections.md) | read | Retrieves connections from Smartcar. |

### Connections

| Action | Operation | Description |
| --- | --- | --- |
| [Get Connection](actions/get-connection.md) | read | Retrieves a connection from Smartcar. |
| [Remove Connection](actions/remove-connection.md) | delete | Deletes an existing connection from Smartcar. |

### Subscriptions

| Action | Operation | Description |
| --- | --- | --- |
| [Create Subscription](actions/create-subscription.md) | create | Creates a new subscription in Smartcar. |
| [Get Subscription](actions/get-subscription.md) | read | Retrieves a subscription from Smartcar. |
| [List Subscriptions](actions/list-subscriptions.md) | read | Retrieves subscriptions from Smartcar. |
| [Remove Subscription](actions/remove-subscription.md) | delete | Deletes an existing subscription from Smartcar. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Remove User](actions/remove-user.md) | delete | Deletes an existing user from Smartcar. |

### Vehicle

| Action | Operation | Description |
| --- | --- | --- |
| [Compatible Vehicles](actions/compatible-vehicles.md) | read | Retrieves compatible vehicles from Smartcar. |

### Webhook Endpoints

| Action | Operation | Description |
| --- | --- | --- |
| [Get Webhook](actions/get-webhook.md) | read | Retrieves a webhook endpoint from Smartcar. |
| [List Webhooks](actions/list-webhooks.md) | read | Retrieves webhook endpoints from Smartcar. |

