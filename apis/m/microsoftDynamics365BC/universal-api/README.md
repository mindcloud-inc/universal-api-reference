# <img src="https://images.mindcloud.co/apps/icons/365_1776859891830.png" alt="Microsoft Dynamics 365 BC logo" width="28" height="28"> Microsoft Dynamics 365 BC: Universal API

Microsoft Dynamics 365 Business Central

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/microsoftDynamics365BC/latest
- **Category:** Commerce / ERP
- **Actions:** 100
- **OpenAPI specification:** [openapi.json](openapi.json)

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Create Credit Memo Itens ODataV4](actions/create-credit-memo-itens-o-data-v4.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/microsoftDynamics365BC/actions/create-credit-memo-itens-o-data-v4/run" \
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

### Addresses

| Action | Operation | Description |
| --- | --- | --- |
| [Create Ship-To Addresses ODataV4](actions/create-ship-to-addresses-o-data-v4.md) | create |  |
| [Create Ship-to Addresses SSI](actions/create-ship-to-addresses-ssi.md) | create |  |
| [Get Inventory By Location SSI](actions/get-inventory-by-location-ssi.md) | read |  |
| [Get Ship-to Addresses SSI](actions/get-ship-to-addresses-ssi.md) | read |  |
| [List Ship-to Addresses SSI  Odata](actions/list-ship-to-addresses-ssi-odata.md) | read |  |
| [Update Ship-to Addresses SSI](actions/update-ship-to-addresses-ssi.md) | update |  |
| [Update Ship-to Addresses SSI ODataV4](actions/update-ship-to-addresses-ssio-data-v4.md) | create |  |

### Company Infos

| Action | Operation | Description |
| --- | --- | --- |
| [List Companies](actions/list-companies.md) | read |  |
| [List Purchase Credit Memo](actions/list-purchase-credit-memo.md) | read |  |
| [List Purchase Invoice](actions/list-purchase-invoice.md) | read |  |
| [List Sales People Purchasers](actions/list-sales-people-purchasers.md) | read |  |

### Customers

| Action | Operation | Description |
| --- | --- | --- |
| [Create Costumer ODataV4](actions/create-costumer-o-data-v4.md) | create |  |
| [Create Customer](actions/create-customer.md) | create |  |
| [Create Customer ODataV4 - With Address 2](actions/create-customer-o-data-v4-with-address2.md) | create |  |
| [Create Customer SSI](actions/create-customer-ssi.md) | create |  |
| [List Customer Payment ODataV4 API V2](actions/list-customer-payment-o-data-v4-apiv2.md) | read |  |
| [List Customers](actions/list-customers.md) | read |  |
| [List Customers ODataV4](actions/list-customers-o-data-v4.md) | read |  |
| [List Customers SSI](actions/list-customers-ssi.md) | read |  |
| [List Default Dimension by Vendor](actions/list-default-dimension-by-vendor.md) | read |  |
| [List Employees ODataV4](actions/list-employees-o-data-v4.md) | read |  |
| [List Payments Terms](actions/list-payments-terms.md) | read |  |
| [List Projects](actions/list-projects.md) | read |  |
| [List Vendors](actions/list-vendors.md) | read |  |
| [Post Journal Lines](actions/post-journal-lines.md) | update |  |
| [Update Costumer ODataV4](actions/update-costumer-o-data-v4.md) | update |  |
| [Update Costumer ODataV4 - With Address 2](actions/update-costumer-o-data-v4-with-address2.md) | update |  |
| [Update Costumer SSI](actions/update-costumer-ssi.md) | update |  |
| [Update Dimension](actions/update-dimension.md) | update |  |

### Invoice Lines

| Action | Operation | Description |
| --- | --- | --- |
| [Create Invoice Items Document No ODataV4](actions/create-invoice-items-document-no-o-data-v4.md) | read |  |
| [List Invoice Items Document No ODataV4](actions/list-invoice-items-document-no-o-data-v4.md) | read |  |

### Invoices

| Action | Operation | Description |
| --- | --- | --- |
| [Create Credit Memo](actions/create-credit-memo.md) | create |  |
| [Create Credit Memo Line Item](actions/create-credit-memo-line-item.md) | create |  |
| [Create Sales Invoice Line Item](actions/create-sales-invoice-line-item.md) | create |  |
| [Create Sales Invoices](actions/create-sales-invoices.md) | create |  |
| [Delete Sales Invoice Line Item](actions/delete-sales-invoice-line-item.md) | delete |  |
| [List Sales Invoice](actions/list-sales-invoice.md) | read |  |
| [List Sales Invoice Line Items](actions/list-sales-invoice-line-items.md) | read |  |
| [Post Credit Memo](actions/post-credit-memo.md) | create |  |
| [Post Sales Invoice](actions/post-sales-invoice.md) | create |  |
| [Update Sales Invoices](actions/update-sales-invoices.md) | create |  |

### Items

| Action | Operation | Description |
| --- | --- | --- |
| [Get Item](actions/get-item.md) | read |  |

### Other

| Action | Operation | Description |
| --- | --- | --- |
| [Create Project Job Planning Lines ODataV4](actions/create-project-job-planning-lines-o-data-v4.md) | create |  |
| [Create Project Job Task Lines ODataV4](actions/create-project-job-task-lines-o-data-v4.md) | create |  |
| [List Items](actions/list-items.md) | read |  |
| [Update Project](actions/update-project.md) | update |  |

### Payments

| Action | Operation | Description |
| --- | --- | --- |
| [Create Bank Deposit Lines ODataV4](actions/create-bank-deposit-lines-o-data-v4.md) | create |  |
| [Create Bank Deposit ODataV4](actions/create-bank-deposit-o-data-v4.md) | create |  |
| [Create Credit Memo Itens ODataV4](actions/create-credit-memo-itens-o-data-v4.md) | read |  |
| [Create Dimension Lines](actions/create-dimension-lines.md) | read |  |
| [Create General Journal ODataV4](actions/create-general-journal-o-data-v4.md) | create |  |
| [Create Journal Line ODataV4](actions/create-journal-line-o-data-v4.md) | create |  |
| [Create Sales Invoice Itens ODataV4](actions/create-sales-invoice-itens-o-data-v4.md) | read |  |
| [Create Sales Invoice ODataV4](actions/create-sales-invoice-o-data-v4.md) | create |  |
| [Create Sales Invoice Using Customer No Only](actions/create-sales-invoice-using-customer-no-only.md) | create | Removed param Sell_to_Customer_Name |
| [Get Aged Transactions](actions/get-aged-transactions.md) | read |  |
| [List Applied Customer Entries ODataV4](actions/list-applied-customer-entries-o-data-v4.md) | read |  |
| [List Bank Deposits Line ODataV4](actions/list-bank-deposits-line-o-data-v4.md) | read |  |
| [List Bank Deposits ODataV4](actions/list-bank-deposits-o-data-v4.md) | read |  |
| [List Credit Memo ODataV4](actions/list-credit-memo-o-data-v4.md) | read |  |
| [List Customer Ledger Entries ODataV4](actions/list-customer-ledger-entries-o-data-v4.md) | read |  |
| [List Detailed Customer Ledger Entries ODataV4](actions/list-detailed-customer-ledger-entries-o-data-v4.md) | read |  |
| [List Dimension Lines](actions/list-dimension-lines.md) | read |  |
| [List General Journal ODataV4](actions/list-general-journal-o-data-v4.md) | read |  |
| [List Journal Lines Payments ODataV4](actions/list-journal-lines-payments-o-data-v4.md) | read |  |
| [List Payroll Journal ODataV4](actions/list-payroll-journal-o-data-v4.md) | read |  |
| [List Sales Invoice Itens ODataV4](actions/list-sales-invoice-itens-o-data-v4.md) | read |  |
| [List Sales Invoice ODataV4](actions/list-sales-invoice-o-data-v4.md) | read |  |
| [Patch Sales Invoice Itens ODataV4](actions/patch-sales-invoice-itens-o-data-v4.md) | read |  |
| [Patch Sales Invoice ODataV4](actions/patch-sales-invoice-o-data-v4.md) | create |  |
| [Update Customer Payment ODataV4](actions/update-customer-payment-o-data-v4.md) | create |  |
| [Update Dimension Lines](actions/update-dimension-lines.md) | read |  |

### Purchase Order Lines

| Action | Operation | Description |
| --- | --- | --- |
| [List Purchase Order Lines](actions/list-purchase-order-lines.md) | read |  |

### Purchase Orders

| Action | Operation | Description |
| --- | --- | --- |
| [Get Purchase Order](actions/get-purchase-order.md) | read |  |
| [List Purchase Orders](actions/list-purchase-orders.md) | read |  |

### Sales Order Lines

| Action | Operation | Description |
| --- | --- | --- |
| [List Sales Order Lines](actions/list-sales-order-lines.md) | read |  |

### Sales Orders

| Action | Operation | Description |
| --- | --- | --- |
| [Create Sales Order](actions/create-sales-order.md) | create |  |
| [Create Sales Order SSI](actions/create-sales-order-ssi.md) | create |  |
| [Create Sales Order Line](actions/create-sales-orders-lines.md) | create |  |
| [Get Sales Order](actions/get-sales-order.md) | read |  |
| [List Journal Line](actions/list-journal-line.md) | read |  |
| [List Sales Orders](actions/list-sales-orders.md) | read |  |
| [List Sales Orders Lines SSI](actions/list-sales-orders-lines-ssi.md) | read |  |
| [List Sales Orders SSI](actions/list-sales-orders-ssi.md) | read |  |
| [Ship and Invoice Order](actions/ship-and-invoice-order.md) | create |  |
| [Update Sales Order](actions/update-sales-order.md) | update |  |
| [Update Sales Order SSI](actions/update-sales-order-ssi.md) | create |  |
| [Update Sales Orders Lines](actions/update-sales-orders-lines.md) | update |  |

### Vendor Bills

| Action | Operation | Description |
| --- | --- | --- |
| [Create Vendor Credit Memo Line ODataV4](actions/create-vendor-credit-memo-line-o-data-v4.md) | create |  |
| [Create Vendor Credit Memo ODataV4](actions/create-vendor-credit-memo-o-data-v4.md) | create |  |
| [Create Vendor Purchase Invoice Line ODataV4](actions/create-vendor-purchase-invoice-line-o-data-v4.md) | create |  |
| [Create Vendor Purchase Invoices ODataV4](actions/create-vendor-purchase-invoices-o-data-v4.md) | create |  |
| [Delete Vendor Credit Memo Line ODataV4](actions/delete-vendor-credit-memo-line-o-data-v4.md) | delete |  |
| [Delete Vendor Purchase Invoice Line ODataV4](actions/delete-vendor-purchase-invoice-line-o-data-v4.md) | delete |  |
| [List Vendor Purchase Credit Memo Lines ODataV4](actions/list-vendor-purchase-credit-memo-lines-o-data-v4.md) | read |  |
| [List Vendor Purchase Credit Memo ODataV4](actions/list-vendor-purchase-credit-memo-o-data-v4.md) | read |  |
| [List Vendor Purchase Invoices Lines ODataV4](actions/list-vendor-purchase-invoices-lines-o-data-v4.md) | read |  |
| [List Vendor Purchase Invoices ODataV4](actions/list-vendor-purchase-invoices-o-data-v4.md) | read |  |
| [Update Vendor Credit Memo ODataV4](actions/update-vendor-credit-memo-o-data-v4.md) | update |  |
| [Update Vendor Purchase Invoices ODataV4](actions/update-vendor-purchase-invoices-o-data-v4.md) | update |  |

