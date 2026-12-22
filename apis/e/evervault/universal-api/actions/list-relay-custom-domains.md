# Evervault: List Relay Custom Domains

Retrieves relay custom domains from Evervault.

```
POST https://connect.mindcloud.co/v2/universal/apps/evervault/actions/list-relay-custom-domains/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Evervault `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/evervault/actions/list-relay-custom-domains/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/evervault/actions/list-relay-custom-domains/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "data": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | array<object> | List of relay custom domain objects. |

## Native endpoint

Through the native Evervault API, this operation is `GET /relays/{relay_id}/custom-domains` (base URL `https://api.evervault.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-relay-custom-domains.md) for the provider-specific parameters and requirements.

