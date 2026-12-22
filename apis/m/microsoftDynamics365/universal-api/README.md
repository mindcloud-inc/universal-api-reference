# <img src="https://images.mindcloud.co/apps/icons/image-2846-vectorized_1782232770557.png" alt="Microsoft Dynamics 365 logo" width="28" height="28"> Microsoft Dynamics 365: Universal API

Microsoft Dynamics 365 through the MindCloud Universal API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/microsoftDynamics365/latest
- **Category:** Commerce / ERP
- **Actions:** 36
- **OpenAPI specification:** [openapi.json](openapi.json)

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Accounts](actions/get-accounts.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/microsoftDynamics365/actions/get-accounts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (36)

### Companies

| Action | Operation | Description |
| --- | --- | --- |
| [Get Accounts](actions/get-accounts.md) | read |  |

### Contacts

| Action | Operation | Description |
| --- | --- | --- |
| [Create Account](actions/create-account.md) | create |  |
| [Create Contact](actions/create-contact.md) | create |  |
| [Get Contact By Id](actions/get-contact-by-id.md) | read |  |
| [Get Contacts](actions/get-contacts.md) | read |  |
| [Get System Users](actions/get-system-users.md) | read |  |
| [Patch Accounts](actions/patch-accounts.md) | create |  |
| [Patch Contact](actions/patch-contact.md) | create |  |
| [Patch Custom Table Field](actions/patch-custom-table-field.md) | create |  |

### Customers

| Action | Operation | Description |
| --- | --- | --- |
| [Create Customer](actions/create-customer.md) | create |  |

### Other

| Action | Operation | Description |
| --- | --- | --- |
| [Create Custom Entity](actions/create-custom-entity.md) | create |  |
| [Create Customer Postal Address](actions/create-customer-postal-address.md) | create |  |
| [Create Distinct Product](actions/create-distinct-product.md) | create |  |
| [Create ProductsV2 Entity](actions/create-products-v2-entity.md) | create |  |
| [Create Project](actions/create-project.md) | create |  |
| [Create Project Contract](actions/create-project-contract.md) | create |  |
| [Create Project Sales Item Requirement](actions/create-project-sales-item-requirement.md) | create |  |
| [Create Sellable Released Product](actions/create-sellable-released-product.md) | create |  |
| [Create WBS Activity Estimate](actions/create-wbs-activity-estimate.md) | create |  |
| [Create WBS Draft Entity](actions/create-wbs-draft-entity.md) | create |  |
| [Get All Available Entities](actions/get-all-available-entities.md) | read |  |
| [Get Custom APIs](actions/get-custom-ap-is.md) | read |  |
| [Get Custom Table](actions/get-custom-table.md) | read |  |
| [Get Custom Table Entry By Id](actions/get-custom-table-entry-by-id.md) | read |  |
| [Get Customers](actions/get-customers.md) | read |  |
| [Get Distinct Products](actions/get-distinct-products.md) | read |  |
| [Get Logistics Postal Address BI Entities](actions/get-logistics-postal-address-bi-entities.md) | read |  |
| [Get ProductsV2](actions/get-products-v2.md) | read |  |
| [Get Project Contracts](actions/get-project-contracts.md) | read |  |
| [Get Projects](actions/get-projects.md) | read |  |
| [Get Released Products V2](actions/get-released-products-v2.md) | read |  |
| [Get Sellable Released Products](actions/get-sellable-released-products.md) | read |  |
| [Get Trv Exp Mobile Activities](actions/get-trv-exp-mobile-activities.md) | read |  |
| [Get Workers](actions/get-workers.md) | read |  |
| [Patch Custom Table](actions/patch-custom-table.md) | update |  |
| [Search Entity Definition](actions/search-entity-definition.md) | read |  |

