# <img src="https://images.mindcloud.co/apps/icons/images-1_1773185346463.png" alt="Pushover logo" width="28" height="28"> Pushover: Universal API

Send Pushover notifications and validate users, groups, and devices

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/pushover/latest
- **Category:** Communication / Team Messaging
- **Actions:** 16
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://pushover.net/
- **Vendor API docs:** https://pushover.net/api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Validate User or Group](actions/validate-user-or-group.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pushover/actions/validate-user-or-group/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "user": "string"
  }
}'
```

## Actions (16)

### App Limit

| Action | Operation | Description |
| --- | --- | --- |
| [Get App Limits](actions/get-app-limits.md) | read |  |

### Glance

| Action | Operation | Description |
| --- | --- | --- |
| [Update Glance](actions/update-glance.md) | update |  |

### Group

| Action | Operation | Description |
| --- | --- | --- |
| [Get Group](actions/get-group.md) | read |  |
| [List Groups](actions/list-groups.md) | read |  |
| [Rename Group](actions/rename-group.md) | update |  |

### Group User

| Action | Operation | Description |
| --- | --- | --- |
| [Add User to Group](actions/add-user-to-group.md) | create |  |
| [Disable Group User](actions/disable-group-user.md) | update |  |
| [Enable Group User](actions/enable-group-user.md) | update |  |
| [Remove User from Group](actions/remove-user-from-group.md) | delete |  |

### Message

| Action | Operation | Description |
| --- | --- | --- |
| [Send Message](actions/send-message.md) | create |  |

### Receipt

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Emergency Receipt](actions/cancel-emergency-receipt.md) | update |  |
| [Cancel Emergency Receipts by Tag](actions/cancel-emergency-receipts-by-tag.md) | update |  |
| [Get Receipt Status](actions/get-receipt-status.md) | read |  |

### Sound

| Action | Operation | Description |
| --- | --- | --- |
| [List Sounds](actions/list-sounds.md) | read |  |

### Subscription User Key

| Action | Operation | Description |
| --- | --- | --- |
| [Migrate Subscription User Key](actions/migrate-subscription-user-key.md) | create |  |

### User Or Group

| Action | Operation | Description |
| --- | --- | --- |
| [Validate User or Group](actions/validate-user-or-group.md) | read |  |

