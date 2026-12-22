# IPLocate: Lookup Historical IP



```
POST https://connect.mindcloud.co/v2/universal/apps/iPLocate/actions/lookup-historical-ip/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a IPLocate `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/iPLocate/actions/lookup-historical-ip/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "ip": "string",
    "at": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/iPLocate/actions/lookup-historical-ip/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "ip": "string",
      "at": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `ip` | string | yes | IPv4 or IPv6 address to look up historically. |
| `at` | string | yes | Specific historical lookup date in YYYY-MM-DD format. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "abuse": {},
      "asn": {},
      "calling_code": "string",
      "city": "string",
      "company": {},
      "continent": "string",
      "country": "string",
      "country_code": "string",
      "currency_code": "string",
      "hosting": {},
      "ip": "string",
      "is_anycast": true,
      "is_eu": true,
      "is_satellite": true,
      "latitude": 1,
      "longitude": 1,
      "postal_code": "string",
      "privacy": {},
      "subdivision": "string",
      "time_zone": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `abuse` | object |  |
| `asn` | object |  |
| `calling_code` | string |  |
| `city` | string |  |
| `company` | object |  |
| `continent` | string |  |
| `country` | string |  |
| `country_code` | string |  |
| `currency_code` | string |  |
| `hosting` | object |  |
| `ip` | string |  |
| `is_anycast` | boolean |  |
| `is_eu` | boolean |  |
| `is_satellite` | boolean |  |
| `latitude` | number |  |
| `longitude` | number |  |
| `postal_code` | string |  |
| `privacy` | object |  |
| `subdivision` | string |  |
| `time_zone` | string |  |

## Native endpoint

Through the native IPLocate API, this operation is `GET /lookup/:ip` (base URL `https://iplocate.io/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/lookup-historical-ip.md) for the provider-specific parameters and requirements.

