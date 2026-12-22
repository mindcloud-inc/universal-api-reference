# Create JTI Expected Receipt with Extensiv 3PL Warehouse

## Endpoint

- **Method:** `POST`
- **Path:** `/inventory/receivers`
- **Base URL:** `{connection}`
- **Official documentation:** [Create JTI Expected Receipt](https://developer.3plcentral.com/#6b615f81-5197-4c21-be0a-ca63bc90e489)

## Parameters

| Parameter | Location | Type | Required |
| --- | --- | --- | --- |
| `customerIdentifier` | body | `object` | yes |
| `facilityIdentifier` | body | `object` | yes |
| `referenceNum` | body | `string` | yes |
| `poNum` | body | `string` | no |
| `expectedDate` | body | `string` | yes |
| `receiptAdviceNumber` | body | `string` | no |
| `billOfLading` | body | `string` | no |
| `carrier` | body | `string` | yes |
| `scacCode` | body | `string` | yes |
| `trailerNumber` | body | `string` | no |
| `warehouseTransactionSourceEnum` | body | `number` | yes |
| `transactionEntryType` | body | `number` | yes |
| `isReturn` | body | `boolean` | yes |
| `receiveItems[]` | body | `array<object>` | yes |
