# <img src="https://images.mindcloud.co/apps/icons/a-weber_1773169334333.png" alt="AWeber logo" width="28" height="28"> AWeber: Universal API

Manage email lists, subscribers, and campaigns in AWeber

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/aWeber/latest
- **Category:** Marketing
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.aweber.com/
- **Vendor API docs:** https://api.aweber.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Accounts](actions/list-accounts.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/aWeber/actions/list-accounts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (24)

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account](actions/get-account.md) | read | Retrieves an account from AWeber. |
| [List Accounts](actions/list-accounts.md) | read | Retrieves accounts from AWeber. |

### Broadcast

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Scheduled Broadcast](actions/cancel-scheduled-broadcast.md) | update | Cancels a scheduled broadcast in AWeber. |
| [Create Broadcast](actions/create-broadcast.md) | create | Creates a new broadcast in AWeber. |
| [Get Broadcast](actions/get-broadcast.md) | read | Retrieves a broadcast from AWeber. |
| [List Broadcasts](actions/list-broadcasts.md) | read | Retrieves broadcasts from AWeber. |
| [Schedule Broadcast](actions/schedule-broadcast.md) | update | Schedules a broadcast in AWeber. |
| [Update Broadcast](actions/update-broadcast.md) | update | Updates an existing broadcast in AWeber. |

### Custom Field

| Action | Operation | Description |
| --- | --- | --- |
| [Add Custom Field](actions/add-custom-field.md) | create | Creates a new custom field in AWeber. |
| [List Custom Fields](actions/list-custom-fields.md) | read | Retrieves custom fields from AWeber. |

### Integration

| Action | Operation | Description |
| --- | --- | --- |
| [List Integrations](actions/list-integrations.md) | read | Retrieves integrations from AWeber. |

### Integrations

| Action | Operation | Description |
| --- | --- | --- |
| [Get Integration](actions/get-integration.md) | read | Retrieves an integration from AWeber. |

### List

| Action | Operation | Description |
| --- | --- | --- |
| [Find Lists](actions/find-lists.md) | read | Finds lists in AWeber. |
| [Get List](actions/get-list.md) | read | Retrieves a list from AWeber. |
| [List Lists](actions/list-lists.md) | read | Retrieves lists from AWeber. |

### Subscriber

| Action | Operation | Description |
| --- | --- | --- |
| [Add Subscriber](actions/add-subscriber.md) | create | Creates a new subscriber in AWeber. |
| [Find Subscribers For Account](actions/find-subscribers-for-account.md) | read | Finds subscribers in an AWeber account. |
| [Find Subscribers For List](actions/find-subscribers-for-list.md) | read | Finds subscribers in an AWeber list. |
| [Get Subscriber](actions/get-subscriber.md) | read | Retrieves a subscriber from AWeber. |
| [List Subscribers](actions/list-subscribers.md) | read | Retrieves subscribers from AWeber. |
| [Move Subscriber](actions/move-subscriber.md) | update | Moves a subscriber in AWeber. |
| [Update Subscriber By ID](actions/update-subscriber-by-id.md) | update | Updates an existing subscriber in AWeber. |

### Subscriber Activity

| Action | Operation | Description |
| --- | --- | --- |
| [Get Subscriber Activity](actions/get-subscriber-activity.md) | read | Retrieves subscriber activity from AWeber. |

### Tag

| Action | Operation | Description |
| --- | --- | --- |
| [Get Tags For List](actions/get-tags-for-list.md) | read | Retrieves tags for a list from AWeber. |

