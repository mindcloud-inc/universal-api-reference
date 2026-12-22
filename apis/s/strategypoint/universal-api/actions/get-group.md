# Strategypoint: Get Group

Retrieves a group from Strategypoint.

```
POST https://connect.mindcloud.co/v2/universal/apps/strategypoint/actions/get-group/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Strategypoint `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/strategypoint/actions/get-group/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "groupId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/strategypoint/actions/get-group/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "groupId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `groupId` | number | yes | The unique group identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "active": true,
      "dashboardAccess": true,
      "groupId": 1,
      "layoutAccess": {},
      "name": "Ava Chen",
      "sortOrder": 1,
      "templateAccess": {},
      "users": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `active` | boolean | Whether the group is active. |
| `dashboardAccess` | boolean | Whether the group has dashboard access. |
| `groupId` | number | The unique group identifier. |
| `layoutAccess` | object | The group's layout access configuration. |
| `name` | string | The group name. |
| `sortOrder` | number | The sort order for the group. |
| `templateAccess` | object | The group's template access configuration. |
| `users` | array<object> | The users assigned to the group. |

## Native endpoint

Through the native Strategypoint API, this operation is `GET /groups/{groupId}` (base URL `https://app.clearpointstrategy.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-group.md) for the provider-specific parameters and requirements.

