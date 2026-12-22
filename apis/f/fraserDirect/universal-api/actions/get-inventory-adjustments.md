# Fraser Direct: Get inventory adjustments



```
POST https://connect.mindcloud.co/v2/universal/apps/fraserDirect/actions/get-inventory-adjustments/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Fraser Direct `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fraserDirect/actions/get-inventory-adjustments/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "startDateTimeGmt": "2025-01-01T03:47:22"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/fraserDirect/actions/get-inventory-adjustments/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "startDateTimeGmt": "2025-01-01T03:47:22"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `startDateTimeGmt` | string | yes | Required UTC timestamp in yyyy-MM-ddTHH:mm:ss format. Example: `2025-01-01T03:47:22`. |
| `endDateTimeGmt` | string | no | Optional UTC timestamp in yyyy-MM-ddTHH:mm:ss format. When omitted, Fraser Direct returns all adjustments on or after StartDateTimeGMT. Example: `2025-02-25T23:59:59`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "errorList": [
        {}
      ],
      "inventoryAdjustmentList": [
        {}
      ],
      "success": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `errorList` | array<object> |  |
| `inventoryAdjustmentList` | array<object> |  |
| `success` | string |  |

## Native endpoint

Through the native Fraser Direct API, this operation is `GET /GetInventoryAdjustments` (base URL `{{credentials.baseURL}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-inventory-adjustments.md) for the provider-specific parameters and requirements.

