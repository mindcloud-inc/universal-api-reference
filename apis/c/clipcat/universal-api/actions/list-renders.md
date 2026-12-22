# Clipcat: List Renders

Retrieves video renders for the current Clipcat workspace.

```
POST https://connect.mindcloud.co/v2/universal/apps/clipcat/actions/list-renders/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Clipcat `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/clipcat/actions/list-renders/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/clipcat/actions/list-renders/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `completed` | boolean | no | Set to true to return only completed renders. |
| `page` | number | no | The page number of render results to retrieve. |
| `template` | string | no | Filter renders by template UID. |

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

Through the native Clipcat API, this operation is `GET /v1/renders` (base URL `https://api.clipcat.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-renders.md) for the provider-specific parameters and requirements.

