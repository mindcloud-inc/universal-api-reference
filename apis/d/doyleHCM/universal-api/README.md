# Doyle HCM: Universal API

Doyle HCM provides payroll and HR services for U.S. employers through white-label employer and employee payroll portals backed by Worklio.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/doyleHCM/latest
- **Category:** Human Resources / HRIS
- **Actions:** 20
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://doylehcm.com
- **Vendor API docs:** https://apidocs.worklio.com/docs/how-to-get-api-access

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get current user](actions/get-current-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/doyleHCM/actions/get-current-user/run" \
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
| [Get company](actions/get-company.md) | read | Retrieves a company from Doyle HCM by ID. |
| [Get company KYC status](actions/get-company-kyc-status.md) | read |  |
| [List companies](actions/list-companies.md) | read | Retrieves visible companies from Doyle HCM. |

### Dashboards

| Action | Operation | Description |
| --- | --- | --- |
| [Get company dashboard](actions/get-company-dashboard.md) | read | Retrieves a company dashboard definition from Doyle HCM. |
| [Get dashboard](actions/get-dashboard.md) | read | Retrieves the current admin dashboard definition from Doyle HCM. |

### Departments

| Action | Operation | Description |
| --- | --- | --- |
| [Create company department](actions/create-company-department.md) | create | Creates a company department in Doyle HCM. |
| [Get company department](actions/get-company-department.md) | read | Retrieves a company department from Doyle HCM. |
| [List company departments](actions/list-company-departments.md) | read | Retrieves company departments from Doyle HCM. |
| [Update company department](actions/update-company-department.md) | update | Updates a company department in Doyle HCM. |

### Documents

| Action | Operation | Description |
| --- | --- | --- |
| [Get company KYC document type](actions/get-company-kyc-document-type.md) | read | Retrieves a company KYC document type from Doyle HCM. |
| [List company KYC document types](actions/list-company-kyc-document-types.md) | read | Retrieves company KYC document types from Doyle HCM. |

### Locations

| Action | Operation | Description |
| --- | --- | --- |
| [Get company work location](actions/get-company-work-location.md) | read | Retrieves a company work location from Doyle HCM. |
| [List company work locations](actions/list-company-work-locations.md) | read | Retrieves company work locations from Doyle HCM. |

### Policies

| Action | Operation | Description |
| --- | --- | --- |
| [Get company access policy](actions/get-company-access-policy.md) | read | Retrieves the company access policy from Doyle HCM. |
| [Set company access policy](actions/set-company-access-policy.md) | update | Updates the company access policy in Doyle HCM. |

### Positions

| Action | Operation | Description |
| --- | --- | --- |
| [Create company position](actions/create-company-position.md) | create | Creates a company position in Doyle HCM. |
| [List company positions](actions/list-company-positions.md) | read | Retrieves company positions from Doyle HCM. |
| [Update company position](actions/update-company-position.md) | update | Updates a company position in Doyle HCM. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Get current user](actions/get-current-user.md) | read | Retrieves the current user profile from Doyle HCM. |
| [List company signatories](actions/list-company-signatories.md) | read | Retrieves company signatories from Doyle HCM. |

