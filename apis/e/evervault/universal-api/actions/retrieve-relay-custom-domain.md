# Evervault: Retrieve Relay Custom Domain

Retrieves a relay custom domain from Evervault.

```
POST https://connect.mindcloud.co/v2/universal/apps/evervault/actions/retrieve-relay-custom-domain/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Evervault `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/evervault/actions/retrieve-relay-custom-domain/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/evervault/actions/retrieve-relay-custom-domain/run', {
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
      "createdAt": 1,
      "customDomain": "string",
      "id": "string",
      "relay": "string",
      "status": "string",
      "updatedAt": 1,
      "validationRecord": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdAt` | number |  |
| `customDomain` | string |  |
| `id` | string |  |
| `relay` | string |  |
| `status` | string |  |
| `updatedAt` | number |  |
| `validationRecord` | object |  |

## Native endpoint

Through the native Evervault API, this operation is `GET /relays/{relay_id}/custom-domains/{id}` (base URL `https://api.evervault.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-relay-custom-domain.md) for the provider-specific parameters and requirements.

