# <img src="https://images.mindcloud.co/apps/icons/images-33_1774903116660.png" alt="vPlan logo" width="28" height="28"> vPlan: Universal API

Plan work, manage boards, collections, cards, resources, orders, projects, and webhooks in vPlan.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/vPlan/latest
- **Actions:** 56
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://vplan.com
- **Vendor API docs:** https://docs.api.vplan.com

## Quickstart

Every action below is called through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Retrieve Authentication Details](actions/retrieve-authentication-details.md):

```bash
curl -X GET "https://connect.mindcloud.co/v1/universal/vPlan/latest/actions/retrieve-authentication-details?connectionId=$CONNECTION_ID" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY"
```

## Actions (56)

### Activities

| Action | Method | Description |
| --- | --- | --- |
| [Create Activity](actions/create-activity.md) | POST | Creates a new activity in vPlan. |
| [Get Activity](actions/get-activity.md) | GET | Retrieves activity details from vPlan. |
| [List Activities](actions/list-activities.md) | GET | Retrieves activities from vPlan. |
| [Update Activity](actions/update-activity.md) | PUT | Updates an existing activity in vPlan. |

### Attachments

| Action | Method | Description |
| --- | --- | --- |
| [Create Attachment Link](actions/create-attachment-link.md) | POST | Creates a new attachment link in vPlan for a collection. |
| [Get Attachment](actions/get-attachment.md) | GET | Retrieves attachment details from vPlan for a collection. |
| [List Attachments](actions/list-attachments.md) | GET | Retrieves attachments from vPlan for a collection. |

### Boards

| Action | Method | Description |
| --- | --- | --- |
| [Create Board](actions/create-board.md) | POST | Creates a new board in vPlan. |
| [Get Board](actions/get-board.md) | GET | Retrieves board details from vPlan. |
| [List Boards](actions/list-boards.md) | GET | Retrieves boards from vPlan. |
| [Update Board](actions/update-board.md) | PUT | Updates an existing board in vPlan. |

### Collections

| Action | Method | Description |
| --- | --- | --- |
| [Create Collection](actions/create-collection.md) | POST | Creates a new collection in vPlan. |
| [Get Collection](actions/get-collection.md) | GET | Retrieves collection details from vPlan. |
| [List Collections](actions/list-collections.md) | GET | Retrieves collections from vPlan. |
| [Update Collection](actions/update-collection.md) | PUT | Updates an existing collection in vPlan. |

### Comments

| Action | Method | Description |
| --- | --- | --- |
| [Create Comment](actions/create-comment.md) | POST | Creates a new comment in vPlan for a collection. |
| [Get Comment](actions/get-comment.md) | GET | Retrieves comment details from vPlan for a collection. |
| [List Comments](actions/list-comments.md) | GET | Retrieves comments from vPlan for a collection. |
| [Update Comment](actions/update-comment.md) | PUT | Updates an existing comment in vPlan for a collection. |

### Projects

| Action | Method | Description |
| --- | --- | --- |
| [Create Project](actions/create-project.md) | POST | Creates a new project in vPlan. |
| [Get Project](actions/get-project.md) | GET | Retrieves project details from vPlan. |
| [List Projects](actions/list-projects.md) | GET | Retrieves projects from vPlan. |
| [Update Project](actions/update-project.md) | PUT | Updates an existing project in vPlan. |

### Stages

| Action | Method | Description |
| --- | --- | --- |
| [Create Stage](actions/create-stage.md) | POST | Creates a new stage in vPlan. |
| [Get Stage](actions/get-stage.md) | GET | Retrieves stage details from vPlan. |
| [List Stages](actions/list-stages.md) | GET | Retrieves stages from vPlan. |
| [Update Stage](actions/update-stage.md) | PUT | Updates an existing stage in vPlan. |

### Unknown Objects

| Action | Method | Description |
| --- | --- | --- |
| [Create Card](actions/create-card.md) | POST | Creates a new card in vPlan for a collection. |
| [Create Item](actions/create-item.md) | POST | Creates a new item in vPlan. |
| [Create Order](actions/create-order.md) | POST | Creates a new order in vPlan. |
| [Create Relation](actions/create-relation.md) | POST | Creates a new relation in vPlan. |
| [Create Time Tracking Entry](actions/create-time-tracking-entry.md) | POST | Creates a new time tracking entry in vPlan. |
| [Create Webhook](actions/create-webhook.md) | POST | Creates a new webhook in vPlan. |
| [Get Card](actions/get-card.md) | GET | Retrieves card details from vPlan for a collection. |
| [Get Group](actions/get-group.md) | GET | Retrieves group details from vPlan. |
| [Get Item](actions/get-item.md) | GET | Retrieves item details from vPlan. |
| [Get Order](actions/get-order.md) | GET | Retrieves order details from vPlan. |
| [Get Relation](actions/get-relation.md) | GET | Retrieves relation details from vPlan. |
| [Get Resource](actions/get-resource.md) | GET | Retrieves resource details from vPlan. |
| [Get Time Tracking Entry](actions/get-time-tracking-entry.md) | GET | Retrieves time tracking entry details from vPlan. |
| [Get Webhook](actions/get-webhook.md) | GET | Retrieves webhook details from vPlan. |
| [List Cards](actions/list-cards.md) | GET | Retrieves cards from vPlan for a collection. |
| [List Groups](actions/list-groups.md) | GET | Retrieves groups from vPlan. |
| [List Items](actions/list-items.md) | GET | Retrieves items from vPlan. |
| [List Orders](actions/list-orders.md) | GET | Retrieves orders from vPlan. |
| [List Relations](actions/list-relations.md) | GET | Retrieves relations from vPlan. |
| [List Resources](actions/list-resources.md) | GET | Retrieves resources from vPlan. |
| [List Time Tracking Entries](actions/list-time-tracking-entries.md) | GET | Retrieves time tracking entries from vPlan. |
| [List Webhooks](actions/list-webhooks.md) | GET | Retrieves webhooks from vPlan. |
| [Update Card](actions/update-card.md) | PUT | Updates an existing card in vPlan for a collection. |

### Users

| Action | Method | Description |
| --- | --- | --- |
| [Get User](actions/get-user.md) | GET | Retrieves user details from vPlan. |
| [List Users](actions/list-users.md) | GET | Retrieves users from vPlan. |
| [Retrieve Authentication Details](actions/retrieve-authentication-details.md) | GET | Retrieves authentication details from vPlan. |

### Warehouses

| Action | Method | Description |
| --- | --- | --- |
| [Create Warehouse](actions/create-warehouse.md) | POST | Creates a new warehouse in vPlan. |
| [Get Warehouse](actions/get-warehouse.md) | GET | Retrieves warehouse details from vPlan. |
| [List Warehouses](actions/list-warehouses.md) | GET | Retrieves warehouses from vPlan. |

