# Google Chat: List Spaces

Retrieves Google Chat spaces the caller is a member of.

```
POST https://connect.mindcloud.co/v2/universal/apps/googleChat/actions/list-spaces/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Google Chat `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/googleChat/actions/list-spaces/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/googleChat/actions/list-spaces/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `filter` | string | no | Optional. Filter spaces by supported Google Chat space fields. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createTime": "2026-05-07T12:00:00.000Z",
      "customer": "string",
      "displayName": "Ava Chen",
      "lastActiveTime": "2026-05-07T12:00:00.000Z",
      "membershipCount": {},
      "name": "Ava Chen",
      "spaceHistoryState": "string",
      "spaceThreadingState": "string",
      "spaceType": "string",
      "spaceUri": "string",
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createTime` | date |  |
| `customer` | string |  |
| `displayName` | string |  |
| `lastActiveTime` | date |  |
| `membershipCount` | object |  |
| `name` | string |  |
| `spaceHistoryState` | string |  |
| `spaceThreadingState` | string |  |
| `spaceType` | string |  |
| `spaceUri` | string |  |
| `type` | string |  |

## Native endpoint

Through the native Google Chat API, this operation is `GET /spaces` (base URL `https://chat.googleapis.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-spaces.md) for the provider-specific parameters and requirements.

