# Cloudinary: Delete Resources by Public IDs

Deletes Cloudinary resources by public IDs.

```
POST https://connect.mindcloud.co/v2/universal/apps/cloudinary/actions/delete-resources-by-public-ids/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Cloudinary `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cloudinary/actions/delete-resources-by-public-ids/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "public_ids[]": [
      "string"
    ],
    "resourceType": "string",
    "type": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cloudinary/actions/delete-resources-by-public-ids/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "public_ids[]": ["string"],
      "resourceType": "string",
      "type": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `public_ids[]` | array<string> | yes | The public IDs to delete. |
| `resourceType` | string | yes | The Cloudinary resource type, such as image, video, or raw. |
| `type` | string | yes | The delivery type, such as upload, private, or authenticated. |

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

Through the native Cloudinary API, this operation is `DELETE /resources/:resource_type/:type` (base URL `https://api.cloudinary.com/v1_1/{{credentials.cloudName}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-resources-by-public-ids.md) for the provider-specific parameters and requirements.

