# Dandelion: Analyze Sentiment From HTML Fragment via HTTP POST

Retrieves sentiment from an HTML fragment in Dandelion via HTTP POST.

```
POST https://connect.mindcloud.co/v2/universal/apps/dandelion/actions/analyze-sentiment-from-html-fragment-post/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Dandelion `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dandelion/actions/analyze-sentiment-from-html-fragment-post/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "htmlFragment": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dandelion/actions/analyze-sentiment-from-html-fragment-post/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "htmlFragment": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `htmlFragment` | string | yes | HTML Fragment to analyze. |
| `lang` | string | no | Language code to force sentiment analysis language. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "lang": "string",
      "langConfidence": 1,
      "sentiment": {},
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
| `lang` | string |  |
| `langConfidence` | number |  |
| `sentiment` | object |  |
| `time` | number |  |
| `timestamp` | string |  |

## Native endpoint

Through the native Dandelion API, this operation is `POST /datatxt/sent/v1` (base URL `https://api.dandelion.eu`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/analyze-sentiment-from-html-fragment-post.md) for the provider-specific parameters and requirements.

