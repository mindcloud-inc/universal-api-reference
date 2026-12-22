# Agility CMS: Sync Content Items (Preview)

Retrieves preview content item sync data from Agility CMS.

```
POST https://connect.mindcloud.co/v2/universal/apps/agilityCMS/actions/sync-content-items-preview/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Agility CMS `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/agilityCMS/actions/sync-content-items-preview/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/agilityCMS/actions/sync-content-items-preview/run', {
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
          "contentID": 1,
          "fields": {},
          "properties": {}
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
| `items[].contentID` | number |  |
| `items[].fields` | object |  |
| `items[].properties` | object |  |
| `syncToken` | number |  |

## Native endpoint

Through the native Agility CMS API, this operation is `GET /:guid/preview/:locale/sync/items` (base URL `https://api.aglty.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/sync-content-items-preview.md) for the provider-specific parameters and requirements.

