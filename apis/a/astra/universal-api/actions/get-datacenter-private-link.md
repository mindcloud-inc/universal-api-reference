# Astra: Get Datacenter Private Link

Retrieves private link details for an Astra datacenter.

```
POST https://connect.mindcloud.co/v2/universal/apps/astra/actions/get-datacenter-private-link/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Astra `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/astra/actions/get-datacenter-private-link/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "databaseId": "string",
    "datacenterId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/astra/actions/get-datacenter-private-link/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "databaseId": "string",
      "datacenterId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `databaseId` | string | yes | The Astra database ID. |
| `datacenterId` | string | yes | The Astra datacenter ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "allowedPrincipals": [
        "string"
      ],
      "datacenterID": "string",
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
| `datacenterID` | string | The datacenter ID. |
| `endpoints` | array<object> | Registered private-link endpoints. |
| `serviceName` | string | The cloud private-link service name. |

## Native endpoint

Through the native Astra API, this operation is `GET /v2/organizations/clusters/:databaseId/datacenters/:datacenterId/private-link` (base URL `https://api.astra.datastax.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-datacenter-private-link.md) for the provider-specific parameters and requirements.

