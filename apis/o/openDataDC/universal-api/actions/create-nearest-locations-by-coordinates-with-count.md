# Open Data DC: Create Nearest Locations By Coordinates With Count



```
POST https://connect.mindcloud.co/v2/universal/apps/openDataDC/actions/create-nearest-locations-by-coordinates-with-count/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Open Data DC `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/openDataDC/actions/create-nearest-locations-by-coordinates-with-count/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "latlong": "string",
    "count": 1,
    "zones": "string",
    "geo": "false"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/openDataDC/actions/create-nearest-locations-by-coordinates-with-count/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "latlong": "string",
      "count": 1,
      "zones": "string",
      "geo": "false"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `latlong` | string | yes | Latitude and longitude, for example 38.888,-77.00. |
| `count` | number | yes | Nearest location number. |
| `zones` | string | yes | Comma-separated zones, for example ward,psa. |
| `geo` | boolean | yes | Whether to include geometry. Default: `false`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "Message": "string",
      "Result": {
        "0": {
          "address": {
            "properties": {
              "FullAddress": "string"
            }
          }
        }
      },
      "Success": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `Message` | string | Provider message. |
| `Result` | array<object> | Nearest address results. |
| `Result.0.address.properties.FullAddress` | string | Matched full address. |
| `Success` | boolean | Whether the request succeeded. |

## Native endpoint

Through the native Open Data DC API, this operation is `POST /api/v2.2/locations/:latlong/:count/:zones/:geo` (base URL `https://datagate.dc.gov/mar/open`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-nearest-locations-by-coordinates-with-count.md) for the provider-specific parameters and requirements.

