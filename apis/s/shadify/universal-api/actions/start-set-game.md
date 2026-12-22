# Shadify: Start Set Game

Retrieves a new Set game state from Shadify.

```
POST https://connect.mindcloud.co/v2/universal/apps/shadify/actions/start-set-game/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Shadify `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/shadify/actions/start-set-game/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/shadify/actions/start-set-game/run', {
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
| `possibleSets` | boolean | no | Optional true or false value that includes possible set hints. Default is true. Default: `true`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "freeCards": [
        {}
      ],
      "layout": [
        {}
      ],
      "possibleSets": [
        [
          "string"
        ]
      ],
      "state": "string",
      "wonCards": [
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
| `freeCards` | array<object> | Cards not currently in play. |
| `layout` | array<object> | Cards available on the table. |
| `possibleSets` | array<array> | Possible set combinations. |
| `state` | string | Serializable game state. |
| `wonCards` | array<object> | Cards already won. |

## Native endpoint

Through the native Shadify API, this operation is `GET /set/start` (base URL `https://shadify.yurace.pro/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/start-set-game.md) for the provider-specific parameters and requirements.

