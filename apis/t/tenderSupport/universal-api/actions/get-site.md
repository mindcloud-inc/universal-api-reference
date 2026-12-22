# Tender Support: Get Site

Retrieves site details from Tender Support.

```
POST https://connect.mindcloud.co/v2/universal/apps/tenderSupport/actions/get-site/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Tender Support `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tenderSupport/actions/get-site/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/tenderSupport/actions/get-site/run', {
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
      "categoriesHref": "string",
      "discussionsHref": "string",
      "faqsHref": "string",
      "href": "string",
      "htmlHref": "string",
      "name": "Ava Chen",
      "permalink": "https://example.com",
      "profileHref": "string",
      "sectionsHref": "string",
      "website": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `categoriesHref` | string |  |
| `discussionsHref` | string |  |
| `faqsHref` | string |  |
| `href` | string |  |
| `htmlHref` | string |  |
| `name` | string |  |
| `permalink` | string |  |
| `profileHref` | string |  |
| `sectionsHref` | string |  |
| `website` | string |  |

## Native endpoint

Through the native Tender Support API, this operation is `GET /` (base URL `https://api.tenderapp.com/help`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-site.md) for the provider-specific parameters and requirements.

