# Create Estimate with ServiceTitan

## Endpoint

- **Method:** `POST`
- **Path:** `sales/v2/tenant/{tenant}/estimates`
- **Base URL:** `https://{baseUrl}/`
- **Official documentation:** [Create Estimate](https://developer.servicetitan.io/docs/apis/tenant-salestech-v2/endpoints/Estimates_Create)

## Parameters

| Parameter | Location | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `jobId` | body | `number` | no | The ServiceTitan job to attach the estimate to. |
| `projectId` | body | `number` | no | — |
| `locationId` | body | `number` | no | — |
| `name` | body | `string` | no | — |
| `summary` | body | `string` | no | — |
| `items[]` | body | `array<object>` | no | — |
| `items[].skuId` | body | `number` | no | — |
| `items[].skuName` | body | `string` | no | — |
| `items[].quantity` | body | `number` | no | — |
| `items[].unitPrice` | body | `number` | no | — |
| `items[].description` | body | `string` | no | — |
| `items[].id` | body | `number` | no | — |
| `items[].parentItemId` | body | `number` | no | — |
| `items[].isAddOn` | body | `boolean` | no | — |
| `items[].skipUpdatingMembershipPrices` | body | `boolean` | no | — |
| `items[].itemGroupName` | body | `string` | no | — |
| `items[].itemGroupRootId` | body | `number` | no | — |
| `items[].chargeable` | body | `boolean` | no | — |
| `items[].useDefaultProjectLabels` | body | `boolean` | no | — |
| `items[].budgetCodeId` | body | `number` | no | — |
| `items[].unitCost` | body | `number` | no | — |
| `items[].membershipDurationBillingId` | body | `number` | no | — |
| `tax` | body | `number` | no | — |
| `status` | body | `list` | no | Accepted values: `Dismissed`, `Open`, `Sold`. |
| `reviewStatus` | body | `list` | no | Accepted values: `Approved`, `NeedsApproval`, `None`, `NotApproved`. |
| `soldBy` | body | `number` | no | — |
| `isRecommended` | body | `boolean` | no | — |
| `budgetCodeId` | body | `number` | no | — |
| `externalLinks[]` | body | `array<object>` | no | — |
| `externalLinks[].name` | body | `string` | no | — |
| `externalLinks[].url` | body | `string` | no | — |
| `useDefaultProjectLabels` | body | `boolean` | no | — |
| `depositAmount` | body | `number` | no | — |
| `depositPercent` | body | `number` | no | — |
| `requireDepositOnSignature` | body | `boolean` | no | — |
