# <img src="https://images.mindcloud.co/apps/icons/ukg-pro-icon_1782394587940.jpg" alt="UKG Pro logo" width="28" height="28"> UKG Pro: Universal API

UKG Pro through the MindCloud Universal API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/ukgPro/latest
- **Category:** Human Resources / HRIS
- **Actions:** 13
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.ukg.com/
- **Vendor API docs:** https://developer.ukg.com/hcm/reference/welcome-to-the-pro-developer-hub

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Platform Configuration Fields](actions/get-platform-configuration-fields.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ukgPro/actions/get-platform-configuration-fields/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (13)

### Companies

| Action | Operation | Description |
| --- | --- | --- |
| [Get Platform Configuration Fields](actions/get-platform-configuration-fields.md) | read |  |

### Employees

| Action | Operation | Description |
| --- | --- | --- |
| [Get All Org Levels](actions/get-all-org-levels.md) | read |  |
| [Get Employee Changes](actions/get-employee-changes.md) | read |  |
| [Get Employee Demographic Details](actions/get-employee-demographic-details.md) | read |  |
| [Get Employment Details](actions/get-employment-details.md) | read |  |
| [Get Person Details](actions/get-person-details.md) | read |  |
| [Retrieve All Job Configurations](actions/retrieve-all-job-configurations.md) | read |  |
| [Retrieve All Locations Configurations](actions/retrieve-all-locations-configurations.md) | read |  |

### Other

| Action | Operation | Description |
| --- | --- | --- |
| [Get All Employee Job History Details](actions/get-all-employee-job-history-details.md) | read |  |
| [Get Earnings History Base Elements](actions/get-earnings-history-base-elements.md) | read | Payroll earnings history base elements for one pay date (page / per_Page). |
| [Get Employee Employment Details](actions/get-employee-employment-details.md) | read |  |
| [Get Employee Multiple Phone Numbers](actions/get-employee-multiple-phone-numbers.md) | read |  |
| [Get User Defined Fields](actions/get-user-defined-fields.md) | read |  |

