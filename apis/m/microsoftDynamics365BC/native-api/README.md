# Microsoft Dynamics 365 BC: Native API Reference

A consolidated summary of Microsoft Dynamics 365 BC's API configuration and 100 documented operations.

- **REST base URL:** `https://api.businesscentral.dynamics.com/v2.0/{tenantId}/{environment}/api/`
- **REST (Copy) base URL:** `https://api.businesscentral.dynamics.com/v2.0/{tenantId}/{environment}/api/ssi/aapi/`

## Authentication

### OAuth 2.0

### Credentials

- **Tenant Id:** `tenantId` · optional
- **Environment:** `environment` · optional
- **Client Id:** `clientId` · optional
- **Client Secret:** `clientSecret` · optional

Register an OAuth application with the provider to obtain client credentials and configure its redirect URI.

1. Send the user to https://login.microsoftonline.com/{{credentials.tenantId}}/oauth2/v2.0/authorize to approve access.
2. Exchange the returned authorization code with a POST request to https://login.microsoftonline.com/{{credentials.tenantId}}/oauth2/v2.0/token.
3. Send the resulting access token as `Authorization: Bearer <accessToken>` on API requests.

Requested scopes: `https://api.businesscentral.dynamics.com/.default offline_access`.

Refresh expired access tokens with a POST request to https://login.microsoftonline.com/{{credentials.tenantId}}/oauth2/v2.0/token.

[Official authentication documentation](https://learn.microsoft.com/en-us/entra/identity-platform/v2-oauth2-auth-code-flow#request-an-authorization-code)

## API conventions

### REST

Request bodies use JSON.

Shared headers:

| Header | Value |
| --- | --- |
| `Content-Type` | `application/json; charset=utf-8` |

Response data is read from `value`.

### REST (Copy)

Request bodies use JSON.

Shared headers:

| Header | Value |
| --- | --- |
| `Content-Type` | `application/json; charset=utf-8` |

Response data is read from `value`.

## Pagination

- **REST:** Use `$top` in the query string to set the page size (default 100; accepted range 1–20000). Use `$skip` in the query string to choose the result range.
- **REST (Copy):** Use `$top` in the query string to set the page size (default 100; accepted range 1–20000). Use `$skip` in the query string as the record offset.

## Endpoints (100 documented)

| Operation | API | Method & path | Vendor docs |
| --- | --- | --- | --- |
| [Create Bank Deposit Lines ODataV4](actions/create-bank-deposit-lines-o-data-v4.md) | REST | `POST https://api.businesscentral.dynamics.com/v2.0/{{credentials.tenantId}}/{{credentials.environment}}/ODataV4/Company(:company)/MindcloudBankDepositLines` |  |
| [Create Bank Deposit ODataV4](actions/create-bank-deposit-o-data-v4.md) | REST | `POST https://api.businesscentral.dynamics.com/v2.0/{{credentials.tenantId}}/{{credentials.environment}}/ODataV4/Company(:company)/MindcloudBankDepositHeader` |  |
| [Create Costumer ODataV4](actions/create-costumer-o-data-v4.md) | REST | `POST https://api.businesscentral.dynamics.com/v2.0/{{credentials.tenantId}}/{{credentials.environment}}/ODataV4/Company(:companyId)/MindcloudCustomerCard` | [docs](https://learn.microsoft.com/en-us/dynamics365/business-central/dev-itpro/api-reference/v2.0/api/dynamics_customer_update) |
| [Create Credit Memo](actions/create-credit-memo.md) | REST | `POST v2.0/companies(:company_id)/salesCreditMemos` | [docs](https://learn.microsoft.com/en-us/dynamics365/business-central/dev-itpro/api-reference/v2.0/api/dynamics_customer_create) |
| [Create Credit Memo Itens ODataV4](actions/create-credit-memo-itens-o-data-v4.md) | REST | `POST https://api.businesscentral.dynamics.com/v2.0/{{credentials.tenantId}}/{{credentials.environment}}/ODataV4/Company(:company)/MindcloudCreditMemoSalesLines` |  |
| [Create Credit Memo Line Item](actions/create-credit-memo-line-item.md) | REST | `POST v2.0/companies(:company_id)/salesCreditMemos(:creditMemoId)/salesCreditMemoLines` | [docs](https://learn.microsoft.com/en-us/dynamics365/business-central/dev-itpro/api-reference/v2.0/api/dynamics_customer_create) |
| [Create Customer](actions/create-customer.md) | REST | `POST v2.0/companies(:company_id)/customers` | [docs](https://learn.microsoft.com/en-us/dynamics365/business-central/dev-itpro/api-reference/v2.0/api/dynamics_customer_create) |
| [Create Customer ODataV4 - With Address 2](actions/create-customer-o-data-v4-with-address2.md) | REST | `POST https://api.businesscentral.dynamics.com/v2.0/{{credentials.tenantId}}/{{credentials.environment}}/ODataV4/Company(:companyId)/MindcloudCustomerCard` | [docs](https://learn.microsoft.com/en-us/dynamics365/business-central/dev-itpro/api-reference/v2.0/api/dynamics_customer_update) |
| [Create Customer SSI](actions/create-customer-ssi.md) | REST (Copy) | `POST v2.0/companies(:company_id)/customersSSI` | [docs](https://anotepad.com/notes/nih23qmd) |
| [Create Dimension Lines](actions/create-dimension-lines.md) | REST | `POST https://api.businesscentral.dynamics.com/v2.0/{{credentials.tenantId}}/{{credentials.environment}}/api/v2.0/companies(:companyId)/:objectType(:objectId)/dimensionSetLines` |  |
| [Create General Journal ODataV4](actions/create-general-journal-o-data-v4.md) | REST | `POST https://api.businesscentral.dynamics.com/v2.0/{{credentials.tenantId}}/{{credentials.environment}}/ODataV4/Company(:company)/MindcloudGeneralJournal` |  |
| [Create Invoice Items Document No ODataV4](actions/create-invoice-items-document-no-o-data-v4.md) | REST | `POST https://api.businesscentral.dynamics.com/v2.0/{{credentials.tenantId}}/{{credentials.environment}}/ODataV4/Company(:company)/MindcloudItemCard` |  |
| [Create Journal Line ODataV4](actions/create-journal-line-o-data-v4.md) | REST | `POST https://api.businesscentral.dynamics.com/v2.0/{{credentials.tenantId}}/{{credentials.environment}}/ODataV4/Company(:company)/Cash_Receipt_Journals_Excel` |  |
| [Create Project Job Planning Lines ODataV4](actions/create-project-job-planning-lines-o-data-v4.md) | REST | `POST https://api.businesscentral.dynamics.com/v2.0/{{credentials.tenantId}}/{{credentials.environment}}/ODataV4/Company(:company)/Job_Planning_Lines` |  |
| [Create Project Job Task Lines ODataV4](actions/create-project-job-task-lines-o-data-v4.md) | REST | `POST https://api.businesscentral.dynamics.com/v2.0/{{credentials.tenantId}}/{{credentials.environment}}/ODataV4/Company(:company)/Job_Task_Lines` |  |
| [Create Sales Invoice Itens ODataV4](actions/create-sales-invoice-itens-o-data-v4.md) | REST | `POST https://api.businesscentral.dynamics.com/v2.0/{{credentials.tenantId}}/{{credentials.environment}}/ODataV4/Company(:company)/MindcloudSalesInvoiceSalesLines` |  |
| [Create Sales Invoice Line Item](actions/create-sales-invoice-line-item.md) | REST | `POST v2.0/companies({{companyId}})/salesInvoices(:invoiceId)/salesInvoiceLines` |  |
| [Create Sales Invoice ODataV4](actions/create-sales-invoice-o-data-v4.md) | REST | `POST https://api.businesscentral.dynamics.com/v2.0/{{credentials.tenantId}}/{{credentials.environment}}/ODataV4/Company(:company)/MindcloudSalesInvoice` |  |
| [Create Sales Invoice Using Customer No Only](actions/create-sales-invoice-using-customer-no-only.md) | REST | `POST https://api.businesscentral.dynamics.com/v2.0/{{credentials.tenantId}}/{{credentials.environment}}/ODataV4/Company(:company)/MindcloudSalesInvoice` |  |
| [Create Sales Invoices](actions/create-sales-invoices.md) | REST | `POST v2.0/companies({{companyId}})/salesInvoices` |  |
| [Create Sales Order](actions/create-sales-order.md) | REST | `POST companies(:id)/salesOrders` | [docs](https://learn.microsoft.com/en-us/dynamics365/business-central/dev-itpro/api-reference/v2.0/api/dynamics_salesorder_create) |
| [Create Sales Order SSI](actions/create-sales-order-ssi.md) | REST (Copy) | `POST /v2.0/companies(:id)/salesHeadersSSI` | [docs](https://anotepad.com/notes/ccfg4kec) |
| [Create Sales Order Line](actions/create-sales-orders-lines.md) | REST | `POST v2.0/companies(:companyId)/salesOrders(:salesOrderId)/salesOrderLines` | [docs](https://learn.microsoft.com/en-us/dynamics365/business-central/dev-itpro/api-reference/v2.0/api/dynamics_salesorderline_create) |
| [Create Ship-To Addresses ODataV4](actions/create-ship-to-addresses-o-data-v4.md) | REST | `POST https://api.businesscentral.dynamics.com/v2.0/{{credentials.tenantId}}/{{credentials.environment}}/ODataV4/Company(:company)/shipToAddresses` |  |
| [Create Ship-to Addresses SSI](actions/create-ship-to-addresses-ssi.md) | REST (Copy) | `POST v2.0/companies(:company_id)/shipToAddressesSSI` | [docs](https://anotepad.com/notes/x8dnaab8) |
| [Create Vendor Credit Memo Line ODataV4](actions/create-vendor-credit-memo-line-o-data-v4.md) | REST | `POST https://api.businesscentral.dynamics.com/v2.0/{{credentials.tenantId}}/{{credentials.environment}}/ODataV4/Company(:company)/MindcloudPurchaseCreditMemoPurchLines` |  |
| [Create Vendor Credit Memo ODataV4](actions/create-vendor-credit-memo-o-data-v4.md) | REST | `POST https://api.businesscentral.dynamics.com/v2.0/{{credentials.tenantId}}/{{credentials.environment}}/ODataV4/Company(:company)/MindcloudPurchaseCreditMemo` |  |
| [Create Vendor Purchase Invoice Line ODataV4](actions/create-vendor-purchase-invoice-line-o-data-v4.md) | REST | `POST https://api.businesscentral.dynamics.com/v2.0/{{credentials.tenantId}}/{{credentials.environment}}/ODataV4/Company(:company)/MincloudPurchaseInvoicePurchLines` |  |
| [Create Vendor Purchase Invoices ODataV4](actions/create-vendor-purchase-invoices-o-data-v4.md) | REST | `POST https://api.businesscentral.dynamics.com/v2.0/{{credentials.tenantId}}/{{credentials.environment}}/ODataV4/Company(:company)/MincloudPurchaseInvoice` |  |
| [Delete Sales Invoice Line Item](actions/delete-sales-invoice-line-item.md) | REST | `DELETE v2.0/companies(:companyId)/salesInvoices(:salesInvoiceId)/salesInvoiceLines(:lineItemId)` | [docs](https://learn.microsoft.com/en-us/dynamics365/business-central/dev-itpro/api-reference/v2.0/api/dynamics_customer_get) |
| [Delete Vendor Credit Memo Line ODataV4](actions/delete-vendor-credit-memo-line-o-data-v4.md) | REST | `DELETE https://api.businesscentral.dynamics.com/v2.0/{{credentials.tenantId}}/{{credentials.environment}}/ODataV4/Company(:company)/MindcloudPurchaseCreditMemoPurchLines(Document_Type=:Document_Type,Document_No=:Document_No,Line_No=:Line_No)` |  |
| [Delete Vendor Purchase Invoice Line ODataV4](actions/delete-vendor-purchase-invoice-line-o-data-v4.md) | REST | `DELETE https://api.businesscentral.dynamics.com/v2.0/{{credentials.tenantId}}/{{credentials.environment}}/ODataV4/Company(:company)/MincloudPurchaseInvoicePurchLines(Document_Type=:Document_Type,Document_No=:Document_No,Line_No=:Line_No)` |  |
| [Get Aged Transactions](actions/get-aged-transactions.md) | REST | `GET https://api.businesscentral.dynamics.com/v2.0/{{credentials.tenantId}}/{{credentials.environment}}/api/ssi/aapi/v2.0/companies(:companyID)/atsagedAccountsReceivables` |  |
| [Get Inventory By Location SSI](actions/get-inventory-by-location-ssi.md) | REST (Copy) | `GET v2.0/companies(:company_id)/inventoryQtyByLocationsSSI` | [docs](https://anotepad.com/notes/x8dnaab8) |
| [Get Item](actions/get-item.md) | REST | `GET v2.0/companies(:companyId)/items(:itemId)` | [docs](https://learn.microsoft.com/en-us/dynamics365/business-central/dev-itpro/api-reference/v2.0/api/dynamics_item_get) |
| [Get Purchase Order](actions/get-purchase-order.md) | REST | `GET v2.0/companies(:companyId)/purchaseOrders(:purchaseOrderId)` | [docs](https://learn.microsoft.com/en-us/dynamics365/business-central/dev-itpro/api-reference/v2.0/api/dynamics_purchaseorder_get) |
| [Get Sales Order](actions/get-sales-order.md) | REST | `GET v2.0/companies(:companyId)/salesOrders(:salesOrderId)` | [docs](https://learn.microsoft.com/en-us/dynamics365/business-central/dev-itpro/api-reference/v2.0/api/dynamics_salesorder_get) |
| [Get Ship-to Addresses SSI](actions/get-ship-to-addresses-ssi.md) | REST (Copy) | `GET v2.0/companies(:company_id)/shipToAddressesSSI` | [docs](https://anotepad.com/notes/x8dnaab8) |
| [List Applied Customer Entries ODataV4](actions/list-applied-customer-entries-o-data-v4.md) | REST | `GET https://api.businesscentral.dynamics.com/v2.0/{{credentials.tenantId}}/{{credentials.environment}}/ODataV4/Company(:company)/MindCloudAppliedCustomerEntries` |  |
| [List Bank Deposits Line ODataV4](actions/list-bank-deposits-line-o-data-v4.md) | REST | `GET https://api.businesscentral.dynamics.com/v2.0/{{credentials.tenantId}}/{{credentials.environment}}/ODataV4/Company(:company)/MindcloudBankDepositLines` |  |
| [List Bank Deposits ODataV4](actions/list-bank-deposits-o-data-v4.md) | REST | `GET https://api.businesscentral.dynamics.com/v2.0/{{credentials.tenantId}}/{{credentials.environment}}/ODataV4/Company(:company)/MindcloudBankDepositHeader` |  |
| [List Companies](actions/list-companies.md) | REST | `GET v2.0/companies` | [docs](https://learn.microsoft.com/en-us/dynamics365/business-central/dev-itpro/api-reference/v2.0/api/dynamics_company_get) |
| [List Credit Memo ODataV4](actions/list-credit-memo-o-data-v4.md) | REST | `GET https://api.businesscentral.dynamics.com/v2.0/{{credentials.tenantId}}/{{credentials.environment}}/ODataV4/Company(:company)/MindcloudCreditMemo` |  |
| [List Customer Ledger Entries ODataV4](actions/list-customer-ledger-entries-o-data-v4.md) | REST | `GET https://api.businesscentral.dynamics.com/v2.0/{{credentials.tenantId}}/{{credentials.environment}}/ODataV4/Company(:company)/Customer_Ledger_Entries_Excel` |  |
| [List Customer Payment ODataV4 API V2](actions/list-customer-payment-o-data-v4-apiv2.md) | REST | `GET https://api.businesscentral.dynamics.com/v2.0/{{credentials.tenantId}}/{{credentials.environment}}/ODataV4/Company(:company)/MindcloudCustomerPayments` |  |
| [List Customers](actions/list-customers.md) | REST (Copy) | `GET https://api.businesscentral.dynamics.com/v2.0/{{credentials.tenantId}}/{{credentials.environment}}/api/v2.0/companies({{companyId}})/customers` | [docs](https://learn.microsoft.com/en-us/dynamics365/business-central/dev-itpro/api-reference/v2.0/api/dynamics_customer_get) |
| [List Customers ODataV4](actions/list-customers-o-data-v4.md) | REST | `GET https://api.businesscentral.dynamics.com/v2.0/{{credentials.tenantId}}/{{credentials.environment}}/ODataV4/Company(:company)/MindcloudCustomerCard` |  |
| [List Customers SSI](actions/list-customers-ssi.md) | REST (Copy) | `GET v2.0/companies({{companyId}})/CustomersSSI` | [docs](https://learn.microsoft.com/en-us/dynamics365/business-central/dev-itpro/api-reference/v2.0/api/dynamics_customer_get) |
| [List Default Dimension by Vendor](actions/list-default-dimension-by-vendor.md) | REST | `GET https://api.businesscentral.dynamics.com/v2.0/{{credentials.tenantId}}/{{credentials.environment}}/api/v2.0/companies(:company)/vendors(:vendorId)/defaultDimensions` |  |
| [List Detailed Customer Ledger Entries ODataV4](actions/list-detailed-customer-ledger-entries-o-data-v4.md) | REST | `GET https://api.businesscentral.dynamics.com/v2.0/{{credentials.tenantId}}/{{credentials.environment}}/ODataV4/Company(:company)/MindCloudDetailedCustomerLedgerEntries` |  |
| [List Dimension Lines](actions/list-dimension-lines.md) | REST | `GET https://api.businesscentral.dynamics.com/v2.0/{{credentials.tenantId}}/{{credentials.environment}}/api/v2.0/companies(:companyId)/:objectType(:objectId)/dimensionSetLines` |  |
| [List Employees ODataV4](actions/list-employees-o-data-v4.md) | REST | `GET https://api.businesscentral.dynamics.com/v2.0/{{credentials.tenantId}}/{{credentials.environment}}/ODataV4/Company(:companyId)/GravityResources` | [docs](https://learn.microsoft.com/en-us/dynamics365/business-central/dev-itpro/api-reference/v2.0/api/dynamics_customer_get) |
| [List General Journal ODataV4](actions/list-general-journal-o-data-v4.md) | REST | `GET https://api.businesscentral.dynamics.com/v2.0/{{credentials.tenantId}}/{{credentials.environment}}/ODataV4/Company(:company)/MindcloudGeneralJournal` |  |
| [List Invoice Items Document No ODataV4](actions/list-invoice-items-document-no-o-data-v4.md) | REST | `GET https://api.businesscentral.dynamics.com/v2.0/{{credentials.tenantId}}/{{credentials.environment}}/ODataV4/Company(:company)/MindcloudItemCard` |  |
| [List Items](actions/list-items.md) | REST | `GET v2.0/companies({{companyId}})/items` |  |
| [List Journal Line](actions/list-journal-line.md) | REST | `GET v2.0/companies(:company_id)/journals(:journal_id)/journalLines` | [docs](https://learn.microsoft.com/en-us/dynamics365/business-central/dev-itpro/api-reference/v2.0/api/dynamics_salesorder_get) |
| [List Journal Lines Payments ODataV4](actions/list-journal-lines-payments-o-data-v4.md) | REST | `GET https://api.businesscentral.dynamics.com/v2.0/{{credentials.tenantId}}/{{credentials.environment}}/ODataV4/Company(:company)/Cash_Receipt_Journals_Excel` |  |
| [List Payments Terms](actions/list-payments-terms.md) | REST | `GET https://api.businesscentral.dynamics.com/v2.0/{{credentials.tenantId}}/{{credentials.environment}}/api/v2.0/companies(:company)/paymentTerms` |  |
| [List Payroll Journal ODataV4](actions/list-payroll-journal-o-data-v4.md) | REST | `GET https://api.businesscentral.dynamics.com/v2.0/{{credentials.tenantId}}/{{credentials.environment}}/ODataV4/Company(:company)/MindcloudPayrollJournal` |  |
| [List Projects](actions/list-projects.md) | REST | `GET v2.0/companies({{companyId}})/projects` | [docs](https://learn.microsoft.com/en-us/dynamics365/business-central/dev-itpro/api-reference/v2.0/api/dynamics_customer_get) |
| [List Purchase Credit Memo](actions/list-purchase-credit-memo.md) | REST | `GET v2.0/companies(:companyId)/purchaseCreditMemos` | [docs](https://learn.microsoft.com/en-us/dynamics365/business-central/dev-itpro/api-reference/v2.0/api/dynamics_company_get) |
| [List Purchase Invoice](actions/list-purchase-invoice.md) | REST | `GET v2.0/companies(:companyId)/purchaseInvoices` | [docs](https://learn.microsoft.com/en-us/dynamics365/business-central/dev-itpro/api-reference/v2.0/api/dynamics_company_get) |
| [List Purchase Order Lines](actions/list-purchase-order-lines.md) | REST | `GET v2.0/companies(:companyId)/purchaseOrders(:purchaseOrderId)/purchaseOrderLines` | [docs](https://learn.microsoft.com/en-us/dynamics365/business-central/dev-itpro/api-reference/v2.0/api/dynamics_purchaseorderline_get) |
| [List Purchase Orders](actions/list-purchase-orders.md) | REST | `GET v2.0/companies(:companyId)/purchaseOrders` | [docs](https://learn.microsoft.com/en-us/dynamics365/business-central/dev-itpro/api-reference/v2.0/resources/dynamics_purchaseorder) |
| [List Sales Invoice](actions/list-sales-invoice.md) | REST | `GET v2.0/companies(:companyId)/salesInvoices` | [docs](https://learn.microsoft.com/en-us/dynamics365/business-central/dev-itpro/api-reference/v2.0/api/dynamics_customer_get) |
| [List Sales Invoice Itens ODataV4](actions/list-sales-invoice-itens-o-data-v4.md) | REST | `GET https://api.businesscentral.dynamics.com/v2.0/{{credentials.tenantId}}/{{credentials.environment}}/ODataV4/Company(:company)/MindcloudSalesInvoiceSalesLines` |  |
| [List Sales Invoice Line Items](actions/list-sales-invoice-line-items.md) | REST | `GET v2.0/companies({{companyId}})/salesInvoices(:salesInvoiceId)/salesInvoiceLines` | [docs](https://learn.microsoft.com/en-us/dynamics365/business-central/dev-itpro/api-reference/v2.0/api/dynamics_customer_get) |
| [List Sales Invoice ODataV4](actions/list-sales-invoice-o-data-v4.md) | REST | `GET https://api.businesscentral.dynamics.com/v2.0/{{credentials.tenantId}}/{{credentials.environment}}/ODataV4/Company(:company)/MindcloudSalesInvoice` |  |
| [List Sales Order Lines](actions/list-sales-order-lines.md) | REST | `GET v2.0/companies(:companyId)/salesOrders(:salesOrderId)/salesOrderLines` | [docs](https://learn.microsoft.com/en-us/dynamics365/business-central/dev-itpro/api-reference/v2.0/api/dynamics_salesorderline_get) |
| [List Sales Orders](actions/list-sales-orders.md) | REST | `GET v2.0/companies(:companyId)/salesOrders` | [docs](https://learn.microsoft.com/en-us/dynamics365/business-central/dev-itpro/api-reference/v2.0/resources/dynamics_salesorder) |
| [List Sales Orders Lines SSI](actions/list-sales-orders-lines-ssi.md) | REST (Copy) | `GET v2.0/companies(:company_id)/salesLinesSSI` | [docs](https://learn.microsoft.com/en-us/dynamics365/business-central/dev-itpro/api-reference/v2.0/api/dynamics_salesorder_get) |
| [List Sales Orders SSI](actions/list-sales-orders-ssi.md) | REST (Copy) | `GET v2.0/companies(:company_id)/salesHeadersSSI(:id)` | [docs](https://learn.microsoft.com/en-us/dynamics365/business-central/dev-itpro/api-reference/v2.0/api/dynamics_salesorder_get) |
| [List Sales People Purchasers](actions/list-sales-people-purchasers.md) | REST | `GET v2.0/companies(:companyId)/salespeoplePurchasers` | [docs](https://learn.microsoft.com/en-us/dynamics365/business-central/dev-itpro/api-reference/v2.0/api/dynamics_company_get) |
| [List Ship-to Addresses SSI  Odata](actions/list-ship-to-addresses-ssi-odata.md) | REST (Copy) | `GET https://api.businesscentral.dynamics.com/v2.0/{{credentials.tenantId}}/{{credentials.environment}}/ODataV4/Company(:company_id)/shipToAddressesSSI` | [docs](https://anotepad.com/notes/x8dnaab8) |
| [List Vendor Purchase Credit Memo Lines ODataV4](actions/list-vendor-purchase-credit-memo-lines-o-data-v4.md) | REST | `GET https://api.businesscentral.dynamics.com/v2.0/{{credentials.tenantId}}/{{credentials.environment}}/ODataV4/Company(:company)/MindcloudPurchaseCreditMemoPurchLines` |  |
| [List Vendor Purchase Credit Memo ODataV4](actions/list-vendor-purchase-credit-memo-o-data-v4.md) | REST | `GET https://api.businesscentral.dynamics.com/v2.0/{{credentials.tenantId}}/{{credentials.environment}}/ODataV4/Company(:company)/MindcloudPurchaseCreditMemo` |  |
| [List Vendor Purchase Invoices Lines ODataV4](actions/list-vendor-purchase-invoices-lines-o-data-v4.md) | REST | `GET https://api.businesscentral.dynamics.com/v2.0/{{credentials.tenantId}}/{{credentials.environment}}/ODataV4/Company(:company)/MincloudPurchaseInvoicePurchLines` |  |
| [List Vendor Purchase Invoices ODataV4](actions/list-vendor-purchase-invoices-o-data-v4.md) | REST | `GET https://api.businesscentral.dynamics.com/v2.0/{{credentials.tenantId}}/{{credentials.environment}}/ODataV4/Company(:company)/MincloudPurchaseInvoice` |  |
| [List Vendors](actions/list-vendors.md) | REST | `GET https://api.businesscentral.dynamics.com/v2.0/{{credentials.tenantId}}/{{credentials.environment}}/api/v2.0/companies(:company)/vendors` |  |
| [Patch Sales Invoice Itens ODataV4](actions/patch-sales-invoice-itens-o-data-v4.md) | REST | `PATCH https://api.businesscentral.dynamics.com/v2.0/{{credentials.tenantId}}/{{credentials.environment}}/ODataV4/Company(:company)/MindcloudSalesInvoiceSalesLines(Document_Type=':documentType',Document_No=':documentNo',Line_No=:lineNo)` |  |
| [Patch Sales Invoice ODataV4](actions/patch-sales-invoice-o-data-v4.md) | REST | `PATCH https://api.businesscentral.dynamics.com/v2.0/{{credentials.tenantId}}/{{credentials.environment}}/ODataV4/Company(:company)/MindcloudSalesInvoice(Document_Type=':documentType',No=':no')` |  |
| [Post Credit Memo](actions/post-credit-memo.md) | REST | `POST v2.0/companies({{companyId}})/salesCreditMemos({{creditMemoId}})/Microsoft.NAV.post` |  |
| [Post Journal Lines](actions/post-journal-lines.md) | REST | `POST v2.0/companies({{companyId}})/journals({{journalId}})/Microsoft.NAV.post` | [docs](https://learn.microsoft.com/en-us/dynamics365/business-central/dev-itpro/api-reference/v2.0/api/dynamics_customer_get) |
| [Post Sales Invoice](actions/post-sales-invoice.md) | REST | `POST v2.0/companies({{companyId}})/salesInvoices({{invoiceId}})/Microsoft.NAV.post` |  |
| [Ship and Invoice Order](actions/ship-and-invoice-order.md) | REST | `POST v2.0/companies(:companyId)/salesOrders(:orderId)/Microsoft.NAV.shipAndInvoice` |  |
| [Update Costumer ODataV4](actions/update-costumer-o-data-v4.md) | REST | `PATCH https://api.businesscentral.dynamics.com/v2.0/{{credentials.tenantId}}/{{credentials.environment}}/ODataV4/Company(:companyId)/MindcloudCustomerCard(':customerId')` | [docs](https://learn.microsoft.com/en-us/dynamics365/business-central/dev-itpro/api-reference/v2.0/api/dynamics_customer_update) |
| [Update Costumer ODataV4 - With Address 2](actions/update-costumer-o-data-v4-with-address2.md) | REST | `PATCH https://api.businesscentral.dynamics.com/v2.0/{{credentials.tenantId}}/{{credentials.environment}}/ODataV4/Company(:companyId)/MindcloudCustomerCard(':customerId')` | [docs](https://learn.microsoft.com/en-us/dynamics365/business-central/dev-itpro/api-reference/v2.0/api/dynamics_customer_update) |
| [Update Costumer SSI](actions/update-costumer-ssi.md) | REST (Copy) | `PATCH v2.0/companies(:companyId)/customersSSI(:customerId)` | [docs](https://learn.microsoft.com/en-us/dynamics365/business-central/dev-itpro/api-reference/v2.0/api/dynamics_customer_update) |
| [Update Customer Payment ODataV4](actions/update-customer-payment-o-data-v4.md) | REST | `PATCH https://api.businesscentral.dynamics.com/v2.0/{{credentials.tenantId}}/{{credentials.environment}}/ODataV4/Company(:company)/Cash_Receipt_Journals_Excel(Journal_Template_Name=':journalTemplateName',Journal_Batch_Name=':journalBatchName',Line_No=:lineNo)` |  |
| [Update Dimension](actions/update-dimension.md) | REST | `PATCH v2.0/companies({{companyId}})/dimensionValues({{dimensionId}})` | [docs](https://learn.microsoft.com/en-us/dynamics365/business-central/dev-itpro/api-reference/v2.0/api/dynamics_customer_get) |
| [Update Dimension Lines](actions/update-dimension-lines.md) | REST | `PATCH https://api.businesscentral.dynamics.com/v2.0/{{credentials.tenantId}}/{{credentials.environment}}/api/v2.0/companies(:companyId)/:objectType(:objectId)/dimensionSetLines(:dimensionSetLineId)` |  |
| [Update Project](actions/update-project.md) | REST | `PATCH v2.0/companies({{companyId}})/projects(:projectId)` |  |
| [Update Sales Invoices](actions/update-sales-invoices.md) | REST | `PATCH v2.0/companies(:companyId)/salesInvoices(:salesInvoiceId)` |  |
| [Update Sales Order](actions/update-sales-order.md) | REST | `PATCH v2.0/companies(:companyId)/salesOrders(:salesOrderId)` | [docs](https://learn.microsoft.com/en-us/dynamics365/business-central/dev-itpro/api-reference/v2.0/api/dynamics_salesorder_update) |
| [Update Sales Order SSI](actions/update-sales-order-ssi.md) | REST (Copy) | `PATCH /v2.0/companies(:id)/salesHeadersSSI(:salesOrderID)` | [docs](https://anotepad.com/notes/ccfg4kec) |
| [Update Sales Orders Lines](actions/update-sales-orders-lines.md) | REST | `PATCH v2.0/companies(:companyId)/salesOrders(:salesOrderId)/salesOrderLines(:salesOrderLineId)` | [docs](https://learn.microsoft.com/en-us/dynamics365/business-central/dev-itpro/api-reference/v2.0/api/dynamics_salesorderline_create) |
| [Update Ship-to Addresses SSI](actions/update-ship-to-addresses-ssi.md) | REST (Copy) | `PATCH v2.0/companies(:company_id)/shipToAddressesSSI(CustomerNo=':customerNo',Code=':shipToAddressCode')` | [docs](https://anotepad.com/notes/x8dnaab8) |
| [Update Ship-to Addresses SSI ODataV4](actions/update-ship-to-addresses-ssio-data-v4.md) | REST (Copy) | `PATCH https://api.businesscentral.dynamics.com/v2.0/{{credentials.tenantId}}/{{credentials.environment}}/ODataV4/Company(:company_id)/shipToAddresses(Customer_No=':Customer_No',Code=':Code')` | [docs](https://anotepad.com/notes/x8dnaab8) |
| [Update Vendor Credit Memo ODataV4](actions/update-vendor-credit-memo-o-data-v4.md) | REST | `PATCH https://api.businesscentral.dynamics.com/v2.0/{{credentials.tenantId}}/{{credentials.environment}}/ODataV4/Company(:company)/MindcloudPurchaseCreditMemo(Document_Type=:Document_Type,No=:No)` |  |
| [Update Vendor Purchase Invoices ODataV4](actions/update-vendor-purchase-invoices-o-data-v4.md) | REST | `PATCH https://api.businesscentral.dynamics.com/v2.0/{{credentials.tenantId}}/{{credentials.environment}}/ODataV4/Company(:company)/MincloudPurchaseInvoice(No=:No,Document_Type=:Document_Type)` |  |
