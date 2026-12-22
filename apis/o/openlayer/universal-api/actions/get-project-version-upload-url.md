# Openlayer: Get Project Version Upload URL

Retrieves a version upload URL for a project in Openlayer.

```
POST https://connect.mindcloud.co/v2/universal/apps/openlayer/actions/get-project-version-upload-url/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Openlayer `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/openlayer/actions/get-project-version-upload-url/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "objectName": "mindcloud-extra.bin",
    "projectId": "2fcd0a42-23a7-44bb-b4fa-4fc3168fe248",
    "storageInterface": "s3"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/openlayer/actions/get-project-version-upload-url/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "objectName": "mindcloud-extra.bin",
      "projectId": "2fcd0a42-23a7-44bb-b4fa-4fc3168fe248",
      "storageInterface": "s3"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `objectName` | string | yes | Artifact object name. Default: `mindcloud-extra.bin`. |
| `projectId` | string | yes | The Openlayer project ID. Default: `2fcd0a42-23a7-44bb-b4fa-4fc3168fe248`. |
| `storageInterface` | string | yes | Storage platform for the upload URL. Default: `s3`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "id": "string",
      "storageUri": "string",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | string |  |
| `storageUri` | string |  |
| `url` | string |  |

## Native endpoint

Through the native Openlayer API, this operation is `GET /projects/:projectId/versions/presigned-url` (base URL `https://api.openlayer.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-project-version-upload-url.md) for the provider-specific parameters and requirements.

