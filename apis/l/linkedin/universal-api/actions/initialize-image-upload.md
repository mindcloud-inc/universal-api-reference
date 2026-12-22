# LinkedIn: Initialize Image Upload

Initializes an image upload in LinkedIn.

```
POST https://connect.mindcloud.co/v2/universal/apps/linkedin/actions/initialize-image-upload/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a LinkedIn `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/linkedin/actions/initialize-image-upload/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "initializeUploadRequest": {},
    "initializeUploadRequest.owner": "urn:li:person:vdyhqnicOV"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/linkedin/actions/initialize-image-upload/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "initializeUploadRequest": {},
      "initializeUploadRequest.owner": "urn:li:person:vdyhqnicOV"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `initializeUploadRequest` | object | yes |  |
| `initializeUploadRequest.mediaLibraryMetadata.associatedAccount` | string | no |  |
| `initializeUploadRequest.owner` | string | yes | Owner URN for the member initializing the upload. Example: `urn:li:person:vdyhqnicOV`. |
| `initializeUploadRequest.mediaLibraryMetadata` | object | no |  |
| `initializeUploadRequest.mediaLibraryMetadata.assetName` | string | no |  |
| `initializeUploadRequest.mediaLibraryMetadata.mediaLibraryStatus` | list<string> | no | One of: `ACTIVE`, `ARCHIVED`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "value": {
        "image": "string",
        "uploadUrl": "https://example.com",
        "uploadUrlExpiresAt": 1
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `value.image` | string |  |
| `value.uploadUrl` | string |  |
| `value.uploadUrlExpiresAt` | number |  |

## Native endpoint

Through the native LinkedIn API, this operation is `POST /rest/images?action=initializeUpload` (base URL `https://api.linkedin.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/initialize-image-upload.md) for the provider-specific parameters and requirements.

