# Frontegg: List Permissions

Finds permissions in your Frontegg environment.

```
POST https://connect.mindcloud.co/v2/universal/apps/frontegg/actions/list-permissions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Frontegg `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/frontegg/actions/list-permissions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/frontegg/actions/list-permissions/run', {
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
      "assignmentType": "string",
      "categoryId": "string",
      "createdAt": "string",
      "description": "string",
      "fePermission": true,
      "id": "string",
      "key": "string",
      "name": "Ava Chen",
      "roleIds": [
        "string"
      ],
      "updatedAt": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `assignmentType` | string |  |
| `categoryId` | string |  |
| `createdAt` | string |  |
| `description` | string |  |
| `fePermission` | boolean |  |
| `id` | string |  |
| `key` | string |  |
| `name` | string |  |
| `roleIds[]` | string |  |
| `updatedAt` | string |  |

## Native endpoint

Through the native Frontegg API, this operation is `GET /identity/resources/permissions/v1` (base URL `https://api.frontegg.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-permissions.md) for the provider-specific parameters and requirements.

