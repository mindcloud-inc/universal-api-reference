# PostcardMania: Place Greeting Card Order with List Count

Creates a greeting card order from a list count in PostcardMania.

```
POST https://connect.mindcloud.co/v2/universal/apps/postcardMania/actions/place-greeting-card-order-with-list-count/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PostcardMania `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/postcardMania/actions/place-greeting-card-order-with-list-count/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/postcardMania/actions/place-greeting-card-order-with-list-count/run', {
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
      "orderID": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `orderID` | number | Created order identifier. |

## Native endpoint

Through the native PostcardMania API, this operation is `POST /order/greeting-card/with-list-count` (base URL `https://v3.pcmintegrations.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/place-greeting-card-order-with-list-count.md) for the provider-specific parameters and requirements.

