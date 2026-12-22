# GanttPRO: List Project Calendars

Retrieves project calendars from your GanttPRO account.

```
POST https://connect.mindcloud.co/v2/universal/apps/ganttPRO/actions/list-project-calendars/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a GanttPRO `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ganttPRO/actions/list-project-calendars/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ganttPRO/actions/list-project-calendars/run', {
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
      "customDays": [
        {}
      ],
      "projectId": 1,
      "worktime": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `customDays` | array<object> |  |
| `projectId` | number |  |
| `worktime` | object |  |

## Native endpoint

Through the native GanttPRO API, this operation is `GET /projects/calendars` (base URL `https://api.ganttpro.com/v1.0`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-project-calendars.md) for the provider-specific parameters and requirements.

