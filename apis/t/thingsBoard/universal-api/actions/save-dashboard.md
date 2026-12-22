# ThingsBoard: Save Dashboard

Creates or updates a dashboard in ThingsBoard.

```
POST https://connect.mindcloud.co/v2/universal/apps/thingsBoard/actions/save-dashboard/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ThingsBoard `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/thingsBoard/actions/save-dashboard/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/thingsBoard/actions/save-dashboard/run', {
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
      "createdTime": 1,
      "id": {
        "entityType": "string",
        "id": "string"
      },
      "image": "string",
      "mobileHide": true,
      "mobileOrder": 1,
      "name": "Ava Chen",
      "ownerId": {
        "id": "string"
      },
      "tenantId": {
        "id": "string"
      },
      "title": "string",
      "version": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdTime` | number |  |
| `id.entityType` | string |  |
| `id.id` | string |  |
| `image` | string |  |
| `mobileHide` | boolean |  |
| `mobileOrder` | number |  |
| `name` | string |  |
| `ownerId.id` | string |  |
| `tenantId.id` | string |  |
| `title` | string |  |
| `version` | number |  |

## Native endpoint

Through the native ThingsBoard API, this operation is `POST /dashboard` (base URL `{{credentials.baseUrl}}/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/save-dashboard.md) for the provider-specific parameters and requirements.

