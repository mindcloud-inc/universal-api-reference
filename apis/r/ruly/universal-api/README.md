# <img src="https://images.mindcloud.co/apps/icons/idqh-rbyu-qg-logos_1777308828784.jpeg" alt="Ruly logo" width="28" height="28"> Ruly: Universal API

Ruly: Build apps, automate workflows, and manage data

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/ruly/latest
- **Category:** IT Operations / Database
- **Actions:** 9
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://rulyapp.com/
- **Vendor API docs:** https://rulyapp.com/quick-tips-using-ruly-api-in-postman-video/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Employees](actions/list-employees.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ruly/actions/list-employees/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (9)

### Employees

| Action | Operation | Description |
| --- | --- | --- |
| [Create Employee Record](actions/create-employee-record.md) | create |  |
| [Delete Employee Record](actions/delete-employee-record.md) | delete |  |
| [Get Employee](actions/get-employee.md) | read |  |
| [Get Employee Records with Specific Fields](actions/get-employee-records-with-specific-fields.md) | read |  |
| [Get Filtered Employee Records](actions/get-filtered-employee-records.md) | read |  |
| [Get Linked Records from Employee](actions/get-linked-records-from-employee.md) | read |  |
| [List Employees](actions/list-employees.md) | read |  |
| [List Employees Sorted by Last Name](actions/list-employees-sorted-by-last-name.md) | read |  |
| [Update Employee City](actions/update-employee-city.md) | update |  |

