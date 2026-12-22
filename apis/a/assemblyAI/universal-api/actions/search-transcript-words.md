# AssemblyAI: Search Transcript Words

Finds keywords in an AssemblyAI transcript.

```
POST https://connect.mindcloud.co/v2/universal/apps/assemblyAI/actions/search-transcript-words/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a AssemblyAI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/assemblyAI/actions/search-transcript-words/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "transcriptId": "string",
    "words": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/assemblyAI/actions/search-transcript-words/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "transcriptId": "string",
      "words": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `transcriptId` | string | yes | The transcript ID to search. |
| `words` | string | yes | One or more keywords to search for in the transcript. Accepts multiple values in one string, delimited by `,`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "id": "string",
      "matches": [
        [
          {}
        ]
      ],
      "totalCount": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | string |  |
| `matches[]` | array<object> |  |
| `matches[].count` | number |  |
| `matches[].indexes[]` | array<number> |  |
| `matches[].text` | string |  |
| `matches[].timestamps[]` | array<object> |  |
| `matches[].timestamps[].value0` | number |  |
| `matches[].timestamps[].value1` | number |  |
| `totalCount` | number |  |

## Native endpoint

Through the native AssemblyAI API, this operation is `GET /v2/transcript/:transcript_id/word-search` (base URL `https://api.assemblyai.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-transcript-words.md) for the provider-specific parameters and requirements.

