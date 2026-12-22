# Agility CMS: Sync Pages (Preview)

Retrieves preview page sync data from Agility CMS.

```
POST https://connect.mindcloud.co/v2/universal/apps/agilityCMS/actions/sync-pages-preview/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Agility CMS `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/agilityCMS/actions/sync-pages-preview/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/agilityCMS/actions/sync-pages-preview/run', {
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
      "items": [
        {
          "pageID": 1,
          "properties": {},
          "title": "string",
          "zones": {}
        }
      ],
      "syncToken": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `items` | array<object> |  |
| `items[].pageID` | number |  |
| `items[].properties` | object |  |
| `items[].title` | string |  |
| `items[].zones` | object |  |
| `syncToken` | number |  |

## Native endpoint

Through the native Agility CMS API, this operation is `GET /:guid/preview/:locale/sync/pages` (base URL `https://api.aglty.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/sync-pages-preview.md) for the provider-specific parameters and requirements.

