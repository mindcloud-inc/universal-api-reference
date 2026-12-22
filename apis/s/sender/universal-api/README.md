# <img src="https://images.mindcloud.co/apps/icons/sender_1773248911731.png" alt="Sender logo" width="28" height="28"> Sender: Universal API

Sender: Create campaigns, automate email and SMS, and manage subscribers

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/sender/latest
- **Category:** Marketing
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.sender.net/
- **Vendor API docs:** https://api.sender.net/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Fields](actions/list-fields.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sender/actions/list-fields/run" \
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

### Campaigns

| Action | Operation | Description |
| --- | --- | --- |
| [Create Campaign](actions/create-campaign.md) | create |  |
| [Create Transactional Campaign](actions/create-transactional-campaign.md) | create |  |
| [Get Campaign](actions/get-campaign.md) | read |  |
| [Get Transactional Campaign](actions/get-transactional-campaign.md) | read |  |
| [List Campaigns](actions/list-campaigns.md) | read |  |
| [Schedule Send](actions/schedule-send.md) | update |  |
| [Send Campaign](actions/send-campaign.md) | update |  |

### Contacts

| Action | Operation | Description |
| --- | --- | --- |
| [Create Subscriber](actions/create-subscriber.md) | create |  |
| [Delete Subscriber](actions/delete-subscriber.md) | delete |  |
| [Get Subscriber](actions/get-subscriber.md) | read |  |
| [List Subscribers](actions/list-subscribers.md) | read |  |
| [List Subscribers in Group](actions/list-subscribers-in-group.md) | read |  |
| [Update Subscriber](actions/update-subscriber.md) | update |  |

### Emails

| Action | Operation | Description |
| --- | --- | --- |
| [Send Transactional Email Without Template](actions/send-transactional-email-without-template.md) | create |  |

### Events

| Action | Operation | Description |
| --- | --- | --- |
| [List Subscriber Events](actions/list-subscriber-events.md) | read |  |

### Field

| Action | Operation | Description |
| --- | --- | --- |
| [List Fields](actions/list-fields.md) | read |  |

### Lists

| Action | Operation | Description |
| --- | --- | --- |
| [Add Subscriber to Group](actions/add-subscriber-to-group.md) | update |  |
| [Create Group](actions/create-group.md) | create |  |
| [Get Group](actions/get-group.md) | read |  |
| [List Groups](actions/list-groups.md) | read |  |
| [List Segments](actions/list-segments.md) | read |  |
| [Remove Subscriber from Group](actions/remove-subscriber-from-group.md) | update |  |
| [Rename Group](actions/rename-group.md) | update |  |

### Transactional Campaign

| Action | Operation | Description |
| --- | --- | --- |
| [List Transactional Campaigns](actions/list-transactional-campaigns.md) | read |  |

