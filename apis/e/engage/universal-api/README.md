# <img src="https://images.mindcloud.co/apps/icons/engage-app_1775575557859.png" alt="Engage logo" width="28" height="28"> Engage: Universal API

Engage is a customer engagement platform for managing users, lists, events, and transactional messaging across email and SMS.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/engage/latest
- **Category:** Marketing
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://engage.so
- **Vendor API docs:** https://docs.engage.so/en-us/a/62bbdd015bfea4dca4834041-api-overview

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Users](actions/list-users.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/engage/actions/list-users/run" \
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

### Batch Request

| Action | Operation | Description |
| --- | --- | --- |
| [Queue Batch Request](actions/queue-batch-request.md) | create | Queues batched user creates, updates, and events in Engage. |

### Email

| Action | Operation | Description |
| --- | --- | --- |
| [Send Email](actions/send-email.md) | create | Sends a transactional email through Engage. |

### Event

| Action | Operation | Description |
| --- | --- | --- |
| [Track User Event](actions/track-user-event.md) | create | Tracks a user event in Engage. |

### List

| Action | Operation | Description |
| --- | --- | --- |
| [Archive List](actions/archive-list.md) | delete | Archives an existing list in Engage. |
| [Create List](actions/create-list.md) | create | Creates a new list in Engage. |
| [Get List](actions/get-list.md) | read | Retrieves a list from Engage by ID. |
| [List Lists](actions/list-lists.md) | read | Retrieves user lists from Engage with pagination. |
| [Remove Subscriber from List](actions/remove-subscriber-from-list.md) | delete | Removes a subscriber from an Engage list. |
| [Subscribe User to List](actions/subscribe-user-to-list.md) | create | Subscribes a user to a list in Engage, creating them if needed. |
| [Update List](actions/update-list.md) | update | Updates an existing list in Engage. |
| [Update Subscriber Status](actions/update-subscriber-status.md) | update | Updates a user's subscription status for an Engage list. |

### Message

| Action | Operation | Description |
| --- | --- | --- |
| [Send SMS](actions/send-sms.md) | create | Sends a transactional SMS through Engage. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Add Customer to Accounts](actions/add-customer-to-accounts.md) | update | Adds a customer to one or more accounts in Engage. |
| [Add User to Lists](actions/add-user-to-lists.md) | update | Adds a user to one or more lists in Engage. |
| [Archive User](actions/archive-user.md) | delete | Archives a customer or account in Engage. |
| [Change Account Role](actions/change-account-role.md) | update | Updates a customer's role in an Engage account. |
| [Delete User](actions/delete-user.md) | delete | Deletes a customer or account from Engage. |
| [List Account Members](actions/list-account-members.md) | read | Retrieves members of an account from Engage. |
| [List Users](actions/list-users.md) | read | Retrieves users from Engage with optional email filtering. |
| [Merge Users](actions/merge-users.md) | update | Merges one user into another in Engage. |
| [Remove Customer from Account](actions/remove-customer-from-account.md) | delete | Removes a customer from an account in Engage. |
| [Retrieve User](actions/retrieve-user.md) | read | Retrieves a user from Engage by user ID. |
| [Update User Attributes](actions/update-user-attributes.md) | update | Updates a user in Engage, or creates one if missing. |
| [Update User Type](actions/update-user-type.md) | update | Converts a user between customer and account in Engage. |

