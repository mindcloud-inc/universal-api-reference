# Sapling: Get Spellcheck Suggestions

Retrieves spellcheck suggestions for text from Sapling.

```
POST https://connect.mindcloud.co/v2/universal/apps/sapling/actions/get-spellcheck-suggestions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Sapling `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sapling/actions/get-spellcheck-suggestions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "text": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sapling/actions/get-spellcheck-suggestions/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "text": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `text` | string | yes | Text to check for spelling errors. |
| `sessionId` | string | no | Optional document or session identifier for the spellcheck request. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "edits": [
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
| `edits` | array<object> | List of spellcheck suggestions. |

## Native endpoint

Through the native Sapling API, this operation is `POST /api/v1/spellcheck` (base URL `https://api.sapling.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-spellcheck-suggestions.md) for the provider-specific parameters and requirements.

