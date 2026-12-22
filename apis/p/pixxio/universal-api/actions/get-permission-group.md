# pixx.io: Get Permission Group

Retrieves a permission group from your pixx.io workspace.

```
POST https://connect.mindcloud.co/v2/universal/apps/pixxio/actions/get-permission-group/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a pixx.io `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pixxio/actions/get-permission-group/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "permissionGroupId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pixxio/actions/get-permission-group/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "permissionGroupId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `permissionGroupId` | number | yes | The pixx.io permission group ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "permissionGroup": {
        "id": 1,
        "name": "Ava Chen"
      },
      "success": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `permissionGroup` | object |  |
| `permissionGroup.id` | number |  |
| `permissionGroup.name` | string |  |
| `success` | boolean |  |

## Native endpoint

Through the native pixx.io API, this operation is `GET /permissionGroups/:permission_group_id` (base URL `https://mindcloudpixx260413.px.media/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-permission-group.md) for the provider-specific parameters and requirements.

