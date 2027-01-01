# Create Purchase Order with Ramp

## Endpoint

- **Method:** `POST`
- **Path:** `purchase-orders`
- **Base URL:** `https://{environment}/developer/v1/`
- **Official documentation:** [Create Purchase Order](https://docs.ramp.com/developer-api/v1/api/purchase-orders#post-developer-v1-purchase-orders)

## Parameters

| Parameter | Location | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `entity_id` | body | `string` | yes | Ramp business entity UUID for this order. |
| `currency` | body | `list<string>` | yes | Choose the currency code for all lines on this order. Accepted values: `AED`, `AFN`, `ALL`, `AMD`, `ANG`, `AOA`, `ARS`, `AUD`, `AWG`, `AZN`, `BAM`, `BBD`, `BDT`, `BGN`, `BHD`, `BIF`, `BMD`, `BND`, `BOB`, `BOV`, `BRL`, `BSD`, `BTN`, `BWP`, `BYN`, `BZD`, `CAD`, `CDF`, `CHE`, `CHF`, `CHW`, `CLF`, `CLP`, `CNH`, `CNY`, `COP`, `COU`, `CRC`, `CUC`, `CUP`, `CVE`, `CZK`, `DJF`, `DKK`, `DOP`, `DZD`, `EGP`, `ERN`, `ETB`, `EUR`, `EURC`, `FJD`, `FKP`, `GBP`, `GEL`, `GHS`, `GIP`, `GMD`, `GNF`, `GTQ`, `GYD`, `HKD`, `HNL`, `HRK`, `HTG`, `HUF`, `IDR`, `ILS`, `INR`, `IQD`, `IRR`, `ISK`, `JMD`, `JOD`, `JPY`, `KES`, `KGS`, `KHR`, `KMF`, `KPW`, `KRW`, `KWD`, `KYD`, `KZT`, `LAK`, `LBP`, `LKR`, `LRD`, `LSL`, `LYD`, `MAD`, `MDL`, `MGA`, `MKD`, `MMK`, `MNT`, `MOP`, `MRU`, `MUR`, `MVR`, `MWK`, `MXN`, `MXNB`, `MXV`, `MYR`, `MZN`, `NAD`, `NGN`, `NIO`, `NOK`, `NPR`, `NZD`, `OMR`, `OPEN_USD`, `PAB`, `PEN`, `PGK`, `PHP`, `PKR`, `PLN`, `PYG`, `QAR`, `RON`, `RSD`, `RUB`, `RWF`, `SAR`, `SBD`, `SCR`, `SDG`, `SEK`, `SGD`, `SHP`, `SLE`, `SLL`, `SOS`, `SRD`, `SSP`, `STN`, `SVC`, `SYP`, `SZL`, `THB`, `TJS`, `TMT`, `TND`, `TOP`, `TRY`, `TTD`, `TWD`, `TZS`, `UAH`, `UGX`, `USD`, `USDB`, `USDC`, `USDG`, `USDT`, `USN`, `UYI`, `UYU`, `UYW`, `UZS`, `VED`, `VES`, `VND`, `VUV`, `WST`, `XAD`, `XAF`, `XAG`, `XAU`, `XBA`, `XBB`, `XBC`, `XBD`, `XCD`, `XCG`, `XDR`, `XOF`, `XPD`, `XPF`, `XPT`, `XSU`, `XTS`, `XUA`, `XXX`, `YER`, `ZAR`, `ZMW`, `ZWG`, `ZWL`. |
| `three_way_match_enabled` | body | `boolean` | yes | Set true to use item receipts for three-way matching, or false to disable it. |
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
| `vendor_id` | body | `string` | no | Ramp vendor UUID. |
| `owner_id` | body | `string` | no | Ramp owner UUID. If omitted, Ramp uses the API caller. |
| `external_id` | body | `string` | no | Your identifier for this order. It must be unique within the business and cannot be changed later. |
| `purchase_order_number` | body | `string` | no | Use a unique PREFIX-number. The prefix allows uppercase letters, digits and dashes. Omit to use automatic numbering if a prefix is configured in Ramp. |
| `name` | body | `string` | no | Enter an order name with at least one non-space character. |
| `memo` | body | `string` | no | Additional information about the order. |
| `net_payment_terms` | body | `number` | no | Enter the whole number of days from invoice receipt until payment is due. |
| `promise_date` | body | `string` | no | Expected delivery date in YYYY-MM-DD format. |
| `spend_start_date` | body | `string` | no | First spending date for the order in YYYY-MM-DD format. |
| `spend_end_date` | body | `string` | no | Last spending date for the order in YYYY-MM-DD format. |
| `withholding_default_rate` | body | `string` | no | Enter the default retainage as a decimal from 0 up to but excluding 1. For example, 0.10 means 10%. |
| `accounting_field_selections[]` | body | `array<object>` | no | Ramp generally supports one vendor accounting field on the order. Each selection needs a field external ID and either an option external ID or free form text. |
| `accounting_field_selections[].field_external_id` | body | `string` | no | Required for each selection. Enter the accounting field ID from the external system. |
| `accounting_field_selections[].field_option_external_id` | body | `string` | no | Enter the external ID of the selected option. Required when free form text is omitted. |
| `accounting_field_selections[].free_form_text` | body | `string` | no | Enter a nonempty value when no option ID is supplied. Use YYYY-MM-DD for date fields. |
