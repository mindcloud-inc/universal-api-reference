# Dandelion: Detect Language From HTML via HTTP POST

Retrieves detected languages from HTML in Dandelion via HTTP POST.

```
POST https://connect.mindcloud.co/v2/universal/apps/dandelion/actions/detect-language-from-html-post/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Dandelion `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dandelion/actions/detect-language-from-html-post/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "html": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dandelion/actions/detect-language-from-html-post/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "html": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `html` | string | yes | HTML to analyze. |
| `clean` | boolean | no | Clean URLs, email addresses, hashtags, and more before analysis. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "detectedLangs": [
        {}
      ],
      "text": "string",
      "time": 1,
      "timestamp": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `detectedLangs` | array<object> |  |
| `text` | string | Extracted main content when html is used. |
| `time` | number |  |
| `timestamp` | string |  |

## Native endpoint

Through the native Dandelion API, this operation is `POST /datatxt/li/v1` (base URL `https://api.dandelion.eu`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/detect-language-from-html-post.md) for the provider-specific parameters and requirements.

