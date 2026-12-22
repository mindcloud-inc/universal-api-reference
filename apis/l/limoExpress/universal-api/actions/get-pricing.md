# LimoExpress: Get Pricing

Retrieves pricing for coordinates in LimoExpress.

```
POST https://connect.mindcloud.co/v2/universal/apps/limoExpress/actions/get-pricing/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a LimoExpress `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [filtering](../filtering.md) (`where`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/limoExpress/actions/get-pricing/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "fromLatitude": 1,
    "fromLongitude": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/limoExpress/actions/get-pricing/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "fromLatitude": 1,
      "fromLongitude": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `fromLatitude` | number | yes | FROM latitude coordinate. |
| `fromLongitude` | number | yes | FROM longitude coordinate. |
| `toLatitude` | number | no | TO latitude coordinate. |
| `toLongitude` | number | no | TO longitude coordinate. |
| `currencyId` | string | no | Currency identifier. |
| `vehicleClassId` | string | no | Vehicle class identifier. |
| `distance` | number | no | Distance between start and end locations. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": [
        {}
      ],
      "message": "string",
      "success": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | array<object> | Pricing result rows. |
| `message` | string | Pricing calculation status message. |
| `success` | boolean | Pricing calculation success flag. |

## Native endpoint

Through the native LimoExpress API, this operation is `GET /api/integration/pricing` (base URL `https://api.limoexpress.me`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-pricing.md) for the provider-specific parameters and requirements.

