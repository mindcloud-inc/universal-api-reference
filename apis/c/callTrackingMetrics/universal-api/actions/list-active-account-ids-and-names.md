# CallTrackingMetrics: List Active Account IDs And Names

Retrieves active account IDs and names from CallTrackingMetrics.

```
POST https://connect.mindcloud.co/v2/universal/apps/callTrackingMetrics/actions/list-active-account-ids-and-names/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a CallTrackingMetrics `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/callTrackingMetrics/actions/list-active-account-ids-and-names/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/callTrackingMetrics/actions/list-active-account-ids-and-names/run', {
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
      "accounts": [
        [
          {}
        ]
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `accounts[]` | array<object> |  |
| `accounts[].id` | number |  |
| `accounts[].name` | string |  |

## Native endpoint

Through the native CallTrackingMetrics API, this operation is `GET /accounts.json` (base URL `https://api.calltrackingmetrics.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-active-account-ids-and-names.md) for the provider-specific parameters and requirements.

