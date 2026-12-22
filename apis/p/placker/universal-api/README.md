# <img src="https://images.mindcloud.co/apps/icons/placker_1775491365351.png" alt="Placker logo" width="28" height="28"> Placker: Universal API

Manage boards, cards, timelines, and reports across projects

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/placker/latest
- **Category:** Productivity / Project Management
- **Actions:** 33
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://placker.com/
- **Vendor API docs:** https://placker.com/docs/api/index.html

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List User Notifications](actions/list-user-notifications.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/placker/actions/list-user-notifications/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (33)

### Board

| Action | Operation | Description |
| --- | --- | --- |
| [Get Board Details](actions/get-board-details.md) | read |  |
| [List Boards](actions/list-boards.md) | read |  |

### Board Attribute

| Action | Operation | Description |
| --- | --- | --- |
| [List Board Attributes](actions/list-board-attributes.md) | read |  |

### Board Label

| Action | Operation | Description |
| --- | --- | --- |
| [List Board Labels](actions/list-board-labels.md) | read |  |

### Board Member

| Action | Operation | Description |
| --- | --- | --- |
| [List Board Members](actions/list-board-members.md) | read |  |

### Card

| Action | Operation | Description |
| --- | --- | --- |
| [Create Card On List](actions/create-card-on-list.md) | create |  |
| [Get Card Details](actions/get-card-details.md) | read |  |
| [List Cards On Board](actions/list-cards-on-board.md) | read |  |
| [List Cards On List](actions/list-cards-on-list.md) | read |  |
| [Mirror Card To Card](actions/mirror-card-to-card.md) | create |  |
| [Mirror Checklist Item To Card](actions/mirror-checklist-item-to-card.md) | create |  |
| [Search Cards](actions/search-cards.md) | read |  |
| [Update Card](actions/update-card.md) | update |  |

### Card Comment

| Action | Operation | Description |
| --- | --- | --- |
| [Add Card Comment](actions/add-card-comment.md) | create |  |
| [List Card Comments](actions/list-card-comments.md) | read |  |

### Card Label

| Action | Operation | Description |
| --- | --- | --- |
| [Add Card Label](actions/add-card-label.md) | create |  |
| [Remove Card Label](actions/remove-card-label.md) | delete |  |

### Card Member

| Action | Operation | Description |
| --- | --- | --- |
| [Add Card Member](actions/add-card-member.md) | create |  |
| [Remove Card Member](actions/remove-card-member.md) | delete |  |

### Checklist

| Action | Operation | Description |
| --- | --- | --- |
| [Create Checklist On Card](actions/create-checklist-on-card.md) | create |  |
| [Delete Checklist](actions/delete-checklist.md) | delete |  |
| [Get Checklist Details](actions/get-checklist-details.md) | read |  |
| [List Card Checklists](actions/list-card-checklists.md) | read |  |
| [Update Checklist](actions/update-checklist.md) | update |  |

### Item

| Action | Operation | Description |
| --- | --- | --- |
| [Create Checklist Item](actions/create-checklist-item.md) | create |  |
| [Delete Checklist Item](actions/delete-checklist-item.md) | delete |  |
| [Mirror Card To Checklist Item](actions/mirror-card-to-checklist-item.md) | create |  |
| [Update Checklist Item](actions/update-checklist-item.md) | update |  |

### List

| Action | Operation | Description |
| --- | --- | --- |
| [List Lists On Board](actions/list-lists-on-board.md) | read |  |

### User Notification

| Action | Operation | Description |
| --- | --- | --- |
| [List User Notifications](actions/list-user-notifications.md) | read |  |

### Webhook Endpoint

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook](actions/create-webhook.md) | create |  |
| [Delete Webhook](actions/delete-webhook.md) | delete |  |

### Webhook Event

| Action | Operation | Description |
| --- | --- | --- |
| [Get Webhook Example Data](actions/get-webhook-example-data.md) | read |  |

