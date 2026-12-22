# Addressfinder: Verify AU Address

Verifies a full Australian address in Addressfinder.

```
POST https://connect.mindcloud.co/v2/universal/apps/addressfinder/actions/verify-au-address/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Addressfinder `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/addressfinder/actions/verify-au-address/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "q": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/addressfinder/actions/verify-au-address/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "q": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `q` | string | yes | The address to be verified. |
| `gnaf` | string | no | Set to 1 to query the GNAF database. Default: `1`. |
| `paf` | string | no | Set to 1 to query the PAF database. Default: `1`. |
| `gps` | string | no | Set to 1 to return latitude and longitude when available. |
| `extended` | string | no | Set to 1 to return additional GNAF metadata. |
| `census` | number | no | Census year used for statistical area identifiers. |
| `stateCodes` | string | no | Filter results by state or territory codes. |
| `domain` | string | no | Registered domain used for activity monitoring. |
| `postBox` | string | no | Set to 0 to exclude box-type addresses from verification results. |
| `ascii` | string | no | Set to 1 to normalize special characters to ASCII equivalents. |
| `format` | string | no | Response format. Default: `json`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Addressfinder API returns.

## Native endpoint

Through the native Addressfinder API, this operation is `GET /au/address/v2/verification` (base URL `https://api.addressfinder.io/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/verify-au-address.md) for the provider-specific parameters and requirements.

