# Tender Support: List Categories

Retrieves support categories from Tender Support.

```
POST https://connect.mindcloud.co/v2/universal/apps/tenderSupport/actions/list-categories/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Tender Support `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tenderSupport/actions/list-categories/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/tenderSupport/actions/list-categories/run', {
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
      "discussionsHref": "string",
      "href": "string",
      "htmlHref": "string",
      "lastUpdatedAt": "2026-05-07T12:00:00.000Z",
      "name": "Ava Chen",
      "permalink": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `discussionsHref` | string |  |
| `href` | string |  |
| `htmlHref` | string |  |
| `lastUpdatedAt` | date |  |
| `name` | string |  |
| `permalink` | string |  |

## Native endpoint

Through the native Tender Support API, this operation is `GET /categories` (base URL `https://api.tenderapp.com/help`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-categories.md) for the provider-specific parameters and requirements.

