# OneMap SG: Convert EPSG:3857 to SVY21

Converts EPSG:3857 coordinates to SVY21 in OneMap SG.

```
POST https://connect.mindcloud.co/v2/universal/apps/oneMapSG/actions/convert3857-to3414/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a OneMap SG `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/oneMapSG/actions/convert3857-to3414/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "x": "11559656.16256661",
    "y": "146924.54200324757"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/oneMapSG/actions/convert3857-to3414/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "x": "11559656.16256661",
      "y": "146924.54200324757"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `x` | number | yes | The EPSG:3857 X coordinate. Example: `11559656.16256661`. |
| `y` | number | yes | The EPSG:3857 Y coordinate. Example: `146924.54200324757`. |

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
| `X` | number |  |
| `Y` | number |  |

## Native endpoint

Through the native OneMap SG API, this operation is `GET /api/common/convert/3857to3414` (base URL `https://www.onemap.gov.sg`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/convert3857-to3414.md) for the provider-specific parameters and requirements.

