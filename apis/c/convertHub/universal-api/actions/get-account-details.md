# ConvertHub: Get Account Details

Retrieves account credits and plan details from ConvertHub.

```
POST https://connect.mindcloud.co/v2/universal/apps/convertHub/actions/get-account-details/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ConvertHub `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/convertHub/actions/get-account-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/convertHub/actions/get-account-details/run', {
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
      "credits_remaining": 1,
      "plan": {
        "credits": 1,
        "file_size_limit": 1,
        "file_size_limit_mb": 1,
        "name": "Ava Chen",
        "price": 1
      },
      "success": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `credits_remaining` | number |  |
| `plan` | object |  |
| `plan.credits` | number |  |
| `plan.file_size_limit` | number |  |
| `plan.file_size_limit_mb` | number |  |
| `plan.name` | string |  |
| `plan.price` | number |  |
| `success` | boolean |  |

## Native endpoint

Through the native ConvertHub API, this operation is `GET /v2/account` (base URL `https://api.converthub.com/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-account-details.md) for the provider-specific parameters and requirements.

