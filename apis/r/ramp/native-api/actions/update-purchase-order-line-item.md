# Update Purchase Order Line Item with Ramp

## Endpoint

- **Method:** `PATCH`
- **Path:** `purchase-orders/:purchaseOrderId/line-items/:lineItemId`
- **Base URL:** `https://{environment}/developer/v1/`
- **Official documentation:** [Update Purchase Order Line Item](https://docs.ramp.com/developer-api/v1/api/purchase-orders#patch-developer-v1-purchase-orders-purchase-order-id-line-items-line-item-id)

## Parameters

| Parameter | Location | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `purchaseOrderId` | path | `string` | yes | Ramp UUID of the purchase order. Use its ID, not the order number. |
| `lineItemId` | path | `string` | yes | Ramp ID of the line belonging to this purchase order. |
| `unit_price` | body | `string` | no | Enter the price per unit as a decimal string. |
| `unit_quantity` | body | `string` | no | Enter the quantity as a decimal string. Fractional quantities are supported. |
| `description` | body | `string` | no | Describe the goods or services on this line. |
| `start_date` | body | `string` | no | First spending date for this line in YYYY-MM-DD format. |
| `end_date` | body | `string` | no | Last spending date for this line in YYYY-MM-DD format. |
| `withholding_rate` | body | `string` | no | Overrides the order rate for this line. Enter a decimal from 0 up to but excluding 1. For example, 0.10 means 10%. |
| `accounting_field_selections[]` | body | `array<object>` | no | Replaces all selections. Include the field external ID and an option external ID or free form text for each entry. |
| `accounting_field_selections[].field_external_id` | body | `string` | no | Required for each selection. Enter the accounting field ID from the external system. |
| `accounting_field_selections[].field_option_external_id` | body | `string` | no | Enter the external ID of the selected option. Required when free form text is omitted. |
| `accounting_field_selections[].free_form_text` | body | `string` | no | Enter a nonempty value when no option ID is supplied. Use YYYY-MM-DD for date fields. |
