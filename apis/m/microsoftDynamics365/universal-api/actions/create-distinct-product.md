# Microsoft Dynamics 365: Create Distinct Product



```
POST https://connect.mindcloud.co/v2/universal/apps/microsoftDynamics365/actions/create-distinct-product/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Microsoft Dynamics 365 `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/microsoftDynamics365/actions/create-distinct-product/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/microsoftDynamics365/actions/create-distinct-product/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `HarmonizedSystemCode` | string | no |  |
| `IsCatchWeightProduct` | string | no |  |
| `ProductDescription` | string | no |  |
| `ProductName` | string | no |  |
| `ProductSearchName` | string | no |  |
| `ProductType` | string | no |  |
| `RetailProductCategoryName` | string | no |  |
| `ServiceType` | string | no |  |
| `STCCCode` | string | no |  |
| `StorageDimensionGroupName` | string | no |  |
| `TrackingDimensionGroupName` | string | no |  |
| `WarrantyDurationTime` | number | no |  |
| `WarrantyDurationTimeUnit` | string | no |  |
| `ProductNumber` | string | no |  |
| `NMFCCode` | string | no |  |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Microsoft Dynamics 365 API returns.

## Native endpoint

Through the native Microsoft Dynamics 365 API, this operation is `POST DistinctProducts` (base URL `{{credentials.baseURL}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-distinct-product.md) for the provider-specific parameters and requirements.

