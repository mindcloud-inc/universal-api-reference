# Shadify: Load Set Game State

Retrieves a Set game state from Shadify.

```
POST https://connect.mindcloud.co/v2/universal/apps/shadify/actions/load-set-game-state/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Shadify `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/shadify/actions/load-set-game-state/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "state": "0-1-2-3-4-5-6-7-8-9-10-11"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/shadify/actions/load-set-game-state/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "state": "0-1-2-3-4-5-6-7-8-9-10-11"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `state` | string | yes | Required Set game state string from a previous Start Set Game response. Default: `0-1-2-3-4-5-6-7-8-9-10-11`. |
| `possibleSets` | boolean | no | Optional true or false value that includes possible set hints. Default is true. Default: `true`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `action` | string | no | Optional add or remove action for the current Set game state. |
| `cards` | string | no | Required for action=remove. Dash-joined card IDs such as 1-2-3. |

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

Through the native Shadify API, this operation is `GET /set/:state` (base URL `https://shadify.yurace.pro/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/load-set-game-state.md) for the provider-specific parameters and requirements.

