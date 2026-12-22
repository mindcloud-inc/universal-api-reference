# Status Hero: Get report



```
POST https://connect.mindcloud.co/v2/universal/apps/statusHero/actions/get-report/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Status Hero `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/statusHero/actions/get-report/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "2026-04-24"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/statusHero/actions/get-report/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "2026-04-24"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | The report ID or report date in YYYY-MM-DD format. Example: `2026-04-24`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "completedStatusIds": [
        "string"
      ],
      "date": "2026-05-07T12:00:00.000Z",
      "id": "string",
      "metrics": {},
      "questionLabels": {},
      "questions": {},
      "teamId": "string",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `completedStatusIds` | array<string> |  |
| `date` | date |  |
| `id` | string |  |
| `metrics` | object |  |
| `questionLabels` | object |  |
| `questions` | object |  |
| `teamId` | string |  |
| `url` | string |  |

## Native endpoint

Through the native Status Hero API, this operation is `GET /reports/:id` (base URL `https://service.statushero.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-report.md) for the provider-specific parameters and requirements.

