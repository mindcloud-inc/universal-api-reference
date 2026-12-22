# Precisely: Timezone By Address

Retrieves time zone details from Precisely by address.

```
POST https://connect.mindcloud.co/v2/universal/apps/precisely/actions/timezone-by-address/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Precisely `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/precisely/actions/timezone-by-address/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "address": "string",
    "timestamp": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/precisely/actions/timezone-by-address/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "address": "string",
      "timestamp": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `address` | string | yes | Single-line address to resolve to a timezone. |
| `timestamp` | number | yes | Unix timestamp in milliseconds for the moment to evaluate. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "dstOffset": 1,
      "matchedAddress": {
        "addressLastLine": "string",
        "areaName1": "Ava Chen",
        "areaName2": "Ava Chen",
        "areaName3": "Ava Chen",
        "country": "string",
        "formattedAddress": "string"
      },
      "timestamp": 1,
      "timezoneName": "Ava Chen",
      "utcOffset": 1,
      "zoneType": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `dstOffset` | number | Daylight saving offset in milliseconds. |
| `matchedAddress.addressLastLine` | string | City, county, region, and country line. |
| `matchedAddress.areaName1` | string | Top-level administrative area, typically state or province. |
| `matchedAddress.areaName2` | string | Secondary administrative area, typically county or district. |
| `matchedAddress.areaName3` | string | City or locality name. |
| `matchedAddress.country` | string | Country code or country name. |
| `matchedAddress.formattedAddress` | string | Formatted matched address. |
| `timestamp` | number | Evaluated Unix timestamp in milliseconds. |
| `timezoneName` | string | Human-readable timezone name. |
| `utcOffset` | number | UTC offset in milliseconds. |
| `zoneType` | string | IANA timezone identifier. |

## Native endpoint

Through the native Precisely API, this operation is `GET /timezone/v1/timezone/byaddress` (base URL `https://api.precisely.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/timezone-by-address.md) for the provider-specific parameters and requirements.

