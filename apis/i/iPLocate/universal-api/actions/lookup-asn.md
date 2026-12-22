# IPLocate: Lookup ASN



```
POST https://connect.mindcloud.co/v2/universal/apps/iPLocate/actions/lookup-asn/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a IPLocate `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/iPLocate/actions/lookup-asn/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/iPLocate/actions/lookup-asn/run', {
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
| `ip` | string | yes | IPv4 or IPv6 address to look up. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "asn": "string",
      "country_code": "string",
      "domain": "string",
      "name": "Ava Chen",
      "netname": "Ava Chen",
      "rir": "string",
      "route": "string",
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `asn` | string |  |
| `country_code` | string |  |
| `domain` | string |  |
| `name` | string |  |
| `netname` | string |  |
| `rir` | string |  |
| `route` | string |  |
| `type` | string |  |

## Native endpoint

Through the native IPLocate API, this operation is `GET /lookup/:ip/asn` (base URL `https://iplocate.io/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/lookup-asn.md) for the provider-specific parameters and requirements.

