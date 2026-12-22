# <img src="https://images.mindcloud.co/apps/icons/captura-de-tela-2026-04-24-as-13_1777046766876.png" alt="Status Hero logo" width="28" height="28"> Status Hero: Universal API

Connect to Status Hero to retrieve team members, reports, check-ins, tags, comments, reactions, and manage absences or status activities.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/statusHero/latest
- **Actions:** 16
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://statushero.com
- **Vendor API docs:** https://api.statushero.com

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List members](actions/list-members.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/statusHero/actions/list-members/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (16)

### Comment

| Action | Operation | Description |
| --- | --- | --- |
| [Get comment](actions/get-comment.md) | read |  |

### Member

| Action | Operation | Description |
| --- | --- | --- |
| [Get member](actions/get-member.md) | read |  |
| [List members](actions/list-members.md) | read |  |

### Member Absence

| Action | Operation | Description |
| --- | --- | --- |
| [Add member absence](actions/add-member-absence.md) | create |  |
| [Remove member absence](actions/remove-member-absence.md) | delete |  |

### Reaction

| Action | Operation | Description |
| --- | --- | --- |
| [Get reaction](actions/get-reaction.md) | read |  |

### Report

| Action | Operation | Description |
| --- | --- | --- |
| [Get report](actions/get-report.md) | read |  |
| [List reports](actions/list-reports.md) | read |  |

### Status

| Action | Operation | Description |
| --- | --- | --- |
| [Get status](actions/get-status.md) | read |  |
| [List statuses](actions/list-statuses.md) | read |  |
| [List statuses by tag](actions/list-statuses-by-tag.md) | read |  |

### Status Activity

| Action | Operation | Description |
| --- | --- | --- |
| [Add status activity](actions/add-status-activity.md) | create |  |
| [Get status activity](actions/get-status-activity.md) | read |  |

### Tag

| Action | Operation | Description |
| --- | --- | --- |
| [List tags](actions/list-tags.md) | read |  |

### Team Absence

| Action | Operation | Description |
| --- | --- | --- |
| [Add team absence](actions/add-team-absence.md) | create |  |
| [Remove team absence](actions/remove-team-absence.md) | delete |  |

