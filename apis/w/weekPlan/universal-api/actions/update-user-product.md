# Week Plan: Update User Product



```
POST https://connect.mindcloud.co/v2/universal/apps/weekPlan/actions/update-user-product/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Week Plan `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/weekPlan/actions/update-user-product/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/weekPlan/actions/update-user-product/run', {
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
      "ExpiresAt": "string",
      "Plan": "string",
      "Status": "string",
      "UserId": 1,
      "UserProductId": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `ExpiresAt` | string |  |
| `Plan` | string |  |
| `Status` | string |  |
| `UserId` | number |  |
| `UserProductId` | number |  |

## Native endpoint

Through the native Week Plan API, this operation is `PATCH userProducts/:userProductId` (base URL `https://api.weekplan.net/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-user-product.md) for the provider-specific parameters and requirements.

