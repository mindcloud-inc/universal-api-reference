# Greip - Fraud Prevention: Get Bulk IP Lookup

Retrieves lookup data for multiple IP addresses from Greip.

```
POST https://connect.mindcloud.co/v2/universal/apps/greip/actions/get-bulk-ip-lookup/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Greip - Fraud Prevention `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/greip/actions/get-bulk-ip-lookup/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "ips": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/greip/actions/get-bulk-ip-lookup/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "ips": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `ips` | string | yes | Comma-separated IPv4 or IPv6 addresses. Greip documents up to 10 IPs per request. |
| `params` | string | no | Comma-separated response modules to include, such as security, currency, timezone, location, or device. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "asn": {},
      "bogon": true,
      "cityName": "Ava Chen",
      "continentCode": "string",
      "continentName": "Ava Chen",
      "countryCode": "string",
      "countryName": "Ava Chen",
      "ip": "string",
      "iPNumber": 1,
      "ipType": "string",
      "latitude": "string",
      "longitude": "string",
      "regionName": "Ava Chen",
      "zipCode": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `asn` | object |  |
| `bogon` | boolean |  |
| `cityName` | string |  |
| `continentCode` | string |  |
| `continentName` | string |  |
| `countryCode` | string |  |
| `countryName` | string |  |
| `ip` | string |  |
| `iPNumber` | number |  |
| `ipType` | string |  |
| `latitude` | string |  |
| `longitude` | string |  |
| `regionName` | string |  |
| `zipCode` | string |  |

## Native endpoint

Through the native Greip - Fraud Prevention API, this operation is `GET /lookup/ip/bulk` (base URL `https://greipapi.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-bulk-ip-lookup.md) for the provider-specific parameters and requirements.

