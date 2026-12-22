# Wikipedia: Expand Templates

Expands templates in Wikipedia wikitext content.

```
POST https://connect.mindcloud.co/v2/universal/apps/wikipedia/actions/expand-templates/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Wikipedia `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/wikipedia/actions/expand-templates/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/wikipedia/actions/expand-templates/run', {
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
      "expandtemplates": {},
      "warnings": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `expandtemplates` | object | Expanded template output from the Wikipedia API. |
| `warnings` | object | Template expansion warnings returned by the API. |

## Native endpoint

Through the native Wikipedia API, this operation is `GET /w/api.php?action=expandtemplates&prop=wikitext&format=json` (base URL `https://en.wikipedia.org`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/expand-templates.md) for the provider-specific parameters and requirements.

