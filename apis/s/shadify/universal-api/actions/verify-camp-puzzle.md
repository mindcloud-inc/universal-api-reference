# Shadify: Verify Camp Puzzle

Retrieves a Camp validation result from Shadify.

```
POST https://connect.mindcloud.co/v2/universal/apps/shadify/actions/verify-camp-puzzle/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Shadify `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/shadify/actions/verify-camp-puzzle/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "rowTents[]": [
      1,
      2,
      2,
      1,
      0,
      2,
      1
    ],
    "columnTents[]": [
      1,
      1,
      0,
      2,
      0,
      2,
      3
    ],
    "solution[]": [
      [
        0,
        0,
        0,
        1,
        0,
        2,
        1
      ],
      [
        0,
        0,
        0,
        2,
        0,
        1,
        2
      ],
      [
        0,
        2,
        0,
        0,
        0,
        2,
        0
      ],
      [
        0,
        1,
        0,
        0,
        0,
        1,
        2
      ],
      [
        0,
        0,
        0,
        0,
        0,
        0,
        1
      ],
      [
        2,
        0,
        0,
        2,
        0,
        0,
        1
      ],
      [
        1,
        0,
        0,
        1,
        0,
        0,
        2
      ]
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/shadify/actions/verify-camp-puzzle/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "rowTents[]": [1,2,2,1,0,2,1],
      "columnTents[]": [1,1,0,2,0,2,3],
      "solution[]": [[0,0,0,1,0,2,1],[0,0,0,2,0,1,2],[0,2,0,0,0,2,0],[0,1,0,0,0,1,2],[0,0,0,0,0,0,1],[2,0,0,2,0,0,1],[1,0,0,1,0,0,2]]
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `rowTents[]` | array<number> | yes | Required array of tent counts for each row. Default: `[1,2,2,1,0,2,1]`. |
| `columnTents[]` | array<number> | yes | Required array of tent counts for each column. Default: `[1,1,0,2,0,2,3]`. |
| `solution[]` | array<array> | yes | Required completed Camp grid, where 1 values are trees and 2 values are tents. Default: `[[0,0,0,1,0,2,1],[0,0,0,2,0,1,2],[0,2,0,0,0,2,0],[0,1,0,0,0,1,2],[0,0,0,0,0,0,1],[2,0,0,2,0,0,1],[1,0,0,1,0,0,2]]`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "isValid": true,
      "message": "string",
      "position": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `isValid` | boolean | Whether the Camp solution is valid. |
| `message` | string | Validation message. |
| `position` | string | Invalid position. |

## Native endpoint

Through the native Shadify API, this operation is `POST /camp/verifier` (base URL `https://shadify.yurace.pro/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/verify-camp-puzzle.md) for the provider-specific parameters and requirements.

