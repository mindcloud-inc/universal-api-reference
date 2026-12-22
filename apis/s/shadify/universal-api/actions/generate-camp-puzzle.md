# Shadify: Generate Camp Puzzle

Retrieves a random Camp puzzle from Shadify.

```
POST https://connect.mindcloud.co/v2/universal/apps/shadify/actions/generate-camp-puzzle/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Shadify `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/shadify/actions/generate-camp-puzzle/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/shadify/actions/generate-camp-puzzle/run', {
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
| `width` | number | no | Optional puzzle width from 5 to 15. Default is 7. Default: `7`. |
| `height` | number | no | Optional puzzle height from 5 to 15. Default is 7. Default: `7`. |
| `solution` | boolean | no | Optional true or false value that includes the solution. Default is true. Default: `true`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "columnTents": [
        1
      ],
      "height": 1,
      "rowTents": [
        1
      ],
      "solution": [
        [
          "string"
        ]
      ],
      "task": [
        [
          "string"
        ]
      ],
      "trees": 1,
      "width": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `columnTents` | array<number> | Tent counts per column. |
| `height` | number | Puzzle height. |
| `rowTents` | array<number> | Tent counts per row. |
| `solution` | array<array> | Solved puzzle grid. |
| `task` | array<array> | Puzzle task grid. |
| `trees` | number | Tree count. |
| `width` | number | Puzzle width. |

## Native endpoint

Through the native Shadify API, this operation is `GET /camp/generator` (base URL `https://shadify.yurace.pro/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/generate-camp-puzzle.md) for the provider-specific parameters and requirements.

