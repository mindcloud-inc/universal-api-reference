# <img src="https://images.mindcloud.co/apps/icons/force-manager_1776290877712.png" alt="ForceManager logo" width="28" height="28"> ForceManager: Universal API

ForceManager (Sage Sales Management) REST API integration for CRM records such as companies, contacts, activities, opportunities, products, users, calendars, views, sales orders, and list-of-values resources.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/forceManager/latest
- **Category:** Sales & CRM / CRM
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.forcemanager.com/
- **Vendor API docs:** https://support.forcemanager.net/en/articles/8613479-using-restful-api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Read Activities](actions/read-activities.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/forceManager/actions/read-activities/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (30)

### Activity

| Action | Operation | Description |
| --- | --- | --- |
| [Create Activity](actions/create-activity.md) | create | Creates a new activity in ForceManager. |
| [Delete Activity](actions/delete-activity.md) | delete | Deletes an existing activity from ForceManager. |
| [Read Activities](actions/read-activities.md) | read | Retrieves activities from your ForceManager account. |
| [Update Activity](actions/update-activity.md) | update | Updates an existing activity in ForceManager. |

### Calendar

| Action | Operation | Description |
| --- | --- | --- |
| [Create Calendar](actions/create-calendar.md) | create | Creates a new calendar in ForceManager. |
| [Delete Calendar](actions/delete-calendar.md) | delete | Deletes an existing calendar from ForceManager. |
| [Read Calendars](actions/read-calendars.md) | read | Retrieves calendars from your ForceManager account. |
| [Update Calendar](actions/update-calendar.md) | update | Updates an existing calendar in ForceManager. |

### Company

| Action | Operation | Description |
| --- | --- | --- |
| [Create Company](actions/create-company.md) | create | Creates a new company in ForceManager. |
| [Delete Company](actions/delete-company.md) | delete | Deletes an existing company from ForceManager. |
| [Read Companies](actions/read-companies.md) | read | Retrieves companies from your ForceManager account. |
| [Update Company](actions/update-company.md) | update | Updates an existing company in ForceManager. |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact](actions/create-contact.md) | create | Creates a new contact in ForceManager. |
| [Delete Contact](actions/delete-contact.md) | delete | Deletes an existing contact from ForceManager. |
| [Read Contacts](actions/read-contacts.md) | read | Retrieves contacts from your ForceManager account. |
| [Update Contact](actions/update-contact.md) | update | Updates an existing contact in ForceManager. |

### Opportunity

| Action | Operation | Description |
| --- | --- | --- |
| [Create Opportunity](actions/create-opportunity.md) | create | Creates a new opportunity in ForceManager. |
| [Delete Opportunity](actions/delete-opportunity.md) | delete | Deletes an existing opportunity from ForceManager. |
| [Read Opportunities](actions/read-opportunities.md) | read | Retrieves opportunities from your ForceManager account. |
| [Update Opportunity](actions/update-opportunity.md) | update | Updates an existing opportunity in ForceManager. |

### Product

| Action | Operation | Description |
| --- | --- | --- |
| [Create Product](actions/create-product.md) | create | Creates a new product in ForceManager. |
| [Delete Product](actions/delete-product.md) | delete | Deletes an existing product from ForceManager. |
| [Read Products](actions/read-products.md) | read | Retrieves products from your ForceManager account. |
| [Update Product](actions/update-product.md) | update | Updates an existing product in ForceManager. |

### Sales Order

| Action | Operation | Description |
| --- | --- | --- |
| [Read Sales Orders](actions/read-sales-orders.md) | read | Retrieves sales orders from your ForceManager account. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Read Users](actions/read-users.md) | read | Retrieves users from your ForceManager account. |

### View

| Action | Operation | Description |
| --- | --- | --- |
| [Create View](actions/create-view.md) | create | Creates a new view in ForceManager. |
| [Delete View](actions/delete-view.md) | delete | Deletes an existing view from ForceManager. |
| [Read Views](actions/read-views.md) | read | Retrieves views from your ForceManager account. |
| [Update View](actions/update-view.md) | update | Updates an existing view in ForceManager. |

