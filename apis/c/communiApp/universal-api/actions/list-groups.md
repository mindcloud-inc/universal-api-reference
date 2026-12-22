# Communi App: List Groups



```
POST https://connect.mindcloud.co/v2/universal/apps/communiApp/actions/list-groups/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Communi App `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/communiApp/actions/list-groups/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "communiApp": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/communiApp/actions/list-groups/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "communiApp": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `communiApp` | number | yes |  |
| `search` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "_loadStatus": 1,
      "_rls": 1,
      "accessType": 1,
      "communiApp": 1,
      "createdBy": 1,
      "createdOn": "2026-05-07T12:00:00.000Z",
      "descriptionFormatted": "string",
      "expireOn": "2026-05-07T12:00:00.000Z",
      "id": 1,
      "name": "Ava Chen",
      "picUrl": "https://example.com",
      "status": 1,
      "title": "string",
      "type": 1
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
| `accessType` | number |  |
| `communiApp` | number |  |
| `createdBy` | number |  |
| `createdOn` | date |  |
| `descriptionFormatted` | string |  |
| `expireOn` | date |  |
| `id` | number |  |
| `name` | string |  |
| `picUrl` | string |  |
| `status` | number |  |
| `title` | string |  |
| `type` | number |  |

## Native endpoint

Through the native Communi App API, this operation is `GET /rest/group` (base URL `https://api.communiapp.de`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-groups.md) for the provider-specific parameters and requirements.

