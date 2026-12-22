# <img src="https://images.mindcloud.co/apps/icons/google-chat_1782742984133.png" alt="Google Chat logo" width="28" height="28"> Google Chat: Universal API

Send messages, manage spaces and memberships, and work with conversations in Google Chat.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/googleChat/latest
- **Category:** Communication / Team Messaging
- **Actions:** 6
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://workspace.google.com/products/chat/
- **Vendor API docs:** https://developers.google.com/workspace/chat/api/reference/rest

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Spaces](actions/list-spaces.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/googleChat/actions/list-spaces/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (6)

### Channels

| Action | Operation | Description |
| --- | --- | --- |
| [Find Direct Message](actions/find-direct-message.md) | read | Finds an existing Google Chat direct message with a user. |
| [Get Space](actions/get-space.md) | read | Retrieves details about a Google Chat space. |
| [List Spaces](actions/list-spaces.md) | read | Retrieves Google Chat spaces the caller is a member of. |

### Memberships

| Action | Operation | Description |
| --- | --- | --- |
| [Get Membership](actions/get-membership.md) | read | Retrieves details about a Google Chat membership. |
| [List Memberships](actions/list-memberships.md) | read | Retrieves memberships in a Google Chat space. |

### Messages

| Action | Operation | Description |
| --- | --- | --- |
| [Create Message](actions/create-message.md) | create | Creates a message in a Google Chat space. |

