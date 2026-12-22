# Sigma: Get Connection



```
POST https://connect.mindcloud.co/v2/universal/apps/sigma/actions/get-connection/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Sigma `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sigma/actions/get-connection/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "connectionId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sigma/actions/get-connection/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "connectionId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `connectionId` | string | yes | Sigma connectionId. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "connectionId": "string",
      "createdAt": "string",
      "createdBy": "string",
      "isAuditLog": true,
      "isSample": true,
      "lastActiveAt": "string",
      "name": "Ava Chen",
      "organizationId": "string",
      "type": "string",
      "updatedAt": "string",
      "updatedBy": "string",
      "useOauth": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `connectionId` | string | Sigma connection identifier |
| `createdAt` | string | Created timestamp |
| `createdBy` | string | Creator user id |
| `isAuditLog` | boolean | Whether audit logging is enabled |
| `isSample` | boolean | Whether this is the sample connection |
| `lastActiveAt` | string | Last activity timestamp |
| `name` | string | Connection name |
| `organizationId` | string | Sigma organization identifier |
| `type` | string | Connection type |
| `updatedAt` | string | Updated timestamp |
| `updatedBy` | string | Last updater user id |
| `useOauth` | boolean | Whether OAuth is used |

## Native endpoint

Through the native Sigma API, this operation is `GET /v2/connections/{connectionId}` (base URL `https://aws-api.sigmacomputing.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-connection.md) for the provider-specific parameters and requirements.

