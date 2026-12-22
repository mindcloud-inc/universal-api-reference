# IPInfo: Get Lite IP Details



```
POST https://connect.mindcloud.co/v2/universal/apps/iPInfo/actions/get-lite-ip-details/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a IPInfo `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/iPInfo/actions/get-lite-ip-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "ip": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/iPInfo/actions/get-lite-ip-details/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "ip": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `ip` | string | yes | A single IPv4 or IPv6 IP address to look up. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "asDomain": "string",
      "asn": "string",
      "asName": "Ava Chen",
      "continent": "string",
      "continentCode": "string",
      "country": "string",
      "countryCode": "string",
      "ip": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `asDomain` | string |  |
| `asn` | string |  |
| `asName` | string |  |
| `continent` | string |  |
| `continentCode` | string |  |
| `country` | string |  |
| `countryCode` | string |  |
| `ip` | string |  |

## Native endpoint

Through the native IPInfo API, this operation is `GET /lite/:ip` (base URL `https://api.ipinfo.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-lite-ip-details.md) for the provider-specific parameters and requirements.

