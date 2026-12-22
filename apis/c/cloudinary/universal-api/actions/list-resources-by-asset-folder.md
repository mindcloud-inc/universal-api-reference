# Cloudinary: List Resources by Asset Folder

Retrieves resources from a specific Cloudinary asset folder.

```
POST https://connect.mindcloud.co/v2/universal/apps/cloudinary/actions/list-resources-by-asset-folder/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Cloudinary `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cloudinary/actions/list-resources-by-asset-folder/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "assetFolder": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cloudinary/actions/list-resources-by-asset-folder/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "assetFolder": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `assetFolder` | string | yes | The asset folder to list. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "next_cursor": "string",
      "resources": [
        {}
      ],
      "total_count": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `next_cursor` | string |  |
| `resources` | array<object> |  |
| `total_count` | number |  |

## Native endpoint

Through the native Cloudinary API, this operation is `GET /resources/by_asset_folder` (base URL `https://api.cloudinary.com/v1_1/{{credentials.cloudName}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-resources-by-asset-folder.md) for the provider-specific parameters and requirements.

