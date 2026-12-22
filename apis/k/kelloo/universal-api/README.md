# <img src="https://images.mindcloud.co/apps/icons/kelloo_1775564834929.png" alt="Kelloo logo" width="28" height="28"> Kelloo: Universal API

Kelloo is resource planning and project portfolio management software for planning projects, resources, teams, scenarios, sprints, and work items.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/kelloo/latest
- **Category:** Productivity / Project Management
- **Actions:** 19
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.kelloo.com
- **Vendor API docs:** https://documenter.getpostman.com/view/14463756/UzBgtpF8

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Application Configuration](actions/get-application-configuration.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/kelloo/actions/get-application-configuration/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (19)

### Application Configuration

| Action | Operation | Description |
| --- | --- | --- |
| [Get Application Configuration](actions/get-application-configuration.md) | read | Retrieves application configuration details from Kelloo. |

### Other

| Action | Operation | Description |
| --- | --- | --- |
| [Get All Products](actions/get-all-products.md) | read | Retrieves all product records from Kelloo. |
| [Get All Projects](actions/get-all-projects.md) | read | Retrieves all project records from Kelloo. |
| [Get All Resources](actions/get-all-resources.md) | read | Retrieves all resource records from Kelloo. |
| [Get All Roles](actions/get-all-roles.md) | read | Retrieves all role records from Kelloo. |
| [Get All Scenario Projects](actions/get-all-scenario-projects.md) | read | Retrieves all scenario projects from Kelloo. |
| [Get All Scenarios](actions/get-all-scenarios.md) | read | Retrieves all scenario records from Kelloo. |
| [Get All Teams](actions/get-all-teams.md) | read | Retrieves all team records from Kelloo. |
| [Get Product](actions/get-product.md) | read | Retrieves a product record from Kelloo. |
| [Get Project](actions/get-project.md) | read | Retrieves a project record from Kelloo. |
| [Get Project Lookup Values](actions/get-project-lookup-values.md) | read | Retrieves values for a Kelloo project lookup. |
| [Get Project Lookups](actions/get-project-lookups.md) | read | Retrieves project lookup definitions from Kelloo. |
| [Get Resource](actions/get-resource.md) | read | Retrieves a resource record from Kelloo. |
| [Get Role](actions/get-role.md) | read | Retrieves a role record from Kelloo. |
| [Get Scenario](actions/get-scenario.md) | read | Retrieves a scenario record from Kelloo. |
| [Get Team](actions/get-team.md) | read | Retrieves a team record from Kelloo. |
| [Get Work Item](actions/get-work-item.md) | read | Retrieves a work item from Kelloo. |
| [Get Work Item Segments](actions/get-work-item-segments.md) | read | Retrieves work item segments from Kelloo. |
| [Get Work Items](actions/get-work-items.md) | read | Retrieves work items from Kelloo. |

