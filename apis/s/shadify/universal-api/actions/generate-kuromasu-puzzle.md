# Shadify: Generate Kuromasu Puzzle

Retrieves a random Kuromasu puzzle from Shadify.

```
POST https://connect.mindcloud.co/v2/universal/apps/shadify/actions/generate-kuromasu-puzzle/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Shadify `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/shadify/actions/generate-kuromasu-puzzle/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/shadify/actions/generate-kuromasu-puzzle/run', {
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
| `width` | number | no | Optional grid width from 4 to 15. Default is 5. Default: `5`. |
| `height` | number | no | Optional grid height from 4 to 15. Default is 5. Default: `5`. |
| `fill` | number | no | Optional ready-cell fill level from 10 to 50 percent. Default is 30. Default: `30`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "height": 1,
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
      "width": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `height` | number | Grid height. |
| `solution` | array<array> | Solved grid. |
| `task` | array<array> | Kuromasu task grid. |
| `width` | number | Grid width. |

## Native endpoint

Through the native Shadify API, this operation is `GET /kuromasu/generator` (base URL `https://shadify.yurace.pro/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/generate-kuromasu-puzzle.md) for the provider-specific parameters and requirements.

