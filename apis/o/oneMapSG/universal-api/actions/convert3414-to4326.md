# OneMap SG: Convert SVY21 to WGS84

Converts SVY21 coordinates to WGS84 in OneMap SG.

```
POST https://connect.mindcloud.co/v2/universal/apps/oneMapSG/actions/convert3414-to4326/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a OneMap SG `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/oneMapSG/actions/convert3414-to4326/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "x": "28983.788791079794",
    "y": "33554.5098132845"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/oneMapSG/actions/convert3414-to4326/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "x": "28983.788791079794",
      "y": "33554.5098132845"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `x` | number | yes | The SVY21 X coordinate. Example: `28983.788791079794`. |
| `y` | number | yes | The SVY21 Y coordinate. Example: `33554.5098132845`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "latitude": 1,
      "longitude": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `latitude` | number |  |
| `longitude` | number |  |

## Native endpoint

Through the native OneMap SG API, this operation is `GET /api/common/convert/3414to4326` (base URL `https://www.onemap.gov.sg`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/convert3414-to4326.md) for the provider-specific parameters and requirements.

