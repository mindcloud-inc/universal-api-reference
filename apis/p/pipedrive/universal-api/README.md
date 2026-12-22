# <img src="https://images.mindcloud.co/apps/icons/pipedrive_1772738753904.png" alt="Pipedrive logo" width="28" height="28"> Pipedrive: Universal API

Manage deals, activities, contacts, and sales pipelines

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/pipedrive/latest
- **Category:** Sales & CRM / CRM
- **Actions:** 39
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.pipedrive.com
- **Vendor API docs:** https://developers.pipedrive.com/docs/api/v1

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get User](actions/get-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pipedrive/actions/get-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": 1
  }
}'
```

## Actions (39)

### Activity

| Action | Operation | Description |
| --- | --- | --- |
| [Add Activity](actions/add-activity.md) | create | Creates a new activity in Pipedrive. |
| [Delete Activity](actions/delete-activity.md) | delete | Deletes an existing activity from Pipedrive. |
| [Get Activities](actions/get-activities.md) | read | Retrieves activities from Pipedrive. |
| [Update Activity](actions/update-activity.md) | update | Updates an existing activity in Pipedrive. |

### Custom Fields Of A Deal

| Action | Operation | Description |
| --- | --- | --- |
| [Get All Deal Fields](actions/get-all-deal-fields.md) | read | Retrieves deal fields from Pipedrive. |

### Custom Fields Of A Person

| Action | Operation | Description |
| --- | --- | --- |
| [Get All Person Fields](actions/get-all-person-fields.md) | read |  |

### Custom Fields Of A Product

| Action | Operation | Description |
| --- | --- | --- |
| [Get All Product Fields](actions/get-all-deal-fields-copy.md) | read | Retrieves product fields from Pipedrive. |

### Custom Fields Of An Organization

| Action | Operation | Description |
| --- | --- | --- |
| [Get All Organization Fields](actions/get-all-organization-fields.md) | read |  |

### Deal

| Action | Operation | Description |
| --- | --- | --- |
| [Add Deal](actions/add-deal.md) | create | Creates a new deal in Pipedrive. |
| [Convert Deal To Lead](actions/convert-deal-to-lead.md) | update | Converts a deal to a lead in Pipedrive. |
| [Convert Lead To Deal](actions/convert-lead-to-deal.md) | create | Converts a lead to a deal in Pipedrive. |
| [Delete Deal](actions/delete-deal.md) | delete | Deletes an existing deal from Pipedrive. |
| [Get Deal](actions/get-deal.md) | read | Retrieves a deal from Pipedrive. |
| [Get Deal Stage](actions/get-deal-stage.md) | read | Retrieves a deal from Pipedrive. |
| [Get Deals Summary](actions/get-deals-summary.md) | read | Retrieves deal summary metrics from Pipedrive. |
| [List Deals](actions/list-deals.md) | read | Retrieves deals from Pipedrive. |
| [Search Deals](actions/search-deals.md) | read | Finds deals in Pipedrive by search term. |
| [Update Deal](actions/update-deal.md) | update | Updates an existing deal in Pipedrive. |

### Lead

| Action | Operation | Description |
| --- | --- | --- |
| [Add Lead](actions/add-lead.md) | create | Creates a new lead in Pipedrive. |
| [Get Leads](actions/get-leads.md) | read | Retrieves leads from Pipedrive. |
| [Search Leads](actions/search-leads.md) | read | Finds leads in Pipedrive by search term. |

### Organization

| Action | Operation | Description |
| --- | --- | --- |
| [Add Organization](actions/add-organization.md) | create | Creates a new organization in Pipedrive. |
| [Get Organization](actions/get-organization.md) | read | Retrieves an organization from Pipedrive. |
| [Get Organizations](actions/get-organizations.md) | read | Retrieves organizations from Pipedrive. |
| [Search Organizations](actions/search-organization.md) | read | Finds organizations in Pipedrive by search term. |
| [Update Organization](actions/update-organization.md) | update | Updates an existing organization in Pipedrive. |

### Person

| Action | Operation | Description |
| --- | --- | --- |
| [Add Person](actions/add-person.md) | create | Creates a new person in Pipedrive. |
| [Find User](actions/find-user.md) | read | Find Pipedrive users by their name or email address. |
| [Get Person](actions/get-person.md) | read | Retrieves a person from Pipedrive. |
| [Get Persons](actions/get-persons.md) | read | Retrieves person records from Pipedrive |
| [Get User](actions/get-user.md) | read | Retrieves a person from Pipedrive. |
| [Search Persons](actions/search-persons.md) | read | Finds people in Pipedrive by search term. |
| [Update Person](actions/update-person.md) | update | Updates an existing person in Pipedrive. |

### Product

| Action | Operation | Description |
| --- | --- | --- |
| [Add Product](actions/add-product.md) | create | Creates a new product in Pipedrive. |
| [Get Products](actions/get-products.md) | read | Retrieves products from Pipedrive. |
| [Search Products](actions/search-products.md) | read | Finds products in Pipedrive by search term. |

### Products

| Action | Operation | Description |
| --- | --- | --- |
| [Add Product to Deal](actions/add-product-to-deal.md) | create | Adds a product to a deal in Pipedrive. |
| [Update a Product](actions/update-a-product.md) | update | Updates an existing product in Pipedrive. |

### Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Add Webhook](actions/add-webhook.md) | create | Creates a new webhook in Pipedrive. |

