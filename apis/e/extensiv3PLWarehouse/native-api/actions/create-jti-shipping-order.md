# Create JTI Shipping Order with Extensiv 3PL Warehouse

## Endpoint

- **Method:** `POST`
- **Path:** `/orders`
- **Base URL:** `{connection}`
- **Official documentation:** [Create JTI Shipping Order](https://developer.3plcentral.com/#d40d2679-5aa2-4080-8e85-78e3b38daedf)

## Parameters

| Parameter | Location | Type | Required |
| --- | --- | --- | --- |
| `customerIdentifier` | body | `object` | yes |
| `facilityIdentifier` | body | `object` | yes |
| `referenceNum` | body | `string` | yes |
| `poNum` | body | `string` | no |
| `shipTo` | body | `object` | yes |
| `routingInfo` | body | `object` | yes |
| `billingCode` | body | `string` | no |
| `earliestShipDate` | body | `string` | no |
| `shippingNotes` | body | `string` | no |
| `notes` | body | `string` | no |
| `soldTo` | body | `object` | no |
| `billTo` | body | `object` | no |
| `orderItems[]` | body | `array<object>` | yes |
