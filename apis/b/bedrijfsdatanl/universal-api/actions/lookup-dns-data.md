# Bedrijfsdata.nl: Lookup DNS Data



```
POST https://connect.mindcloud.co/v2/universal/apps/bedrijfsdatanl/actions/lookup-dns-data/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Bedrijfsdata.nl `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bedrijfsdatanl/actions/lookup-dns-data/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/bedrijfsdatanl/actions/lookup-dns-data/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `domain` | string | no | Domain to inspect for DNS records. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "creditsUsed": 1,
      "creditsUsedMonth": 1,
      "dns": {
        "dnsA": [
          "string"
        ],
        "dnsMx": [
          "string"
        ],
        "dnsNs": [
          "string"
        ],
        "dnsserver": "string",
        "dnsSoa": [
          "string"
        ],
        "dnsTxt": [
          "string"
        ],
        "dnsWwwA": [
          "string"
        ],
        "dnsWwwCname": [
          "Ava Chen"
        ],
        "domain": "string",
        "host": "string",
        "hostType": "string",
        "ip": "string",
        "ipint": 1,
        "mailserver": "string",
        "spf": "string"
      },
      "monthlyCredits": 1,
      "product": "string",
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `creditsUsed` | number |  |
| `creditsUsedMonth` | number |  |
| `dns.dnsA[]` | string |  |
| `dns.dnsMx[]` | string |  |
| `dns.dnsNs[]` | string |  |
| `dns.dnsserver` | string |  |
| `dns.dnsSoa[]` | string |  |
| `dns.dnsTxt[]` | string |  |
| `dns.dnsWwwA[]` | string |  |
| `dns.dnsWwwCname[]` | string |  |
| `dns.domain` | string |  |
| `dns.host` | string |  |
| `dns.hostType` | string |  |
| `dns.ip` | string |  |
| `dns.ipint` | number |  |
| `dns.mailserver` | string |  |
| `dns.spf` | string |  |
| `monthlyCredits` | number |  |
| `product` | string |  |
| `status` | string |  |

## Native endpoint

Through the native Bedrijfsdata.nl API, this operation is `GET /dns` (base URL `https://fapi.bedrijfsdata.nl/v1.2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/lookup-dns-data.md) for the provider-specific parameters and requirements.

