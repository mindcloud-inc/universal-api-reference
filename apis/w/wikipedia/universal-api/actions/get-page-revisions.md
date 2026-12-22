# Wikipedia: Get Page Revisions

Retrieves revisions for a Wikipedia page.

```
POST https://connect.mindcloud.co/v2/universal/apps/wikipedia/actions/get-page-revisions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Wikipedia `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/wikipedia/actions/get-page-revisions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/wikipedia/actions/get-page-revisions/run', {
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
      "batchcomplete": true,
      "continue": {},
      "query": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `batchcomplete` | boolean | Indicates whether the response finished without a continuation token. |
| `continue` | object | Continuation values to request the next page of results. |
| `query` | object | Wikipedia query payload containing the requested results. |

## Native endpoint

Through the native Wikipedia API, this operation is `GET /w/api.php?action=query&prop=revisions&rvprop=ids|timestamp|user|comment|size&format=json&formatversion=2&redirects=1` (base URL `https://en.wikipedia.org`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-page-revisions.md) for the provider-specific parameters and requirements.

