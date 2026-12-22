# Float: List Time Off Types

Retrieves time off types from Float.

```
POST https://connect.mindcloud.co/v2/universal/apps/float/actions/list-time-off-types/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Float `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/float/actions/list-time-off-types/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/float/actions/list-time-off-types/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `active` | number | no | Filter only on active or inactive time off types |

## Response

```json
{
  "success": true,
  "data": [
    {
      "active": 1,
      "approvalRequired": 1,
      "color": "string",
      "createdBy": 1,
      "groupId": 1,
      "sortOrder": 1,
      "timeoffTypeId": 1,
      "timeoffTypeName": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `active` | number |  |
| `approvalRequired` | number |  |
| `color` | string |  |
| `createdBy` | number |  |
| `groupId` | number |  |
| `sortOrder` | number |  |
| `timeoffTypeId` | number |  |
| `timeoffTypeName` | string |  |

## Native endpoint

Through the native Float API, this operation is `GET /timeoff-types` (base URL `https://api.float.com/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-time-off-types.md) for the provider-specific parameters and requirements.

