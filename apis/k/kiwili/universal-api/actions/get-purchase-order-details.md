# Kiwili: Get Purchase Order Details

Retrieves details for a purchase order in Kiwili.

```
POST https://connect.mindcloud.co/v2/universal/apps/kiwili/actions/get-purchase-order-details/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Kiwili `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/kiwili/actions/get-purchase-order-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "purchase_order_id": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/kiwili/actions/get-purchase-order-details/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "purchase_order_id": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `purchase_order_id` | number | yes | The Kiwili purchase order ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "Description": "string",
      "Id": 1,
      "Number": "string",
      "ProjectId": 1,
      "ProviderId": 1,
      "Status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `Description` | string |  |
| `Id` | number |  |
| `Number` | string |  |
| `ProjectId` | number |  |
| `ProviderId` | number |  |
| `Status` | string |  |

## Native endpoint

Through the native Kiwili API, this operation is `GET /purchaseorder/:purchase_order_id` (base URL `https://mindcloud.kiwili.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-purchase-order-details.md) for the provider-specific parameters and requirements.

