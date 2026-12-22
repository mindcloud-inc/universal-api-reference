# <img src="https://images.mindcloud.co/apps/icons/ns-logo-transparent_1794243192101.png" alt="NetSuite - Advanced logo" width="28" height="28"> NetSuite - Advanced: Universal API

Leading integrated cloud business software suite, including business accounting, ERP, CRM and e-commerce software.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/netsuite/latest
- **Category:** Commerce / ERP
- **Actions:** 182
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.netsuite.com/portal/home.shtml
- **Vendor API docs:** https://docs.oracle.com/en/cloud/saas/netsuite/ns-online-help/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Items](actions/get-assembly-items.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/netsuite/actions/get-assembly-items/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (182)

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [Create Account](actions/create-account.md) | create |  |
| [List Accounts](actions/list-accounts.md) | read |  |
| [Update Account](actions/update-account.md) | update |  |

### Accounting Period

| Action | Operation | Description |
| --- | --- | --- |
| [List Accounting Periods](actions/list-accounting-periods.md) | read |  |

### Bin Number

| Action | Operation | Description |
| --- | --- | --- |
| [List Bin Numbers](actions/list-bin-numbers.md) | read |  |

### Cash Sale

| Action | Operation | Description |
| --- | --- | --- |
| [Create Cash Sale](actions/create-cash-sale.md) | create |  |
| [Delete Cash Sale](actions/delete-cash-sale.md) | delete |  |
| [List Cash Sales](actions/list-cash-sales.md) | read |  |
| [Update Cash Sale](actions/update-cash-sale.md) | update |  |

### Classification

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Assembly Item](actions/delete-assembly-item.md) | delete |  |
| [Delete Classification](actions/delete-classification.md) | delete |  |
| [Delete Group Item](actions/delete-group-item.md) | delete |  |
| [Delete Inventory Item](actions/delete-inventory-item.md) | delete |  |
| [Delete Item](actions/delete-item.md) | delete |  |
| [Delete Location](actions/delete-location.md) | delete |  |
| [Delete Lot Numbered Assembly Item](actions/delete-lot-numbered-assembly-item.md) | delete |  |
| [Delete Lot Numbered Inventory Item](actions/delete-lot-numbered-inventory-item.md) | delete |  |
| [Delete Non-Inventory Item](actions/delete-non-inventory-item.md) | delete |  |
| [Delete Other Charge Item](actions/delete-other-charge-item.md) | delete |  |
| [Delete Serialized Assembly Item](actions/delete-serialized-assembly-item.md) | delete |  |
| [Delete Serialized Inventory Item](actions/delete-serialized-inventory-item.md) | delete |  |
| [Delete Service Item](actions/delete-service-item.md) | delete |  |
| [List Classifications](actions/list-classifications.md) | read |  |
| [Update Classification](actions/update-classification.md) | update |  |

### Contacts

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Contact](actions/delete-contact.md) | delete |  |

### Credit Memo

| Action | Operation | Description |
| --- | --- | --- |
| [Create Credit Memo](actions/create-credit-memo.md) | create |  |
| [Delete Credit Memo](actions/delete-credit-memo.md) | delete |  |
| [List Credit Memos](actions/list-credit-memos.md) | read |  |
| [Update Credit Memo](actions/update-credit-memo.md) | update |  |

### Custom

| Action | Operation | Description |
| --- | --- | --- |
| [Create Custom Record](actions/create-custom-record.md) | create |  |

### Custom Record

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Custom Record](actions/delete-custom-record.md) | delete |  |
| [List Custom Records](actions/list-custom-records.md) | read |  |
| [Update Custom Record](actions/update-custom-record.md) | update |  |

### Customer Refund

| Action | Operation | Description |
| --- | --- | --- |
| [Create Customer Refund](actions/create-customer-refund.md) | create |  |
| [Delete Customer Refund](actions/delete-customer-refund.md) | delete |  |
| [List Customer Refunds](actions/list-customer-refunds.md) | read |  |
| [Update Customer Refund](actions/update-customer-refund.md) | update |  |

### Customization

| Action | Operation | Description |
| --- | --- | --- |
| [Execute Custom Code](actions/execute-custom-code.md) | update | Execute custom code using the SuiteScript scripting language |
| [List Record Fields](actions/list-record-fields.md) | read |  |

### Deposit

| Action | Operation | Description |
| --- | --- | --- |
| [Create Customer Deposit](actions/create-customer-deposit.md) | create |  |
| [Create Deposit](actions/create-deposit.md) | create |  |
| [Delete Customer Deposit](actions/delete-customer-deposit.md) | delete |  |
| [List Customer Deposits](actions/list-customer-deposits.md) | read |  |
| [Update Customer Deposit](actions/update-customer-deposit.md) | update |  |

### Inventory Adjustment

| Action | Operation | Description |
| --- | --- | --- |
| [Create Inventory Adjustment](actions/create-inventory-adjustment.md) | create |  |
| [Delete Inventory Adjustment](actions/delete-inventory-adjustment.md) | delete |  |
| [List Inventory Adjustments](actions/list-inventory-adjustments.md) | read |  |
| [Update Inventory Adjustment](actions/update-inventory-adjustment.md) | update |  |
| [Update Vendor Return Authorization](actions/update-vendor-return-authorization.md) | update |  |

### Item Fulfillment

| Action | Operation | Description |
| --- | --- | --- |
| [Create Assembly Item](actions/create-assembly-item.md) | create |  |
| [Create Contact](actions/create-contact.md) | create |  |
| [Create Customer](actions/create-customer.md) | create |  |
| [Create Customer Payment](actions/create-customer-payment.md) | create |  |
| [Create Employee](actions/create-employee.md) | create |  |
| [Create Group Item](actions/create-group-item.md) | create |  |
| [Create Inventory Item](actions/create-inventory-item.md) | create |  |
| [Create Invoice](actions/create-invoice.md) | create |  |
| [Create Item Fulfillment](actions/create-item-fulfillment.md) | create | Item Fulfillment is a record that says, “We shipped these items to the customer.” It’s how NetSuite keeps track of what was sent out from a… |
| [Create Lot Numbered Assembly Item](actions/create-lot-numbered-assembly-item.md) | create |  |
| [Create Lot Numbered Inventory Item](actions/create-lot-numbered-inventory-item.md) | create |  |
| [Create Non-Inventory Item](actions/create-non-inventory-item.md) | create |  |
| [Create Other Charge Item](actions/create-other-charge-item.md) | create |  |
| [Create Project](actions/create-project.md) | create |  |
| [Create Project Task](actions/create-project-task.md) | create |  |
| [Create Purchase Order](actions/create-purchase-order.md) | create |  |
| [Create Sales Order](actions/create-sales-order.md) | create |  |
| [Create Serialized Assembly Item](actions/create-serialized-assembly-item.md) | create |  |
| [Create Serialized Inventory Item](actions/create-serialized-inventory-item.md) | create |  |
| [Create Service Item](actions/create-service-item.md) | create |  |
| [Create Term](actions/create-term.md) | create |  |
| [Create Time Bill](actions/create-time-bill.md) | create |  |
| [Create Vendor](actions/create-vendor.md) | create |  |
| [Create Vendor Return Authorization](actions/create-vendor-return-authorization.md) | create |  |
| [Delete Account](actions/delete-account.md) | delete |  |
| [Delete Customer](actions/delete-customer.md) | delete |  |
| [Delete Customer Payment](actions/delete-customer-payment.md) | delete |  |
| [Delete Invoice](actions/delete-invoice.md) | delete |  |
| [Delete Item Fulfillment](actions/delete-item-fulfillment.md) | delete |  |
| [Delete Purchase Order](actions/delete-purchase-order.md) | delete |  |
| [Delete Sales Order](actions/delete-sales-order.md) | delete |  |
| [Delete Term](actions/delete-term.md) | delete |  |
| [Delete Vendor](actions/delete-vendor.md) | delete |  |
| [List Items](actions/get-assembly-items.md) | read |  |
| [List Assembly Items](actions/list-assembly-items.md) | read |  |
| [List Contacts](actions/list-contacts.md) | read |  |
| [List Customer Payments](actions/list-customer-payments.md) | read |  |
| [List Customers](actions/list-customers.md) | read |  |
| [List Departments](actions/list-departments.md) | read |  |
| [List Employees](actions/list-employees.md) | read |  |
| [List Files](actions/list-files.md) | read |  |
| [List Group Items](actions/list-group-items.md) | read |  |
| [List Inventory Items](actions/list-inventory-items.md) | read |  |
| [List Inventory Numbers](actions/list-inventory-numbers.md) | read |  |
| [List Invoices](actions/list-invoices.md) | read |  |
| [List Item Fulfillments](actions/list-item-fulfillments.md) | read | Item Fulfillment is a record that says, “We shipped these items to the customer.” It’s how NetSuite keeps track of what was sent out from a… |
| [List Lot Numbered Assembly Items](actions/list-lot-numbered-assembly-items.md) | read |  |
| [List Lot Numbered Inventory Items](actions/list-lot-numbered-inventory-items.md) | read |  |
| [List Non-Inventory Items](actions/list-non-inventory-items.md) | read |  |
| [List Opportunities](actions/list-opportunities.md) | read |  |
| [List Other Charge Items](actions/list-other-charge-items.md) | read |  |
| [List Payment Methods](actions/list-payment-methods.md) | read |  |
| [List Project Tasks](actions/list-project-tasks.md) | read |  |
| [List Projects](actions/list-projects.md) | read |  |
| [List Purchase Orders](actions/list-purchase-orders.md) | read |  |
| [List Sales Orders](actions/list-sales-orders.md) | read |  |
| [List Serialized Assembly Items](actions/list-serialized-assembly-items.md) | read |  |
| [List Serialized Inventory Items](actions/list-serialized-inventory-items.md) | read |  |
| [List Service Items](actions/list-service-items.md) | read |  |
| [List Tasks](actions/list-tasks.md) | read |  |
| [List Time Bills](actions/list-time-bills.md) | read |  |
| [List Vendors](actions/list-vendors.md) | read |  |
| [Get Item Fulfillment](actions/new-action1.md) | read |  |
| [Update Assembly Item](actions/update-assembly-item.md) | update |  |
| [Update Contact](actions/update-contact.md) | update |  |
| [Update Customer](actions/update-customer.md) | update |  |
| [Update Customer Payment](actions/update-customer-payment.md) | update |  |
| [Update Employee](actions/update-employee.md) | update |  |
| [Update Group Item](actions/update-group-item.md) | update |  |
| [Update Inventory Item](actions/update-inventory-item.md) | update |  |
| [Update Invoice](actions/update-invoice.md) | update |  |
| [Update Item Fulfillments](actions/update-item-fulfillments.md) | update | Item Fulfillment is a record that says, “We shipped these items to the customer.” It’s how NetSuite keeps track of what was sent out from a… |
| [Update Lot Numbered Assembly Item](actions/update-lot-numbered-assembly-item.md) | update |  |
| [Update Lot Numbered Inventory Item](actions/update-lot-numbered-inventory-item.md) | update |  |
| [Update Non-Inventory Item](actions/update-non-inventory-item.md) | update |  |
| [Update Term](actions/update-other-change-item.md) | update |  |
| [Update Other Charge Item](actions/update-other-charge-item.md) | update |  |
| [Update Project](actions/update-project.md) | update |  |
| [Update Project Task](actions/update-project-task.md) | update |  |
| [Update Purchase Order](actions/update-purchase-order.md) | update |  |
| [Update Sales Order](actions/update-sales-order.md) | update |  |
| [Update Serialized Assembly Item](actions/update-serialized-assembly-item.md) | update |  |
| [Update Serialized Inventory Item](actions/update-serialized-inventory-item.md) | update |  |
| [Update Service Item](actions/update-service-item.md) | update |  |
| [Update Time Bill](actions/update-time-bill.md) | update |  |
| [Update Vendor](actions/update-vendor.md) | update |  |

### Item Receipt

| Action | Operation | Description |
| --- | --- | --- |
| [Create Item Receipt](actions/create-item-receipt.md) | create |  |
| [Delete Item Receipt](actions/delete-item-receipt.md) | delete |  |
| [List Item Receipts](actions/list-item-receipts.md) | read |  |
| [Update Item Receipt](actions/update-item-receipt.md) | update |  |

### Location

| Action | Operation | Description |
| --- | --- | --- |
| [Create Location](actions/create-location.md) | create |  |
| [List Locations](actions/list-locations.md) | read |  |
| [Update Location](actions/update-location.md) | update |  |

### Promotion Code

| Action | Operation | Description |
| --- | --- | --- |
| [Create Promotion Code](actions/create-promotion-code.md) | create |  |
| [Delete Accounting Period](actions/delete-accounting-period.md) | delete |  |
| [Delete Employee](actions/delete-employee.md) | delete |  |
| [Delete File](actions/delete-file.md) | delete |  |
| [Delete Project](actions/delete-project.md) | delete |  |
| [Delete Project Task](actions/delete-project-task.md) | delete |  |
| [Delete Promotion Code](actions/delete-promotion-code.md) | delete |  |
| [Delete Time Bill](actions/delete-time-bill.md) | delete |  |
| [List Promotion Codes](actions/list-promotion-codes.md) | read |  |
| [Update Promotion Code](actions/update-promotion-code.md) | update |  |

### Refund

| Action | Operation | Description |
| --- | --- | --- |
| [Create Cash Refund](actions/create-cash-refund.md) | create |  |
| [Delete Cash Refund](actions/delete-cash-refund.md) | delete |  |
| [Delete Shipping Item](actions/delete-shipping-item.md) | delete |  |
| [List Cash Refunds](actions/list-cash-refunds.md) | read |  |
| [Update Cash Refund](actions/update-cash-refund.md) | update |  |

### Return Authorization

| Action | Operation | Description |
| --- | --- | --- |
| [List Return Authorizations](actions/list-return-authorizations.md) | read |  |
| [Update Return Authorization](actions/update-return-authorization.md) | update |  |

### Search

| Action | Operation | Description |
| --- | --- | --- |
| [Get Restlet](actions/get-restlet.md) | read |  |
| [Search using Saved Search](actions/get-saved-search.md) | read | Search using a previously saved search using NetSuite's Query Language |

### Shipment

| Action | Operation | Description |
| --- | --- | --- |
| [List Inbound Shipments](actions/list-inbound-shipments.md) | read |  |

### Shipping Item

| Action | Operation | Description |
| --- | --- | --- |
| [Create Shipping Item](actions/create-shipping-item.md) | create |  |
| [List Shipping Items](actions/list-shipping-items.md) | read |  |
| [Update Shipping Item](actions/update-shipping-item.md) | update |  |

### State

| Action | Operation | Description |
| --- | --- | --- |
| [List States](actions/list-states.md) | read |  |

### Subsidiary

| Action | Operation | Description |
| --- | --- | --- |
| [List Subsidiaries](actions/list-subsidiaries.md) | read |  |

### Term

| Action | Operation | Description |
| --- | --- | --- |
| [List Terms](actions/list-terms.md) | read |  |

### Transfer Order

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Transfer Order](actions/delete-transfer-order.md) | delete |  |
| [List Transfer Orders](actions/list-transfer-orders.md) | read |  |
| [Update Transfer Order](actions/update-transfer-order.md) | update |  |

### Vendor Bill

| Action | Operation | Description |
| --- | --- | --- |
| [Create Vendor Bill](actions/create-vendor-bill.md) | create |  |
| [Delete Vendor Bill](actions/delete-vendor-bill.md) | delete |  |
| [Delete Vendor Credit](actions/delete-vendor-credit.md) | delete |  |
| [List Vendor Bills](actions/list-vendor-bills.md) | read |  |
| [List Vendor Credits](actions/list-vendor-credits.md) | read |  |
| [Update Vendor Bill](actions/update-vendor-bill.md) | update |  |
| [Update Vendor Credit](actions/update-vendor-credit.md) | update |  |

### Vendor Return Authorization

| Action | Operation | Description |
| --- | --- | --- |
| [List Vendor Return Authorizations](actions/list-vendor-return-authorizations.md) | read |  |

### Work Order

| Action | Operation | Description |
| --- | --- | --- |
| [Create Work Order](actions/create-work-order.md) | create |  |
| [List Work Orders](actions/list-work-orders.md) | read |  |
| [Update Work Order](actions/update-work-order.md) | update |  |

