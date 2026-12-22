# ActiveMerge: Get User Credits

Retrieves remaining user credits from ActiveMerge.

```
POST https://connect.mindcloud.co/v2/universal/apps/activeMerge/actions/get-user-credits/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ActiveMerge `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/activeMerge/actions/get-user-credits/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/activeMerge/actions/get-user-credits/run', {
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
      "left": 1,
      "total": 1,
      "used": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `left` | number |  |
| `total` | number |  |
| `used` | number |  |

## Native endpoint

Through the native ActiveMerge API, this operation is `GET /api/user/credits` (base URL `https://app.activemerge.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-user-credits.md) for the provider-specific parameters and requirements.

