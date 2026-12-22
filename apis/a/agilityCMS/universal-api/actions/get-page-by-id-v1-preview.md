# Agility CMS: Get Page By ID V1 (Preview)

Retrieves a preview page by ID from Agility CMS v1.

```
POST https://connect.mindcloud.co/v2/universal/apps/agilityCMS/actions/get-page-by-id-v1-preview/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Agility CMS `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/agilityCMS/actions/get-page-by-id-v1-preview/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "2"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/agilityCMS/actions/get-page-by-id-v1-preview/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "2"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | number | yes | The pageID of the page to retrieve. Example: `2`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "menuText": "string",
      "name": "Ava Chen",
      "pageID": 1,
      "pageType": "string",
      "path": "string",
      "properties": {},
      "scripts": {},
      "seo": {},
      "templateName": "Ava Chen",
      "title": "string",
      "visible": {},
      "zones": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `menuText` | string |  |
| `name` | string |  |
| `pageID` | number |  |
| `pageType` | string |  |
| `path` | string |  |
| `properties` | object |  |
| `scripts` | object |  |
| `seo` | object |  |
| `templateName` | string |  |
| `title` | string |  |
| `visible` | object |  |
| `zones` | object |  |

## Native endpoint

Through the native Agility CMS API, this operation is `GET /v1/:guid/preview/:locale/page/:id` (base URL `https://api.aglty.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-page-by-id-v1-preview.md) for the provider-specific parameters and requirements.

