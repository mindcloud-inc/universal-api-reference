# BASIC: Get project activity stats

Retrieves project activity stats from BASIC.

```
POST https://connect.mindcloud.co/v2/universal/apps/bASIC/actions/get-project-activity-stats/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a BASIC `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bASIC/actions/get-project-activity-stats/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/bASIC/actions/get-project-activity-stats/run', {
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
      "dau": 1,
      "mau": 1,
      "series": [
        {
          "active_users": 1,
          "date": "2026-05-07T12:00:00.000Z"
        }
      ],
      "total": 1,
      "wau": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `dau` | number |  |
| `mau` | number |  |
| `series[].active_users` | number |  |
| `series[].date` | date |  |
| `total` | number |  |
| `wau` | number |  |

## Native endpoint

Through the native BASIC API, this operation is `GET /project/{id}/user/stats` (base URL `https://api.basic.tech`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-project-activity-stats.md) for the provider-specific parameters and requirements.

