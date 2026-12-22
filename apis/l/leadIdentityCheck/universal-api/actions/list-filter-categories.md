# Lead Identity Check: List Filter Categories



```
POST https://connect.mindcloud.co/v2/universal/apps/leadIdentityCheck/actions/list-filter-categories/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Lead Identity Check `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/leadIdentityCheck/actions/list-filter-categories/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/leadIdentityCheck/actions/list-filter-categories/run', {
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
      "category": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `category` | string | Available lead filter category name. |

## Native endpoint

Through the native Lead Identity Check API, this operation is `POST /filters/categories` (base URL `https://leadidentitycheck-node.vercel.app`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-filter-categories.md) for the provider-specific parameters and requirements.

