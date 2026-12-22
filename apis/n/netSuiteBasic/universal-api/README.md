# <img src="https://images.mindcloud.co/apps/icons/net-suite_1780348776698.png" alt="NetSuite - Basic logo" width="28" height="28"> NetSuite - Basic: Universal API

Connect to Oracle NetSuite SuiteTalk REST Web Services for core ERP, CRM, sales, purchasing, billing, and lookup records.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/netSuiteBasic/latest
- **Category:** Commerce / Accounting
- **Actions:** 100
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.netsuite.com/
- **Vendor API docs:** https://docs.oracle.com/en/cloud/saas/netsuite/ns-online-help/chapter_1540391670.html

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Accounts](actions/list-accounts.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/netSuiteBasic/actions/list-accounts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (100)

### Accounting Periods

| Action | Operation | Description |
| --- | --- | --- |
| [List Accounting Periods](actions/list-accounting-periods.md) | read | Retrieves a list of accounting periods from NetSuite. |

### Accounts

| Action | Operation | Description |
| --- | --- | --- |
| [List Accounts](actions/list-accounts.md) | read | Retrieves a list of accounts from NetSuite. |

### Bills

| Action | Operation | Description |
| --- | --- | --- |
| [Get Vendor Bill](actions/get-vendor-bill.md) | read | Retrieves details for the vendor bill in NetSuite. |
| [List Vendor Bills](actions/list-vendor-bills.md) | read | Retrieves a list of vendor bills from NetSuite. |

### Contacts

| Action | Operation | Description |
| --- | --- | --- |
| [Get Contact](actions/get-contact.md) | read | Retrieves details for the contact in NetSuite. |
| [List Contacts](actions/list-contacts.md) | read | Retrieves a list of contacts from NetSuite. |

### Coupons

| Action | Operation | Description |
| --- | --- | --- |
| [List Promotion Codes](actions/list-promotion-codes.md) | read | Retrieves a list of promotion codes from NetSuite. |

### Credit Notes

| Action | Operation | Description |
| --- | --- | --- |
| [List Credit Memos](actions/list-credit-memos.md) | read | Retrieves a list of credit memos from NetSuite. |

### Custom Record

| Action | Operation | Description |
| --- | --- | --- |
| [List Custom Records](actions/list-custom-records.md) | read | Retrieves a list of custom records from NetSuite. |

### Customers

| Action | Operation | Description |
| --- | --- | --- |
| [Get Customer](actions/get-customer.md) | read | Retrieves details for the customer in NetSuite. |
| [List Customers](actions/list-customers.md) | read | Retrieves a list of customers from NetSuite. |

### Customization

| Action | Operation | Description |
| --- | --- | --- |
| [List Record Fields](actions/list-record-fields.md) | read | Retrieves a list of record fields from NetSuite. |
| [Test Connection](actions/test-connection.md) | read | Tests whether the NetSuite connection is working. |

### Departments

| Action | Operation | Description |
| --- | --- | --- |
| [List Departments](actions/list-departments.md) | read | Retrieves a list of departments from NetSuite. |

### Employees

| Action | Operation | Description |
| --- | --- | --- |
| [List Employees](actions/list-employees.md) | read | Retrieves a list of employees from NetSuite. |

### Fulfillments

| Action | Operation | Description |
| --- | --- | --- |
| [List Item Fulfillments](actions/list-item-fulfillments.md) | read | Retrieves a list of item fulfillments from NetSuite. |

### Goods Receipts

| Action | Operation | Description |
| --- | --- | --- |
| [List Item Receipts](actions/list-item-receipts.md) | read | Retrieves a list of item receipts from NetSuite. |

### Inventories

| Action | Operation | Description |
| --- | --- | --- |
| [List Inventory Numbers](actions/list-inventory-numbers.md) | read | Retrieves a list of inventory numbers from NetSuite. |

### Invoices

| Action | Operation | Description |
| --- | --- | --- |
| [Get Invoice](actions/get-invoice.md) | read | Retrieves details for the invoice in NetSuite. |
| [List Invoices](actions/list-invoices.md) | read | Retrieves a list of invoices from NetSuite. |

### Item Fulfillment

| Action | Operation | Description |
| --- | --- | --- |
| [List Service Items](actions/list-service-items.md) | read | Retrieves a list of service items from NetSuite. |
| [List Tasks](actions/list-tasks.md) | read | Retrieves a list of tasks from NetSuite. |
| [List Time Bills](actions/list-time-bills.md) | read | Retrieves a list of time bills from NetSuite. |

### Items

| Action | Operation | Description |
| --- | --- | --- |
| [Get Inventory Item](actions/get-inventory-item.md) | read | Retrieves details for the inventory item in NetSuite. |
| [Get Non-Inventory Sale Item](actions/get-non-inventory-sale-item.md) | read | Retrieves details for the non-inventory sale item in NetSuite. |
| [List Assembly Items](actions/list-assembly-items.md) | read | Retrieves a list of assembly items from NetSuite. |
| [List Group Items](actions/list-group-items.md) | read | Retrieves a list of group items from NetSuite. |
| [List Inventory Items](actions/list-inventory-items.md) | read | Retrieves a list of inventory items from NetSuite. |
| [List Lot Numbered Assembly Items](actions/list-lot-numbered-assembly-items.md) | read | Retrieves a list of lot numbered assembly items from NetSuite. |
| [List Lot Numbered Inventory Items](actions/list-lot-numbered-inventory-items.md) | read | Retrieves a list of lot numbered inventory items from NetSuite. |
| [List Non-Inventory Items](actions/list-non-inventory-items.md) | read | Retrieves a list of non-inventory items from NetSuite. |
| [List Non-Inventory Sale Items](actions/list-non-inventory-sale-items.md) | read | Retrieves a list of non-inventory sale items from NetSuite. |
| [List Other Charge Items](actions/list-other-charge-items.md) | read | Retrieves a list of other charge items from NetSuite. |
| [List Serialized Assembly Items](actions/list-serialized-assembly-items.md) | read | Retrieves a list of serialized assembly items from NetSuite. |
| [List Serialized Inventory Items](actions/list-serialized-inventory-items.md) | read | Retrieves a list of serialized inventory items from NetSuite. |

### Locations

| Action | Operation | Description |
| --- | --- | --- |
| [List Locations](actions/list-locations.md) | read | Retrieves a list of locations from NetSuite. |

### Metadata

| Action | Operation | Description |
| --- | --- | --- |
| [Get Record Types](actions/get-record-types.md) | read | Retrieves details for the record types in NetSuite. |

### Opportunities

| Action | Operation | Description |
| --- | --- | --- |
| [List Opportunities](actions/list-opportunities.md) | read | Retrieves a list of opportunities from NetSuite. |

### Other

| Action | Operation | Description |
| --- | --- | --- |
| [Create Account](actions/create-account.md) | create | Creates a new account in NetSuite. |
| [Create Classification](actions/create-classification.md) | create | Creates a new classification in NetSuite. |
| [Create Contact](actions/create-contact.md) | create | Creates a new contact in NetSuite. |
| [Create Customer](actions/create-customer.md) | create | Creates a new customer in NetSuite. |
| [Create Employee](actions/create-employee.md) | create | Creates a new employee in NetSuite. |
| [Create Location](actions/create-location.md) | create | Creates a new location in NetSuite. |
| [Create Purchase Order](actions/create-purchase-order.md) | create | Creates a new purchase order in NetSuite. |
| [Create Term](actions/create-term.md) | create | Creates a new term in NetSuite. |
| [Create Time Bill](actions/create-time-bill.md) | create | Creates a new time bill in NetSuite. |
| [Create Vendor](actions/create-vendor.md) | create | Creates a new vendor in NetSuite. |
| [Create Vendor Bill](actions/create-vendor-bill.md) | create | Creates a new vendor bill in NetSuite. |
| [Delete Account](actions/delete-account.md) | delete | Deletes an existing account from NetSuite. |
| [Delete Classification](actions/delete-classification.md) | delete | Deletes an existing classification from NetSuite. |
| [Delete Contact](actions/delete-contact.md) | delete | Deletes an existing contact from NetSuite. |
| [Delete Customer](actions/delete-customer.md) | delete | Deletes an existing customer from NetSuite. |
| [Delete Employee](actions/delete-employee.md) | delete | Deletes an existing employee from NetSuite. |
| [Delete Location](actions/delete-location.md) | delete | Deletes an existing location from NetSuite. |
| [Delete Purchase Order](actions/delete-purchase-order.md) | delete | Deletes an existing purchase order from NetSuite. |
| [Delete Term](actions/delete-term.md) | delete | Deletes an existing term from NetSuite. |
| [Delete Time Bill](actions/delete-time-bill.md) | delete | Deletes an existing time bill from NetSuite. |
| [Delete Vendor](actions/delete-vendor.md) | delete | Deletes an existing vendor from NetSuite. |
| [Delete Vendor Bill](actions/delete-vendor-bill.md) | delete | Deletes an existing vendor bill from NetSuite. |
| [Update Account](actions/update-account.md) | update | Updates an existing account in NetSuite. |
| [Update Classification](actions/update-classification.md) | update | Updates an existing classification in NetSuite. |
| [Update Contact](actions/update-contact.md) | update | Updates an existing contact in NetSuite. |
| [Update Customer](actions/update-customer.md) | update | Updates an existing customer in NetSuite. |
| [Update Employee](actions/update-employee.md) | update | Updates an existing employee in NetSuite. |
| [Update Location](actions/update-location.md) | update | Updates an existing location in NetSuite. |
| [Update Purchase Order](actions/update-purchase-order.md) | update | Updates an existing purchase order in NetSuite. |
| [Update Term](actions/update-term.md) | update | Updates an existing term in NetSuite. |
| [Update Time Bill](actions/update-time-bill.md) | update | Updates an existing time bill in NetSuite. |
| [Update Vendor](actions/update-vendor.md) | update | Updates an existing vendor in NetSuite. |
| [Update Vendor Bill](actions/update-vendor-bill.md) | update | Updates an existing vendor bill in NetSuite. |

### Payment Methods

| Action | Operation | Description |
| --- | --- | --- |
| [List Payment Methods](actions/list-payment-methods.md) | read | Retrieves a list of payment methods from NetSuite. |

### Payments

| Action | Operation | Description |
| --- | --- | --- |
| [Create Customer Payment](actions/create-customer-payment.md) | create | Creates a new customer payment in NetSuite. |
| [List Customer Deposits](actions/list-customer-deposits.md) | read | Retrieves a list of customer deposits from NetSuite. |
| [List Customer Payments](actions/list-customer-payments.md) | read | Retrieves a list of customer payments from NetSuite. |

### Purchase Orders

| Action | Operation | Description |
| --- | --- | --- |
| [Get Purchase Order](actions/get-purchase-order.md) | read | Retrieves details for the purchase order in NetSuite. |
| [List Purchase Orders](actions/list-purchase-orders.md) | read | Retrieves a list of purchase orders from NetSuite. |

### Refunds

| Action | Operation | Description |
| --- | --- | --- |
| [List Cash Refunds](actions/list-cash-refunds.md) | read | Retrieves a list of cash refunds from NetSuite. |
| [List Customer Refunds](actions/list-customer-refunds.md) | read | Retrieves a list of customer refunds from NetSuite. |

### Returns

| Action | Operation | Description |
| --- | --- | --- |
| [List Return Authorizations](actions/list-return-authorizations.md) | read | Retrieves a list of return authorizations from NetSuite. |

### Sales Orders

| Action | Operation | Description |
| --- | --- | --- |
| [Get Sales Order](actions/get-sales-order.md) | read | Retrieves details for the sales order in NetSuite. |
| [List Sales Orders](actions/list-sales-orders.md) | read | Retrieves a list of sales orders from NetSuite. |

### Search

| Action | Operation | Description |
| --- | --- | --- |
| [Get Record Fields](actions/get-record-fields.md) | read | Retrieves details for the record fields in NetSuite. |
| [Search using SuiteQL](actions/search-using-suite-ql.md) | read | Finds NetSuite records using a SuiteQL query. |

### Shipments

| Action | Operation | Description |
| --- | --- | --- |
| [List Inbound Shipments](actions/list-inbound-shipments.md) | read | Retrieves a list of inbound shipments from NetSuite. |

### Shipping Item

| Action | Operation | Description |
| --- | --- | --- |
| [List Shipping Items](actions/list-shipping-items.md) | read | Retrieves a list of shipping items from NetSuite. |

### Stock Movements

| Action | Operation | Description |
| --- | --- | --- |
| [List Inventory Adjustments](actions/list-inventory-adjustments.md) | read | Retrieves a list of inventory adjustments from NetSuite. |

### Subsidiaries

| Action | Operation | Description |
| --- | --- | --- |
| [List Subsidiaries](actions/list-subsidiaries.md) | read | Retrieves a list of subsidiaries from NetSuite. |

### Term

| Action | Operation | Description |
| --- | --- | --- |
| [List Terms](actions/list-terms.md) | read | Retrieves a list of terms from NetSuite. |

### Tracking Categories

| Action | Operation | Description |
| --- | --- | --- |
| [List Classifications](actions/list-classifications.md) | read | Retrieves a list of classifications from NetSuite. |

### Transactions

| Action | Operation | Description |
| --- | --- | --- |
| [Get Estimate](actions/get-estimate.md) | read | Retrieves details for the estimate in NetSuite. |
| [List Cash Sales](actions/list-cash-sales.md) | read | Retrieves a list of cash sales from NetSuite. |
| [List Estimates](actions/list-estimates.md) | read | Retrieves a list of estimates from NetSuite. |

### Transfer Order

| Action | Operation | Description |
| --- | --- | --- |
| [List Transfer Orders](actions/list-transfer-orders.md) | read | Retrieves a list of transfer orders from NetSuite. |

### Vendor Bill

| Action | Operation | Description |
| --- | --- | --- |
| [List Vendor Credits](actions/list-vendor-credits.md) | read | Retrieves a list of vendor credits from NetSuite. |

### Vendor Return Authorization

| Action | Operation | Description |
| --- | --- | --- |
| [List Vendor Return Authorizations](actions/list-vendor-return-authorizations.md) | read | Retrieves a list of vendor return authorizations from NetSuite. |

### Vendors

| Action | Operation | Description |
| --- | --- | --- |
| [Get Vendor](actions/get-vendor.md) | read | Retrieves details for the vendor in NetSuite. |
| [List Vendors](actions/list-vendors.md) | read | Retrieves a list of vendors from NetSuite. |

### Warehouses

| Action | Operation | Description |
| --- | --- | --- |
| [List Bin Numbers](actions/list-bin-numbers.md) | read | Retrieves a list of bin numbers from NetSuite. |

### Work Order

| Action | Operation | Description |
| --- | --- | --- |
| [List Work Orders](actions/list-work-orders.md) | read | Retrieves a list of work orders from NetSuite. |

