# IP2Location.io IP Geolocation: List Hosted Domains by IP

Retrieves hosted domains from IP2Location.io by IP address.

```
POST https://connect.mindcloud.co/v2/universal/apps/iP2LocationioIPGeolocationAPI/actions/list-hosted-domains-by-ip/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a IP2Location.io IP Geolocation `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/iP2LocationioIPGeolocationAPI/actions/list-hosted-domains-by-ip/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "ip": "8.8.8.8"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/iP2LocationioIPGeolocationAPI/actions/list-hosted-domains-by-ip/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "ip": "8.8.8.8"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `ip` | string | yes | IPv4 or IPv6 address to look up. Example: `8.8.8.8`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `page` | number | no | Page number for hosted domain results. Example: `1`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "domains": [
        "string"
      ],
      "ip": "string",
      "page": 1,
      "perPage": 1,
      "totalDomains": 1,
      "totalPages": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `domains` | array<string> |  |
| `ip` | string |  |
| `page` | number |  |
| `perPage` | number |  |
| `totalDomains` | number |  |
| `totalPages` | number |  |

## Native endpoint

Through the native IP2Location.io IP Geolocation API, this operation is `GET https://domains.ip2whois.com/domains` (base URL `https://api.ip2location.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-hosted-domains-by-ip.md) for the provider-specific parameters and requirements.

