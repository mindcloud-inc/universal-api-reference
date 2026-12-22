# Mindee: Start Classification Job From URL

Creates a new classification job in Mindee from a URL.

```
POST https://connect.mindcloud.co/v2/universal/apps/mindee/actions/start-classification-job-from-url/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Mindee `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mindee/actions/start-classification-job-from-url/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "modelId": "string",
    "url": "https://example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mindee/actions/start-classification-job-from-url/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "modelId": "string",
      "url": "https://example.com"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `modelId` | string | yes | Model ID to use for the inference. |
| `url` | string | yes | Download the file from a public HTTPS URL. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "job": {
        "created_at": "2026-05-07T12:00:00.000Z",
        "filename": "Ava Chen",
        "id": "string",
        "model_id": "string",
        "polling_url": "https://example.com",
        "status": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `job.created_at` | date |  |
| `job.filename` | string |  |
| `job.id` | string |  |
| `job.model_id` | string |  |
| `job.polling_url` | string |  |
| `job.status` | string |  |

## Native endpoint

Through the native Mindee API, this operation is `POST /v2/products/classification/enqueue` (base URL `https://api-v2.mindee.net`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/start-classification-job-from-url.md) for the provider-specific parameters and requirements.

