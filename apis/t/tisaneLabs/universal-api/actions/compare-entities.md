# Tisane Labs: Compare Entities

Compares named entities in Tisane Labs.

```
POST https://connect.mindcloud.co/v2/universal/apps/tisaneLabs/actions/compare-entities/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Tisane Labs `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tisaneLabs/actions/compare-entities/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "language1": "en",
    "entity1": "Gary Youngman MD",
    "language2": "en",
    "entity2": "Gary Oldman"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/tisaneLabs/actions/compare-entities/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "language1": "en",
      "entity1": "Gary Youngman MD",
      "language2": "en",
      "entity2": "Gary Oldman"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `language1` | string | yes | IETF language tag for the first entity. Example: `en`. |
| `entity1` | string | yes | First compound named entity to compare. Example: `Gary Youngman MD`. |
| `language2` | string | yes | IETF language tag for the second entity. Example: `en`. |
| `entity2` | string | yes | Second compound named entity to compare. Example: `Gary Oldman`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "differences": [
        "string"
      ],
      "result": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `differences` | array<string> | Detected entity differences. |
| `result` | string | Comparison result. |

## Native endpoint

Through the native Tisane Labs API, this operation is `POST /compare/entities` (base URL `https://api.tisane.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/compare-entities.md) for the provider-specific parameters and requirements.

