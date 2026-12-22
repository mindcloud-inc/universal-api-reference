# Addressfinder: Get AU Address Metadata

Retrieves metadata for an Australian address from Addressfinder.

```
POST https://connect.mindcloud.co/v2/universal/apps/addressfinder/actions/get-au-address-metadata/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Addressfinder `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/addressfinder/actions/get-au-address-metadata/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/addressfinder/actions/get-au-address-metadata/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | Unique address identifier obtained from the AU Address Autocomplete API. |
| `source` | string | no | Address source dataset filter. Default: `GNAF,PAF`. |
| `gps` | string | no | Set to 1 to include latitude and longitude when available. |
| `census` | number | no | Census year used for statistical area identifiers. Default: `2016`. |
| `domain` | string | no | Registered domain used for activity monitoring. |
| `ascii` | string | no | Set to 1 to normalize special characters to ASCII equivalents. |
| `format` | string | no | Response format. Default: `json`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Addressfinder API returns.

## Native endpoint

Through the native Addressfinder API, this operation is `GET /au/address/metadata` (base URL `https://api.addressfinder.io/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-au-address-metadata.md) for the provider-specific parameters and requirements.

