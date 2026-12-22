# Astra: List Organization Private Links

Retrieves private link connections for an Astra organization.

```
POST https://connect.mindcloud.co/v2/universal/apps/astra/actions/list-organization-private-links/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Astra `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/astra/actions/list-organization-private-links/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/astra/actions/list-organization-private-links/run', {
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
      "allowedPrincipals": [
        "string"
      ],
      "clusterId": "string",
      "datacenterId": "string",
      "endpoints": [
        {}
      ],
      "serviceName": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `allowedPrincipals` | array<string> | Allowed principals for the private link. |
| `clusterId` | string | The cluster or database ID when a private link exists. |
| `datacenterId` | string | The datacenter ID when a private link exists. |
| `endpoints` | array<object> | Registered private-link endpoints. |
| `serviceName` | string | The cloud private-link service name. |

## Native endpoint

Through the native Astra API, this operation is `GET /v2/organizations/private-link` (base URL `https://api.astra.datastax.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-organization-private-links.md) for the provider-specific parameters and requirements.

