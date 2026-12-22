# DNSFilter: Bulk Lookup Domains



```
POST https://connect.mindcloud.co/v2/universal/apps/dNSFilter/actions/bulk-lookup-domains/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a DNSFilter `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dNSFilter/actions/bulk-lookup-domains/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dNSFilter/actions/bulk-lookup-domains/run', {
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
| `fqdns` | string | no | Comma separated list of FQDNs to lookup |

## Response

```json
{
  "success": true,
  "data": [
    {
      "attributes": {},
      "category": "string",
      "id": "string",
      "name": "Ava Chen",
      "relationships": {},
      "type": "string",
      "uuid": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `attributes` | object |  |
| `category` | string |  |
| `id` | string |  |
| `name` | string |  |
| `relationships` | object |  |
| `type` | string |  |
| `uuid` | string |  |

## Native endpoint

Through the native DNSFilter API, this operation is `GET /v1/domains/bulk_lookup` (base URL `https://api.dnsfilter.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/bulk-lookup-domains.md) for the provider-specific parameters and requirements.

