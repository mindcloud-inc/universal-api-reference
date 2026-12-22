# Hey Reach: Get Overall Stats

Retrieves overall stats from Hey Reach.

```
POST https://connect.mindcloud.co/v2/universal/apps/heyReach/actions/get-overall-stats/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Hey Reach `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/heyReach/actions/get-overall-stats/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/heyReach/actions/get-overall-stats/run', {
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
| `accountIds[]` | array<number> | no |  |
| `campaignIds[]` | array<string> | no |  |
| `startDate` | date | no |  |
| `endDate` | date | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "byDayStats": {},
      "overallStats": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `byDayStats` | object |  |
| `overallStats` | object |  |

## Native endpoint

Through the native Hey Reach API, this operation is `POST /api/public/stats/GetOverallStats` (base URL `https://api.heyreach.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-overall-stats.md) for the provider-specific parameters and requirements.

