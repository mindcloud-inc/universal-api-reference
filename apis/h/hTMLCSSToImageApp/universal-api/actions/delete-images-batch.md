# HTML/CSS to Image app: Delete Images Batch



```
POST https://connect.mindcloud.co/v2/universal/apps/hTMLCSSToImageApp/actions/delete-images-batch/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a HTML/CSS to Image app `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hTMLCSSToImageApp/actions/delete-images-batch/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "ids[]": [
      "string"
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hTMLCSSToImageApp/actions/delete-images-batch/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "ids[]": ["string"]
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `ids[]` | array<string> | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "ids": [
        "string"
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `ids[]` | string | Identifiers echoed by the wrapper for each deleted image in the batch. |

## Native endpoint

Through the native HTML/CSS to Image app API, this operation is `DELETE /v1/image/batch` (base URL `https://hcti.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-images-batch.md) for the provider-specific parameters and requirements.

