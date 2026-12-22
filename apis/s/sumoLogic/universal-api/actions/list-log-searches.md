# Sumo Logic: List Log Searches

Retrieves saved log searches from Sumo Logic.

```
POST https://connect.mindcloud.co/v2/universal/apps/sumoLogic/actions/list-log-searches/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Sumo Logic `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sumoLogic/actions/list-log-searches/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sumoLogic/actions/list-log-searches/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "createdAt": "2026-05-07T12:00:00.000Z",
      "createdBy": "string",
      "description": "string",
      "id": "string",
      "intervalTimeType": "string",
      "modifiedAt": "2026-05-07T12:00:00.000Z",
      "modifiedBy": "string",
      "name": "Ava Chen",
      "parentId": "string",
      "parsingMode": "string",
      "properties": "string",
      "queryParameters": [
        {
          "dataType": "string",
          "description": "string",
          "name": "Ava Chen",
          "value": "string"
        }
      ],
      "queryString": "string",
      "runByReceiptTime": true,
      "schedule": {
        "cronExpression": "string",
        "displayableTimeRange": "string",
        "muteErrorEmails": true,
        "notification": {
          "taskType": "string"
        },
        "parameters": [
          {
            "name": "Ava Chen",
            "value": "string"
          }
        ],
        "parseableTimeRange": {
          "type": "string"
        },
        "scheduleType": "string",
        "threshold": {
          "count": 1,
          "operator": "string",
          "thresholdType": "string"
        },
        "timeZone": "string"
      },
      "timeRange": {
        "type": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdAt` | date |  |
| `createdBy` | string |  |
| `description` | string |  |
| `id` | string |  |
| `intervalTimeType` | string |  |
| `modifiedAt` | date |  |
| `modifiedBy` | string |  |
| `name` | string |  |
| `parentId` | string |  |
| `parsingMode` | string |  |
| `properties` | string |  |
| `queryParameters[].dataType` | string |  |
| `queryParameters[].description` | string |  |
| `queryParameters[].name` | string |  |
| `queryParameters[].value` | string |  |
| `queryString` | string |  |
| `runByReceiptTime` | boolean |  |
| `schedule.cronExpression` | string |  |
| `schedule.displayableTimeRange` | string |  |
| `schedule.muteErrorEmails` | boolean |  |
| `schedule.notification.taskType` | string |  |
| `schedule.parameters[].name` | string |  |
| `schedule.parameters[].value` | string |  |
| `schedule.parseableTimeRange.type` | string |  |
| `schedule.scheduleType` | string |  |
| `schedule.threshold.count` | number |  |
| `schedule.threshold.operator` | string |  |
| `schedule.threshold.thresholdType` | string |  |
| `schedule.timeZone` | string |  |
| `timeRange.type` | string |  |

## Native endpoint

Through the native Sumo Logic API, this operation is `GET /v1/logSearches` (base URL `https://api.sumologic.com/api`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-log-searches.md) for the provider-specific parameters and requirements.

