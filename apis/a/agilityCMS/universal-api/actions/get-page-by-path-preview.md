# Agility CMS: Get Page By Path (Preview)

Retrieves a preview page by path from Agility CMS.

```
POST https://connect.mindcloud.co/v2/universal/apps/agilityCMS/actions/get-page-by-path-preview/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Agility CMS `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/agilityCMS/actions/get-page-by-path-preview/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "path": "/home"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/agilityCMS/actions/get-page-by-path-preview/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "path": "/home"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `path` | string | yes | The page path to resolve, for example /home or /blog. Example: `/home`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "page": {
        "pageID": 1,
        "properties": {},
        "title": "string",
        "zones": {}
      },
      "sitemapNode": {
        "pageID": 1,
        "path": "string",
        "title": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `page` | object |  |
| `page.pageID` | number |  |
| `page.properties` | object |  |
| `page.title` | string |  |
| `page.zones` | object |  |
| `sitemapNode` | object |  |
| `sitemapNode.pageID` | number |  |
| `sitemapNode.path` | string |  |
| `sitemapNode.title` | string |  |

## Native endpoint

Through the native Agility CMS API, this operation is `GET /:guid/preview/:locale/page/:channel` (base URL `https://api.aglty.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-page-by-path-preview.md) for the provider-specific parameters and requirements.

