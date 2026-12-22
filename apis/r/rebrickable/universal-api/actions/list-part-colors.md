# Rebrickable: List Part Colors

Retrieves available colors for a LEGO part in Rebrickable.

```
POST https://connect.mindcloud.co/v2/universal/apps/rebrickable/actions/list-part-colors/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Rebrickable `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rebrickable/actions/list-part-colors/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "partNum": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rebrickable/actions/list-part-colors/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "partNum": "string"
    },
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `partNum` | string | yes | Rebrickable part number. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "color_id": 1,
      "color_name": "Ava Chen",
      "elements": [
        "string"
      ],
      "num_set_parts": 1,
      "num_sets": 1,
      "part_img_url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `color_id` | number |  |
| `color_name` | string |  |
| `elements` | array<string> |  |
| `num_set_parts` | number |  |
| `num_sets` | number |  |
| `part_img_url` | string |  |

## Native endpoint

Through the native Rebrickable API, this operation is `GET /lego/parts/:part_num/colors/` (base URL `https://rebrickable.com/api/v3`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-part-colors.md) for the provider-specific parameters and requirements.

