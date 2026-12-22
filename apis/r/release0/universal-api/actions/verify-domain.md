# Release0: Verify Domain

Checks whether a custom domain is verified in Release0.

```
POST https://connect.mindcloud.co/v2/universal/apps/release0/actions/verify-domain/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Release0 `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/release0/actions/verify-domain/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "name": "Ava Chen",
    "workspaceId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/release0/actions/verify-domain/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "name": "Ava Chen",
      "workspaceId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `name` | string | yes | The domain name to verify. |
| `workspaceId` | string | yes | The workspace that owns the domain to verify. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "configJson": {
        "misconfigured": true,
        "serviceType": "string"
      },
      "domainJson": {
        "apexName": "Ava Chen",
        "createdAt": 1,
        "name": "Ava Chen",
        "projectId": "string",
        "updatedAt": 1,
        "verified": true
      },
      "verificationJson": {
        "error": {
          "code": "string",
          "message": "string"
        }
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `configJson.misconfigured` | boolean |  |
| `configJson.serviceType` | string |  |
| `domainJson.apexName` | string |  |
| `domainJson.createdAt` | number |  |
| `domainJson.name` | string |  |
| `domainJson.projectId` | string |  |
| `domainJson.updatedAt` | number |  |
| `domainJson.verified` | boolean |  |
| `verificationJson.error.code` | string |  |
| `verificationJson.error.message` | string |  |

## Native endpoint

Through the native Release0 API, this operation is `GET /v1/domains/:name/verify` (base URL `https://release0.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/verify-domain.md) for the provider-specific parameters and requirements.

