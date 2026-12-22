# Port API AI: Search Entities

Finds entities in Port.

```
POST https://connect.mindcloud.co/v2/universal/apps/portAPIAI/actions/search-entities/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Port API AI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/portAPIAI/actions/search-entities/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "combinator": "string",
    "rules[]": [
      {}
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/portAPIAI/actions/search-entities/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "combinator": "string",
      "rules[]": [{}]
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `combinator` | string | yes | Search combinator |
| `rules[]` | array<object> | yes | Search rules |

## Response

```json
{
  "success": true,
  "data": [
    {
      "entities": [
        {}
      ],
      "failedBlueprints": [
        "string"
      ],
      "matchingBlueprints": [
        "string"
      ],
      "ok": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `entities` | array<object> |  |
| `failedBlueprints` | array<string> |  |
| `matchingBlueprints` | array<string> |  |
| `ok` | boolean |  |

## Native endpoint

Through the native Port API AI API, this operation is `POST /entities/search` (base URL `https://api.port.io/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-entities.md) for the provider-specific parameters and requirements.

