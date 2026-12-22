# IPLocate: Lookup Hosting



```
POST https://connect.mindcloud.co/v2/universal/apps/iPLocate/actions/lookup-hosting/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a IPLocate `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/iPLocate/actions/lookup-hosting/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/iPLocate/actions/lookup-hosting/run', {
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
| `ip` | string | yes | IPv4 or IPv6 address to inspect. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "domain": "string",
      "network": "string",
      "provider": "string",
      "region": "string",
      "service": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `domain` | string |  |
| `network` | string |  |
| `provider` | string |  |
| `region` | string |  |
| `service` | string |  |

## Native endpoint

Through the native IPLocate API, this operation is `GET /lookup/:ip/hosting` (base URL `https://iplocate.io/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/lookup-hosting.md) for the provider-specific parameters and requirements.

