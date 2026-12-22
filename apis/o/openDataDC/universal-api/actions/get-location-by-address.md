# Open Data DC: Get Location By Address



```
POST https://connect.mindcloud.co/v2/universal/apps/openDataDC/actions/get-location-by-address/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Open Data DC `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/openDataDC/actions/get-location-by-address/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "address": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/openDataDC/actions/get-location-by-address/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "address": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `address` | string | yes | Address string value. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "Message": "string",
      "Result": {
        "addresses": {
          "0": {
            "address": {
              "properties": {
                "FullAddress": "string",
                "Latitude": 1,
                "Longitude": 1,
                "MarId": "string",
                "Ward": "string"
              }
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
| `Message` | string | Provider message when present. |
| `Result.addresses` | array<object> | Matched address records with geometry and zones. |
| `Result.addresses.0.address.properties.FullAddress` | string | Matched full address. |
| `Result.addresses.0.address.properties.Latitude` | number | Latitude. |
| `Result.addresses.0.address.properties.Longitude` | number | Longitude. |
| `Result.addresses.0.address.properties.MarId` | string | Master Address Repository identifier. |
| `Result.addresses.0.address.properties.Ward` | string | Ward value when included. |
| `Success` | boolean | Whether the MAR lookup succeeded. |

## Native endpoint

Through the native Open Data DC API, this operation is `GET /api/v2.2/locations/:address` (base URL `https://datagate.dc.gov/mar/open`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-location-by-address.md) for the provider-specific parameters and requirements.

