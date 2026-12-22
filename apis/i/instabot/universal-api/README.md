# <img src="https://images.mindcloud.co/apps/icons/instabot_1777039599285.png" alt="Instabot logo" width="28" height="28"> Instabot: Universal API

Build chatbots that answer questions, capture leads, and book meetings

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/instabot/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 17
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.instabot.io
- **Vendor API docs:** https://docs.instabot.io/docs/serverapi

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Application Info](actions/get-application-info.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/instabot/actions/get-application-info/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (17)

### Application

| Action | Operation | Description |
| --- | --- | --- |
| [Get Application Info](actions/get-application-info.md) | read | Retrieves application details from Instabot. |

### Bot

| Action | Operation | Description |
| --- | --- | --- |
| [List Bots](actions/list-bots.md) | read | Retrieves bots from Instabot. |

### Bot Summary

| Action | Operation | Description |
| --- | --- | --- |
| [Get Bot Common Summary Of Reply](actions/get-bot-common-summary-of-reply.md) | read | Retrieves a bot reply summary from Instabot. |
| [Get Bot Itemized Summary Of Reply](actions/get-bot-itemized-summary-of-reply.md) | read | Retrieves an itemized bot reply summary from Instabot. |

### Chat

| Action | Operation | Description |
| --- | --- | --- |
| [Search Chats](actions/search-chats.md) | read | Finds chats in Instabot by search filters. |

### Conversation

| Action | Operation | Description |
| --- | --- | --- |
| [List Conversations](actions/list-conversations.md) | read | Retrieves conversations from Instabot. |

### Display Settings

| Action | Operation | Description |
| --- | --- | --- |
| [Get Display Settings](actions/get-display-settings.md) | read | Retrieves display settings from Instabot. |

### Live Chat Status Count

| Action | Operation | Description |
| --- | --- | --- |
| [Get Live Chat Status Counts](actions/get-live-chat-status-counts.md) | read | Retrieves live chat status counts from Instabot. |

### Message Template

| Action | Operation | Description |
| --- | --- | --- |
| [List Message Templates](actions/list-message-templates.md) | read | Retrieves message templates from Instabot. |

### Template

| Action | Operation | Description |
| --- | --- | --- |
| [List Templates](actions/list-templates.md) | read | Retrieves templates from Instabot. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Create User](actions/create-user.md) | create | Creates a new user in Instabot. |
| [Delete User](actions/delete-user.md) | delete | Deletes an existing user from Instabot. |
| [Get User](actions/get-user.md) | read | Retrieves a user from Instabot. |
| [List Recently Updated Users](actions/list-recently-updated-users.md) | read | Finds users in Instabot by update time. |
| [List Users](actions/list-users.md) | read | Retrieves users from Instabot. |
| [Restore User](actions/restore-user.md) | update | Restores a deleted user in Instabot. |
| [Update User](actions/update-user.md) | update | Updates an existing user in Instabot. |

