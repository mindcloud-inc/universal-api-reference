# <img src="https://images.mindcloud.co/apps/icons/microsoft-dynamics365sales_1792675584525.png" alt="Microsoft Dynamics 365 Sales logo" width="28" height="28"> Microsoft Dynamics 365 Sales: Universal API

Manage leads, opportunities, accounts, contacts, and sales records in Microsoft Dynamics 365 Sales.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/microsoftDynamics365Sales/latest
- **Category:** Sales & CRM / CRM
- **Actions:** 28
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.microsoft.com/en-us/dynamics-365/products/sales
- **Vendor API docs:** https://learn.microsoft.com/en-us/dynamics365/sales/developer/developer-guide

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current User](actions/get-current-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/microsoftDynamics365Sales/actions/get-current-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (28)

### Accounts

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account](actions/get-account.md) | read |  |
| [List Accounts](actions/list-accounts.md) | read |  |
| [Update Account](actions/update-account.md) | update |  |

### Contacts

| Action | Operation | Description |
| --- | --- | --- |
| [Get Contact](actions/get-contact.md) | read |  |
| [List Contacts](actions/list-contacts.md) | read |  |
| [Update Contact](actions/update-contact.md) | update |  |

### Custom Records

| Action | Operation | Description |
| --- | --- | --- |
| [Get Custom Record](actions/get-custom-record.md) | read |  |
| [List Custom Records](actions/list-custom-records.md) | read |  |
| [Update Custom Record](actions/update-custom-record.md) | update |  |

### Leads

| Action | Operation | Description |
| --- | --- | --- |
| [Get Lead](actions/get-lead.md) | read |  |
| [List Leads](actions/list-leads.md) | read |  |
| [Update Lead](actions/update-lead.md) | update |  |

### Opportunities

| Action | Operation | Description |
| --- | --- | --- |
| [Create Opportunity](actions/create-opportunity.md) | create |  |
| [Get Opportunity](actions/get-opportunity.md) | read |  |
| [List Opportunities](actions/list-opportunities.md) | read |  |
| [Update Opportunity](actions/update-opportunity.md) | update |  |

### Other

| Action | Operation | Description |
| --- | --- | --- |
| [Create Account](actions/create-account.md) | create |  |
| [Create Competitor](actions/create-competitor.md) | create |  |
| [Create Contact](actions/create-contact.md) | create |  |
| [Create Property](actions/create-property.md) | create |  |
| [Create Property Contact](actions/create-property-contact.md) | create |  |
| [Lose Opportunity](actions/lose-opportunity.md) | update |  |
| [Win Opportunity](actions/win-opportunity.md) | update |  |

### Table Definitions

| Action | Operation | Description |
| --- | --- | --- |
| [Get Table Definition](actions/get-table-definition.md) | read |  |
| [List Table Columns](actions/list-table-columns.md) | read |  |
| [List Tables](actions/list-tables.md) | read |  |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User](actions/get-current-user.md) | read |  |
| [List Users](actions/list-users.md) | read |  |

