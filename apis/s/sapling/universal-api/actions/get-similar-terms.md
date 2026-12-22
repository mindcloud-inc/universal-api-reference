# Sapling: Get Similar Terms

Retrieves similar terms for text from Sapling.

```
POST https://connect.mindcloud.co/v2/universal/apps/sapling/actions/get-similar-terms/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Sapling `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sapling/actions/get-similar-terms/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sapling/actions/get-similar-terms/run', {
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
| `query` | string | yes | Term to find similar terms for. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "neighbors": [
        {}
      ],
      "synonyms": [
        "string"
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `neighbors` | array<object> | Nearby terms with similarity metadata. |
| `synonyms` | array<string> | Synonym suggestions. |

## Native endpoint

Through the native Sapling API, this operation is `POST /api/v1/thesaurus` (base URL `https://api.sapling.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-similar-terms.md) for the provider-specific parameters and requirements.

