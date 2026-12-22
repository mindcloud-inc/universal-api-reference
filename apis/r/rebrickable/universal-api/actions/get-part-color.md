# Rebrickable: Get Part Color

Retrieves a LEGO part color from Rebrickable.

```
POST https://connect.mindcloud.co/v2/universal/apps/rebrickable/actions/get-part-color/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Rebrickable `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rebrickable/actions/get-part-color/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "partNum": "string",
    "colorId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rebrickable/actions/get-part-color/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "partNum": "string",
      "colorId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `partNum` | string | yes | Rebrickable part number. |
| `colorId` | number | yes | Rebrickable color ID for the part/color combination. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "elements": [
        "string"
      ],
      "num_set_parts": 1,
      "num_sets": 1,
      "part_img_url": "https://example.com",
      "year_from": 1,
      "year_to": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `elements` | array<string> |  |
| `num_set_parts` | number |  |
| `num_sets` | number |  |
| `part_img_url` | string |  |
| `year_from` | number |  |
| `year_to` | number |  |

## Native endpoint

Through the native Rebrickable API, this operation is `GET /lego/parts/:part_num/colors/:color_id/` (base URL `https://rebrickable.com/api/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-part-color.md) for the provider-specific parameters and requirements.

