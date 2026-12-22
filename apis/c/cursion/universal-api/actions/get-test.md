# Cursion: Get Test

Retrieves an existing test from Cursion.

```
POST https://connect.mindcloud.co/v2/universal/apps/cursion/actions/get-test/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Cursion `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cursion/actions/get-test/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "testId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cursion/actions/get-test/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "testId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `testId` | string | yes | The test identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "component_scores": {},
      "html_delta": {},
      "id": "string",
      "images_delta": {},
      "lighthouse_delta": {},
      "logs_delta": {},
      "page": "string",
      "post_scan": "string",
      "post_scan_configs": {},
      "pre_scan": "string",
      "pre_scan_configs": {},
      "score": 1,
      "site": "string",
      "status": "string",
      "tags": [
        "string"
      ],
      "threshold": 1,
      "time_completed": "string",
      "time_created": "string",
      "type": [
        "string"
      ],
      "yellowlab_delta": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `component_scores` | object |  |
| `html_delta` | object |  |
| `id` | string |  |
| `images_delta` | object |  |
| `lighthouse_delta` | object |  |
| `logs_delta` | object |  |
| `page` | string |  |
| `post_scan` | string |  |
| `post_scan_configs` | object |  |
| `pre_scan` | string |  |
| `pre_scan_configs` | object |  |
| `score` | number |  |
| `site` | string |  |
| `status` | string |  |
| `tags` | array<string> |  |
| `threshold` | number |  |
| `time_completed` | string |  |
| `time_created` | string |  |
| `type` | array<string> |  |
| `yellowlab_delta` | object |  |

## Native endpoint

Through the native Cursion API, this operation is `GET /test/{{testId}}` (base URL `https://api.cursion.dev/v1/ops`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-test.md) for the provider-specific parameters and requirements.

