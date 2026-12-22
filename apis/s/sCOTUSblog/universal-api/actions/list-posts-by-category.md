# SCOTUSblog: List Posts by Category



```
POST https://connect.mindcloud.co/v2/universal/apps/sCOTUSblog/actions/list-posts-by-category/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SCOTUSblog `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sCOTUSblog/actions/list-posts-by-category/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "categorySlug": "court-news"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sCOTUSblog/actions/list-posts-by-category/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "categorySlug": "court-news"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `categorySlug` | string | yes | Category archive slug from the SCOTUSblog URL, for example court-news. Example: `court-news`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native SCOTUSblog API returns.

## Native endpoint

Through the native SCOTUSblog API, this operation is `GET /category/:categorySlug/feed/` (base URL `https://www.scotusblog.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-posts-by-category.md) for the provider-specific parameters and requirements.

