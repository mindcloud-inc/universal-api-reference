# KickFire: Get Company by IP Address

Retrieves company firmographic data from KickFire by IP address.

```
POST https://connect.mindcloud.co/v2/universal/apps/kickFire/actions/get-company-by-ip-address/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a KickFire `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/kickFire/actions/get-company-by-ip-address/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "ip": "104.244.42.129"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/kickFire/actions/get-company-by-ip-address/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "ip": "104.244.42.129"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `ip` | string | yes | Public IPv4 address to enrich. Example: `104.244.42.129`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": [
        [
          {}
        ]
      ],
      "results": 1,
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data[]` | array<object> |  |
| `data[].companyName` | string |  |
| `data[].confidence` | number |  |
| `data[].dstOffset` | number |  |
| `data[].isISP` | number |  |
| `data[].isMobile` | number |  |
| `data[].isWifi` | number |  |
| `data[].timeZoneId` | string |  |
| `data[].timeZoneName` | string |  |
| `data[].tradeName` | string |  |
| `data[].utcOffset` | string |  |
| `data[].website` | string |  |
| `results` | number |  |
| `status` | string |  |

## Native endpoint

Through the native KickFire API, this operation is `GET /v3/company` (base URL `https://api.kickfire.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-company-by-ip-address.md) for the provider-specific parameters and requirements.

