# Cheddar: List Promotions

Retrieves promotion coupon records from Cheddar.

```
POST https://connect.mindcloud.co/v2/universal/apps/cheddar/actions/list-promotions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Cheddar `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cheddar/actions/list-promotions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cheddar/actions/list-promotions/run', {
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
      "promotions": [
        {
          "code": "string"
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `promotions` | array<object> |  |
| `promotions[].code` | string |  |

## Native endpoint

Through the native Cheddar API, this operation is `GET /promotions/get/productCode/{{credentials.productCode}}` (base URL `https://getcheddar.com/xml`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-promotions.md) for the provider-specific parameters and requirements.

