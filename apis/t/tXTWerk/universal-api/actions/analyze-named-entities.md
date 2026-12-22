# TXT Werk: Analyze Named Entities

Retrieves named entities from text in TXT Werk.

```
POST https://connect.mindcloud.co/v2/universal/apps/tXTWerk/actions/analyze-named-entities/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a TXT Werk `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tXTWerk/actions/analyze-named-entities/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/tXTWerk/actions/analyze-named-entities/run', {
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
| `text` | string | yes | The text to analyze. |
| `language` | string | no | Optional input language; omit to let TXT Werk detect it automatically. |
| `nentities` | number | no | Maximum number of entities to return. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `nerMinConfidence` | number | no | Minimum confidence threshold for returned entities. |
| `nerMinRelevance` | number | no | Minimum relevance threshold for returned entities. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "language": "string",
      "text": "string",
      "timestamp": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `language` | string |  |
| `text` | string |  |
| `timestamp` | number |  |

## Native endpoint

Through the native TXT Werk API, this operation is `POST /rest/txt/analyzer` (base URL `https://api.txtwerk.de`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/analyze-named-entities.md) for the provider-specific parameters and requirements.

