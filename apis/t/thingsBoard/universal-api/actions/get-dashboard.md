# ThingsBoard: Get Dashboard

Retrieves a dashboard with configuration from ThingsBoard.

```
POST https://connect.mindcloud.co/v2/universal/apps/thingsBoard/actions/get-dashboard/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ThingsBoard `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/thingsBoard/actions/get-dashboard/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "dashboardId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/thingsBoard/actions/get-dashboard/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "dashboardId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `dashboardId` | string | yes | The ThingsBoard dashboard ID. |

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

Through the native ThingsBoard API, this operation is `GET /dashboard/:dashboardId` (base URL `{{credentials.baseUrl}}/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-dashboard.md) for the provider-specific parameters and requirements.

