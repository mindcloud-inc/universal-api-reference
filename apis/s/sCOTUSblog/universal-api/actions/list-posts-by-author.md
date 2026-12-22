# SCOTUSblog: List Posts by Author



```
POST https://connect.mindcloud.co/v2/universal/apps/sCOTUSblog/actions/list-posts-by-author/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SCOTUSblog `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sCOTUSblog/actions/list-posts-by-author/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "authorSlug": "adam-feldman"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sCOTUSblog/actions/list-posts-by-author/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "authorSlug": "adam-feldman"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `authorSlug` | string | yes | Author archive slug from the SCOTUSblog URL, for example adam-feldman. Example: `adam-feldman`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native SCOTUSblog API returns.

## Native endpoint

Through the native SCOTUSblog API, this operation is `GET /author/:authorSlug/feed/` (base URL `https://www.scotusblog.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-posts-by-author.md) for the provider-specific parameters and requirements.

