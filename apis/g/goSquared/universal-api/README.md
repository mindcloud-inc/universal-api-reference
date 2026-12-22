# <img src="https://images.mindcloud.co/apps/icons/go-squared_1774557543174.png" alt="GoSquared logo" width="28" height="28"> GoSquared: Universal API

GoSquared: Track visitors, analyze traffic, and manage live chats

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/goSquared/latest
- **Category:** Business Intelligence / Analytics & BI
- **Actions:** 19
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.gosquared.com/
- **Vendor API docs:** https://www.gosquared.com/docs/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Sites](actions/list-sites.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/goSquared/actions/list-sites/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (19)

### Blocked Bots Setting

| Action | Operation | Description |
| --- | --- | --- |
| [Get Blocked Bots Setting](actions/get-blocked-bots-setting.md) | read | Retrieves the blocked bots setting from GoSquared. |

### Blocked Ip

| Action | Operation | Description |
| --- | --- | --- |
| [List Blocked IPs](actions/list-blocked-ips.md) | read | Retrieves blocked IP addresses from GoSquared. |

### Blocked Visitor

| Action | Operation | Description |
| --- | --- | --- |
| [List Blocked Visitors](actions/list-blocked-visitors.md) | read | Retrieves blocked visitors for a GoSquared site. |

### Chat

| Action | Operation | Description |
| --- | --- | --- |
| [List Active Chats](actions/list-active-chats.md) | read | Retrieves active chats for a GoSquared site. |
| [List Archived Chats](actions/list-archived-chats.md) | read | Retrieves archived chats for a GoSquared site. |

### Device

| Action | Operation | Description |
| --- | --- | --- |
| [List Devices](actions/list-devices.md) | read | Retrieves visitor devices tracked in GoSquared. |

### Event Type

| Action | Operation | Description |
| --- | --- | --- |
| [List Event Types](actions/list-event-types.md) | read | Retrieves person event types from GoSquared. |

### Person

| Action | Operation | Description |
| --- | --- | --- |
| [Get Person](actions/get-person.md) | read | Retrieves a person from GoSquared by ID. |
| [List Smart Group People](actions/list-smart-group-people.md) | read | Retrieves people from a GoSquared smart group. |
| [Search People](actions/search-people.md) | read | Finds people in GoSquared by search query. |

### Person Event

| Action | Operation | Description |
| --- | --- | --- |
| [Get Person Feed](actions/get-person-feed.md) | read | Retrieves a person's feed events from GoSquared. |

### Property Type

| Action | Operation | Description |
| --- | --- | --- |
| [List Property Types](actions/list-property-types.md) | read | Retrieves person property types from GoSquared. |

### Shared User

| Action | Operation | Description |
| --- | --- | --- |
| [List Shared Users](actions/list-shared-users.md) | read | Retrieves account shared users from GoSquared. |

### Site

| Action | Operation | Description |
| --- | --- | --- |
| [List Sites](actions/list-sites.md) | read | Retrieves sites from the connected GoSquared account. |

### Smart Group

| Action | Operation | Description |
| --- | --- | --- |
| [Get Smart Group](actions/get-smart-group.md) | read | Retrieves a smart group from GoSquared by ID. |
| [List Smart Groups](actions/list-smart-groups.md) | read | Retrieves people smart groups from GoSquared. |

### Tagged Visitor

| Action | Operation | Description |
| --- | --- | --- |
| [List Tagged Visitors](actions/list-tagged-visitors.md) | read | Retrieves tagged visitors for a GoSquared site. |

### Trigger Type

| Action | Operation | Description |
| --- | --- | --- |
| [List Trigger Types](actions/list-trigger-types.md) | read | Retrieves account trigger types from GoSquared. |

### Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [List Webhooks](actions/list-webhooks.md) | read | Retrieves account webhooks configured in GoSquared. |

