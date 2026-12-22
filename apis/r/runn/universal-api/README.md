# <img src="https://images.mindcloud.co/apps/icons/images-31_1774902440174.png" alt="Runn logo" width="28" height="28"> Runn: Universal API

Runn is resource and project planning software for managing people, projects, allocations, capacity, time off, and utilization.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/runn/latest
- **Category:** Productivity / Project Management
- **Actions:** 42
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.runn.io
- **Vendor API docs:** https://developer.runn.io/reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current User](actions/get-current-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/runn/actions/get-current-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (42)

### Assignment

| Action | Operation | Description |
| --- | --- | --- |
| [List Assignments](actions/list-assignments.md) | read |  |
| [List Person Assignments](actions/list-person-assignments.md) | read |  |
| [List Project Assignments](actions/list-project-assignments.md) | read |  |

### Client

| Action | Operation | Description |
| --- | --- | --- |
| [Get Client](actions/get-client.md) | read |  |
| [List Clients](actions/list-clients.md) | read |  |

### Holiday

| Action | Operation | Description |
| --- | --- | --- |
| [List Holiday Group Holidays](actions/list-holiday-group-holidays.md) | read |  |

### Holiday Group

| Action | Operation | Description |
| --- | --- | --- |
| [Get Holiday Group](actions/get-holiday-group.md) | read |  |
| [List Holiday Groups](actions/list-holiday-groups.md) | read |  |

### Hour Report

| Action | Operation | Description |
| --- | --- | --- |
| [List Person Hour Report](actions/list-person-hour-report.md) | read |  |
| [List Project Hour Report](actions/list-project-hour-report.md) | read |  |

### Milestone

| Action | Operation | Description |
| --- | --- | --- |
| [List Milestones](actions/list-milestones.md) | read |  |
| [List Project Milestones](actions/list-project-milestones.md) | read |  |

### Person

| Action | Operation | Description |
| --- | --- | --- |
| [Get Person](actions/get-person.md) | read |  |
| [List People](actions/list-people.md) | read |  |
| [List Project People](actions/list-project-people.md) | read |  |
| [List Skill People](actions/list-skill-people.md) | read |  |
| [List Team People](actions/list-team-people.md) | read |  |

### Phase

| Action | Operation | Description |
| --- | --- | --- |
| [List Project Phases](actions/list-project-phases.md) | read |  |

### Project

| Action | Operation | Description |
| --- | --- | --- |
| [Get Project](actions/get-project.md) | read |  |
| [List Client Projects](actions/list-client-projects.md) | read |  |
| [List Person Projects](actions/list-person-projects.md) | read |  |
| [List Projects](actions/list-projects.md) | read |  |

### Project Rate

| Action | Operation | Description |
| --- | --- | --- |
| [List Project Rates](actions/list-project-rates.md) | read |  |

### Project Total

| Action | Operation | Description |
| --- | --- | --- |
| [Get Project Total](actions/get-project-total.md) | read |  |
| [List Project Totals](actions/list-project-totals.md) | read |  |

### Rate Card

| Action | Operation | Description |
| --- | --- | --- |
| [Get Rate Card](actions/get-rate-card.md) | read |  |
| [List Rate Cards](actions/list-rate-cards.md) | read |  |

### Role

| Action | Operation | Description |
| --- | --- | --- |
| [Get Role](actions/get-role.md) | read |  |
| [List Roles](actions/list-roles.md) | read |  |

### Skill

| Action | Operation | Description |
| --- | --- | --- |
| [Get Skill](actions/get-skill.md) | read |  |
| [List Person Skills](actions/list-person-skills.md) | read |  |
| [List Skills](actions/list-skills.md) | read |  |

### Team

| Action | Operation | Description |
| --- | --- | --- |
| [Get Person Current Team](actions/get-person-current-team.md) | read |  |
| [Get Team](actions/get-team.md) | read |  |
| [List Teams](actions/list-teams.md) | read |  |

### Time Off

| Action | Operation | Description |
| --- | --- | --- |
| [List Person Holiday Time Off](actions/list-person-holiday-time-off.md) | read |  |
| [List Person Leave Time Off](actions/list-person-leave-time-off.md) | read |  |
| [List Person Rostered Off Time Off](actions/list-person-rostered-off-time-off.md) | read |  |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User](actions/get-current-user.md) | read |  |
| [Get User](actions/get-user.md) | read |  |
| [List Users](actions/list-users.md) | read |  |

### Workstream

| Action | Operation | Description |
| --- | --- | --- |
| [List Project Workstreams](actions/list-project-workstreams.md) | read |  |

