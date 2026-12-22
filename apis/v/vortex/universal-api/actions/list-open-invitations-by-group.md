# Vortex: List Open Invitations By Group



```
POST https://connect.mindcloud.co/v2/universal/apps/vortex/actions/list-open-invitations-by-group/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Vortex `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/vortex/actions/list-open-invitations-by-group/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/vortex/actions/list-open-invitations-by-group/run', {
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
      "invitations": [
        {
          "accountId": "string",
          "createdAt": "string",
          "deactivated": true,
          "expired": true,
          "expires": "string",
          "id": "string",
          "invitationType": "string",
          "modifiedAt": "string",
          "scope": "string",
          "scopeType": "string",
          "status": "string",
          "target": [
            {
              "avatarUrl": "https://example.com",
              "name": "Ava Chen",
              "type": "string",
              "value": "string"
            }
          ]
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `invitations[].accountId` | string |  |
| `invitations[].createdAt` | string |  |
| `invitations[].deactivated` | boolean |  |
| `invitations[].expired` | boolean |  |
| `invitations[].expires` | string |  |
| `invitations[].id` | string |  |
| `invitations[].invitationType` | string |  |
| `invitations[].modifiedAt` | string |  |
| `invitations[].scope` | string |  |
| `invitations[].scopeType` | string |  |
| `invitations[].status` | string |  |
| `invitations[].target[].avatarUrl` | string |  |
| `invitations[].target[].name` | string |  |
| `invitations[].target[].type` | string |  |
| `invitations[].target[].value` | string |  |

## Native endpoint

Through the native Vortex API, this operation is `GET /api/v1/invitations/by-group/{groupType}/{groupId}` (base URL `https://api.vortexsoftware.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-open-invitations-by-group.md) for the provider-specific parameters and requirements.

