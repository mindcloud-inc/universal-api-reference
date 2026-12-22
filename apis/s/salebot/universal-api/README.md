# <img src="https://images.mindcloud.co/apps/icons/salebot_1776781196971.png" alt="Salebot logo" width="28" height="28"> Salebot: Universal API

Manage Salebot CRM clients, variables, deals, callbacks, and messaging workflows.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/salebot/latest
- **Category:** Sales & CRM / CRM
- **Actions:** 26
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://salebot.pro
- **Vendor API docs:** https://docs.salebot.pro/rabota-s-api/api-konstruktora

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Clients](actions/list-clients.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/salebot/actions/list-clients/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (26)

### Channels

| Action | Operation | Description |
| --- | --- | --- |
| [List Connected Channels](actions/list-connected-channels.md) | read |  |

### Contacts

| Action | Operation | Description |
| --- | --- | --- |
| [Find All Client IDs by Variable](actions/find-all-client-ids-by-variable.md) | read |  |
| [Find Client ID by Variable](actions/find-client-id-by-variable.md) | read |  |
| [Find Client IDs by Platform ID](actions/find-client-ids-by-platform-id.md) | read |  |
| [Find Client IDs by Several Variables](actions/find-client-ids-by-several-variables.md) | read |  |
| [Find Clients](actions/find-clients.md) | read |  |
| [Find Latest Client ID by Variable](actions/find-latest-client-id-by-variable.md) | read |  |
| [Get Variables](actions/get-variables.md) | read |  |
| [List Clients](actions/list-clients.md) | read |  |
| [Resolve Online Chat Client](actions/resolve-online-chat-client.md) | read |  |
| [Save Variables](actions/save-variables.md) | update |  |

### Deals

| Action | Operation | Description |
| --- | --- | --- |
| [Create Order](actions/create-order.md) | create |  |
| [Get Current Order ID](actions/get-current-order-id.md) | read |  |
| [Get Order State](actions/get-order-state.md) | read |  |
| [Get Order Variables](actions/get-order-variables.md) | read |  |
| [List Orders](actions/list-orders.md) | read |  |
| [Move Order to Next State](actions/move-order-to-next-state.md) | update |  |
| [Set Order Variables](actions/set-order-variables.md) | update |  |

### Messages

| Action | Operation | Description |
| --- | --- | --- |
| [Clear Message History](actions/clear-message-history.md) | delete |  |
| [Get Message History](actions/get-message-history.md) | read |  |
| [List Bot Messages](actions/list-bot-messages.md) | read |  |
| [Send Broadcast](actions/send-broadcast.md) | create |  |
| [Send Callback by Platform ID](actions/send-callback-by-platform-id.md) | create |  |
| [Send Message](actions/send-message.md) | create |  |
| [Trigger Callback](actions/trigger-callback.md) | create |  |
| [Trigger Email Callback](actions/trigger-email-callback.md) | create |  |

