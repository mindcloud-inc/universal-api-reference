# Stackoverflow: List Full Reputation History

Retrieves a user's full reputation history from Stackoverflow.

```
POST https://connect.mindcloud.co/v2/universal/apps/stackoverflow/actions/full-reputation-history/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Stackoverflow `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/stackoverflow/actions/full-reputation-history/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/stackoverflow/actions/full-reputation-history/run', {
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
      "creation_date": 1,
      "post_id": 1,
      "reputation_change": 1,
      "reputation_history_type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `creation_date` | number |  |
| `post_id` | number |  |
| `reputation_change` | number |  |
| `reputation_history_type` | string |  |

## Native endpoint

Through the native Stackoverflow API, this operation is `GET /users/[:id]/reputation-history/full` (base URL `https://api.stackexchange.com/2.3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/full-reputation-history.md) for the provider-specific parameters and requirements.

