# Agility CMS: Get Gallery (Preview)

Retrieves a preview gallery from Agility CMS.

```
POST https://connect.mindcloud.co/v2/universal/apps/agilityCMS/actions/get-gallery-preview/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Agility CMS `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/agilityCMS/actions/get-gallery-preview/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "1"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/agilityCMS/actions/get-gallery-preview/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "1"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | number | yes | The Agility CMS gallery ID to retrieve. Default: `1`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "count": 1,
      "description": "string",
      "galleryId": 1,
      "media": [
        {
          "fileName": "Ava Chen",
          "mediaID": 1,
          "metaData": {},
          "modifiedOn": "string",
          "size": 1,
          "url": "https://example.com"
        }
      ],
      "name": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `count` | number |  |
| `description` | string |  |
| `galleryId` | number |  |
| `media` | array<object> |  |
| `media[].fileName` | string |  |
| `media[].mediaID` | number |  |
| `media[].metaData` | object |  |
| `media[].modifiedOn` | string |  |
| `media[].size` | number |  |
| `media[].url` | string |  |
| `name` | string |  |

## Native endpoint

Through the native Agility CMS API, this operation is `GET /v2/:guid/preview/gallery/:id` (base URL `https://api.aglty.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-gallery-preview.md) for the provider-specific parameters and requirements.

