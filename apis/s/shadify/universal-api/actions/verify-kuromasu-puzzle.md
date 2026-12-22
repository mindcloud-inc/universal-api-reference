# Shadify: Verify Kuromasu Puzzle

Retrieves a Kuromasu validation result from Shadify.

```
POST https://connect.mindcloud.co/v2/universal/apps/shadify/actions/verify-kuromasu-puzzle/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Shadify `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/shadify/actions/verify-kuromasu-puzzle/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "solution[]": [
      [
        "6",
        "4",
        "x",
        "4",
        "6"
      ],
      [
        "9",
        "7",
        "8",
        "7",
        "9"
      ],
      [
        "9",
        "7",
        "8",
        "7",
        "9"
      ],
      [
        "5",
        "x",
        "4",
        "x",
        "5"
      ],
      [
        "9",
        "5",
        "8",
        "5",
        "9"
      ]
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/shadify/actions/verify-kuromasu-puzzle/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "solution[]": [["6","4","x","4","6"],["9","7","8","7","9"],["9","7","8","7","9"],["5","x","4","x","5"],["9","5","8","5","9"]]
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `solution[]` | array<array> | yes | Required completed Kuromasu grid. Default: `[["6","4","x","4","6"],["9","7","8","7","9"],["9","7","8","7","9"],["5","x","4","x","5"],["9","5","8","5","9"]]`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "isValid": true,
      "position": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `isValid` | boolean | Whether the Kuromasu solution is valid. |
| `position` | object | Invalid row and column position. |

## Native endpoint

Through the native Shadify API, this operation is `POST /kuromasu/verifier` (base URL `https://shadify.yurace.pro/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/verify-kuromasu-puzzle.md) for the provider-specific parameters and requirements.

