# <img src="https://images.mindcloud.co/apps/icons/kiwili_1774874785722.png" alt="Kiwili logo" width="28" height="28"> Kiwili: Universal API

Kiwili is an ERP and business management platform for small businesses, covering enterprises, contacts, invoices, expenses, projects, time, products, services, and related finance operations.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/kiwili/latest
- **Category:** Commerce / ERP
- **Actions:** 54
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.kiwili.com
- **Vendor API docs:** https://api.kiwili.com/api/openapi/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Enterprises](actions/list-enterprises.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/kiwili/actions/list-enterprises/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (54)

### Accounting Code

| Action | Operation | Description |
| --- | --- | --- |
| [Get Accounting Code Details](actions/get-accounting-code-details.md) | read | Retrieves details for an accounting code in Kiwili. |
| [List Accounting Codes](actions/list-accounting-codes.md) | read | Retrieves all accounting codes from Kiwili. |

### Bank Account

| Action | Operation | Description |
| --- | --- | --- |
| [Get Bank Account Details](actions/get-bank-account-details.md) | read | Retrieves details for a bank account in Kiwili. |
| [List Bank Accounts](actions/list-bank-accounts.md) | read | Retrieves all bank accounts from Kiwili. |

### Company

| Action | Operation | Description |
| --- | --- | --- |
| [Get Company Details](actions/get-company-details.md) | read | Retrieves details for a company in Kiwili. |
| [List Companies](actions/list-companies.md) | read | Retrieves all company records from Kiwili. |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact](actions/create-contact.md) | create | Creates a new contact in Kiwili. |
| [Delete Contact](actions/delete-contact.md) | delete | Deletes an existing contact from Kiwili. |
| [Get Contact Details](actions/get-contact-details.md) | read | Retrieves details for a contact in Kiwili. |
| [List Contacts](actions/list-contacts.md) | read | Retrieves all contact records from Kiwili. |
| [Update Contact](actions/update-contact.md) | update | Updates an existing contact in Kiwili. |

### Currency

| Action | Operation | Description |
| --- | --- | --- |
| [Get Currency Details](actions/get-currency-details.md) | read | Retrieves details for a currency in Kiwili. |
| [List Currencies](actions/list-currencies.md) | read | Retrieves all currency records from Kiwili. |

### Enterprise

| Action | Operation | Description |
| --- | --- | --- |
| [Create Enterprise](actions/create-enterprise.md) | create | Creates a new enterprise in Kiwili. |
| [Delete Enterprise](actions/delete-enterprise.md) | delete | Deletes an existing enterprise from Kiwili. |
| [Get Enterprise Details](actions/get-enterprise-details.md) | read | Retrieves details for an enterprise in Kiwili. |
| [List Enterprises](actions/list-enterprises.md) | read | Retrieves all enterprise records from Kiwili. |
| [Update Enterprise](actions/update-enterprise.md) | update | Updates an existing enterprise in Kiwili. |

### Estimate

| Action | Operation | Description |
| --- | --- | --- |
| [Get Estimate Details](actions/get-estimate-details.md) | read | Retrieves details for an estimate in Kiwili. |
| [List Estimates](actions/list-estimates.md) | read | Retrieves all estimate records from Kiwili. |

### Expense

| Action | Operation | Description |
| --- | --- | --- |
| [Get Expense Details](actions/get-expense-details.md) | read | Retrieves details for an expense in Kiwili. |
| [List Expenses](actions/list-expenses.md) | read | Retrieves all expense records from Kiwili. |

### Invoice

| Action | Operation | Description |
| --- | --- | --- |
| [Get Invoice Details](actions/get-invoice-details.md) | read | Retrieves details for an invoice in Kiwili. |
| [List Invoices](actions/list-invoices.md) | read | Retrieves all invoice records from Kiwili. |

### Invoice Payment

| Action | Operation | Description |
| --- | --- | --- |
| [Get Invoice Payment Details](actions/get-invoice-payment-details.md) | read | Retrieves details for an invoice payment in Kiwili. |
| [List Invoice Payments](actions/list-invoice-payments.md) | read | Retrieves all invoice payments from Kiwili. |

### Payment Type

| Action | Operation | Description |
| --- | --- | --- |
| [Get Payment Type Details](actions/get-payment-type-details.md) | read | Retrieves details for a payment type in Kiwili. |
| [List Payment Types](actions/list-payment-types.md) | read | Retrieves all payment types from Kiwili. |

### Product

| Action | Operation | Description |
| --- | --- | --- |
| [Create Product](actions/create-product.md) | create | Creates a new product in Kiwili. |
| [Delete Product](actions/delete-product.md) | delete | Deletes an existing product from Kiwili. |
| [Get Product Details](actions/get-product-details.md) | read | Retrieves details for a product in Kiwili. |
| [List Products](actions/list-products.md) | read | Retrieves all product records from Kiwili. |
| [Update Product](actions/update-product.md) | update | Updates an existing product in Kiwili. |

### Project

| Action | Operation | Description |
| --- | --- | --- |
| [Create Project](actions/create-project.md) | create | Creates a new project in Kiwili. |
| [Get Project Details](actions/get-project-details.md) | read | Retrieves details for a project in Kiwili. |
| [List Projects](actions/list-projects.md) | read | Retrieves all project records from Kiwili. |
| [Update Project](actions/update-project.md) | update | Updates an existing project in Kiwili. |

### Purchase Order

| Action | Operation | Description |
| --- | --- | --- |
| [Get Purchase Order Details](actions/get-purchase-order-details.md) | read | Retrieves details for a purchase order in Kiwili. |
| [List Purchase Orders](actions/list-purchase-orders.md) | read | Retrieves all purchase orders from Kiwili. |

### Service

| Action | Operation | Description |
| --- | --- | --- |
| [Create Service](actions/create-service.md) | create | Creates a new service in Kiwili. |
| [Delete Service](actions/delete-service.md) | delete | Deletes an existing service from Kiwili. |
| [Get Service Details](actions/get-service-details.md) | read | Retrieves details for a service in Kiwili. |
| [List Services](actions/list-services.md) | read | Retrieves all service records from Kiwili. |
| [Update Service](actions/update-service.md) | update | Updates an existing service in Kiwili. |

### Task

| Action | Operation | Description |
| --- | --- | --- |
| [Create Task](actions/create-task.md) | create | Creates a new task in Kiwili. |
| [Get Task Details](actions/get-task-details.md) | read | Retrieves details for a task in Kiwili. |
| [List Tasks](actions/list-tasks.md) | read | Retrieves all task records from Kiwili. |
| [Update Task](actions/update-task.md) | update | Updates an existing task in Kiwili. |

### Tax Profile

| Action | Operation | Description |
| --- | --- | --- |
| [Get Tax Profile Details](actions/get-tax-profile-details.md) | read | Retrieves details for a tax profile in Kiwili. |
| [List Tax Profiles](actions/list-tax-profiles.md) | read | Retrieves all tax profiles from Kiwili. |

### Time Entry

| Action | Operation | Description |
| --- | --- | --- |
| [Get Time Entry Details](actions/get-time-entry-details.md) | read | Retrieves details for a time entry in Kiwili. |
| [List Time Entries](actions/list-time-entries.md) | read | Retrieves all time entries from Kiwili. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get User Details](actions/get-user-details.md) | read | Retrieves details for a user in Kiwili. |
| [List Users](actions/list-users.md) | read | Retrieves all user records from Kiwili. |

