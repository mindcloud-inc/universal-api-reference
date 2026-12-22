# Worktivity: Get Productivity Insights

Retrieves productivity insights from Worktivity for selected filters.

```
POST https://connect.mindcloud.co/v2/universal/apps/worktivity/actions/get-productivity-insights/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Worktivity `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/worktivity/actions/get-productivity-insights/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/worktivity/actions/get-productivity-insights/run', {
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
      "activityApp": {},
      "activityLevel": 1,
      "clockIn": "2026-05-07T12:00:00.000Z",
      "clockOut": "2026-05-07T12:00:00.000Z",
      "employee": {},
      "id": "string",
      "idle": 1,
      "natural": 1,
      "onBreak": 1,
      "organizationApp": {},
      "productive": 1,
      "productivity": 1,
      "status": 1,
      "totalMins": 1,
      "unproductive": 1,
      "working": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `activityApp` | object |  |
| `activityLevel` | number |  |
| `clockIn` | date |  |
| `clockOut` | date |  |
| `employee` | object |  |
| `id` | string |  |
| `idle` | number |  |
| `natural` | number |  |
| `onBreak` | number |  |
| `organizationApp` | object |  |
| `productive` | number |  |
| `productivity` | number |  |
| `status` | number |  |
| `totalMins` | number |  |
| `unproductive` | number |  |
| `working` | number |  |

## Native endpoint

Through the native Worktivity API, this operation is `POST /Insights/Productivity` (base URL `https://open-api.useworktivity.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-productivity-insights.md) for the provider-specific parameters and requirements.

