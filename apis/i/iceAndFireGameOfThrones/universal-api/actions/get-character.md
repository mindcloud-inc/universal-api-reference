# Ice and Fire (Game of Thrones): Get Character



```
POST https://connect.mindcloud.co/v2/universal/apps/iceAndFireGameOfThrones/actions/get-character/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Ice and Fire (Game of Thrones) `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/iceAndFireGameOfThrones/actions/get-character/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "characterId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/iceAndFireGameOfThrones/actions/get-character/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "characterId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `characterId` | number | yes | The numeric ID of the character to retrieve. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "aliases": [
        "string"
      ],
      "allegiances": [
        "string"
      ],
      "books": [
        "string"
      ],
      "born": "string",
      "culture": "string",
      "died": "string",
      "father": "string",
      "gender": "string",
      "mother": "string",
      "name": "Ava Chen",
      "playedBy": [
        "string"
      ],
      "povBooks": [
        "string"
      ],
      "spouse": "string",
      "titles": [
        "string"
      ],
      "tvSeries": [
        "string"
      ],
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `aliases` | array<string> |  |
| `allegiances` | array<string> |  |
| `books` | array<string> |  |
| `born` | string |  |
| `culture` | string |  |
| `died` | string |  |
| `father` | string |  |
| `gender` | string |  |
| `mother` | string |  |
| `name` | string |  |
| `playedBy` | array<string> |  |
| `povBooks` | array<string> |  |
| `spouse` | string |  |
| `titles` | array<string> |  |
| `tvSeries` | array<string> |  |
| `url` | string |  |

## Native endpoint

Through the native Ice and Fire (Game of Thrones) API, this operation is `GET /characters/:characterId` (base URL `https://anapioficeandfire.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-character.md) for the provider-specific parameters and requirements.

