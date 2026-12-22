# Yutori: Get Usage

Retrieves Yutori account usage, active scouts, and rate limits.

```
POST https://connect.mindcloud.co/v2/universal/apps/yutori/actions/get-usage/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Yutori `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/yutori/actions/get-usage/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/yutori/actions/get-usage/run', {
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
| `period` | string | no | Usage window to return: 24h, 7d, 30d, or 90d. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "active_scout_ids": [
        "string"
      ],
      "activity": {},
      "n1_rate_limits": {},
      "num_active_scouts": 1,
      "rate_limits": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `active_scout_ids` | array |  |
| `activity` | object |  |
| `n1_rate_limits` | object |  |
| `num_active_scouts` | number |  |
| `rate_limits` | object |  |

## Native endpoint

Through the native Yutori API, this operation is `GET /v1/usage` (base URL `https://api.yutori.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-usage.md) for the provider-specific parameters and requirements.

