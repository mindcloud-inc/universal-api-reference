# Syntage: Get Extraction

Retrieves an extraction from Syntage.

```
POST https://connect.mindcloud.co/v2/universal/apps/syntage/actions/get-extraction/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Syntage `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/syntage/actions/get-extraction/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/syntage/actions/get-extraction/run', {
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
| `id` | string | yes | The extraction identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "@id": "string",
      "@type": "string",
      "createdAt": "string",
      "createdDataPoints": 1,
      "errorCode": "string",
      "extractor": "string",
      "finishedAt": "2026-05-07T12:00:00.000Z",
      "id": "string",
      "options": {},
      "rateLimitedAt": "2026-05-07T12:00:00.000Z",
      "startedAt": "2026-05-07T12:00:00.000Z",
      "status": "string",
      "taxpayer": {},
      "updatedAt": "string",
      "updatedDataPoints": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `@id` | string |  |
| `@type` | string |  |
| `createdAt` | string |  |
| `createdDataPoints` | number |  |
| `errorCode` | string |  |
| `extractor` | string |  |
| `finishedAt` | date |  |
| `id` | string |  |
| `options` | object |  |
| `rateLimitedAt` | date |  |
| `startedAt` | date |  |
| `status` | string |  |
| `taxpayer` | object |  |
| `updatedAt` | string |  |
| `updatedDataPoints` | number |  |

## Native endpoint

Through the native Syntage API, this operation is `GET /extractions/:id` (base URL `https://api.sandbox.syntage.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-extraction.md) for the provider-specific parameters and requirements.

