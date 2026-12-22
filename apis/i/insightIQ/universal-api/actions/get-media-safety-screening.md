# InsightIQ: Get Media Safety Screening

Retrieves a media safety screening from InsightIQ.

```
POST https://connect.mindcloud.co/v2/universal/apps/insightIQ/actions/get-media-safety-screening/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a InsightIQ `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/insightIQ/actions/get-media-safety-screening/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/insightIQ/actions/get-media-safety-screening/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | InsightIQ job ID for the media safety screening |

## Response

```json
{
  "success": true,
  "data": [
    {
      "error": {},
      "id": "string",
      "report": {},
      "risk_rating": {},
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `error` | object |  |
| `id` | string |  |
| `report` | object |  |
| `risk_rating` | object |  |
| `status` | string |  |

## Native endpoint

Through the native InsightIQ API, this operation is `GET /v1/safety/media-screening/:id` (base URL `{{credentials.baseUrl}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-media-safety-screening.md) for the provider-specific parameters and requirements.

