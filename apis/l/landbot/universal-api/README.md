# <img src="https://images.mindcloud.co/apps/icons/landbot_1773417342416.png" alt="Landbot logo" width="28" height="28"> Landbot: Universal API

Manage Landbot channels, customers, and chatbot data

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/landbot/latest
- **Category:** Communication / Team Messaging
- **Actions:** 20
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://landbot.io/
- **Vendor API docs:** https://api.landbot.io

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Channel](actions/get-channel.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/landbot/actions/get-channel/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "channelId": 1
  }
}'
```

## Actions (20)

### Channel

| Action | Operation | Description |
| --- | --- | --- |
| [Get Channel](actions/get-channel.md) | read | Retrieves a channel from Landbot. |
| [List Channels](actions/list-channels.md) | read | Retrieves channels from Landbot. |

### Customer

| Action | Operation | Description |
| --- | --- | --- |
| [Archive Customer](actions/archive-customer.md) | update | Archives a customer in Landbot. |
| [Assign Customer](actions/assign-customer.md) | update | Assigns a customer in Landbot. |
| [Assign Customer to Agent](actions/assign-customer-to-agent.md) | update | Assigns a customer to an agent in Landbot. |
| [Assign Customer to Bot](actions/assign-customer-to-bot.md) | update | Assigns a customer to a bot in Landbot. |
| [Block Customer](actions/block-customer.md) | update | Blocks a customer in Landbot. |
| [Get Customer](actions/get-customer.md) | read | Retrieves a customer from Landbot. |
| [List Customers](actions/list-customers.md) | read | Retrieves customers from Landbot. |
| [Unarchive Customer](actions/unarchive-customer.md) | update | Unarchives a customer in Landbot. |
| [Unassign Customer](actions/unassign-customer.md) | update | Unassigns a customer in Landbot. |
| [Unblock Customer](actions/unblock-customer.md) | update | Unblocks a customer in Landbot. |

### Customer Field

| Action | Operation | Description |
| --- | --- | --- |
| [Create Customer Field](actions/create-customer-field.md) | create | Creates a customer field in Landbot. |
| [Get Customer Field](actions/get-customer-field.md) | read | Retrieves a customer field from Landbot. |
| [Update Customer Field](actions/update-customer-field.md) | update | Updates a customer field in Landbot. |

### Message Hook

| Action | Operation | Description |
| --- | --- | --- |
| [Create Message Hook](actions/create-message-hook.md) | create | Creates a message hook for a Landbot channel. |
| [Delete Message Hook](actions/delete-message-hook.md) | delete | Deletes a message hook from a Landbot channel. |
| [Get Message Hook](actions/get-message-hook.md) | read | Retrieves a message hook from a Landbot channel. |
| [List Message Hooks](actions/list-message-hooks.md) | read | Retrieves message hooks for a Landbot channel. |

### Whatsapp Template

| Action | Operation | Description |
| --- | --- | --- |
| [List WhatsApp Templates](actions/list-whatsapp-templates.md) | read | Retrieves WhatsApp templates from Landbot. |

