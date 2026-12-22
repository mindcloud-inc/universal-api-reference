# Aspire: List Opportunity Service Kit Items

Retrieves opportunity service kit items from your Aspire account.

```
POST https://connect.mindcloud.co/v2/universal/apps/aspire/actions/list-opportunity-service-kit-items/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Aspire `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/aspire/actions/list-opportunity-service-kit-items/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/aspire/actions/list-opportunity-service-kit-items/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `filter` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "AllocationUnitTypeID": 1,
      "AllocationUnitTypeName": "Ava Chen",
      "AvailableToCrew": true,
      "BreakEven": 1,
      "CatalogItemCategoryID": 1,
      "CatalogItemCategoryName": "Ava Chen",
      "CatalogItemID": 1,
      "ExtendedHours": 1,
      "InvertFactor": true,
      "InvertFactorOrig": true,
      "ItemCost": 1,
      "ItemCostExtended": 1,
      "ItemCostOrig": 1,
      "ItemFactor": 1,
      "ItemFactorOrig": 1,
      "ItemName": "Ava Chen",
      "ItemQuantity": 1,
      "ItemQuantityExact": 1,
      "ItemQuantityExtended": 1,
      "ItemQuantityUnit": 1,
      "ItemType": "string",
      "OpportunityID": 1,
      "OpportunityServiceGroupID": 1,
      "OpportunityServiceID": 1,
      "OpportunityServiceItemID": 1,
      "OpportunityServiceKitItemID": 1,
      "Overhead": 1,
      "PerHours": 1,
      "PerHoursOrig": 1,
      "PerPrice": 1,
      "TakeOffItemID": 1,
      "TakeOffItemName": "Ava Chen",
      "UnitPrice": 1,
      "WastePercent": 1,
      "WastePercentOrig": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `AllocationUnitTypeID` | number |  |
| `AllocationUnitTypeName` | string |  |
| `AvailableToCrew` | boolean |  |
| `BreakEven` | number |  |
| `CatalogItemCategoryID` | number |  |
| `CatalogItemCategoryName` | string |  |
| `CatalogItemID` | number |  |
| `ExtendedHours` | number |  |
| `InvertFactor` | boolean |  |
| `InvertFactorOrig` | boolean |  |
| `ItemCost` | number |  |
| `ItemCostExtended` | number |  |
| `ItemCostOrig` | number |  |
| `ItemFactor` | number |  |
| `ItemFactorOrig` | number |  |
| `ItemName` | string |  |
| `ItemQuantity` | number |  |
| `ItemQuantityExact` | number |  |
| `ItemQuantityExtended` | number |  |
| `ItemQuantityUnit` | number |  |
| `ItemType` | string |  |
| `OpportunityID` | number |  |
| `OpportunityServiceGroupID` | number |  |
| `OpportunityServiceID` | number |  |
| `OpportunityServiceItemID` | number |  |
| `OpportunityServiceKitItemID` | number |  |
| `Overhead` | number |  |
| `PerHours` | number |  |
| `PerHoursOrig` | number |  |
| `PerPrice` | number |  |
| `TakeOffItemID` | number |  |
| `TakeOffItemName` | string |  |
| `UnitPrice` | number |  |
| `WastePercent` | number |  |
| `WastePercentOrig` | number |  |

## Native endpoint

Through the native Aspire API, this operation is `GET OpportunityServiceKitItems` (base URL `https://{{credentials.environment}}.youraspire.com/`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-opportunity-service-kit-items.md) for the provider-specific parameters and requirements.

