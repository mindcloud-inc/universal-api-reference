# Siteleaf: List Collection Files

Retrieves collection files from Siteleaf.

```
POST https://connect.mindcloud.co/v2/universal/apps/siteleaf/actions/list-collection-files/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Siteleaf `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/siteleaf/actions/list-collection-files/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/siteleaf/actions/list-collection-files/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `collectionPath` | string | no | Collection path slug |
| `siteId` | string | no | Siteleaf site identifier |

## Response

```json
{
  "success": true,
  "data": [
    {
      "basename": "Ava Chen",
      "content_type": "string",
      "created_at": "2026-05-07T12:00:00.000Z",
      "directory": "string",
      "download_url": "https://example.com",
      "edited_by_id": "string",
      "filename": "Ava Chen",
      "filesize": 1,
      "sha": "string",
      "site_id": "string",
      "updated_at": "2026-05-07T12:00:00.000Z",
      "url": "https://example.com",
      "user_id": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `basename` | string |  |
| `content_type` | string |  |
| `created_at` | date |  |
| `directory` | string |  |
| `download_url` | string |  |
| `edited_by_id` | string |  |
| `filename` | string |  |
| `filesize` | number |  |
| `sha` | string |  |
| `site_id` | string |  |
| `updated_at` | date |  |
| `url` | string |  |
| `user_id` | string |  |

## Native endpoint

Through the native Siteleaf API, this operation is `GET /sites/:site_id/collections/:path/files` (base URL `https://api.siteleaf.com/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-collection-files.md) for the provider-specific parameters and requirements.

