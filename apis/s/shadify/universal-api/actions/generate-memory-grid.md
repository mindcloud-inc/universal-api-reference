# Shadify: Generate Memory Grid

Retrieves a random memory grid from Shadify.

```
POST https://connect.mindcloud.co/v2/universal/apps/shadify/actions/generate-memory-grid/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Shadify `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/shadify/actions/generate-memory-grid/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/shadify/actions/generate-memory-grid/run', {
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
| `width` | number | no | Optional grid width. Default is 6. Default: `6`. |
| `height` | number | no | Optional grid height. Default is 4. Default: `4`. |
| `pairSize` | number | no | Optional matching group size. Available values are 2, 3, and 4. Default is 3. Default: `3`. |
| `showPositions` | boolean | no | Optional true or false value that includes positions for each pair. Default is true. Default: `true`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "grid": [
        [
          "string"
        ]
      ],
      "height": 1,
      "pairPositions": [
        {}
      ],
      "pairSize": 1,
      "totalPairs": 1,
      "width": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `grid` | array<array> | Memory grid. |
| `height` | number | Grid height. |
| `pairPositions` | array<object> | Positions for each value. |
| `pairSize` | number | Pair size. |
| `totalPairs` | number | Total number of pairs. |
| `width` | number | Grid width. |

## Native endpoint

Through the native Shadify API, this operation is `GET /memory/generator` (base URL `https://shadify.yurace.pro/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/generate-memory-grid.md) for the provider-specific parameters and requirements.

