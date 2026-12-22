# Openlayer: Get Storage Download URL

Retrieves a storage download URL from Openlayer.

```
POST https://connect.mindcloud.co/v2/universal/apps/openlayer/actions/get-storage-download-url/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Openlayer `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/openlayer/actions/get-storage-download-url/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "storageUri": "s3://api-openlayer-assets-us-west-2/workspaces/b9ef2789-e1dd-4946-9ab0-189dcee20750/users/5e0d836f-f7a3-45db-bb5a-632f9e03aa8d/uploads/1775742330-d2efa942/mindcloud-openlayer-runtime.bin"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/openlayer/actions/get-storage-download-url/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "storageUri": "s3://api-openlayer-assets-us-west-2/workspaces/b9ef2789-e1dd-4946-9ab0-189dcee20750/users/5e0d836f-f7a3-45db-bb5a-632f9e03aa8d/uploads/1775742330-d2efa942/mindcloud-openlayer-runtime.bin"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `storageUri` | string | yes | Stored object URI. Default: `s3://api-openlayer-assets-us-west-2/workspaces/b9ef2789-e1dd-4946-9ab0-189dcee20750/users/5e0d836f-f7a3-45db-bb5a-632f9e03aa8d/uploads/1775742330-d2efa942/mindcloud-openlayer-runtime.bin`. |
| `workspaceId` | string | no | Workspace scope for the storage URL. Default: `b9ef2789-e1dd-4946-9ab0-189dcee20750`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `url` | string |  |

## Native endpoint

Through the native Openlayer API, this operation is `GET /storage/presigned-url` (base URL `https://api.openlayer.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-storage-download-url.md) for the provider-specific parameters and requirements.

