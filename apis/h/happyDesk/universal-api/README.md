# <img src="https://images.mindcloud.co/apps/icons/fav_1777490137096.png" alt="HappyDesk logo" width="28" height="28"> HappyDesk: Universal API

HappyDesk is a helpdesk and ticketing platform for customer and employee support, with omnichannel requests, automation, a knowledge base, and a customer portal.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/happyDesk/latest
- **Category:** Support / Ticketing
- **Actions:** 20
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://happydesk.ru/
- **Vendor API docs:** https://staffy.happydesk.ru/api-docs/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Company Settings](actions/get-company-settings.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/happyDesk/actions/get-company-settings/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (20)

### Companies

| Action | Operation | Description |
| --- | --- | --- |
| [Get Company Settings](actions/get-company-settings.md) | read |  |

### Current User

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User](actions/get-current-user.md) | read |  |

### Issue

| Action | Operation | Description |
| --- | --- | --- |
| [Get Issues](actions/get-issues.md) | read |  |

### Issue Category Tree

| Action | Operation | Description |
| --- | --- | --- |
| [Get Nested Issue Categories](actions/get-nested-issue-categories.md) | read |  |

### Issue Channel

| Action | Operation | Description |
| --- | --- | --- |
| [Get Issue Channels](actions/get-issue-channels.md) | read |  |

### Issue Priority

| Action | Operation | Description |
| --- | --- | --- |
| [Get Issue Priorities](actions/get-issue-priorities.md) | read |  |

### Issue Status

| Action | Operation | Description |
| --- | --- | --- |
| [Get Issue Statuses](actions/get-issue-statuses.md) | read |  |

### Issue Template

| Action | Operation | Description |
| --- | --- | --- |
| [Get Issue Templates](actions/get-issue-templates.md) | read |  |

### Issue Type

| Action | Operation | Description |
| --- | --- | --- |
| [Get Issue Types](actions/get-issue-types.md) | read |  |

### Knowledge Category

| Action | Operation | Description |
| --- | --- | --- |
| [Get All Knowledge Categories](actions/get-all-knowledge-categories.md) | read |  |
| [Get Knowledge Categories](actions/get-knowledge-categories.md) | read |  |

### Knowledge Instruction

| Action | Operation | Description |
| --- | --- | --- |
| [Get All Knowledge Instructions](actions/get-all-knowledge-instructions.md) | read |  |
| [Get Knowledge Instructions](actions/get-knowledge-instructions.md) | read |  |

### Knowledge Section

| Action | Operation | Description |
| --- | --- | --- |
| [Get All Knowledge Sections](actions/get-all-knowledge-sections.md) | read |  |
| [Get Knowledge Sections](actions/get-knowledge-sections.md) | read |  |

### Schedule

| Action | Operation | Description |
| --- | --- | --- |
| [Get Schedules](actions/get-schedules.md) | read |  |

### System Environment

| Action | Operation | Description |
| --- | --- | --- |
| [Get System Environments](actions/get-system-environments.md) | read |  |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get Users](actions/get-users.md) | read |  |

### User Company

| Action | Operation | Description |
| --- | --- | --- |
| [Get User Company](actions/get-user-company.md) | read |  |

### User Group

| Action | Operation | Description |
| --- | --- | --- |
| [Get User Groups](actions/get-user-groups.md) | read |  |

