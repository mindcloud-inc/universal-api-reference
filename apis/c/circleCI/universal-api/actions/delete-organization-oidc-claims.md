# CircleCI: Delete Organization OIDC Claims



```
POST https://connect.mindcloud.co/v2/universal/apps/circleCI/actions/delete-organization-oidc-claims/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a CircleCI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/circleCI/actions/delete-organization-oidc-claims/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "claims": "string",
    "orgID": "afbcafd1-31ea-4324-bc26-bf5d7e8e3e16"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/circleCI/actions/delete-organization-oidc-claims/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "claims": "string",
      "orgID": "afbcafd1-31ea-4324-bc26-bf5d7e8e3e16"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `claims` | string | yes | Comma-separated claim names to delete. |
| `orgID` | string | yes | The CircleCI organization UUID. Default: `afbcafd1-31ea-4324-bc26-bf5d7e8e3e16`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "audience": [
        "string"
      ],
      "audienceUpdatedAt": "string",
      "orgId": "string",
      "projectId": "string",
      "ttl": "string",
      "ttlUpdatedAt": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `audience` | array<string> |  |
| `audienceUpdatedAt` | string |  |
| `orgId` | string |  |
| `projectId` | string |  |
| `ttl` | string |  |
| `ttlUpdatedAt` | string |  |

## Native endpoint

Through the native CircleCI API, this operation is `DELETE /org/:orgID/oidc-custom-claims` (base URL `https://circleci.com/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-organization-oidc-claims.md) for the provider-specific parameters and requirements.

