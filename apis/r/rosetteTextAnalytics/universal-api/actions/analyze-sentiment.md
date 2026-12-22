# Rosette Text Analytics: Analyze Sentiment



```
POST https://connect.mindcloud.co/v2/universal/apps/rosetteTextAnalytics/actions/analyze-sentiment/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Rosette Text Analytics `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rosetteTextAnalytics/actions/analyze-sentiment/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rosetteTextAnalytics/actions/analyze-sentiment/run', {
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
| `content` | string | no | Text to process. |
| `contentUri` | string | no | URI to accessible content. Mutually exclusive with content. |
| `language` | string | no | Three-letter ISO 639-3 language code. |
| `options.modelType` | string | no | Use DNN for the English deep neural network sentiment model. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "document": {},
      "entities": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `document` | object |  |
| `entities` | array<object> |  |

## Native endpoint

Through the native Rosette Text Analytics API, this operation is `POST /sentiment` (base URL `https://api.rosette.com/rest/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/analyze-sentiment.md) for the provider-specific parameters and requirements.

