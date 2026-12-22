# Formbricks: Get Me

Retrieves the current user from Formbricks.

```
POST https://connect.mindcloud.co/v2/universal/apps/formbricks/actions/get-me/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Formbricks `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/formbricks/actions/get-me/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/formbricks/actions/get-me/run', {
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
      "environments": [
        {
          "environmentId": "string",
          "environmentType": "string",
          "permission": "string",
          "projectId": "string",
          "projectName": "Ava Chen"
        }
      ],
      "organizationAccess": {
        "accessControl": {
          "read": true,
          "write": true
        }
      },
      "organizationId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `environments` | array<object> | Environments accessible to the API key. |
| `environments[].environmentId` | string | Environment ID. |
| `environments[].environmentType` | string | Environment type such as production. |
| `environments[].permission` | string | Permission granted for the environment. |
| `environments[].projectId` | string | Project ID for the environment. |
| `environments[].projectName` | string | Project name for the environment. |
| `organizationAccess` | object | Organization-level access information for the API key. |
| `organizationAccess.accessControl` | object | Read and write permissions for the organization. |
| `organizationAccess.accessControl.read` | boolean | Whether the API key can read organization resources. |
| `organizationAccess.accessControl.write` | boolean | Whether the API key can write organization resources. |
| `organizationId` | string | Organization ID associated with the API key. |

## Native endpoint

Through the native Formbricks API, this operation is `GET /me` (base URL `https://app.formbricks.com/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-me.md) for the provider-specific parameters and requirements.

