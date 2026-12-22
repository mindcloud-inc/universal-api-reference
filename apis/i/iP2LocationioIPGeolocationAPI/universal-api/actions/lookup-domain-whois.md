# IP2Location.io IP Geolocation: Lookup Domain WHOIS

Retrieves domain WHOIS details from IP2Location.io by domain name.

```
POST https://connect.mindcloud.co/v2/universal/apps/iP2LocationioIPGeolocationAPI/actions/lookup-domain-whois/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a IP2Location.io IP Geolocation `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/iP2LocationioIPGeolocationAPI/actions/lookup-domain-whois/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "domain": "example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/iP2LocationioIPGeolocationAPI/actions/lookup-domain-whois/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "domain": "example.com"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `domain` | string | yes | Domain name to look up. Example: `example.com`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "admin": {},
      "billing": {},
      "createDate": "string",
      "domain": "string",
      "domainAge": 1,
      "domainId": "string",
      "expireDate": "string",
      "nameservers": [
        "Ava Chen"
      ],
      "registrant": {},
      "registrar": {},
      "status": "string",
      "tech": {},
      "updateDate": "string",
      "whoisServer": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `admin` | object |  |
| `billing` | object |  |
| `createDate` | string |  |
| `domain` | string |  |
| `domainAge` | number |  |
| `domainId` | string |  |
| `expireDate` | string |  |
| `nameservers` | array<string> |  |
| `registrant` | object |  |
| `registrar` | object |  |
| `status` | string |  |
| `tech` | object |  |
| `updateDate` | string |  |
| `whoisServer` | string |  |

## Native endpoint

Through the native IP2Location.io IP Geolocation API, this operation is `GET https://api.ip2whois.com/v2` (base URL `https://api.ip2location.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/lookup-domain-whois.md) for the provider-specific parameters and requirements.

