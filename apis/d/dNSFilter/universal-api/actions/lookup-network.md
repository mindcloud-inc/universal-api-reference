# DNSFilter: Lookup Network



```
POST https://connect.mindcloud.co/v2/universal/apps/dNSFilter/actions/lookup-network/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a DNSFilter `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dNSFilter/actions/lookup-network/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "requestingIpAddress": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dNSFilter/actions/lookup-network/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "requestingIpAddress": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `requestingIpAddress` | string | yes | Requesting IP address |

## Response

```json
{
  "success": true,
  "data": [
    {
      "block_default_appearance": true,
      "block_email_addr": "ava@example.com",
      "block_logo_uuid": "string",
      "block_org_name": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `block_default_appearance` | boolean |  |
| `block_email_addr` | string |  |
| `block_logo_uuid` | string |  |
| `block_org_name` | string |  |

## Native endpoint

Through the native DNSFilter API, this operation is `GET /v1/networks/lookup` (base URL `https://api.dnsfilter.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/lookup-network.md) for the provider-specific parameters and requirements.

