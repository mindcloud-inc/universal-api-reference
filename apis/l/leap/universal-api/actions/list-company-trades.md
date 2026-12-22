# Leap: List Company Trades

Retrieves company trade records from Leap.

```
POST https://connect.mindcloud.co/v2/universal/apps/leap/actions/list-company-trades/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Leap `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/leap/actions/list-company-trades/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/leap/actions/list-company-trades/run', {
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
      "data": [
        {}
      ],
      "status": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | array<object> | List of company trade records returned by Leap. |
| `status` | number | HTTP-style status value returned by Leap. |

## Native endpoint

Through the native Leap API, this operation is `GET /company/trades` (base URL `https://api.jobprogress.com/api/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-company-trades.md) for the provider-specific parameters and requirements.

