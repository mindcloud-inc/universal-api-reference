# PhantomJsCloud: Capture Screenshot as JPEG

Captures a page screenshot as JPEG in PhantomJsCloud.

```
POST https://connect.mindcloud.co/v2/universal/apps/phantomJsCloud/actions/capture-screenshot-as-jpeg/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PhantomJsCloud `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/phantomJsCloud/actions/capture-screenshot-as-jpeg/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "url": "https://example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/phantomJsCloud/actions/capture-screenshot-as-jpeg/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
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
| `url` | string | yes | The page URL to load and render. Default: `https://example.com`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": [
        1
      ],
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data[]` | number |  |
| `type` | string |  |

## Native endpoint

Through the native PhantomJsCloud API, this operation is `POST /:apiKey/` (base URL `https://phantomjscloud.com/api/browser/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/capture-screenshot-as-jpeg.md) for the provider-specific parameters and requirements.

