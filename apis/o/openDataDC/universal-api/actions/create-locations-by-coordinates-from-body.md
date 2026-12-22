# Open Data DC: Create Locations By Coordinates From Body



```
POST https://connect.mindcloud.co/v2/universal/apps/openDataDC/actions/create-locations-by-coordinates-from-body/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Open Data DC `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/openDataDC/actions/create-locations-by-coordinates-from-body/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "latlong": "string",
    "distance": "string",
    "zones": "string",
    "geo": "false"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/openDataDC/actions/create-locations-by-coordinates-from-body/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "latlong": "string",
      "distance": "string",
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
| `latlong` | string | yes | Latitude/longitude string value in the request JSON object. Provider runtime expects the singular key `latlong`. |
| `distance` | string | yes | Distance, for example 100ft. |
| `zones` | string | yes | Comma-delimited zone values, for example ward,psa. |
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
| `Result` | array<object> | Reverse geocoded address results. |
| `Result.0.address.properties.FullAddress` | string | Matched full address. |
| `Success` | boolean | Whether the request succeeded. |

## Native endpoint

Through the native Open Data DC API, this operation is `POST /api/v2.2/locations/:distance/:geo` (base URL `https://datagate.dc.gov/mar/open`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-locations-by-coordinates-from-body.md) for the provider-specific parameters and requirements.

