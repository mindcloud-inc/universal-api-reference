# National Weather Service: Get Latest Product By Type And Location

Retrieves the latest text product from National Weather Service by type and location.

```
POST https://connect.mindcloud.co/v2/universal/apps/nationalWeatherService/actions/get-latest-product-by-type-and-location/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a National Weather Service `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/nationalWeatherService/actions/get-latest-product-by-type-and-location/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/nationalWeatherService/actions/get-latest-product-by-type-and-location/run', {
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
| `locationId` | string | no | NWS text product location identifier, such as TOP. |
| `typeId` | string | no | NWS text product type identifier, such as AFD. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native National Weather Service API returns.

## Native endpoint

Through the native National Weather Service API, this operation is `GET /products/types/:typeId/locations/:locationId/latest` (base URL `https://api.weather.gov`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-latest-product-by-type-and-location.md) for the provider-specific parameters and requirements.

