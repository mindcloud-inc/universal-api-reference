# Microsoft Dynamics 365 BC Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model Microsoft Dynamics 365 BC expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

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

## Microsoft Dynamics 365 BC actions that support pagination

- [Create Credit Memo Itens ODataV4](actions/create-credit-memo-itens-o-data-v4.md)
- [Create Dimension Lines](actions/create-dimension-lines.md)
- [Create Invoice Items Document No ODataV4](actions/create-invoice-items-document-no-o-data-v4.md)
- [Create Sales Invoice Itens ODataV4](actions/create-sales-invoice-itens-o-data-v4.md)
- [Get Aged Transactions](actions/get-aged-transactions.md)
- [Get Inventory By Location SSI](actions/get-inventory-by-location-ssi.md)
- [List Applied Customer Entries ODataV4](actions/list-applied-customer-entries-o-data-v4.md)
- [List Bank Deposits Line ODataV4](actions/list-bank-deposits-line-o-data-v4.md)
- [List Bank Deposits ODataV4](actions/list-bank-deposits-o-data-v4.md)
- [List Companies](actions/list-companies.md)
- [List Credit Memo ODataV4](actions/list-credit-memo-o-data-v4.md)
- [List Customer Ledger Entries ODataV4](actions/list-customer-ledger-entries-o-data-v4.md)
- [List Customer Payment ODataV4 API V2](actions/list-customer-payment-o-data-v4-apiv2.md)
- [List Customers](actions/list-customers.md)
- [List Customers ODataV4](actions/list-customers-o-data-v4.md)
- [List Customers SSI](actions/list-customers-ssi.md)
- [List Default Dimension by Vendor](actions/list-default-dimension-by-vendor.md)
- [List Detailed Customer Ledger Entries ODataV4](actions/list-detailed-customer-ledger-entries-o-data-v4.md)
- [List Dimension Lines](actions/list-dimension-lines.md)
- [List Employees ODataV4](actions/list-employees-o-data-v4.md)
- [List General Journal ODataV4](actions/list-general-journal-o-data-v4.md)
- [List Invoice Items Document No ODataV4](actions/list-invoice-items-document-no-o-data-v4.md)
- [List Items](actions/list-items.md)
- [List Journal Lines Payments ODataV4](actions/list-journal-lines-payments-o-data-v4.md)
- [List Payments Terms](actions/list-payments-terms.md)
- [List Payroll Journal ODataV4](actions/list-payroll-journal-o-data-v4.md)
- [List Projects](actions/list-projects.md)
- [List Purchase Credit Memo](actions/list-purchase-credit-memo.md)
- [List Purchase Invoice](actions/list-purchase-invoice.md)
- [List Purchase Order Lines](actions/list-purchase-order-lines.md)
- [List Purchase Orders](actions/list-purchase-orders.md)
- [List Sales Invoice](actions/list-sales-invoice.md)
- [List Sales Invoice Itens ODataV4](actions/list-sales-invoice-itens-o-data-v4.md)
- [List Sales Invoice Line Items](actions/list-sales-invoice-line-items.md)
- [List Sales Invoice ODataV4](actions/list-sales-invoice-o-data-v4.md)
- [List Sales Order Lines](actions/list-sales-order-lines.md)
- [List Sales Orders](actions/list-sales-orders.md)
- [List Sales Orders SSI](actions/list-sales-orders-ssi.md)
- [List Sales People Purchasers](actions/list-sales-people-purchasers.md)
- [List Ship-to Addresses SSI  Odata](actions/list-ship-to-addresses-ssi-odata.md)
- [List Vendor Purchase Credit Memo Lines ODataV4](actions/list-vendor-purchase-credit-memo-lines-o-data-v4.md)
- [List Vendor Purchase Credit Memo ODataV4](actions/list-vendor-purchase-credit-memo-o-data-v4.md)
- [List Vendor Purchase Invoices Lines ODataV4](actions/list-vendor-purchase-invoices-lines-o-data-v4.md)
- [List Vendor Purchase Invoices ODataV4](actions/list-vendor-purchase-invoices-o-data-v4.md)
- [List Vendors](actions/list-vendors.md)
- [Patch Sales Invoice Itens ODataV4](actions/patch-sales-invoice-itens-o-data-v4.md)
- [Update Dimension Lines](actions/update-dimension-lines.md)
