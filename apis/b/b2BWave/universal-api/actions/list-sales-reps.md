# B2B Wave: List Sales Reps

Retrieves sales reps from B2B Wave.

```
POST https://connect.mindcloud.co/v2/universal/apps/b2BWave/actions/list-sales-reps/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a B2B Wave `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/b2BWave/actions/list-sales-reps/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/b2BWave/actions/list-sales-reps/run', {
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
      "commission": "string",
      "email": "ava@example.com",
      "id": 1,
      "is_active": true,
      "name": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `commission` | string |  |
| `email` | string |  |
| `id` | number |  |
| `is_active` | boolean |  |
| `name` | string |  |

## Native endpoint

Through the native B2B Wave API, this operation is `GET /sales_reps` (base URL `{{credentials.storeUrl}}/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-sales-reps.md) for the provider-specific parameters and requirements.

