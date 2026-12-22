# <img src="https://images.mindcloud.co/apps/icons/easy-content_1774985268794.png" alt="EasyContent logo" width="28" height="28"> EasyContent: Universal API

Content API for EasyContent.io

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/easyContent/latest
- **Category:** Website & App Building / CMS
- **Actions:** 20
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://easycontent.io
- **Vendor API docs:** https://easycontent.io/content-api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Check API Key](actions/check-api-key.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/easyContent/actions/check-api-key/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (20)

### Api Key

| Action | Operation | Description |
| --- | --- | --- |
| [Check API Key](actions/check-api-key.md) | read | Checks an EasyContent API key and returns its project. |
| [Check Zapier Auth](actions/check-zapier-auth.md) | read | Checks an EasyContent Zapier API key and returns its account. |

### Brief

| Action | Operation | Description |
| --- | --- | --- |
| [Get Brief](actions/get-brief.md) | read | Retrieves a brief from EasyContent by ID. |
| [List Briefs](actions/list-briefs.md) | read | Retrieves briefs from the connected EasyContent project. |

### Category

| Action | Operation | Description |
| --- | --- | --- |
| [Get Category](actions/get-category.md) | read | Retrieves a category from EasyContent by ID. |
| [List Categories](actions/list-categories.md) | read | Retrieves categories from the connected EasyContent project. |
| [List Project Categories](actions/list-project-categories.md) | read | Retrieves categories from a selected EasyContent project. |

### Content Item

| Action | Operation | Description |
| --- | --- | --- |
| [Change Content Item Assignees And Due Dates](actions/change-content-item-assignees-and-due-dates.md) | update | Updates assignees or due dates for an EasyContent item. |
| [Change Content Item Status](actions/change-content-item-status.md) | update | Updates a content item's workflow status in EasyContent. |
| [Create Item](actions/create-item.md) | create | Creates a new content item in EasyContent. |
| [Get Content Item](actions/get-content-item.md) | read | Retrieves a content item from EasyContent by ID. |
| [List Content Items](actions/list-content-items.md) | read | Retrieves content items from the connected EasyContent project. |
| [List Project Content Items](actions/list-project-content-items.md) | read | Retrieves content items from a selected EasyContent project. |
| [List Template Content Items](actions/list-template-content-items.md) | read | Retrieves EasyContent items that use a specific template. |

### Project

| Action | Operation | Description |
| --- | --- | --- |
| [List Projects](actions/list-projects.md) | read | Retrieves projects available to the connected EasyContent account. |

### Template

| Action | Operation | Description |
| --- | --- | --- |
| [Get Template](actions/get-template.md) | read | Retrieves a template structure from EasyContent by ID. |
| [List Project Templates](actions/list-project-templates.md) | read | Retrieves templates from a selected EasyContent project. |
| [List Templates](actions/list-templates.md) | read | Retrieves active templates from the connected EasyContent project. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [List Status Users](actions/list-status-users.md) | read | Retrieves users assignable to a selected EasyContent workflow status. |

### Workflow Status

| Action | Operation | Description |
| --- | --- | --- |
| [List Workflow Statuses](actions/list-workflow-statuses.md) | read | Retrieves workflow statuses from a selected EasyContent project. |

