# Add Purchase Order Line Items with Ramp

## Endpoint

- **Method:** `POST`
- **Path:** `purchase-orders/:purchaseOrderId/line-items`
- **Base URL:** `https://{environment}/developer/v1/`
- **Official documentation:** [Add Purchase Order Line Items](https://docs.ramp.com/developer-api/v1/api/purchase-orders#post-developer-v1-purchase-orders-purchase-order-id-line-items)

## Parameters

| Parameter | Location | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `purchaseOrderId` | path | `string` | yes | Ramp UUID of the purchase order. Use its ID, not the order number. |
| `line_items[]` | body | `array<object>` | yes | Enter each line with its unit price and quantity. |
| `line_items[].unit_price` | body | `string` | yes | Enter the price per unit as a decimal string. |
| `line_items[].unit_quantity` | body | `string` | yes | Enter the quantity as a decimal string. Fractional quantities are supported. |
| `line_items[].description` | body | `string` | no | Describe the goods or services on this line. |
| `line_items[].external_id` | body | `string` | no | Your identifier for this line. It must be unique within the order and cannot be changed later. |
| `line_items[].start_date` | body | `string` | no | First spending date for this line in YYYY-MM-DD format. |
| `line_items[].end_date` | body | `string` | no | Last spending date for this line in YYYY-MM-DD format. |
| `line_items[].withholding_rate` | body | `string` | no | Overrides the order rate for this line. Enter a decimal from 0 up to but excluding 1. For example, 0.10 means 10%. |
| `line_items[].accounting_field_selections[]` | body | `array<object>` | no | Code this line with accounting selections. Each selection needs a field external ID and either an option external ID or free form text. |
| `line_items[].accounting_field_selections[].field_external_id` | body | `string` | no | Required for each selection. Enter the accounting field ID from the external system. |
| `line_items[].accounting_field_selections[].field_option_external_id` | body | `string` | no | Enter the external ID of the selected option. Required when free form text is omitted. |
| `line_items[].accounting_field_selections[].free_form_text` | body | `string` | no | Enter a nonempty value when no option ID is supplied. Use YYYY-MM-DD for date fields. |
