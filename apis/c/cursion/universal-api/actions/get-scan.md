# Cursion: Get Scan

Retrieves an existing scan from Cursion.

```
POST https://connect.mindcloud.co/v2/universal/apps/cursion/actions/get-scan/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Cursion `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cursion/actions/get-scan/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "scanId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cursion/actions/get-scan/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "scanId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `scanId` | string | yes | The scan identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "configs": {},
      "html": "string",
      "id": "string",
      "images": [
        {}
      ],
      "lighthouse": {},
      "logs": [
        {}
      ],
      "page": "string",
      "paired_scan": "string",
      "score": 1,
      "site": "string",
      "tags": [
        "string"
      ],
      "time_completed": "string",
      "time_created": "string",
      "type": [
        "string"
      ],
      "yellowlab": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `configs` | object |  |
| `html` | string |  |
| `id` | string |  |
| `images` | array<object> |  |
| `lighthouse` | object |  |
| `logs` | array<object> |  |
| `page` | string |  |
| `paired_scan` | string |  |
| `score` | number |  |
| `site` | string |  |
| `tags` | array<string> |  |
| `time_completed` | string |  |
| `time_created` | string |  |
| `type` | array<string> |  |
| `yellowlab` | object |  |

## Native endpoint

Through the native Cursion API, this operation is `GET /scan/{{scanId}}` (base URL `https://api.cursion.dev/v1/ops`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-scan.md) for the provider-specific parameters and requirements.

