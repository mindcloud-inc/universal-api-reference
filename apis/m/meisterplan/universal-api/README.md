# <img src="https://images.mindcloud.co/apps/icons/meisterplan_1774469654432.png" alt="Meisterplan logo" width="28" height="28"> Meisterplan: Universal API

Coordinate people across teams and initiatives

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/meisterplan/latest
- **Category:** Productivity / Project Management
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://meisterplan.com
- **Vendor API docs:** https://api.us.meisterplan.com/docs/api.html

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Scenarios](actions/list-scenarios.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/meisterplan/actions/list-scenarios/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (40)

### Calendar

| Action | Operation | Description |
| --- | --- | --- |
| [List Calendars](actions/list-calendars.md) | read | Retrieves a list of calendars from Meisterplan. |

### Milestones

| Action | Operation | Description |
| --- | --- | --- |
| [Create Milestone](actions/create-milestone.md) | create | Creates a new milestone in Meisterplan. |
| [Get Milestone](actions/get-milestone.md) | read | Retrieves a milestone from Meisterplan. |
| [List Milestones](actions/list-milestones.md) | read | Retrieves a list of milestones from Meisterplan. |

### Other

| Action | Operation | Description |
| --- | --- | --- |
| [Create Or Update Allocation](actions/create-or-update-allocation.md) | create | Creates or updates project allocations in Meisterplan. |
| [Delete Allocation](actions/delete-allocation.md) | delete | Deletes an existing project allocation from Meisterplan. |
| [Delete Milestone](actions/delete-milestone.md) | delete | Deletes an existing milestone from Meisterplan. |
| [Get Allocation](actions/get-allocation.md) | read | Retrieves a project allocation from Meisterplan. |
| [List Allocations](actions/list-allocations.md) | read | Retrieves a list of project allocations from Meisterplan. |
| [Update Allocation](actions/update-allocation.md) | update | Updates an existing project allocation in Meisterplan. |
| [Update Milestone](actions/update-milestone.md) | update | Updates an existing milestone in Meisterplan. |

### Portfolio

| Action | Operation | Description |
| --- | --- | --- |
| [List Portfolios](actions/list-portfolios.md) | read | Retrieves a list of portfolios from Meisterplan. |

### Programs

| Action | Operation | Description |
| --- | --- | --- |
| [Create Program](actions/create-program.md) | create | Creates a new program in Meisterplan. |
| [Delete Program](actions/delete-program.md) | delete | Deletes an existing program from Meisterplan. |
| [Get Program](actions/get-program.md) | read | Retrieves a program from Meisterplan. |
| [List Programs](actions/list-programs.md) | read | Retrieves a list of programs from Meisterplan. |
| [Update Program](actions/update-program.md) | update | Updates an existing program in Meisterplan. |

### Projects

| Action | Operation | Description |
| --- | --- | --- |
| [Create Project](actions/create-project.md) | create | Creates a new project in Meisterplan. |
| [Delete Project](actions/delete-project.md) | delete | Deletes an existing project from Meisterplan. |
| [Get Project](actions/get-project.md) | read | Retrieves a project from Meisterplan. |
| [List Projects](actions/list-projects.md) | read | Retrieves a list of projects from Meisterplan. |
| [Update Project](actions/update-project.md) | update | Updates an existing project in Meisterplan. |

### Resource

| Action | Operation | Description |
| --- | --- | --- |
| [Create Resource](actions/create-resource.md) | create | Creates a new resource in Meisterplan. |
| [Delete Resource](actions/delete-resource.md) | delete | Deletes an existing resource from Meisterplan. |
| [Find Or Create Resources](actions/find-or-create-resources.md) | create | Finds resources in Meisterplan, or creates them if needed. |
| [Get Resource](actions/get-resource.md) | read | Retrieves a resource from Meisterplan. |
| [List Resources](actions/list-resources.md) | read | Retrieves a list of resources from Meisterplan. |
| [Update Resource](actions/update-resource.md) | update | Updates an existing resource in Meisterplan. |

### Role

| Action | Operation | Description |
| --- | --- | --- |
| [Create Role](actions/create-role.md) | create | Creates a new role in Meisterplan. |
| [Delete Role](actions/delete-role.md) | delete | Deletes an existing role from Meisterplan. |
| [Get Role](actions/get-role.md) | read | Retrieves a role from Meisterplan. |
| [List Roles](actions/list-roles.md) | read | Retrieves a list of roles from Meisterplan. |
| [Update Role](actions/update-role.md) | update | Updates an existing role in Meisterplan. |

### Scenario

| Action | Operation | Description |
| --- | --- | --- |
| [Get Scenario](actions/get-scenario.md) | read | Retrieves a scenario from Meisterplan. |
| [List Scenarios](actions/list-scenarios.md) | read | Retrieves a list of scenarios from Meisterplan. |

### Team

| Action | Operation | Description |
| --- | --- | --- |
| [Create Team](actions/create-team.md) | create | Creates a new team in Meisterplan. |
| [Delete Team](actions/delete-team.md) | delete | Deletes an existing team from Meisterplan. |
| [Get Team](actions/get-team.md) | read | Retrieves a team from Meisterplan. |
| [List Teams](actions/list-teams.md) | read | Retrieves a list of teams from Meisterplan. |
| [Update Team](actions/update-team.md) | update | Updates an existing team in Meisterplan. |

