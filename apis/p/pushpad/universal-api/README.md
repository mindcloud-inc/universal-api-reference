# <img src="https://images.mindcloud.co/apps/icons/pushpad_1775138646773.png" alt="Pushpad logo" width="28" height="28"> Pushpad: Universal API

Send push notifications and manage projects, senders, and subscriptions

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/pushpad/latest
- **Category:** Marketing
- **Actions:** 19
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://pushpad.xyz
- **Vendor API docs:** https://pushpad.xyz/docs/rest_api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Projects](actions/list-projects.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pushpad/actions/list-projects/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (19)

### Notifications

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Scheduled Notification](actions/cancel-scheduled-notification.md) | delete | Cancels a scheduled notification in Pushpad. |
| [Get Notification](actions/get-notification.md) | read | Retrieves a Pushpad notification and its stats. |
| [List Latest Notifications](actions/list-latest-notifications.md) | read | Retrieves the latest notifications from a Pushpad project. |
| [Send Notification](actions/send-notification.md) | create | Sends a web push notification with Pushpad. |

### Projects

| Action | Operation | Description |
| --- | --- | --- |
| [Create Project](actions/create-project.md) | create | Creates a new project in Pushpad. |
| [Delete Project](actions/delete-project.md) | delete | Deletes an existing project from Pushpad asynchronously. |
| [Get Project](actions/get-project.md) | read | Retrieves a specific project from Pushpad. |
| [List Projects](actions/list-projects.md) | read | Retrieves all projects available in Pushpad. |
| [Update Project](actions/update-project.md) | update | Updates an existing project in Pushpad. |

### Sender

| Action | Operation | Description |
| --- | --- | --- |
| [Create Sender](actions/create-sender.md) | create | Creates a new sender in Pushpad. |
| [Delete Sender](actions/delete-sender.md) | delete | Deletes an existing sender from Pushpad. |
| [Get Sender](actions/get-sender.md) | read | Retrieves a specific sender from Pushpad. |
| [List Senders](actions/list-senders.md) | read | Retrieves all senders available in Pushpad. |
| [Update Sender](actions/update-sender.md) | update | Updates an existing sender in Pushpad. |

### Subscriptions

| Action | Operation | Description |
| --- | --- | --- |
| [Create or Import Subscription](actions/create-or-import-subscription.md) | create | Creates or imports a subscription into a Pushpad project. |
| [Delete Subscription](actions/delete-subscription.md) | delete | Deletes a subscription from a Pushpad project. |
| [Get Subscription](actions/get-subscription.md) | read | Retrieves a subscription from a Pushpad project. |
| [List Subscriptions](actions/list-subscriptions.md) | read | Retrieves subscriptions from a Pushpad project. |
| [Update Subscription](actions/update-subscription.md) | update | Updates a subscription in a Pushpad project. |

