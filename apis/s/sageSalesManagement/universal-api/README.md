# <img src="https://images.mindcloud.co/apps/icons/sage-sales-management-icon-square_1776171352713.png" alt="Sage Sales Management logo" width="28" height="28"> Sage Sales Management: Universal API

Sage Sales Management is Sage's CRM and field sales platform for managing accounts, contacts, opportunities, activities, products, orders, users, and related operational data through the official REST API v4.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/sageSalesManagement/latest
- **Category:** Sales & CRM / CRM
- **Actions:** 129
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://developer.forcemanager.com/
- **Vendor API docs:** https://developer.forcemanager.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Account](actions/get-account.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sageSalesManagement/actions/get-account/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

## Actions (129)

### Companies

| Action | Operation | Description |
| --- | --- | --- |
| [Create Account](actions/create-account.md) | create | Creates an account in Sage Sales Management. |
| [Delete Account](actions/delete-account.md) | delete | Deletes an account from Sage Sales Management. |
| [Get Account](actions/get-account.md) | read | Retrieves an account from Sage Sales Management. |
| [Get Account Address](actions/get-account-address.md) | read | Retrieves an account address from Sage Sales Management. |
| [Get Account Addresses Schema](actions/get-account-addresses-schema.md) | read | Retrieves the account addresses schema from Sage Sales Management. |
| [Get Account Segments Schema](actions/get-account-segments-schema.md) | read | Retrieves the account segments schema from Sage Sales Management. |
| [Get Account Statuses Schema](actions/get-account-statuses-schema.md) | read | Retrieves the account statuses schema from Sage Sales Management. |
| [Get Account Types Schema](actions/get-account-types-schema.md) | read | Retrieves the account types schema from Sage Sales Management. |
| [Get Accounts Schema](actions/get-accounts-schema.md) | read | Retrieves the accounts schema from Sage Sales Management. |
| [Get Branch](actions/get-branch.md) | read | Retrieves a branch from Sage Sales Management. |
| [Get Branches Schema](actions/get-branches-schema.md) | read | Retrieves the branches schema from Sage Sales Management. |
| [Get Countries Schema](actions/get-countries-schema.md) | read | Retrieves the countries schema from Sage Sales Management. |
| [Get Currencies Schema](actions/get-currencies-schema.md) | read | Retrieves the currencies schema from Sage Sales Management. |
| [Get Related Account](actions/get-related-account.md) | read | Retrieves a related account from Sage Sales Management. |
| [Get Related Account Type](actions/get-related-account-type.md) | read | Retrieves a related account type from Sage Sales Management. |
| [Get Related Account Types Schema](actions/get-related-account-types-schema.md) | read | Retrieves the related account types schema from Sage Sales Management. |
| [Get Related Accounts Schema](actions/get-related-accounts-schema.md) | read | Retrieves the related accounts schema from Sage Sales Management. |
| [List Account Addresses](actions/list-account-addresses.md) | read | Retrieves account addresses from Sage Sales Management. |
| [List Account Segments](actions/list-account-segments.md) | read | Retrieves account segments from Sage Sales Management. |
| [List Account Statuses](actions/list-account-statuses.md) | read | Retrieves account statuses from Sage Sales Management. |
| [List Account Types](actions/list-account-types.md) | read | Retrieves account types from Sage Sales Management. |
| [List Accounts](actions/list-accounts.md) | read | Retrieves accounts from Sage Sales Management. |
| [List Branches](actions/list-branches.md) | read | Retrieves branches from Sage Sales Management. |
| [List Countries](actions/list-countries.md) | read | Retrieves countries from Sage Sales Management. |
| [List Currencies](actions/list-currencies.md) | read | Retrieves currencies from Sage Sales Management. |
| [List Related Account Types](actions/list-related-account-types.md) | read | Retrieves related account types from Sage Sales Management. |
| [List Related Accounts](actions/list-related-accounts.md) | read | Retrieves related accounts from Sage Sales Management. |
| [List Time Zones](actions/list-time-zones.md) | read | Retrieves time zones from Sage Sales Management. |
| [Update Account](actions/update-account.md) | update | Updates an account in Sage Sales Management. |

### Contacts

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact](actions/create-contact.md) | create | Creates a contact in Sage Sales Management. |
| [Delete Contact](actions/delete-contact.md) | delete | Deletes a contact from Sage Sales Management. |
| [Get Call](actions/get-call.md) | read | Retrieves a call from Sage Sales Management. |
| [Get Contact](actions/get-contact.md) | read | Retrieves a contact from Sage Sales Management. |
| [Get Contact Types Schema](actions/get-contact-types-schema.md) | read | Retrieves the contact types schema from Sage Sales Management. |
| [Get Contacts Schema](actions/get-contacts-schema.md) | read | Retrieves the contacts schema from Sage Sales Management. |
| [Get Email](actions/get-email.md) | read | Retrieves an email from Sage Sales Management. |
| [Get Emails Schema](actions/get-emails-schema.md) | read | Retrieves the emails schema from Sage Sales Management. |
| [Get Entity Contacts Schema](actions/get-entity-contacts-schema.md) | read | Retrieves the entity contacts schema from Sage Sales Management. |
| [Get Resources](actions/get-resources.md) | read | Retrieves a resources from Sage Sales Management. |
| [Get Resources by Phone Number](actions/get-resources-by-phone-number.md) | read | Finds resources in Sage Sales Management by phone number. |
| [List Calls](actions/list-calls.md) | read | Retrieves calls from Sage Sales Management. |
| [List Contact Types](actions/list-contact-types.md) | read | Retrieves contact types from Sage Sales Management. |
| [List Contacts](actions/list-contacts.md) | read | Retrieves contacts from Sage Sales Management. |
| [List Emails](actions/list-emails.md) | read | Retrieves emails from Sage Sales Management. |
| [List Entity Contacts](actions/list-entity-contacts.md) | read | Retrieves entity contacts from Sage Sales Management. |
| [Update Contact](actions/update-contact.md) | update | Updates a contact in Sage Sales Management. |

### Deals

| Action | Operation | Description |
| --- | --- | --- |
| [Create Opportunity](actions/create-opportunity.md) | create | Creates an opportunity in Sage Sales Management. |
| [Delete Opportunity](actions/delete-opportunity.md) | delete | Deletes an opportunity from Sage Sales Management. |
| [Get Campaign](actions/get-campaign.md) | read | Retrieves a campaign from Sage Sales Management. |
| [Get Campaign Question](actions/get-campaign-question.md) | read | Retrieves a campaign question from Sage Sales Management. |
| [Get Opportunities Schema](actions/get-opportunities-schema.md) | read | Retrieves the opportunities schema from Sage Sales Management. |
| [Get Opportunity](actions/get-opportunity.md) | read | Retrieves an opportunity from Sage Sales Management. |
| [Get Opportunity Statuses Schema](actions/get-opportunity-statuses-schema.md) | read | Retrieves the opportunity statuses schema from Sage Sales Management. |
| [Get Opportunity Types Schema](actions/get-opportunity-types-schema.md) | read | Retrieves the opportunity types schema from Sage Sales Management. |
| [Get Sale](actions/get-sale.md) | read | Retrieves a sale from Sage Sales Management. |
| [Get Sales Schema](actions/get-sales-schema.md) | read | Retrieves the sales schema from Sage Sales Management. |
| [List Campaign Questions](actions/list-campaign-questions.md) | read | Retrieves campaign questions from Sage Sales Management. |
| [List Campaign Statuses](actions/list-campaign-statuses.md) | read | Retrieves campaign statuses from Sage Sales Management. |
| [List Campaigns](actions/list-campaigns.md) | read | Retrieves campaigns from Sage Sales Management. |
| [List Opportunities](actions/list-opportunities.md) | read | Retrieves opportunities from Sage Sales Management. |
| [List Opportunity Statuses](actions/list-opportunity-statuses.md) | read | Retrieves opportunity statuses from Sage Sales Management. |
| [List Opportunity Types](actions/list-opportunity-types.md) | read | Retrieves opportunity types from Sage Sales Management. |
| [List Sales](actions/list-sales.md) | read | Retrieves sales from Sage Sales Management. |
| [Update Opportunity](actions/update-opportunity.md) | update | Updates an opportunity in Sage Sales Management. |

### Items

| Action | Operation | Description |
| --- | --- | --- |
| [Create Product](actions/create-product.md) | create | Creates a product in Sage Sales Management. |
| [Delete Product](actions/delete-product.md) | delete | Deletes a product from Sage Sales Management. |
| [Get Product](actions/get-product.md) | read | Retrieves a product from Sage Sales Management. |
| [Get Product Categories Schema](actions/get-product-categories-schema.md) | read | Retrieves the product categories schema from Sage Sales Management. |
| [Get Product Families Schema](actions/get-product-families-schema.md) | read | Retrieves the product families schema from Sage Sales Management. |
| [Get Product Rate](actions/get-product-rate.md) | read | Retrieves a product rate from Sage Sales Management. |
| [Get Product Rates Schema](actions/get-product-rates-schema.md) | read | Retrieves the product rates schema from Sage Sales Management. |
| [Get Products Schema](actions/get-products-schema.md) | read | Retrieves the products schema from Sage Sales Management. |
| [Get Rate](actions/get-rate.md) | read | Retrieves a rate from Sage Sales Management. |
| [Get Rates Schema](actions/get-rates-schema.md) | read | Retrieves the rates schema from Sage Sales Management. |
| [List Product Categories](actions/list-product-categories.md) | read | Retrieves product categories from Sage Sales Management. |
| [List Product Families](actions/list-product-families.md) | read | Retrieves product families from Sage Sales Management. |
| [List Product Rates](actions/list-product-rates.md) | read | Retrieves product rates from Sage Sales Management. |
| [List Products](actions/list-products.md) | read | Retrieves products from Sage Sales Management. |
| [List Rates](actions/list-rates.md) | read | Retrieves rates from Sage Sales Management. |
| [Update Product](actions/update-product.md) | update | Updates a product in Sage Sales Management. |

### Sales Orders

| Action | Operation | Description |
| --- | --- | --- |
| [Create Sales Order](actions/create-sales-order.md) | create | Creates a sales order in Sage Sales Management. |
| [Delete Sales Order](actions/delete-sales-order.md) | delete | Deletes a sales order from Sage Sales Management. |
| [Get Order Line](actions/get-order-line.md) | read | Retrieves an order line from Sage Sales Management. |
| [Get Order Lines Schema](actions/get-order-lines-schema.md) | read | Retrieves the order lines schema from Sage Sales Management. |
| [Get Order Status](actions/get-order-status.md) | read | Retrieves an order status from Sage Sales Management. |
| [Get Order Statuses Schema](actions/get-order-statuses-schema.md) | read | Retrieves the order statuses schema from Sage Sales Management. |
| [Get Order Type](actions/get-order-type.md) | read | Retrieves an order type from Sage Sales Management. |
| [Get Order Types Schema](actions/get-order-types-schema.md) | read | Retrieves the order types schema from Sage Sales Management. |
| [Get Sales Order](actions/get-sales-order.md) | read | Retrieves a sales order from Sage Sales Management. |
| [Get Sales Orders Schema](actions/get-sales-orders-schema.md) | read | Retrieves the sales orders schema from Sage Sales Management. |
| [List Order Lines](actions/list-order-lines.md) | read | Retrieves order lines from Sage Sales Management. |
| [List Order Statuses](actions/list-order-statuses.md) | read | Retrieves order statuses from Sage Sales Management. |
| [List Order Types](actions/list-order-types.md) | read | Retrieves order types from Sage Sales Management. |
| [List Sales Orders](actions/list-sales-orders.md) | read | Retrieves sales orders from Sage Sales Management. |
| [Update Sales Order](actions/update-sales-order.md) | update | Updates a sales order in Sage Sales Management. |

### Tasks

| Action | Operation | Description |
| --- | --- | --- |
| [Create Activity](actions/create-activity.md) | create | Creates an activity in Sage Sales Management. |
| [Delete Activity](actions/delete-activity.md) | delete | Deletes an activity from Sage Sales Management. |
| [Get Activities Schema](actions/get-activities-schema.md) | read | Retrieves the activities schema from Sage Sales Management. |
| [Get Activity](actions/get-activity.md) | read | Retrieves an activity from Sage Sales Management. |
| [Get Activity Type](actions/get-activity-type.md) | read | Retrieves an activity type from Sage Sales Management. |
| [Get Activity Types Schema](actions/get-activity-types-schema.md) | read | Retrieves the activity types schema from Sage Sales Management. |
| [Get Calendar](actions/get-calendar.md) | read | Retrieves a calendar entry from Sage Sales Management. |
| [Get Calendar Schema](actions/get-calendar-schema.md) | read | Retrieves the calendar schema from Sage Sales Management. |
| [Get Webhook](actions/get-webhook.md) | read | Retrieves a webhook from Sage Sales Management. |
| [List Activities](actions/list-activities.md) | read | Retrieves activities from Sage Sales Management. |
| [List Activity Points](actions/list-activity-points.md) | read | Retrieves activity points from Sage Sales Management. |
| [List Activity Types](actions/list-activity-types.md) | read | Retrieves activity types from Sage Sales Management. |
| [List Calendar](actions/list-calendar.md) | read | Retrieves calendar entries from Sage Sales Management. |
| [List Document Folders](actions/list-document-folders.md) | read | Retrieves document folders from Sage Sales Management. |
| [List Documents](actions/list-documents.md) | read | Retrieves documents from Sage Sales Management. |
| [List News](actions/list-news.md) | read | Retrieves news from Sage Sales Management. |
| [List Webhooks](actions/list-webhooks.md) | read | Retrieves webhooks from Sage Sales Management. |
| [Update Activity](actions/update-activity.md) | update | Updates an activity in Sage Sales Management. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Get Entity Owners Schema](actions/get-entity-owners-schema.md) | read | Retrieves the entity owners schema from Sage Sales Management. |
| [Get Role](actions/get-role.md) | read | Retrieves a role from Sage Sales Management. |
| [Get Roles Schema](actions/get-roles-schema.md) | read | Retrieves the roles schema from Sage Sales Management. |
| [Get User](actions/get-user.md) | read | Retrieves an user from Sage Sales Management. |
| [Get User Type](actions/get-user-type.md) | read | Retrieves an user type from Sage Sales Management. |
| [Get User Types Schema](actions/get-user-types-schema.md) | read | Retrieves the user types schema from Sage Sales Management. |
| [Get Users Schema](actions/get-users-schema.md) | read | Retrieves the users schema from Sage Sales Management. |
| [List Entity Owners](actions/list-entity-owners.md) | read | Retrieves entity owners from Sage Sales Management. |
| [List Roles](actions/list-roles.md) | read | Retrieves roles from Sage Sales Management. |
| [List Roles of User](actions/list-roles-of-user.md) | read | Retrieves roles for a user from Sage Sales Management. |
| [List User Hierarchy](actions/list-user-hierarchy.md) | read | Retrieves the user hierarchy from Sage Sales Management. |
| [List User Scores](actions/list-user-scores.md) | read | Retrieves user scores from Sage Sales Management. |
| [List User Types](actions/list-user-types.md) | read | Retrieves user types from Sage Sales Management. |
| [List Users](actions/list-users.md) | read | Retrieves users from Sage Sales Management. |
| [List Users in Role](actions/list-users-in-role.md) | read | Retrieves users in a role from Sage Sales Management. |
| [Login](actions/login.md) | read | Retrieves a session key from Sage Sales Management. |

