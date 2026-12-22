# Bookvault: List Retailers

Retrieves available retailers from Bookvault.

```
POST https://connect.mindcloud.co/v2/universal/apps/bookvault/actions/list-retailers/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Bookvault `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bookvault/actions/list-retailers/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/bookvault/actions/list-retailers/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "Currency": "string",
      "IconImage": "string",
      "Name": "Ava Chen",
      "OrderPercentage": 1,
      "OrderRate": 1,
      "SoldAtDiscount": true,
      "StoreID": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `Currency` | string |  |
| `IconImage` | string |  |
| `Name` | string |  |
| `OrderPercentage` | number |  |
| `OrderRate` | number |  |
| `SoldAtDiscount` | boolean |  |
| `StoreID` | number |  |

## Native endpoint

Through the native Bookvault API, this operation is `GET /Retailers` (base URL `https://api.bookvault.app/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-retailers.md) for the provider-specific parameters and requirements.

