# Erase.bg: List Files

Retrieves files from Erase.bg storage by search filters.

```
POST https://connect.mindcloud.co/v2/universal/apps/erasebg/actions/list-files/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Erase.bg `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/erasebg/actions/list-files/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/erasebg/actions/list-files/run', {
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
| `format` | string | no | Filter by file format. |
| `name` | string | no | Find items with a matching name. |
| `onlyFiles` | boolean | no | Fixed Stage 1 test-action query flag for PixelBin listFiles. Default: `false`. |
| `path` | string | no | Find items in the specified path. |
| `onlyFolders` | boolean | no | Fixed Stage 1 test-action query flag for PixelBin listFiles. Default: `false`. |
| `pageNo` | number | no | Fixed Stage 1 page number for the Erase.bg connection test action. Default: `1`. |
| `pageSize` | number | no | Fixed Stage 1 page size for the Erase.bg connection test action. Default: `10`. |
| `sort` | string | no | Fixed Stage 1 sort field for the Erase.bg connection test action. Default: `name`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "items": [
        {
          "_id": "string",
          "access": "string",
          "assetType": "string",
          "createdAt": "2026-05-07T12:00:00.000Z",
          "fileId": "string",
          "format": "string",
          "isActive": true,
          "name": "Ava Chen",
          "path": "string",
          "size": 1,
          "updatedAt": "2026-05-07T12:00:00.000Z",
          "url": "https://example.com"
        }
      ],
      "page": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `items` | array<object> | Files returned by the query. |
| `items[]._id` | string |  |
| `items[].access` | string |  |
| `items[].assetType` | string |  |
| `items[].createdAt` | date |  |
| `items[].fileId` | string |  |
| `items[].format` | string |  |
| `items[].isActive` | boolean |  |
| `items[].name` | string |  |
| `items[].path` | string |  |
| `items[].size` | number |  |
| `items[].updatedAt` | date |  |
| `items[].url` | string |  |
| `page` | object | Pagination metadata. |

## Native endpoint

Through the native Erase.bg API, this operation is `GET /service/platform/assets/v1.0/listFiles` (base URL `https://api.pixelbin.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-files.md) for the provider-specific parameters and requirements.

