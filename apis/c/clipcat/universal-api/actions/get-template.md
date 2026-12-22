# Clipcat: Get Template

Retrieves a video template from Clipcat.

```
POST https://connect.mindcloud.co/v2/universal/apps/clipcat/actions/get-template/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Clipcat `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/clipcat/actions/get-template/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "uid": "sample-template-uid"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/clipcat/actions/get-template/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "uid": "sample-template-uid"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `uid` | string | yes | The template UID to retrieve. Default: `sample-template-uid`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "created_at": "string",
      "frame_rate": 1,
      "height": 1,
      "scenes": [
        {}
      ],
      "self": "string",
      "title": "string",
      "type": "string",
      "uid": "string",
      "width": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `created_at` | string |  |
| `frame_rate` | number |  |
| `height` | number |  |
| `scenes` | array<object> |  |
| `self` | string |  |
| `title` | string |  |
| `type` | string |  |
| `uid` | string |  |
| `width` | number |  |

## Native endpoint

Through the native Clipcat API, this operation is `GET /v1/templates/:uid` (base URL `https://api.clipcat.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-template.md) for the provider-specific parameters and requirements.

