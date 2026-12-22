# <img src="https://images.mindcloud.co/apps/icons/v_1744240433900.png" alt="Viewpoint Spectrum logo" width="28" height="28"> Viewpoint Spectrum: Universal API

Web-based construction ERP solution with leading-edge tools

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/viewpointSpectrum/latest
- **Actions:** 26
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.viewpoint.com/resource-library/spectrum
- **Vendor API docs:** https://help.trimble.com/en/spectrum/spectrum/api-web-services/api-web-services

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Vendors](actions/list-vendors.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/viewpointSpectrum/actions/list-vendors/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (26)

### Customers

| Action | Operation | Description |
| --- | --- | --- |
| [Create Customer](actions/create-customer.md) | create |  |
| [Create Vendor Invoice (SOAP)](actions/create-vendor-invoice-soap.md) | create |  |
| [Create Vendor (SOAP)](actions/create-vendor-soap.md) | create |  |
| [Get Customers](actions/get-customers.md) | read |  |
| [List Customers](actions/list-customers.md) | read |  |
| [List Employee](actions/list-employee.md) | read |  |
| [Update Customer](actions/update-customer.md) | update |  |
| [Upsert Customer Bill-To](actions/upsert-customer-bill-to.md) | create |  |

### Invoices

| Action | Operation | Description |
| --- | --- | --- |
| [Add Work Order Site Address](actions/add-work-order-site-address.md) | create |  |
| [Create AR Customer Invoice Multi-Line](actions/create-ar-customer-invoice-multi-line.md) | create |  |
| [Create Customer Invoice](actions/create-customer-invoice.md) | create |  |
| [Create Vendor Invoice](actions/create-vendor-invoice.md) | create |  |
| [Create Vendor Invoice Multi-Line](actions/create-vendor-invoice-multi-line.md) | create |  |
| [Create Work Orders](actions/create-work-orders.md) | create |  |

### Item Receipts

| Action | Operation | Description |
| --- | --- | --- |
| [Add Cash Receipts](actions/add-cash-receipts.md) | create |  |

### Jobs

| Action | Operation | Description |
| --- | --- | --- |
| [Create Job](actions/create-job.md) | create |  |
| [Create Phase](actions/create-phase.md) | create |  |

### Journal Entries

| Action | Operation | Description |
| --- | --- | --- |
| [Add G/L Journal Entry](actions/add-gl-journal-entry.md) | create | Adds one line to a G/L journal entry batch in Spectrum. Lines sent with the same GUID form one balanced journal. |

### Other

| Action | Operation | Description |
| --- | --- | --- |
| [Add Cash Receipts (SOAP)](actions/add-cash-receipts-soap.md) | create |  |

### Purchase Orders

| Action | Operation | Description |
| --- | --- | --- |
| [Create Purchase Order](actions/create-purchase-order.md) | create |  |

### Vendors

| Action | Operation | Description |
| --- | --- | --- |
| [Create Vendor](actions/create-vendor.md) | create |  |
| [List Vendors](actions/list-vendors.md) | read |  |
| [Send Timesheet (SOAP)](actions/send-timesheet-soap.md) | create |  |
| [Update Vendor](actions/update-vendor.md) | update |  |
| [Update Vendor (SOAP)](actions/update-vendor-soap.md) | update |  |

### Wsdl

| Action | Operation | Description |
| --- | --- | --- |
| [Get WSDL](actions/get-wsdl.md) | read |  |

