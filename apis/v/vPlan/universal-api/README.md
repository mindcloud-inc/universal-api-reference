# <img src="https://images.mindcloud.co/apps/icons/images-33_1774903116660.png" alt="vPlan logo" width="28" height="28"> vPlan: Universal API

Plan work, manage boards, collections, cards, resources, orders, projects, and webhooks in vPlan.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/vPlan/latest
- **Actions:** 56
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://vplan.com
- **Vendor API docs:** https://docs.api.vplan.com

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Retrieve Authentication Details](actions/retrieve-authentication-details.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/vPlan/actions/retrieve-authentication-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (56)

### Activities

| Action | Operation | Description |
| --- | --- | --- |
| [Create Activity](actions/create-activity.md) | create | Creates a new activity in vPlan. |
| [Get Activity](actions/get-activity.md) | read | Retrieves activity details from vPlan. |
| [List Activities](actions/list-activities.md) | read | Retrieves activities from vPlan. |
| [Update Activity](actions/update-activity.md) | update | Updates an existing activity in vPlan. |

### Attachments

| Action | Operation | Description |
| --- | --- | --- |
| [Create Attachment Link](actions/create-attachment-link.md) | create | Creates a new attachment link in vPlan for a collection. |
| [Get Attachment](actions/get-attachment.md) | read | Retrieves attachment details from vPlan for a collection. |
| [List Attachments](actions/list-attachments.md) | read | Retrieves attachments from vPlan for a collection. |

### Boards

| Action | Operation | Description |
| --- | --- | --- |
| [Create Board](actions/create-board.md) | create | Creates a new board in vPlan. |
| [Get Board](actions/get-board.md) | read | Retrieves board details from vPlan. |
| [List Boards](actions/list-boards.md) | read | Retrieves boards from vPlan. |
| [Update Board](actions/update-board.md) | update | Updates an existing board in vPlan. |

### Collections

| Action | Operation | Description |
| --- | --- | --- |
| [Create Collection](actions/create-collection.md) | create | Creates a new collection in vPlan. |
| [Get Collection](actions/get-collection.md) | read | Retrieves collection details from vPlan. |
| [List Collections](actions/list-collections.md) | read | Retrieves collections from vPlan. |
| [Update Collection](actions/update-collection.md) | update | Updates an existing collection in vPlan. |

### Comments

| Action | Operation | Description |
| --- | --- | --- |
| [Create Comment](actions/create-comment.md) | create | Creates a new comment in vPlan for a collection. |
| [Get Comment](actions/get-comment.md) | read | Retrieves comment details from vPlan for a collection. |
| [List Comments](actions/list-comments.md) | read | Retrieves comments from vPlan for a collection. |
| [Update Comment](actions/update-comment.md) | update | Updates an existing comment in vPlan for a collection. |

### Projects

| Action | Operation | Description |
| --- | --- | --- |
| [Create Project](actions/create-project.md) | create | Creates a new project in vPlan. |
| [Get Project](actions/get-project.md) | read | Retrieves project details from vPlan. |
| [List Projects](actions/list-projects.md) | read | Retrieves projects from vPlan. |
| [Update Project](actions/update-project.md) | update | Updates an existing project in vPlan. |

### Stages

| Action | Operation | Description |
| --- | --- | --- |
| [Create Stage](actions/create-stage.md) | create | Creates a new stage in vPlan. |
| [Get Stage](actions/get-stage.md) | read | Retrieves stage details from vPlan. |
| [List Stages](actions/list-stages.md) | read | Retrieves stages from vPlan. |
| [Update Stage](actions/update-stage.md) | update | Updates an existing stage in vPlan. |

### Unknown Objects

| Action | Operation | Description |
| --- | --- | --- |
| [Create Card](actions/create-card.md) | create | Creates a new card in vPlan for a collection. |
| [Create Item](actions/create-item.md) | create | Creates a new item in vPlan. |
| [Create Order](actions/create-order.md) | create | Creates a new order in vPlan. |
| [Create Relation](actions/create-relation.md) | create | Creates a new relation in vPlan. |
| [Create Time Tracking Entry](actions/create-time-tracking-entry.md) | create | Creates a new time tracking entry in vPlan. |
| [Create Webhook](actions/create-webhook.md) | create | Creates a new webhook in vPlan. |
| [Get Card](actions/get-card.md) | read | Retrieves card details from vPlan for a collection. |
| [Get Group](actions/get-group.md) | read | Retrieves group details from vPlan. |
| [Get Item](actions/get-item.md) | read | Retrieves item details from vPlan. |
| [Get Order](actions/get-order.md) | read | Retrieves order details from vPlan. |
| [Get Relation](actions/get-relation.md) | read | Retrieves relation details from vPlan. |
| [Get Resource](actions/get-resource.md) | read | Retrieves resource details from vPlan. |
| [Get Time Tracking Entry](actions/get-time-tracking-entry.md) | read | Retrieves time tracking entry details from vPlan. |
| [Get Webhook](actions/get-webhook.md) | read | Retrieves webhook details from vPlan. |
| [List Cards](actions/list-cards.md) | read | Retrieves cards from vPlan for a collection. |
| [List Groups](actions/list-groups.md) | read | Retrieves groups from vPlan. |
| [List Items](actions/list-items.md) | read | Retrieves items from vPlan. |
| [List Orders](actions/list-orders.md) | read | Retrieves orders from vPlan. |
| [List Relations](actions/list-relations.md) | read | Retrieves relations from vPlan. |
| [List Resources](actions/list-resources.md) | read | Retrieves resources from vPlan. |
| [List Time Tracking Entries](actions/list-time-tracking-entries.md) | read | Retrieves time tracking entries from vPlan. |
| [List Webhooks](actions/list-webhooks.md) | read | Retrieves webhooks from vPlan. |
| [Update Card](actions/update-card.md) | update | Updates an existing card in vPlan for a collection. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Get User](actions/get-user.md) | read | Retrieves user details from vPlan. |
| [List Users](actions/list-users.md) | read | Retrieves users from vPlan. |
| [Retrieve Authentication Details](actions/retrieve-authentication-details.md) | read | Retrieves authentication details from vPlan. |

### Warehouses

| Action | Operation | Description |
| --- | --- | --- |
| [Create Warehouse](actions/create-warehouse.md) | create | Creates a new warehouse in vPlan. |
| [Get Warehouse](actions/get-warehouse.md) | read | Retrieves warehouse details from vPlan. |
| [List Warehouses](actions/list-warehouses.md) | read | Retrieves warehouses from vPlan. |

