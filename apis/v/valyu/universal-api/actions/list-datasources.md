# Valyu: List Datasources



```
POST https://connect.mindcloud.co/v2/universal/apps/valyu/actions/list-datasources/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Valyu `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/valyu/actions/list-datasources/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/valyu/actions/list-datasources/run', {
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
| `category` | string | no | Filter datasources by category. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "category": "string",
      "coverage": {},
      "description": "string",
      "exampleQueries": [
        "string"
      ],
      "id": "string",
      "languages": [
        "string"
      ],
      "modality": [
        "string"
      ],
      "name": "Ava Chen",
      "pricing": {},
      "responseSchema": {},
      "size": 1,
      "source": "string",
      "topics": [
        "string"
      ],
      "type": "string",
      "updateFrequency": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `category` | string |  |
| `coverage` | object |  |
| `description` | string |  |
| `exampleQueries` | array<string> |  |
| `id` | string |  |
| `languages` | array<string> |  |
| `modality` | array<string> |  |
| `name` | string |  |
| `pricing` | object |  |
| `responseSchema` | object |  |
| `size` | number |  |
| `source` | string |  |
| `topics` | array<string> |  |
| `type` | string |  |
| `updateFrequency` | string |  |

## Native endpoint

Through the native Valyu API, this operation is `GET /datasources` (base URL `https://api.valyu.ai/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-datasources.md) for the provider-specific parameters and requirements.

