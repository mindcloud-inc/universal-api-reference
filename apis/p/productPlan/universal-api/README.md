# <img src="https://images.mindcloud.co/apps/icons/product-plan_1774908415844.png" alt="ProductPlan logo" width="28" height="28"> ProductPlan: Universal API

ProductPlan is product management and roadmap software for managing roadmaps, discovery, objectives, launches, and product work alignment.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/productPlan/latest
- **Category:** Productivity / Project Management
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.productplan.com
- **Vendor API docs:** https://productplan.readme.io/reference/overview

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Status](actions/get-status.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/productPlan/actions/get-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (30)

### Backlog Items

| Action | Operation | Description |
| --- | --- | --- |
| [Get Bar](actions/get-bar.md) | read | Retrieves a bar from ProductPlan. |
| [List Child Bars](actions/list-child-bars.md) | read | Lists child bars for a bar in ProductPlan. |
| [List Roadmap Bars](actions/list-roadmap-bars.md) | read | Lists bars for a roadmap in ProductPlan. |
| [List Roadmap Lanes](actions/list-roadmap-lanes.md) | read | Lists lanes for a roadmap in ProductPlan. |

### Checklists

| Action | Operation | Description |
| --- | --- | --- |
| [Get Checklist Section](actions/get-checklist-section.md) | read | Retrieves a checklist section from ProductPlan. |
| [List Checklist Sections](actions/list-checklist-sections.md) | read | Lists checklist sections for a launch in ProductPlan. |

### Comments

| Action | Operation | Description |
| --- | --- | --- |
| [List Bar Comments](actions/list-bar-comments.md) | read | Lists comments for a bar in ProductPlan. |

### Connections

| Action | Operation | Description |
| --- | --- | --- |
| [List Bar Connections](actions/list-bar-connections.md) | read | Lists connections for a bar in ProductPlan. |

### Customers

| Action | Operation | Description |
| --- | --- | --- |
| [List Customers](actions/list-customers.md) | read | Lists customers associated with ProductPlan discovery ideas. |

### Feature Requests

| Action | Operation | Description |
| --- | --- | --- |
| [Get Idea](actions/get-idea.md) | read | Retrieves an idea from ProductPlan. |
| [List Ideas](actions/list-ideas.md) | read | Lists all ideas accessible in ProductPlan. |

### Forms

| Action | Operation | Description |
| --- | --- | --- |
| [Get Idea Form](actions/get-idea-form.md) | read | Retrieves an idea form from ProductPlan. |
| [List Idea Forms](actions/list-idea-forms.md) | read | Lists idea forms in ProductPlan. |

### Key Results

| Action | Operation | Description |
| --- | --- | --- |
| [Get Key Result](actions/get-key-result.md) | read | Retrieves a key result from ProductPlan. |
| [List Key Results](actions/list-key-results.md) | read | Lists key results for an objective in ProductPlan. |

### Labels

| Action | Operation | Description |
| --- | --- | --- |
| [List Tags](actions/list-tags.md) | read | Lists tags associated with ProductPlan discovery ideas. |

### Milestones

| Action | Operation | Description |
| --- | --- | --- |
| [List Roadmap Milestones](actions/list-roadmap-milestones.md) | read | Lists milestones for a roadmap in ProductPlan. |

### Objectives

| Action | Operation | Description |
| --- | --- | --- |
| [Get Objective](actions/get-objective.md) | read | Retrieves an objective from ProductPlan. |
| [List Objectives](actions/list-objectives.md) | read | Lists all objectives accessible in ProductPlan. |

### Opportunities

| Action | Operation | Description |
| --- | --- | --- |
| [Get Opportunity](actions/get-opportunity.md) | read | Retrieves an opportunity from ProductPlan. |
| [List Opportunities](actions/list-opportunities.md) | read | Lists all opportunities accessible in ProductPlan. |

### Projects

| Action | Operation | Description |
| --- | --- | --- |
| [Get Roadmap](actions/get-roadmap.md) | read | Retrieves a roadmap from ProductPlan. |
| [List Roadmaps](actions/list-roadmaps.md) | read | Lists all roadmaps accessible in ProductPlan. |

### Releases

| Action | Operation | Description |
| --- | --- | --- |
| [Get Launch](actions/get-launch.md) | read | Retrieves a launch from ProductPlan. |
| [List Launches](actions/list-launches.md) | read | Lists all launches in ProductPlan. |

### Statuses

| Action | Operation | Description |
| --- | --- | --- |
| [Get Status](actions/get-status.md) | read | Retrieves application status details from ProductPlan. |

### Tasks

| Action | Operation | Description |
| --- | --- | --- |
| [Get Task](actions/get-task.md) | read | Retrieves a task from ProductPlan. |
| [List Tasks](actions/list-tasks.md) | read | Lists tasks for a launch in ProductPlan. |

### Teams

| Action | Operation | Description |
| --- | --- | --- |
| [List Teams](actions/list-teams.md) | read | Lists all teams in ProductPlan. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [List Users](actions/list-users.md) | read | Lists all users in ProductPlan. |

