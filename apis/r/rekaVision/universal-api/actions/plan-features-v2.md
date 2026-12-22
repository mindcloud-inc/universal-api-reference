# Reka Vision: Plan Features (V2)

Retrieves feature planning results from Reka Vision.

```
POST https://connect.mindcloud.co/v2/universal/apps/rekaVision/actions/plan-features-v2/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Reka Vision `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rekaVision/actions/plan-features-v2/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "videoId": "string",
    "desired[]": [
      "string"
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rekaVision/actions/plan-features-v2/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "videoId": "string",
      "desired[]": ["string"]
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `videoId` | string | yes |  |
| `desired[]` | array<string> | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "actionable": [
        "string"
      ],
      "allRequired": [
        "string"
      ],
      "blocked": [
        "string"
      ],
      "done": true,
      "errors": {},
      "processing": [
        "string"
      ],
      "reconfigure": {},
      "statuses": {},
      "videoId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `actionable` | array<string> |  |
| `allRequired` | array<string> |  |
| `blocked` | array<string> |  |
| `done` | boolean |  |
| `errors` | object |  |
| `processing` | array<string> |  |
| `reconfigure` | object |  |
| `statuses` | object |  |
| `videoId` | string |  |

## Native endpoint

Through the native Reka Vision API, this operation is `POST /v2/videos/:videoId/features/plan` (base URL `https://vision-agent.api.reka.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/plan-features-v2.md) for the provider-specific parameters and requirements.

