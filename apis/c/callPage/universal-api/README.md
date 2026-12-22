# <img src="https://images.mindcloud.co/apps/icons/company-avatar-64ca5cf30a1ae-x2_1781290954132.png" alt="CallPage logo" width="28" height="28"> CallPage: Universal API

Manage CallPage widgets, users, calls, voice, and SMS

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/callPage/latest
- **Category:** Support / Contact Center
- **Actions:** 29
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.callpage.io/
- **Vendor API docs:** https://callpage.github.io/documentation-rest/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Users](actions/list-users.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/callPage/actions/list-users/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (29)

### Call

| Action | Operation | Description |
| --- | --- | --- |
| [Call Or Schedule](actions/call-or-schedule.md) | create | Starts or schedules a widget call in CallPage. |
| [Get Call](actions/get-call.md) | read | Retrieves a single call from CallPage. |
| [List Calls](actions/list-calls.md) | read | Retrieves call history records from CallPage. |
| [Start Widget Call](actions/start-widget-call.md) | create | Starts a widget call in CallPage. |
| [Update Call Field](actions/update-call-field.md) | update | Updates a field on an existing call in CallPage. |

### Other

| Action | Operation | Description |
| --- | --- | --- |
| [Add Users To Widget](actions/add-users-to-widget.md) | update | Adds users to an existing widget in CallPage. |
| [Create Manager](actions/create-manager.md) | create | Creates a new manager in CallPage. |
| [Create SMS Message](actions/create-sms-message.md) | create | Creates a new SMS message in CallPage. |
| [Create Voice Message](actions/create-voice-message.md) | create | Creates a new voice message in CallPage. |
| [Create Widget](actions/create-widget.md) | create | Creates a new widget in CallPage. |
| [Delete Manager](actions/delete-manager.md) | delete | Deletes an existing manager from CallPage. |
| [Delete Widget](actions/delete-widget.md) | delete | Deletes an existing widget from CallPage. |
| [Get Manager](actions/get-manager.md) | read | Retrieves a single manager from CallPage. |
| [Get Widget](actions/get-widget.md) | read | Retrieves a single widget from CallPage. |
| [List Managers](actions/list-managers.md) | read | Retrieves all available managers from CallPage. |
| [List SMS Messages](actions/list-sms-messages.md) | read | Retrieves all SMS messages from CallPage. |
| [List Voice Messages](actions/list-voice-messages.md) | read | Retrieves all voice messages from CallPage. |
| [List Widgets](actions/list-widgets.md) | read | Retrieves all available widgets from CallPage. |
| [Reset SMS Messages](actions/reset-sms-messages.md) | delete | Deletes all SMS messages from CallPage. |
| [Reset Voice Messages](actions/reset-voice-messages.md) | delete | Deletes all voice messages from CallPage. |
| [Update Manager](actions/update-manager.md) | update | Updates an existing manager in CallPage. |
| [Update SMS Message](actions/update-sms-message.md) | update | Updates an existing SMS message in CallPage. |
| [Update Voice Message](actions/update-voice-message.md) | update | Updates an existing voice message in CallPage. |
| [Update Widget](actions/update-widget.md) | update | Updates an existing widget in CallPage. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [List Users](actions/list-users.md) | read | Retrieves all available users from CallPage. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Create User](actions/create-user.md) | create | Creates a new user in CallPage. |
| [Delete User](actions/delete-user.md) | delete | Deletes an existing user from CallPage. |
| [Get User](actions/get-user.md) | read | Retrieves a single user from CallPage. |
| [Update User](actions/update-user.md) | update | Updates an existing user in CallPage. |

