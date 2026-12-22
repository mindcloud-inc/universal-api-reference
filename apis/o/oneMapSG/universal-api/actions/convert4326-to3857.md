# OneMap SG: Convert WGS84 to EPSG:3857

Converts WGS84 coordinates to EPSG:3857 in OneMap SG.

```
POST https://connect.mindcloud.co/v2/universal/apps/oneMapSG/actions/convert4326-to3857/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a OneMap SG `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/oneMapSG/actions/convert4326-to3857/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "latitude": "1.319728905",
    "longitude": "103.8421581"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/oneMapSG/actions/convert4326-to3857/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "latitude": "1.319728905",
      "longitude": "103.8421581"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `latitude` | number | yes | The WGS84 latitude value. Example: `1.319728905`. |
| `longitude` | number | yes | The WGS84 longitude value. Example: `103.8421581`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "X": 1,
      "Y": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `X` | number | The converted EPSG:3857 X coordinate. |
| `Y` | number | The converted EPSG:3857 Y coordinate. |

## Native endpoint

Through the native OneMap SG API, this operation is `GET /api/common/convert/4326to3857` (base URL `https://www.onemap.gov.sg`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/convert4326-to3857.md) for the provider-specific parameters and requirements.

