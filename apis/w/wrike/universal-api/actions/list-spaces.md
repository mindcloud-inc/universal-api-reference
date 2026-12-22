# Wrike: List Spaces

Finds spaces in Wrike.

```
POST https://connect.mindcloud.co/v2/universal/apps/wrike/actions/list-spaces/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Wrike `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/wrike/actions/list-spaces/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/wrike/actions/list-spaces/run', {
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
      "accessType": "string",
      "archived": true,
      "avatarUrl": "https://example.com",
      "defaultProjectWorkflowId": "string",
      "defaultTaskWorkflowId": "string",
      "description": "string",
      "id": "string",
      "members": [
        {}
      ],
      "title": "string",
      "workScheduleId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `accessType` | string |  |
| `archived` | boolean |  |
| `avatarUrl` | string |  |
| `defaultProjectWorkflowId` | string |  |
| `defaultTaskWorkflowId` | string |  |
| `description` | string |  |
| `id` | string |  |
| `members` | array<object> |  |
| `title` | string |  |
| `workScheduleId` | string |  |

## Native endpoint

Through the native Wrike API, this operation is `GET /spaces` (base URL `https://{{credentials.accessTokenRequest.host}}/api/v4`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-spaces.md) for the provider-specific parameters and requirements.

