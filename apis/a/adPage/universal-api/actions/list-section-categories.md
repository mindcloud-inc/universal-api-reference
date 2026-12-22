# AdPage: List Section Categories

Retrieves section categories from AdPage.

```
POST https://connect.mindcloud.co/v2/universal/apps/adPage/actions/list-section-categories/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a AdPage `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/adPage/actions/list-section-categories/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/adPage/actions/list-section-categories/run', {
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
      "categories": [
        "string"
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `categories` | array<string> | Available section category identifiers that can be used in the builder. |

## Native endpoint

Through the native AdPage API, this operation is `GET /api/section/categories` (base URL `https://whitelabel.adpage.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-section-categories.md) for the provider-specific parameters and requirements.

