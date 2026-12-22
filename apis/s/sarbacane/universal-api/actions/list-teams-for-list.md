# Sarbacane: List Teams for List

Retrieves groups for a list in Sarbacane.

```
POST https://connect.mindcloud.co/v2/universal/apps/sarbacane/actions/list-teams-for-list/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Sarbacane `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sarbacane/actions/list-teams-for-list/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sarbacane/actions/list-teams-for-list/run', {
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
      "id": "string",
      "name": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | string | Team identifier. |
| `name` | string | Team display name. |

## Native endpoint

Through the native Sarbacane API, this operation is `GET /lists/{listId}/teams` (base URL `https://api.sarbacane.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-teams-for-list.md) for the provider-specific parameters and requirements.

