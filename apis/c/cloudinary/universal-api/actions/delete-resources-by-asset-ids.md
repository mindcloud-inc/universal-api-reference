# Cloudinary: Delete Resources by Asset IDs

Deletes Cloudinary resources by asset IDs.

```
POST https://connect.mindcloud.co/v2/universal/apps/cloudinary/actions/delete-resources-by-asset-ids/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Cloudinary `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cloudinary/actions/delete-resources-by-asset-ids/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "asset_ids[]": [
      "string"
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cloudinary/actions/delete-resources-by-asset-ids/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "asset_ids[]": ["string"]
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `asset_ids[]` | array<string> | yes | The asset IDs to delete. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "deleted": {},
      "deleted_counts": {},
      "partial": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `deleted` | object |  |
| `deleted_counts` | object |  |
| `partial` | boolean |  |

## Native endpoint

Through the native Cloudinary API, this operation is `DELETE /resources` (base URL `https://api.cloudinary.com/v1_1/{{credentials.cloudName}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-resources-by-asset-ids.md) for the provider-specific parameters and requirements.

