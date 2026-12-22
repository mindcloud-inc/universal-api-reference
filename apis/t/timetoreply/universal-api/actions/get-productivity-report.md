# Timetoreply: Get Productivity Report



```
POST https://connect.mindcloud.co/v2/universal/apps/timetoreply/actions/get-productivity-report/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Timetoreply `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/timetoreply/actions/get-productivity-report/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/timetoreply/actions/get-productivity-report/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `date` | string | no | Reference date for the productivity report. |
| `model` | string | no | ID, name, email address, or domain to report on. |
| `modelType` | string | no | Model type for the selected model. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "activity": {},
      "average_reply_times": {},
      "conversations": {},
      "email_volumes": {},
      "page": 1,
      "responsiveness": {},
      "stats": {},
      "total": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `activity` | object |  |
| `average_reply_times` | object |  |
| `conversations` | object |  |
| `email_volumes` | object |  |
| `page` | number |  |
| `responsiveness` | object |  |
| `stats` | object |  |
| `total` | number |  |

## Native endpoint

Through the native Timetoreply API, this operation is `GET /api/reports/productivity` (base URL `https://portal.timetoreply.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/get-productivity-report.md) for the provider-specific parameters and requirements.

