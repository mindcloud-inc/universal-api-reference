# WordsAPI: Get Word

Retrieves full details for a word from WordsAPI.

```
POST https://connect.mindcloud.co/v2/universal/apps/wordsAPI/actions/get-word/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a WordsAPI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/wordsAPI/actions/get-word/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "word": "soliloquy"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/wordsAPI/actions/get-word/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "word": "soliloquy"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `word` | string | yes | The word to retrieve from WordsAPI. Example: `soliloquy`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native WordsAPI API returns.

## Native endpoint

Through the native WordsAPI API, this operation is `GET /words/{word}` (base URL `https://wordsapiv1.p.rapidapi.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-word.md) for the provider-specific parameters and requirements.

