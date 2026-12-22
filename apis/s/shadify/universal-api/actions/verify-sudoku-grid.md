# Shadify: Verify Sudoku Grid

Retrieves a Sudoku validation result from Shadify.

```
POST https://connect.mindcloud.co/v2/universal/apps/shadify/actions/verify-sudoku-grid/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Shadify `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/shadify/actions/verify-sudoku-grid/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "task[]": [
      [
        1,
        2,
        3,
        4,
        5,
        6,
        7,
        8,
        9
      ],
      [
        4,
        5,
        6,
        7,
        8,
        9,
        1,
        2,
        3
      ],
      [
        7,
        8,
        9,
        1,
        2,
        3,
        4,
        5,
        6
      ],
      [
        2,
        3,
        4,
        5,
        6,
        7,
        8,
        9,
        1
      ],
      [
        5,
        6,
        7,
        8,
        9,
        1,
        2,
        3,
        4
      ],
      [
        8,
        9,
        1,
        2,
        3,
        4,
        5,
        6,
        7
      ],
      [
        3,
        4,
        5,
        6,
        7,
        8,
        9,
        1,
        2
      ],
      [
        6,
        7,
        8,
        9,
        1,
        2,
        3,
        4,
        5
      ],
      [
        9,
        1,
        2,
        3,
        4,
        5,
        6,
        7,
        8
      ]
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/shadify/actions/verify-sudoku-grid/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "task[]": [[1,2,3,4,5,6,7,8,9],[4,5,6,7,8,9,1,2,3],[7,8,9,1,2,3,4,5,6],[2,3,4,5,6,7,8,9,1],[5,6,7,8,9,1,2,3,4],[8,9,1,2,3,4,5,6,7],[3,4,5,6,7,8,9,1,2],[6,7,8,9,1,2,3,4,5],[9,1,2,3,4,5,6,7,8]]
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `task[]` | array<array> | yes | Required solved Sudoku grid as a 9x9 array of numbers. Default: `[[1,2,3,4,5,6,7,8,9],[4,5,6,7,8,9,1,2,3],[7,8,9,1,2,3,4,5,6],[2,3,4,5,6,7,8,9,1],[5,6,7,8,9,1,2,3,4],[8,9,1,2,3,4,5,6,7],[3,4,5,6,7,8,9,1,2],[6,7,8,9,1,2,3,4,5],[9,1,2,3,4,5,6,7,8]]`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "isValid": true,
      "position": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `isValid` | boolean | Whether the Sudoku task is valid. |
| `position` | string | Error position, or an empty string when valid. |

## Native endpoint

Through the native Shadify API, this operation is `POST /sudoku/verifier` (base URL `https://shadify.yurace.pro/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/verify-sudoku-grid.md) for the provider-specific parameters and requirements.

