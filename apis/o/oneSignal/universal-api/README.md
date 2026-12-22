# <img src="https://images.mindcloud.co/apps/icons/one-signal_1773346831267.png" alt="OneSignal logo" width="28" height="28"> OneSignal: Universal API

Send messages and manage users, segments, and templates

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/oneSignal/latest
- **Category:** Marketing
- **Actions:** 19
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://onesignal.com
- **Vendor API docs:** https://documentation.onesignal.com/reference/rest-api-overview

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Messages](actions/list-messages.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/oneSignal/actions/list-messages/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (19)

### Alias

| Action | Operation | Description |
| --- | --- | --- |
| [Create or Update Alias](actions/create-or-update-alias.md) | update | Creates or updates a user alias in OneSignal. |
| [Remove Alias](actions/remove-alias.md) | delete | Removes a user alias from OneSignal. |

### Message

| Action | Operation | Description |
| --- | --- | --- |
| [Export Audience Activity CSV](actions/export-audience-activity-csv.md) | read | Exports audience activity as CSV from OneSignal. |
| [Get Message](actions/get-message.md) | read | Retrieves message details from OneSignal. |
| [List Messages](actions/list-messages.md) | read | Retrieves messages from OneSignal. |

### Segment

| Action | Operation | Description |
| --- | --- | --- |
| [Get Segment](actions/get-segment.md) | read | Retrieves segment details from OneSignal. |
| [List Segments](actions/list-segments.md) | read | Retrieves segments from OneSignal. |

### Subscription

| Action | Operation | Description |
| --- | --- | --- |
| [Create Subscription by Alias](actions/create-subscription-by-alias.md) | create | Creates a subscription in OneSignal by alias. |
| [Delete Subscription](actions/delete-subscription.md) | delete | Deletes a subscription from OneSignal. |
| [Update Subscription by ID](actions/update-subscription-by-id.md) | update | Updates a subscription in OneSignal by ID. |

### Template

| Action | Operation | Description |
| --- | --- | --- |
| [Create Template](actions/create-template.md) | create | Creates a template in OneSignal. |
| [Delete Template](actions/delete-template.md) | delete | Deletes a template from OneSignal. |
| [Get Template](actions/get-template.md) | read | Retrieves template details from OneSignal. |
| [List Templates](actions/list-templates.md) | read | Retrieves templates from OneSignal. |
| [Update Template](actions/update-template.md) | update | Updates an existing template in OneSignal. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Create User](actions/create-user.md) | create | Creates a user in OneSignal. |
| [Delete User](actions/delete-user.md) | delete | Deletes a user from OneSignal. |
| [Get User](actions/get-user.md) | read | Retrieves a user from OneSignal by alias. |
| [Update User](actions/update-user.md) | update | Updates an existing user in OneSignal. |

