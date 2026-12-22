# Precisely: Get PreciselyID By Address

Retrieves a PreciselyID for an address in Precisely.

```
POST https://connect.mindcloud.co/v2/universal/apps/precisely/actions/get-preciselyid-by-address/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Precisely `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/precisely/actions/get-preciselyid-by-address/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/precisely/actions/get-preciselyid-by-address/run', {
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
| `address` | string | yes | Single-line address to resolve to a PreciselyID. |
| `country` | string | no | ISO country code or country name. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "key": "string",
      "matchedAddress": {
        "addressLastLine": "string",
        "addressNumber": "string",
        "areaName1": "Ava Chen",
        "areaName2": "Ava Chen",
        "areaName3": "Ava Chen",
        "country": "string",
        "formattedAddress": "string",
        "mainAddressLine": "string",
        "postCode": "string",
        "postCodeExt": "string",
        "streetName": "Ava Chen"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `key` | string | PreciselyID returned for the input address. |
| `matchedAddress.addressLastLine` | string | City, region, and postal line. |
| `matchedAddress.addressNumber` | string | Address number. |
| `matchedAddress.areaName1` | string | Top-level administrative area, typically state or province. |
| `matchedAddress.areaName2` | string | Secondary administrative area, typically county or district. |
| `matchedAddress.areaName3` | string | City or locality name. |
| `matchedAddress.country` | string | Country code or country name. |
| `matchedAddress.formattedAddress` | string | Fully formatted matched address. |
| `matchedAddress.mainAddressLine` | string | Primary street-address line. |
| `matchedAddress.postCode` | string | Postal code. |
| `matchedAddress.postCodeExt` | string | Postal code extension. |
| `matchedAddress.streetName` | string | Street name. |

## Native endpoint

Through the native Precisely API, this operation is `GET /geocode/v1/key/byaddress` (base URL `https://api.precisely.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-preciselyid-by-address.md) for the provider-specific parameters and requirements.

