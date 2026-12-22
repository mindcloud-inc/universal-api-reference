# Datamuse: Find Nouns For Adjective

Finds nouns often described by an adjective in Datamuse.

```
POST https://connect.mindcloud.co/v2/universal/apps/datamuse/actions/find-nouns-for-adjective/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Datamuse `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/datamuse/actions/find-nouns-for-adjective/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "adjective": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/datamuse/actions/find-nouns-for-adjective/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "adjective": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `adjective` | string | yes | Adjective to find nouns it commonly modifies. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `topics` | string | no | Optional topic words used to rank noun results. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "score": 1,
      "word": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `score` | number | Datamuse ranking score when provided. |
| `word` | string | Matching word or phrase. |

## Native endpoint

Through the native Datamuse API, this operation is `GET /words` (base URL `https://api.datamuse.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/find-nouns-for-adjective.md) for the provider-specific parameters and requirements.

