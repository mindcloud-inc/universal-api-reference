# Box: List Root Folder Items



```
POST https://connect.mindcloud.co/v2/universal/apps/box/actions/list-root-folder-items/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Box `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/box/actions/list-root-folder-items/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "folderId": "0"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/box/actions/list-root-folder-items/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "folderId": "0"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `folderId` | string | yes | Root folder ID. This action is preconfigured to use `0`. Default: `0`. Example: `0`. |
| `limit` | number | no | Maximum number of root items to return. Example: `100`. |
| `offset` | number | no | Offset-based pagination start position for root items. Example: `0`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `usemarker` | boolean | no | Set true to use marker-based pagination for root items. Example: `true`. |
| `marker` | string | no | Marker token for the next page of root items. Example: `AAEAAQ...`. |
| `sort` | string | no | Optional secondary sort field for root items. Example: `name`. |
| `direction` | string | no | Sort direction: ASC or DESC. Example: `ASC`. |
| `fields` | string | no | Box fields to request for each item. Defaults to id, type, name, size, and modified_at; this is separate from Universal API response field selection. Default: `id,type,name,size,modified_at`. Example: `id,type,name,size,modified_at`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "entries": [
        {
          "id": "string",
          "modified_at": "2026-05-07T12:00:00.000Z",
          "name": "Ava Chen",
          "size": 1,
          "type": "string"
        }
      ],
      "limit": 1,
      "next_marker": "string",
      "offset": 1,
      "total_count": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `entries` | array<object> | The root folder items returned for this page. |
| `entries[].id` | string | Box ID of a listed file or folder. |
| `entries[].modified_at` | date | Box modification timestamp. |
| `entries[].name` | string | Name of the listed file or folder. |
| `entries[].size` | number | Item size in bytes. |
| `entries[].type` | string | Box item type, such as file or folder. |
| `limit` | number | The page size limit. |
| `next_marker` | string | Marker for the next page when marker pagination is active. |
| `offset` | number | The offset used for this page when offset pagination is active. |
| `total_count` | number | The total number of root items available. |

## Native endpoint

Through the native Box API, this operation is `GET /folders/:folder_id/items` (base URL `https://api.box.com/2.0`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-root-folder-items.md) for the provider-specific parameters and requirements.

