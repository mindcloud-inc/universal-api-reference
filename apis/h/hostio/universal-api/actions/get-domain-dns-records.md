# Host.io: Get Domain DNS Records

Retrieves DNS records for a domain from Host.io.

```
POST https://connect.mindcloud.co/v2/universal/apps/hostio/actions/get-domain-dns-records/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Host.io `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hostio/actions/get-domain-dns-records/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "domain": "facebook.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hostio/actions/get-domain-dns-records/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "domain": "facebook.com"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `domain` | string | yes | Domain to retrieve DNS records for. Default: `facebook.com`. Example: `facebook.com`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "a": [
        "string"
      ],
      "aaaa": [
        "string"
      ],
      "domain": "string",
      "mx": [
        "string"
      ],
      "ns": [
        "string"
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `a` | array<string> | IPv4 A records. |
| `aaaa` | array<string> | IPv6 AAAA records. |
| `domain` | string | Domain name. |
| `mx` | array<string> | MX mailserver records. |
| `ns` | array<string> | NS nameserver records. |

## Native endpoint

Through the native Host.io API, this operation is `GET /dns/:domain` (base URL `https://host.io/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-domain-dns-records.md) for the provider-specific parameters and requirements.

