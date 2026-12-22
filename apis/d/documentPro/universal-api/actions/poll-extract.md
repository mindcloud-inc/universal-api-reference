# DocumentPro: Poll Extract

Retrieves an extract job result from DocumentPro.

```
POST https://connect.mindcloud.co/v2/universal/apps/documentPro/actions/poll-extract/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a DocumentPro `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/documentPro/actions/poll-extract/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "request_id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/documentPro/actions/poll-extract/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "request_id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `request_id` | string | yes | The request_id returned from Run Extract. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "created_at": "string",
      "request_id": "string",
      "request_status": "string",
      "response_body": {},
      "updated_at": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `created_at` | string |  |
| `request_id` | string |  |
| `request_status` | string |  |
| `response_body` | object |  |
| `updated_at` | string |  |

## Native endpoint

Through the native DocumentPro API, this operation is `GET /files` (base URL `https://api.documentpro.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/poll-extract.md) for the provider-specific parameters and requirements.

