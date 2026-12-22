# InflatableOffice: List Categories By WordPress Sync

Retrieves categories for a WordPress sync from InflatableOffice.

```
POST https://connect.mindcloud.co/v2/universal/apps/inflatableOffice/actions/list-categories-by-word-press-sync/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a InflatableOffice `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/inflatableOffice/actions/list-categories-by-word-press-sync/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "wordpressSyncId": "0"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/inflatableOffice/actions/list-categories-by-word-press-sync/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "wordpressSyncId": "0"
    },
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `wordpressSyncId` | number | yes | WordPress sync entry ID to filter categories for a specific WordPress sync. Example: `0`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "description": "string",
      "href": "string",
      "id": "string",
      "imageloc": "string",
      "imagelocbig": "string",
      "locationId": "string",
      "name": "Ava Chen",
      "order": "string",
      "wordpressUrls": [
        {
          "relativeUrl": "https://example.com",
          "website": "https://example.com"
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `description` | string |  |
| `href` | string |  |
| `id` | string |  |
| `imageloc` | string |  |
| `imagelocbig` | string |  |
| `locationId` | string |  |
| `name` | string |  |
| `order` | string |  |
| `wordpressUrls[].relativeUrl` | string |  |
| `wordpressUrls[].website` | string |  |

## Native endpoint

Through the native InflatableOffice API, this operation is `GET /categories_list` (base URL `https://rental.software/api6`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-categories-by-word-press-sync.md) for the provider-specific parameters and requirements.

