# ScraperAPI: List DataPipeline Projects

Retrieves DataPipeline projects from ScraperAPI.

```
POST https://connect.mindcloud.co/v2/universal/apps/scraperAPI/actions/list-data-pipeline-projects/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ScraperAPI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/scraperAPI/actions/list-data-pipeline-projects/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/scraperAPI/actions/list-data-pipeline-projects/run', {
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
      "createdAt": "2026-05-07T12:00:00.000Z",
      "id": 1,
      "name": "Ava Chen",
      "notificationConfig": {},
      "projectInput": {},
      "projectType": "string",
      "scheduledAt": "2026-05-07T12:00:00.000Z",
      "schedulingEnabled": true,
      "scrapingInterval": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdAt` | date |  |
| `id` | number |  |
| `name` | string |  |
| `notificationConfig` | object |  |
| `projectInput` | object |  |
| `projectType` | string |  |
| `scheduledAt` | date |  |
| `schedulingEnabled` | boolean |  |
| `scrapingInterval` | string |  |

## Native endpoint

Through the native ScraperAPI API, this operation is `GET https://datapipeline.scraperapi.com/api/projects` (base URL `https://api.scraperapi.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-data-pipeline-projects.md) for the provider-specific parameters and requirements.

