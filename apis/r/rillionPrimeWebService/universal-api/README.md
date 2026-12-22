# <img src="https://images.mindcloud.co/apps/icons/rillion-prime-web-service_1785258584935.png" alt="Rillion Prime Web Service logo" width="28" height="28"> Rillion Prime Web Service: Universal API

Exchange invoices, purchase orders, and master data with Rillion Prime AP automation through its SOAP web service.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/rillionPrimeWebService/latest
- **Category:** Commerce / Accounting
- **Actions:** 56
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.rillion.com
- **Vendor API docs:** https://support.rillion.com

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Count Account Coded Invoices](actions/count-account-coded-invoices.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rillionPrimeWebService/actions/count-account-coded-invoices/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "invoiceSeries": "string",
    "invoiceNo": 1
  }
}'
```

## Actions (56)

### Accounting Periods

| Action | Operation | Description |
| --- | --- | --- |
| [Insert Period](actions/insert-period.md) | create | Insert an accounting period into the Prime register queue. |

### Assets

| Action | Operation | Description |
| --- | --- | --- |
| [Insert Asset](actions/insert-asset.md) | create | Insert an asset into the Prime register queue. |
| [Insert Asset Type](actions/insert-asset-type.md) | create | Insert an asset type into the Prime register queue. |

### Audit Logs

| Action | Operation | Description |
| --- | --- | --- |
| [Insert Event Log](actions/insert-event-log.md) | create | Write an event log entry in Rillion Prime. |

### Categories

| Action | Operation | Description |
| --- | --- | --- |
| [Get Commodity](actions/get-commodity.md) | read | Get one commodity by identifier. |
| [Insert Commodity](actions/insert-commodity.md) | create | Insert a commodity into the Prime register queue. |
| [List Commodities](actions/list-commodities.md) | read | List commodities in Rillion Prime. |

### Code Relation

| Action | Operation | Description |
| --- | --- | --- |
| [Insert Code Relation](actions/insert-code-relation.md) | create | Insert a coding relation into the Prime register queue. |

### Companies

| Action | Operation | Description |
| --- | --- | --- |
| [Insert Company](actions/insert-company.md) | create | Insert a company into the Prime register queue. |
| [List Companies](actions/list-companies.md) | read | List the company identifiers available in the connected Rillion Prime environment. |
| [List Company Data](actions/list-company-data.md) | read | List configuration data for one company in Rillion Prime. |

### Custom Setting

| Action | Operation | Description |
| --- | --- | --- |
| [Insert Custom Setting](actions/insert-custom-setting.md) | create | Insert a custom setting in Rillion Prime. Administrative operation — changes Prime configuration. Undocumented details: confirm with… |
| [List Custom Settings](actions/list-custom-settings.md) | read | List custom settings in Rillion Prime. Administrative operation. |
| [Update Custom Setting](actions/update-custom-setting.md) | update | Update a custom setting in Rillion Prime. Administrative operation — changes Prime configuration. Undocumented details: confirm with… |

### Dimensions

| Action | Operation | Description |
| --- | --- | --- |
| [Insert Object](actions/insert-object.md) | create | Insert an accounting object (coding dimension value) into the Prime register queue. |
| [Insert Object Type](actions/insert-object-type.md) | create | Insert an accounting object type (coding dimension) into the Prime register queue. |

### Emails

| Action | Operation | Description |
| --- | --- | --- |
| [Send Email](actions/send-email.md) | create | Send an email through Rillion Prime. Side-effectful — Prime delivers the email to its recipients. |

### Environments

| Action | Operation | Description |
| --- | --- | --- |
| [List Environment Data](actions/list-environment-data.md) | read | List configuration data for the connected Rillion Prime environment. |
| [List Environments](actions/list-environments.md) | read | List the Rillion Prime environment names available to the connected login. |

### Erp

| Action | Operation | Description |
| --- | --- | --- |
| [List ERPs](actions/list-erps.md) | read | List the ERP systems configured in Rillion Prime. |

### Exchange Rates

| Action | Operation | Description |
| --- | --- | --- |
| [Insert Currency](actions/insert-currency.md) | create | Insert a currency exchange rate into the Prime register queue. |

### Goods Receipts

| Action | Operation | Description |
| --- | --- | --- |
| [Insert Purchase Order Delivery](actions/insert-purchase-order-delivery.md) | create | Register a delivery against a purchase order in Prime. |
| [Insert Purchase Order Receipt](actions/insert-purchase-order-receipt.md) | create | Insert a purchase order receipt in Prime. |

### Holiday

| Action | Operation | Description |
| --- | --- | --- |
| [Insert Holiday](actions/insert-holiday.md) | create | Insert a holiday calendar entry into the Prime register queue. |

### Invoices

| Action | Operation | Description |
| --- | --- | --- |
| [Count Account Coded Invoices](actions/count-account-coded-invoices.md) | read | Count how many times an invoice has been account coded. |
| [Get Invoice Image](actions/get-invoice-image.md) | read | Get the stored image files for one invoice. |
| [Insert Invoice](actions/insert-invoice.md) | create | Insert an invoice into the Prime invoice queue. |
| [Insert Invoice Receipt by UQ](actions/insert-invoice-receipt-by-uq.md) | create | Insert an invoice receipt identified by its unique key (company, supplier, supplier invoice number). |
| [List Invoices](actions/list-invoices.md) | read | List invoices from the Prime invoice queue. |
| [List Invoices ERP](actions/list-invoices-erp.md) | read | List invoices from the Prime invoice queue for one ERP. |
| [List Invoices for Update in ERP](actions/list-invoices-for-update-in-erp.md) | read | List invoices with updated account coding that should be updated in the ERP. |
| [List Invoices Missing Payment Date](actions/list-invoices-missing-payment-date.md) | read | List invoices that have no payment date registered in Prime. |
| [List Invoices Ready for Deletion](actions/list-invoices-ready-for-deletion.md) | read | List invoices marked ready for deletion in the Prime invoice queue. |
| [List Invoices Ready for Deletion ERP](actions/list-invoices-ready-for-deletion-erp.md) | read | List invoices marked ready for deletion for one ERP. |
| [List Invoices Ready for Final Recording](actions/list-invoices-ready-for-final-recording.md) | read | List approved invoices ready for definite recording in the ERP. |
| [List Invoices Ready for Final Recording ERP](actions/list-invoices-ready-for-final-recording-erp.md) | read | List approved invoices ready for definite recording for one ERP. |
| [List Invoices Ready for Preliminary Recording](actions/list-invoices-ready-for-preliminary-recording.md) | read | List invoices ready for preliminary recording in the ERP. |
| [List Invoices Ready for Preliminary Recording ERP](actions/list-invoices-ready-for-preliminary-recording-erp.md) | read | List invoices ready for preliminary recording for one ERP. |
| [Send Invoice Reply](actions/send-invoice-reply.md) | update | Confirm back to Prime how an exported invoice was processed in the ERP. |
| [Set Invoice Payment Date](actions/set-invoice-payment-date.md) | update | Register the payment date for an invoice in Prime. |
| [Set Invoice Payment Date by UQ](actions/set-invoice-payment-date-by-uq.md) | update | Register the payment date for an invoice identified by its unique key. |

### Items

| Action | Operation | Description |
| --- | --- | --- |
| [Insert Item](actions/insert-item.md) | create | Insert a purchasing item into the Prime register queue. |
| [List Items](actions/list-items.md) | read | List purchasing items in Rillion Prime. |

### Ledger Accounts

| Action | Operation | Description |
| --- | --- | --- |
| [Insert Account](actions/insert-account.md) | create | Insert a general ledger account into the Prime register queue. |

### Purchase Orders

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Purchase Order](actions/delete-purchase-order.md) | delete | Delete a purchase order from Prime. Undocumented in the vendor guide — confirm semantics with Rillion before production use. |
| [Insert Purchase Order](actions/insert-purchase-order.md) | create | Insert a purchase order into the Prime purchase order queue. |
| [List Purchase Orders](actions/list-purchase-orders.md) | read | List purchase orders from the Prime purchase order queue by status. |
| [List Purchase Orders ERP](actions/list-purchase-orders-erp.md) | read | List purchase orders from the Prime purchase order queue by status for one ERP. |
| [Synchronize Purchase Order](actions/synchronize-purchase-order.md) | update | Synchronize an existing purchase order in Prime with the ERP version. Undocumented in the vendor guide — confirm semantics with Rillion… |

### Queues

| Action | Operation | Description |
| --- | --- | --- |
| [List Item Queues](actions/list-item-queues.md) | read | List entries in the Prime item queue. |
| [Process Item Queue](actions/process-item-queue.md) | update | Trigger processing of the Prime item queue. Administrative operation — understand queue state before running. |

### Roles

| Action | Operation | Description |
| --- | --- | --- |
| [Insert User Profile Role](actions/insert-user-profile-role.md) | create | Insert a user profile role assignment into the Prime register queue. Administrative operation. |

### System

| Action | Operation | Description |
| --- | --- | --- |
| [Get Version](actions/get-version.md) | read | Get the Rillion Prime web service version. |

### Tax Codes

| Action | Operation | Description |
| --- | --- | --- |
| [Insert VAT Code](actions/insert-vat-code.md) | create | Insert a VAT code into the Prime register queue. |

### Vendors

| Action | Operation | Description |
| --- | --- | --- |
| [Insert Supplier](actions/insert-supplier.md) | create | Insert a supplier into the Prime register queue. |

### Workflows

| Action | Operation | Description |
| --- | --- | --- |
| [Insert Dynamic Flow](actions/insert-dynamic-flow.md) | create | Insert a dynamic approval flow into the Prime register queue. |

