# <img src="https://images.mindcloud.co/apps/icons/365_1776859891830.png" alt="Microsoft Dynamics 365 BC logo" width="28" height="28"> Microsoft Dynamics 365 BC: Universal API

Microsoft Dynamics 365 Business Central

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/microsoftDynamics365BC/latest
- **Category:** Commerce / ERP
- **Actions:** 94
- **OpenAPI specification:** [openapi.json](openapi.json)

## Quickstart

Every action below is called through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Create Credit Memo Itens ODataV4](actions/create-credit-memo-itens-o-data-v4.md):

```bash
curl -X GET "https://connect.mindcloud.co/v1/universal/microsoftDynamics365BC/latest/actions/create-credit-memo-itens-o-data-v4?connectionId=$CONNECTION_ID&limit=25&offset=0" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY"
```

## Actions (94)

### Addresses

| Action | Method | Description |
| --- | --- | --- |
| [Create Ship-To Addresses ODataV4](actions/create-ship-to-addresses-o-data-v4.md) | POST |  |
| [Create Ship-to Addresses SSI](actions/create-ship-to-addresses-ssi.md) | POST |  |
| [Get Inventory By Location SSI](actions/get-inventory-by-location-ssi.md) | GET |  |
| [Get Ship-to Addresses SSI](actions/get-ship-to-addresses-ssi.md) | GET |  |
| [List Ship-to Addresses SSI  Odata](actions/list-ship-to-addresses-ssi-odata.md) | GET |  |
| [Update Ship-to Addresses SSI](actions/update-ship-to-addresses-ssi.md) | PUT |  |
| [Update Ship-to Addresses SSI ODataV4](actions/update-ship-to-addresses-ssio-data-v4.md) | POST |  |

### Company Infos

| Action | Method | Description |
| --- | --- | --- |
| [List Companies](actions/list-companies.md) | GET |  |

### Customers

| Action | Method | Description |
| --- | --- | --- |
| [Create Costumer ODataV4](actions/create-costumer-o-data-v4.md) | POST |  |
| [Create Customer](actions/create-customer.md) | POST |  |
| [Create Customer ODataV4 - With Address 2](actions/create-customer-o-data-v4-with-address2.md) | POST |  |
| [Create Customer SSI](actions/create-customer-ssi.md) | POST |  |
| [List Customer Payment ODataV4 API V2](actions/list-customer-payment-o-data-v4-apiv2.md) | GET |  |
| [List Customers](actions/list-customers.md) | GET |  |
| [List Customers ODataV4](actions/list-customers-o-data-v4.md) | GET |  |
| [List Customers SSI](actions/list-customers-ssi.md) | GET |  |
| [List Default Dimension by Vendor](actions/list-default-dimension-by-vendor.md) | GET |  |
| [List Employees ODataV4](actions/list-employees-o-data-v4.md) | GET |  |
| [List Payments Terms](actions/list-payments-terms.md) | GET |  |
| [List Projects](actions/list-projects.md) | GET |  |
| [List Vendors](actions/list-vendors.md) | GET |  |
| [Post Journal Lines](actions/post-journal-lines.md) | PUT |  |
| [Update Costumer ODataV4](actions/update-costumer-o-data-v4.md) | PUT |  |
| [Update Costumer ODataV4 - With Address 2](actions/update-costumer-o-data-v4-with-address2.md) | PUT |  |
| [Update Costumer SSI](actions/update-costumer-ssi.md) | PUT |  |
| [Update Dimension](actions/update-dimension.md) | PUT |  |

### Invoice Lines

| Action | Method | Description |
| --- | --- | --- |
| [Create Invoice Items Document No ODataV4](actions/create-invoice-items-document-no-o-data-v4.md) | GET |  |
| [List Invoice Items Document No ODataV4](actions/list-invoice-items-document-no-o-data-v4.md) | GET |  |

### Invoices

| Action | Method | Description |
| --- | --- | --- |
| [Create Credit Memo](actions/create-credit-memo.md) | POST |  |
| [Create Credit Memo Line Item](actions/create-credit-memo-line-item.md) | POST |  |
| [Create Sales Invoice Line Item](actions/create-sales-invoice-line-item.md) | POST |  |
| [Create Sales Invoices](actions/create-sales-invoices.md) | POST |  |
| [Delete Sales Invoice Line Item](actions/delete-sales-invoice-line-item.md) | DELETE |  |
| [List Sales Invoice](actions/list-sales-invoice.md) | GET |  |
| [List Sales Invoice Line Items](actions/list-sales-invoice-line-items.md) | GET |  |
| [Post Credit Memo](actions/post-credit-memo.md) | POST |  |
| [Post Sales Invoice](actions/post-sales-invoice.md) | POST |  |
| [Update Sales Invoices](actions/update-sales-invoices.md) | POST |  |

### Items

| Action | Method | Description |
| --- | --- | --- |
| [Get Item](actions/get-item.md) | GET |  |

### Other

| Action | Method | Description |
| --- | --- | --- |
| [Create Project Job Planning Lines ODataV4](actions/create-project-job-planning-lines-o-data-v4.md) | POST |  |
| [Create Project Job Task Lines ODataV4](actions/create-project-job-task-lines-o-data-v4.md) | POST |  |
| [List Items](actions/list-items.md) | GET |  |
| [Update Project](actions/update-project.md) | PUT |  |

### Payments

| Action | Method | Description |
| --- | --- | --- |
| [Create Bank Deposit Lines ODataV4](actions/create-bank-deposit-lines-o-data-v4.md) | POST |  |
| [Create Bank Deposit ODataV4](actions/create-bank-deposit-o-data-v4.md) | POST |  |
| [Create Credit Memo Itens ODataV4](actions/create-credit-memo-itens-o-data-v4.md) | GET |  |
| [Create General Journal ODataV4](actions/create-general-journal-o-data-v4.md) | POST |  |
| [Create Journal Line ODataV4](actions/create-journal-line-o-data-v4.md) | POST |  |
| [Create Sales Invoice Itens ODataV4](actions/create-sales-invoice-itens-o-data-v4.md) | GET |  |
| [Create Sales Invoice ODataV4](actions/create-sales-invoice-o-data-v4.md) | POST |  |
| [Create Sales Invoice Using Customer No Only](actions/create-sales-invoice-using-customer-no-only.md) | POST | Removed param Sell_to_Customer_Name |
| [Get Aged Transactions](actions/get-aged-transactions.md) | GET |  |
| [List Applied Customer Entries ODataV4](actions/list-applied-customer-entries-o-data-v4.md) | GET |  |
| [List Bank Deposits Line ODataV4](actions/list-bank-deposits-line-o-data-v4.md) | GET |  |
| [List Bank Deposits ODataV4](actions/list-bank-deposits-o-data-v4.md) | GET |  |
| [List Credit Memo ODataV4](actions/list-credit-memo-o-data-v4.md) | GET |  |
| [List Customer Ledger Entries ODataV4](actions/list-customer-ledger-entries-o-data-v4.md) | GET |  |
| [List Detailed Customer Ledger Entries ODataV4](actions/list-detailed-customer-ledger-entries-o-data-v4.md) | GET |  |
| [List General Journal ODataV4](actions/list-general-journal-o-data-v4.md) | GET |  |
| [List Journal Lines Payments ODataV4](actions/list-journal-lines-payments-o-data-v4.md) | GET |  |
| [List Payroll Journal ODataV4](actions/list-payroll-journal-o-data-v4.md) | GET |  |
| [List Sales Invoice Itens ODataV4](actions/list-sales-invoice-itens-o-data-v4.md) | GET |  |
| [List Sales Invoice ODataV4](actions/list-sales-invoice-o-data-v4.md) | GET |  |
| [Patch Sales Invoice Itens ODataV4](actions/patch-sales-invoice-itens-o-data-v4.md) | GET |  |
| [Patch Sales Invoice ODataV4](actions/patch-sales-invoice-o-data-v4.md) | POST |  |
| [Update Customer Payment ODataV4](actions/update-customer-payment-o-data-v4.md) | POST |  |

### Purchase Order Lines

| Action | Method | Description |
| --- | --- | --- |
| [List Purchase Order Lines](actions/list-purchase-order-lines.md) | GET |  |

### Purchase Orders

| Action | Method | Description |
| --- | --- | --- |
| [Get Purchase Order](actions/get-purchase-order.md) | GET |  |
| [List Purchase Orders](actions/list-purchase-orders.md) | GET |  |

### Sales Order Lines

| Action | Method | Description |
| --- | --- | --- |
| [List Sales Order Lines](actions/list-sales-order-lines.md) | GET |  |

### Sales Orders

| Action | Method | Description |
| --- | --- | --- |
| [Create Sales Order](actions/create-sales-order.md) | POST |  |
| [Create Sales Order SSI](actions/create-sales-order-ssi.md) | POST |  |
| [Create Sales Order Line](actions/create-sales-orders-lines.md) | POST |  |
| [Get Sales Order](actions/get-sales-order.md) | GET |  |
| [List Journal Line](actions/list-journal-line.md) | GET |  |
| [List Sales Orders](actions/list-sales-orders.md) | GET |  |
| [List Sales Orders Lines SSI](actions/list-sales-orders-lines-ssi.md) | GET |  |
| [List Sales Orders SSI](actions/list-sales-orders-ssi.md) | GET |  |
| [Ship and Invoice Order](actions/ship-and-invoice-order.md) | POST |  |
| [Update Sales Order](actions/update-sales-order.md) | PUT |  |
| [Update Sales Order SSI](actions/update-sales-order-ssi.md) | POST |  |
| [Update Sales Orders Lines](actions/update-sales-orders-lines.md) | PUT |  |

### Vendor Bills

| Action | Method | Description |
| --- | --- | --- |
| [Create Vendor Credit Memo Line ODataV4](actions/create-vendor-credit-memo-line-o-data-v4.md) | POST |  |
| [Create Vendor Credit Memo ODataV4](actions/create-vendor-credit-memo-o-data-v4.md) | POST |  |
| [Create Vendor Purchase Invoice Line ODataV4](actions/create-vendor-purchase-invoice-line-o-data-v4.md) | POST |  |
| [Create Vendor Purchase Invoices ODataV4](actions/create-vendor-purchase-invoices-o-data-v4.md) | POST |  |
| [Delete Vendor Credit Memo Line ODataV4](actions/delete-vendor-credit-memo-line-o-data-v4.md) | DELETE |  |
| [Delete Vendor Purchase Invoice Line ODataV4](actions/delete-vendor-purchase-invoice-line-o-data-v4.md) | DELETE |  |
| [List Vendor Purchase Credit Memo Lines ODataV4](actions/list-vendor-purchase-credit-memo-lines-o-data-v4.md) | GET |  |
| [List Vendor Purchase Credit Memo ODataV4](actions/list-vendor-purchase-credit-memo-o-data-v4.md) | GET |  |
| [List Vendor Purchase Invoices Lines ODataV4](actions/list-vendor-purchase-invoices-lines-o-data-v4.md) | GET |  |
| [List Vendor Purchase Invoices ODataV4](actions/list-vendor-purchase-invoices-o-data-v4.md) | GET |  |
| [Update Vendor Credit Memo ODataV4](actions/update-vendor-credit-memo-o-data-v4.md) | PUT |  |
| [Update Vendor Purchase Invoices ODataV4](actions/update-vendor-purchase-invoices-o-data-v4.md) | PUT |  |

