# Communi App: Get User Group



```
POST https://connect.mindcloud.co/v2/universal/apps/communiApp/actions/get-user-group/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Communi App `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/communiApp/actions/get-user-group/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "343753-88729"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/communiApp/actions/get-user-group/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "343753-88729"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | Default: `343753-88729`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "_loadStatus": 1,
      "_rls": 1,
      "createdOn": "2026-05-07T12:00:00.000Z",
      "group": 1,
      "id": "string",
      "roleId": 1,
      "status": 1,
      "statusChangedBy": 1,
      "statusChangedOn": "2026-05-07T12:00:00.000Z",
      "user": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `_loadStatus` | number |  |
| `_rls` | number |  |
| `createdOn` | date |  |
| `group` | number |  |
| `id` | string |  |
| `roleId` | number |  |
| `status` | number |  |
| `statusChangedBy` | number |  |
| `statusChangedOn` | date |  |
| `user` | number |  |

## Native endpoint

Through the native Communi App API, this operation is `GET /rest/userGroup/:id` (base URL `https://api.communiapp.de`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-user-group.md) for the provider-specific parameters and requirements.

