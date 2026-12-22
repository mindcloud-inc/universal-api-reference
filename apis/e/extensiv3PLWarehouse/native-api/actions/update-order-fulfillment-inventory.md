# Update Order Fulfillment Inventory with Extensiv 3PL Warehouse

## Endpoint

- **Method:** `PUT`
- **Path:** `/orders/:order_id/fulfillinv`
- **Base URL:** `{connection}`
- **Official documentation:** [Update Order Fulfillment Inventory](https://developer.3plcentral.com/#bd20268f-6da7-4618-b5a6-a84a4d38b268)

## Parameters

| Parameter | Location | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `order_id` | path | `list<number>` | yes | Extensiv order identifier. |
| `If-Match` | query | `string` | yes | Current order ETag from the corresponding GET request, used for optimistic concurrency. |
| `fulfillInvShippingAndHandling` | body | `number` | no | Shipping and handling amount for fulfillment invoicing. |
| `fulfillInvTax` | body | `number` | no | Tax amount for fulfillment invoicing. |
| `fulfillInvDiscountCode` | body | `string` | no | Discount code for fulfillment invoicing. |
| `fulfillInvDiscountAmount` | body | `number` | no | Discount amount for fulfillment invoicing. |
| `fulfillInvGiftMessage` | body | `string` | no | Gift message for fulfillment invoicing. |
