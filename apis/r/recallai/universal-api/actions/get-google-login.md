# Recallai: Get Google Login

Retrieves a Google login from Recallai.

```
POST https://connect.mindcloud.co/v2/universal/apps/recallai/actions/get-google-login/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Recallai `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/recallai/actions/get-google-login/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "loginId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/recallai/actions/get-google-login/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "loginId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `loginId` | string | yes | A UUID string identifying this google login. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createdAt": "string",
      "email": "ava@example.com",
      "groupId": "string",
      "id": "string",
      "isActive": true,
      "ssoV2Cert": "string",
      "ssoV2PrivateKey": "string",
      "ssoV2WorkspaceDomain": "string",
      "updatedAt": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdAt` | string |  |
| `email` | string |  |
| `groupId` | string |  |
| `id` | string |  |
| `isActive` | boolean |  |
| `ssoV2Cert` | string |  |
| `ssoV2PrivateKey` | string |  |
| `ssoV2WorkspaceDomain` | string |  |
| `updatedAt` | string |  |

## Native endpoint

Through the native Recallai API, this operation is `GET /api/v2/google-logins/:id/` (base URL `https://{{credentials.workspaceRegion}}.recall.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-google-login.md) for the provider-specific parameters and requirements.

