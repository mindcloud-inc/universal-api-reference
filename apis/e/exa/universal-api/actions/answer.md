# Exa: Answer

Retrieves an answer from Exa.

```
POST https://connect.mindcloud.co/v2/universal/apps/exa/actions/answer/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Exa `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/exa/actions/answer/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "query": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/exa/actions/answer/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "query": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `query` | string | yes | The question or query to answer. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `stream` | boolean | no | If true, the response is returned as a server-sent events (SSS) stream. Default: `false`. |
| `text` | boolean | no | If true, the response includes full text content in the search results Default: `false`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "answer": "string",
      "citations": {
        "author": "string",
        "favicon": "string",
        "id": "string",
        "image": "string",
        "publishedDate": "2026-05-07T12:00:00.000Z",
        "text": "string",
        "title": "string",
        "url": "https://example.com"
      },
      "costDollars": {
        "total": 1
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `answer` | string |  |
| `citations` | array<object> |  |
| `citations.author` | string |  |
| `citations.favicon` | string |  |
| `citations.id` | string |  |
| `citations.image` | string |  |
| `citations.publishedDate` | date |  |
| `citations.text` | string |  |
| `citations.title` | string |  |
| `citations.url` | string |  |
| `costDollars` | object |  |
| `costDollars.total` | number |  |

## Native endpoint

Through the native Exa API, this operation is `POST /answer` (base URL `https://api.exa.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/answer.md) for the provider-specific parameters and requirements.

