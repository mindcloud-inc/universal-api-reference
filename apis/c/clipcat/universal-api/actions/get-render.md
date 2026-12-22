# Clipcat: Get Render

Retrieves a video render from Clipcat.

```
POST https://connect.mindcloud.co/v2/universal/apps/clipcat/actions/get-render/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Clipcat `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/clipcat/actions/get-render/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "uid": "sample-render-uid"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/clipcat/actions/get-render/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "uid": "sample-render-uid"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `uid` | string | yes | The render UID to retrieve. Default: `sample-render-uid`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "created_at": "string",
      "credits": 1,
      "metadata": "string",
      "modifications": [
        {}
      ],
      "progress": 1,
      "self": "string",
      "status": "string",
      "template": "string",
      "uid": "string",
      "url": "https://example.com",
      "webhook_response_code": 1,
      "webhook_url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `created_at` | string |  |
| `credits` | number |  |
| `metadata` | string |  |
| `modifications` | array<object> |  |
| `progress` | number |  |
| `self` | string |  |
| `status` | string |  |
| `template` | string |  |
| `uid` | string |  |
| `url` | string |  |
| `webhook_response_code` | number |  |
| `webhook_url` | string |  |

## Native endpoint

Through the native Clipcat API, this operation is `GET /v1/renders/:uid` (base URL `https://api.clipcat.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-render.md) for the provider-specific parameters and requirements.

