# Delete Invoice Item with ServiceTitan

## Endpoint

- **Method:** `DELETE`
- **Path:** `accounting/v2/tenant/{tenant}/invoices/:invoiceId/items/:itemId`
- **Base URL:** `https://{baseUrl}/`
- **Official documentation:** [Delete Invoice Item](https://developer.servicetitan.io/docs/apis/tenant-accounting-v2/endpoints/Invoices_DeleteInvoiceItem)

## Parameters

| Parameter | Location | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `invoiceId` | path | `number` | yes | ServiceTitan invoice ID. |
| `itemId` | path | `number` | yes | ID of the item to remove from the invoice. ServiceTitan also returns success when the item no longer exists; re-read the invoice to confirm the removal. |
