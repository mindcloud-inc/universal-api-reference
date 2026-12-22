# Moderation API: Remove Words From Wordlist

Removes words from a wordlist in Moderation API.

```
POST https://connect.mindcloud.co/v2/universal/apps/moderationAPI/actions/remove-words-from-wordlist/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Moderation API `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/moderationAPI/actions/remove-words-from-wordlist/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string",
    "words[]": [
      "string"
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/moderationAPI/actions/remove-words-from-wordlist/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string",
      "words[]": ["string"]
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | ID of the wordlist to remove words from |
| `words[]` | array<string> | yes | Array of words to remove from the wordlist |

## Response

```json
{
  "success": true,
  "data": [
    {
      "removedCount": 1,
      "removedWords": [
        "string"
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
| `removedCount` | number | Number of words removed |
| `removedWords` | array<string> | List of words removed |
| `totalCount` | number | Total number of words in wordlist |

## Native endpoint

Through the native Moderation API API, this operation is `DELETE /wordlist/:id/words` (base URL `https://api.moderationapi.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/remove-words-from-wordlist.md) for the provider-specific parameters and requirements.

