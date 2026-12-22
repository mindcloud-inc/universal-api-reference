# PdfFiller: List Templates

Retrieves templates from PdfFiller.

```
POST https://connect.mindcloud.co/v2/universal/apps/pdfFiller/actions/list-templates/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PdfFiller `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pdfFiller/actions/list-templates/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pdfFiller/actions/list-templates/run', {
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
      "current_page": 1,
      "items": [
        {
          "created": 1,
          "fillable": true,
          "folder": {
            "folder_id": 1,
            "name": "Ava Chen"
          },
          "id": 1,
          "name": "Ava Chen",
          "status": "string",
          "type": "string",
          "updated": 1
        }
      ],
      "next_page_url": "https://example.com",
      "per_page": 1,
      "prev_page_url": "https://example.com",
      "total": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `current_page` | number |  |
| `items[].created` | number |  |
| `items[].fillable` | boolean |  |
| `items[].folder.folder_id` | number |  |
| `items[].folder.name` | string |  |
| `items[].id` | number |  |
| `items[].name` | string |  |
| `items[].status` | string |  |
| `items[].type` | string |  |
| `items[].updated` | number |  |
| `next_page_url` | string |  |
| `per_page` | number |  |
| `prev_page_url` | string |  |
| `total` | number |  |

## Native endpoint

Through the native PdfFiller API, this operation is `GET /v2/templates` (base URL `https://api.pdffiller.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-templates.md) for the provider-specific parameters and requirements.

