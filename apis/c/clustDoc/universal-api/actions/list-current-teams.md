# ClustDoc: List Current Teams



```
POST https://connect.mindcloud.co/v2/universal/apps/clustDoc/actions/list-current-teams/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ClustDoc `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/clustDoc/actions/list-current-teams/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/clustDoc/actions/list-current-teams/run', {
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
      "cname_domain": "Ava Chen",
      "cname_status": 1,
      "id": 1,
      "name": "Ava Chen",
      "photo_url": "https://example.com",
      "user_current_team": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `cname_domain` | string |  |
| `cname_status` | number |  |
| `id` | number |  |
| `name` | string |  |
| `photo_url` | string |  |
| `user_current_team` | boolean |  |

## Native endpoint

Through the native ClustDoc API, this operation is `GET /teams` (base URL `https://api.clustdoc.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-current-teams.md) for the provider-specific parameters and requirements.

