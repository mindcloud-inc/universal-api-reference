# Rebrickable: List Parts

Finds LEGO part records in Rebrickable.

```
POST https://connect.mindcloud.co/v2/universal/apps/rebrickable/actions/list-parts/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Rebrickable `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rebrickable/actions/list-parts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rebrickable/actions/list-parts/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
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
| `search` | string | no | Search term for part name or number. |
| `partNum` | string | no | Filter by one exact Rebrickable part number. |
| `partNums` | string | no | Comma-separated Rebrickable part numbers to fetch together. |
| `partCatId` | number | no | Only return parts in this Rebrickable part category. |
| `colorId` | number | no | Only return parts in this Rebrickable color. |
| `bricklinkId` | string | no | Filter by BrickLink part ID. |
| `brickowlId` | string | no | Filter by BrickOwl part ID. |
| `legoId` | string | no | Filter by LEGO element or design ID. |
| `ldrawId` | string | no | Filter by LDraw part ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "external_ids": {},
      "name": "Ava Chen",
      "part_cat_id": 1,
      "part_img_url": "https://example.com",
      "part_num": "string",
      "part_url": "https://example.com",
      "print_of": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `external_ids` | object |  |
| `name` | string |  |
| `part_cat_id` | number |  |
| `part_img_url` | string |  |
| `part_num` | string |  |
| `part_url` | string |  |
| `print_of` | string |  |

## Native endpoint

Through the native Rebrickable API, this operation is `GET /lego/parts/` (base URL `https://rebrickable.com/api/v3`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-parts.md) for the provider-specific parameters and requirements.

