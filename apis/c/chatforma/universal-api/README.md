# <img src="https://images.mindcloud.co/apps/icons/chatforma_1775584276272.png" alt="Chatforma logo" width="28" height="28"> Chatforma: Universal API

Create chatbots, manage forms, and message bot users

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/chatforma/latest
- **Category:** Communication / Team Messaging
- **Actions:** 25
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.chatforma.com
- **Vendor API docs:** https://docs.chatforma.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current Account](actions/get-current-account.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/chatforma/actions/get-current-account/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (25)

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current Account](actions/get-current-account.md) | read | Retrieves current account authorization status from Chatforma. |

### Bot

| Action | Operation | Description |
| --- | --- | --- |
| [List Bots](actions/list-bots.md) | read | Retrieves chatbot bot records from Chatforma. |

### Bot Variable

| Action | Operation | Description |
| --- | --- | --- |
| [Create Bot Variable](actions/create-bot-variable.md) | create | Creates a new bot variable in Chatforma. |
| [Delete Bot Variable](actions/delete-bot-variable.md) | delete | Deletes an existing bot variable from Chatforma. |
| [List Bot Variables](actions/list-bot-variables.md) | read | Retrieves bot variable records from Chatforma. |

### Dispatch

| Action | Operation | Description |
| --- | --- | --- |
| [Create Dispatch To Segment](actions/create-dispatch-to-segment.md) | create | Creates a segment dispatch in Chatforma. |
| [Create Dispatch To User](actions/create-dispatch-to-user.md) | create | Creates a user dispatch in Chatforma. |

### Form

| Action | Operation | Description |
| --- | --- | --- |
| [List Forms](actions/list-forms.md) | read | Retrieves submitted form records from Chatforma. |

### Messages

| Action | Operation | Description |
| --- | --- | --- |
| [List Bot Messages](actions/list-bot-messages.md) | read | Retrieves bot message records from Chatforma. |
| [List User Messages](actions/list-user-messages.md) | read | Retrieves user message records from Chatforma. |
| [Send Existing Message To Segment](actions/send-existing-message-to-segment.md) | create | Sends an existing message to a Chatforma segment. |
| [Send Existing Message To User](actions/send-existing-message-to-user.md) | create | Sends an existing message to a Chatforma user. |
| [Send Message To Dialog User](actions/send-message-to-dialog-user.md) | create | Creates a dialog message for a Chatforma user. |

### Notification Sample

| Action | Operation | Description |
| --- | --- | --- |
| [Get Notification Sample](actions/get-notification-sample.md) | read | Retrieves notification sample fields from Chatforma. |

### Notification Subscription

| Action | Operation | Description |
| --- | --- | --- |
| [List Notifications](actions/list-notifications.md) | read | Retrieves notification subscription records from Chatforma. |
| [Subscribe To Notifications](actions/subscribe-to-notifications.md) | create | Creates a new notification subscription in Chatforma. |
| [Unsubscribe From Notifications](actions/unsubscribe-from-notifications.md) | delete | Deletes a notification subscription from Chatforma. |

### Segments

| Action | Operation | Description |
| --- | --- | --- |
| [List Segments](actions/list-segments.md) | read | Retrieves audience segment records from Chatforma. |

### User Variable

| Action | Operation | Description |
| --- | --- | --- |
| [Create User Variable](actions/create-user-variable.md) | create | Creates a new user variable in Chatforma. |
| [Get User Variable](actions/get-user-variable.md) | read | Retrieves user variable details from Chatforma. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Add User To Segment](actions/add-user-to-segment.md) | create | Adds a user to a Chatforma segment. |
| [List Bot Users](actions/list-bot-users.md) | read | Retrieves bot user records from Chatforma. |
| [List Open Dialog Users](actions/list-open-dialog-users.md) | read | Retrieves users with open dialogs from Chatforma. |
| [List Segment Users](actions/list-segment-users.md) | read | Retrieves users in a Chatforma segment. |
| [Remove User From Segment](actions/remove-user-from-segment.md) | delete | Deletes a user from a Chatforma segment. |

