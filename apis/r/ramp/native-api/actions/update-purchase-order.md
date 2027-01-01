# Update Purchase Order with Ramp

## Endpoint

- **Method:** `PATCH`
- **Path:** `purchase-orders/:purchaseOrderId`
- **Base URL:** `https://{environment}/developer/v1/`
- **Official documentation:** [Update Purchase Order](https://docs.ramp.com/developer-api/v1/api/purchase-orders#patch-developer-v1-purchase-orders-purchase-order-id)

## Parameters

| Parameter | Location | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `purchaseOrderId` | path | `string` | yes | Ramp UUID of the purchase order. Use its ID, not the order number. |
| `name` | body | `string` | no | Enter a name containing a non-space character. Omit to preserve the current name. Ramp accepts JSON null to clear it. |
| `memo` | body | `string` | no | Additional information about the order. |
| `owner_id` | body | `string` | no | Ramp UUID of the new owner of the approved order. |
| `spend_start_date` | body | `string` | no | First spending date for the order in YYYY-MM-DD format. |
| `spend_end_date` | body | `string` | no | Last spending date for the order in YYYY-MM-DD format. |
| `withholding_default_rate` | body | `string` | no | Enter the default retainage as a decimal from 0 up to but excluding 1. For example, 0.10 means 10%. |
| `accounting_field_selections[]` | body | `array<object>` | no | Replaces all selections. Include the field external ID and an option external ID or free form text for each entry. Ramp generally supports one vendor field. |
| `accounting_field_selections[].field_external_id` | body | `string` | no | Required for each selection. Enter the accounting field ID from the external system. |
| `accounting_field_selections[].field_option_external_id` | body | `string` | no | Enter the external ID of the selected option. Required when free form text is omitted. |
| `accounting_field_selections[].free_form_text` | body | `string` | no | Enter a nonempty value when no option ID is supplied. Use YYYY-MM-DD for date fields. |
