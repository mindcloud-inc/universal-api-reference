# Captain Data: Get Quotas

Retrieves workspace quota details from Captain Data.

```
POST https://connect.mindcloud.co/v2/universal/apps/captainData/actions/get-quotas/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Captain Data `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/captainData/actions/get-quotas/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/captainData/actions/get-quotas/run', {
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
      "credits_left": 1,
      "credits_max": 1,
      "credits_used": 1,
      "current_month_end": "string",
      "current_month_start": "string",
      "name": "Ava Chen",
      "plan_name": "Ava Chen",
      "uid": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `credits_left` | number |  |
| `credits_max` | number |  |
| `credits_used` | number |  |
| `current_month_end` | string |  |
| `current_month_start` | string |  |
| `name` | string |  |
| `plan_name` | string |  |
| `uid` | string |  |

## Native endpoint

Through the native Captain Data API, this operation is `GET /quotas` (base URL `https://api.captaindata.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-quotas.md) for the provider-specific parameters and requirements.

