# Reward Sciences: List Reward Categories



```
POST https://connect.mindcloud.co/v2/universal/apps/rewardSciences/actions/list-reward-categories/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Reward Sciences `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rewardSciences/actions/list-reward-categories/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rewardSciences/actions/list-reward-categories/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "data": [
        {}
      ],
      "meta": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | array<object> | Reward category records. |
| `meta` | object | Pagination metadata. |

## Native endpoint

Through the native Reward Sciences API, this operation is `GET /reward_categories` (base URL `https://api.rewardsciences.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-reward-categories.md) for the provider-specific parameters and requirements.

