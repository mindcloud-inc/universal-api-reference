# Doppler Marketing Automation: Get Task

Retrieves a task from Doppler Marketing Automation.

```
POST https://connect.mindcloud.co/v2/universal/apps/dopplerMarketingAutomation/actions/get-task/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Doppler Marketing Automation `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dopplerMarketingAutomation/actions/get-task/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "taskId": "import-2843"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dopplerMarketingAutomation/actions/get-task/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "taskId": "import-2843"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `taskId` | string | yes | Doppler task identifier. Example: `import-2843`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "_links": [
        {}
      ],
      "finishDate": "2026-05-07T12:00:00.000Z",
      "importDetails": {},
      "itemsProcessed": 1,
      "startDate": "2026-05-07T12:00:00.000Z",
      "status": "string",
      "taskId": "string",
      "taskType": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `_links` | array<object> |  |
| `finishDate` | date |  |
| `importDetails` | object |  |
| `itemsProcessed` | number |  |
| `startDate` | date |  |
| `status` | string |  |
| `taskId` | string |  |
| `taskType` | string |  |

## Native endpoint

Through the native Doppler Marketing Automation API, this operation is `GET /accounts/:accountName/tasks/:taskId` (base URL `https://restapi.fromdoppler.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-task.md) for the provider-specific parameters and requirements.

