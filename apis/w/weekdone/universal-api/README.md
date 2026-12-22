# <img src="https://images.mindcloud.co/apps/icons/weekdone_1774294537228.png" alt="Weekdone logo" width="28" height="28"> Weekdone: Universal API

Weekdone is an OKR, weekly reporting, and team planning platform. This wrapper lets MindCloud read and manage Weekdone items, reports, tags, objectives, KPIs, teams, users, and company metadata through the official Weekdone API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/weekdone/latest
- **Category:** Productivity / Project Management
- **Actions:** 37
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://weekdone.com/
- **Vendor API docs:** https://weekdone.com/developer

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Company Info](actions/get-company-info.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/weekdone/actions/get-company-info/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (37)

### Categories

| Action | Operation | Description |
| --- | --- | --- |
| [List Types](actions/list-types.md) | read | Lists item types in Weekdone. |

### Comments

| Action | Operation | Description |
| --- | --- | --- |
| [Add Item Comment](actions/add-item-comment.md) | create | Creates a comment on an item in Weekdone. |
| [Add Objective Comment](actions/add-objective-comment.md) | create | Creates a comment on an objective in Weekdone. |
| [Delete Item Comment](actions/delete-item-comment.md) | delete | Deletes a comment from an item in Weekdone. |
| [Delete Objective Comment](actions/delete-objective-comment.md) | delete | Deletes a comment from an objective in Weekdone. |
| [List Item Comments](actions/list-item-comments.md) | read | Lists comments for an item in Weekdone. |
| [List Objective Comments](actions/list-objective-comments.md) | read | Lists comments for an objective in Weekdone. |
| [Update Objective Comment](actions/update-objective-comment.md) | update | Updates an objective comment in Weekdone. |

### Company

| Action | Operation | Description |
| --- | --- | --- |
| [Get Company Info](actions/get-company-info.md) | read | Retrieves company details from Weekdone. |

### Items

| Action | Operation | Description |
| --- | --- | --- |
| [Assign Item](actions/assign-item.md) | update | Assigns an item to a user in Weekdone. |
| [Create Item](actions/create-item.md) | create | Creates a new item in Weekdone. |
| [Delete Item](actions/delete-item.md) | delete | Deletes an existing item from Weekdone. |
| [Search Items](actions/search-items.md) | read | Finds items in Weekdone. |
| [Sort Items](actions/sort-items.md) | update | Updates item order for a week in Weekdone. |
| [Update Item](actions/update-item.md) | update | Updates an existing item in Weekdone. |

### Key Results

| Action | Operation | Description |
| --- | --- | --- |
| [Add Objective Result](actions/add-objective-result.md) | create | Creates a key result for an objective in Weekdone. |
| [Delete Objective Result](actions/delete-objective-result.md) | delete | Deletes a key result from an objective in Weekdone. |
| [Update Objective Result](actions/update-objective-result.md) | update | Updates a key result for an objective in Weekdone. |

### Metrics

| Action | Operation | Description |
| --- | --- | --- |
| [Create KPI](actions/create-kpi.md) | create | Creates a new KPI in Weekdone. |
| [Delete KPI](actions/delete-kpi.md) | delete | Deletes an existing KPI from Weekdone. |
| [List KPIs](actions/list-kpis.md) | read | Lists KPIs in Weekdone. |
| [Update KPI](actions/update-kpi.md) | update | Updates an existing KPI in Weekdone. |
| [Update KPI Value](actions/update-kpi-value.md) | update | Updates progress for a KPI in Weekdone. |

### Objectives

| Action | Operation | Description |
| --- | --- | --- |
| [Create Objective](actions/create-objective.md) | create | Creates a new objective in Weekdone. |
| [Delete Objective](actions/delete-objective.md) | delete | Deletes an existing objective from Weekdone. |
| [List Objectives](actions/list-objectives.md) | read | Lists objectives in Weekdone. |
| [Update Objective](actions/update-objective.md) | update | Updates an existing objective in Weekdone. |

### Reactions

| Action | Operation | Description |
| --- | --- | --- |
| [Add Item Like](actions/add-item-like.md) | create | Creates a like for an item in Weekdone. |
| [Delete Item Like](actions/delete-item-like.md) | delete | Deletes a like from an item in Weekdone. |
| [List Item Likes](actions/list-item-likes.md) | read | Lists likes for an item in Weekdone. |

### Reports

| Action | Operation | Description |
| --- | --- | --- |
| [Get Report](actions/get-report.md) | read | Retrieves the current report from Weekdone. |

### Tags

| Action | Operation | Description |
| --- | --- | --- |
| [Get Tag](actions/get-tag.md) | read | Retrieves a specific tag from Weekdone. |
| [List Tags](actions/list-tags.md) | read | Lists tags in Weekdone. |
| [Update Tag Priority](actions/update-tag-priority.md) | update | Updates priority status for a tag in Weekdone. |
| [Update Tag Status](actions/update-tag-status.md) | update | Updates status text for a tag in Weekdone. |

### Teams

| Action | Operation | Description |
| --- | --- | --- |
| [List Teams](actions/list-teams.md) | read | Lists teams in Weekdone. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [List Users](actions/list-users.md) | read | Lists users in Weekdone. |

