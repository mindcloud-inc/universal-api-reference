# Agility CMS: Get URL Redirections (Preview)

Retrieves preview URL redirections from Agility CMS.

```
POST https://connect.mindcloud.co/v2/universal/apps/agilityCMS/actions/get-url-redirections-preview/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Agility CMS `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/agilityCMS/actions/get-url-redirections-preview/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/agilityCMS/actions/get-url-redirections-preview/run', {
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
      "isUpToDate": true,
      "items": [
        {
          "destinationUrl": "https://example.com",
          "id": 1,
          "originUrl": "https://example.com",
          "statusCode": 1
        }
      ],
      "lastAccessDate": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `isUpToDate` | boolean |  |
| `items` | array<object> |  |
| `items[].destinationUrl` | string |  |
| `items[].id` | number |  |
| `items[].originUrl` | string |  |
| `items[].statusCode` | number |  |
| `lastAccessDate` | string |  |

## Native endpoint

Through the native Agility CMS API, this operation is `GET /:guid/preview/urlredirection` (base URL `https://api.aglty.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-url-redirections-preview.md) for the provider-specific parameters and requirements.

