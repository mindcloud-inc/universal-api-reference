# UKG Ready: Get Pay Types



```
POST https://connect.mindcloud.co/v2/universal/apps/uKGReady/actions/get-pay-types/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a UKG Ready `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/uKGReady/actions/get-pay-types/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/uKGReady/actions/get-pay-types/run', {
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
      "payTypes": [
        {
          "id": 1,
          "name": "Ava Chen",
          "orderIndex": 1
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
| `payTypes[].id` | number |  |
| `payTypes[].name` | string |  |
| `payTypes[].orderIndex` | number |  |

## Native endpoint

Through the native UKG Ready API, this operation is `GET /v1/employee/accrual-balances` (base URL `https://{{credentials.hostname}}/ta/rest`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-pay-types.md) for the provider-specific parameters and requirements.

