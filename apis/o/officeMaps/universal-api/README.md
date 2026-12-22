# <img src="https://images.mindcloud.co/apps/icons/office-maps_1775761317655.png" alt="OfficeMaps logo" width="28" height="28"> OfficeMaps: Universal API

OfficeMaps is workspace management software for interactive office maps, visual staff directories, hot desk booking, car space booking, and meeting room booking.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/officeMaps/latest
- **Category:** Human Resources / HRIS
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://officemaps.io
- **Vendor API docs:** https://api.officemaps.io/docs/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Departments](actions/get-departments.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/officeMaps/actions/get-departments/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Department

| Action | Operation | Description |
| --- | --- | --- |
| [Add Department Administrator](actions/add-department-administrator.md) | update | Adds an administrator to a department in OfficeMaps. |
| [Add Department Manager](actions/add-department-manager.md) | update | Adds a manager to a department in OfficeMaps. |
| [Add Department Member](actions/add-department-member.md) | update | Adds a member to a department in OfficeMaps. |
| [Bulk Add Department Administrators](actions/bulk-add-department-administrators.md) | update | Adds multiple administrators to a department in OfficeMaps. |
| [Bulk Add Department Managers](actions/bulk-add-department-managers.md) | update | Adds multiple managers to a department in OfficeMaps. |
| [Bulk Add Department Members](actions/bulk-add-department-members.md) | update | Adds multiple members to a department in OfficeMaps. |
| [Bulk Remove Department Administrators](actions/bulk-remove-department-administrators.md) | update | Removes multiple administrators from a department in OfficeMaps. |
| [Bulk Remove Department Managers](actions/bulk-remove-department-managers.md) | update | Removes multiple managers from a department in OfficeMaps. |
| [Bulk Remove Department Members](actions/bulk-remove-department-members.md) | update | Removes multiple members from a department in OfficeMaps. |
| [Get Department Details](actions/get-department-details.md) | read | Retrieves department details from OfficeMaps. |
| [Get Department Tree List](actions/get-department-tree-list.md) | read | Retrieves the full department tree from OfficeMaps. |
| [Get Department Tree List By Id](actions/get-department-tree-list-by-id.md) | read | Retrieves a department tree from OfficeMaps by department ID. |
| [Get Departments](actions/get-departments.md) | read | Retrieves departments from OfficeMaps with membership data. |
| [Remove Department Administrator](actions/remove-department-administrator.md) | update | Removes an administrator from a department in OfficeMaps. |
| [Remove Department Manager](actions/remove-department-manager.md) | update | Removes a manager from a department in OfficeMaps. |
| [Remove Department Member](actions/remove-department-member.md) | update | Removes a member from a department in OfficeMaps. |

### Employee

| Action | Operation | Description |
| --- | --- | --- |
| [Create Person](actions/create-person.md) | create | Creates a new person in OfficeMaps. |
| [Delete Person](actions/delete-person.md) | delete | Deletes an existing person from OfficeMaps. |
| [Get Department Administrators](actions/get-department-administrators.md) | read | Retrieves administrators in an OfficeMaps department. |
| [Get Department Managers](actions/get-department-managers.md) | read | Retrieves managers in an OfficeMaps department. |
| [Get Department Members](actions/get-department-members.md) | read | Retrieves members in an OfficeMaps department. |
| [Get Person](actions/get-person.md) | read | Retrieves a person from OfficeMaps by ID. |
| [Search Persons](actions/search-persons.md) | read | Finds people in OfficeMaps by search filters. |
| [Update Person](actions/update-person.md) | update | Updates an existing person in OfficeMaps. |

