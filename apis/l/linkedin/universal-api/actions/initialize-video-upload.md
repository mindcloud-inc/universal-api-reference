# LinkedIn: Initialize Video Upload

Initializes a video upload in LinkedIn.

```
POST https://connect.mindcloud.co/v2/universal/apps/linkedin/actions/initialize-video-upload/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a LinkedIn `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/linkedin/actions/initialize-video-upload/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "initializeUploadRequest": {},
    "initializeUploadRequest.owner": "urn:li:person:vdyhqnicOV",
    "initializeUploadRequest.fileSizeBytes": "1200345"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/linkedin/actions/initialize-video-upload/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "initializeUploadRequest": {},
      "initializeUploadRequest.owner": "urn:li:person:vdyhqnicOV",
      "initializeUploadRequest.fileSizeBytes": "1200345"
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
| `initializeUploadRequest.fileSizeBytes` | number | yes | Example: `1200345`. |
| `initializeUploadRequest.mediaLibraryMetadata.assetName` | string | no |  |
| `initializeUploadRequest.mediaLibraryMetadata.mediaLibraryStatus` | list<string> | no | One of: `ACTIVE`, `ARCHIVED`. |
| `initializeUploadRequest.uploadCaptions` | boolean | no | Only one English-language captions file is supported. |
| `initializeUploadRequest.uploadThumbnail` | boolean | no | Requests a thumbnail upload URL. |
| `initializeUploadRequest.templateName` | string | no | Supported with LinkedIn API version 202602 or later. |
| `initializeUploadRequest.linkbackContext` | string | no | Supported with LinkedIn API version 202602 or later. |
| `initializeUploadRequest.mediaLibraryMetadata` | object | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "value": {
        "uploadInstructions": [
          {
            "firstByte": 1,
            "lastByte": 1,
            "uploadUrl": "https://example.com"
          }
        ],
        "uploadToken": "string",
        "uploadUrlsExpireAt": 1,
        "video": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `value.uploadInstructions[].firstByte` | number |  |
| `value.uploadInstructions[].lastByte` | number |  |
| `value.uploadInstructions[].uploadUrl` | string |  |
| `value.uploadToken` | string |  |
| `value.uploadUrlsExpireAt` | number |  |
| `value.video` | string |  |

## Native endpoint

Through the native LinkedIn API, this operation is `POST /rest/videos?action=initializeUpload` (base URL `https://api.linkedin.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/initialize-video-upload.md) for the provider-specific parameters and requirements.

