# Dropbox: List File Requests

Retrieves file requests for the current user from Dropbox.

```
POST https://connect.mindcloud.co/v2/universal/apps/dropbox/actions/list-file-requests/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Dropbox `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dropbox/actions/list-file-requests/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dropbox/actions/list-file-requests/run', {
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
| `limit` | number | no | Maximum number of file requests to return. Example: `100`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "cursor": "string",
      "fileRequests": [
        {
          "created": "2026-05-07T12:00:00.000Z",
          "description": "string",
          "destination": "string",
          "fileCount": 1,
          "id": "string",
          "isOpen": true,
          "title": "string",
          "url": "https://example.com"
        }
      ],
      "hasMore": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `cursor` | string |  |
| `fileRequests[].created` | date |  |
| `fileRequests[].description` | string |  |
| `fileRequests[].destination` | string |  |
| `fileRequests[].fileCount` | number |  |
| `fileRequests[].id` | string |  |
| `fileRequests[].isOpen` | boolean |  |
| `fileRequests[].title` | string |  |
| `fileRequests[].url` | string |  |
| `hasMore` | boolean |  |

## Native endpoint

Through the native Dropbox API, this operation is `POST /file_requests/list_v2` (base URL `https://api.dropboxapi.com/2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-file-requests.md) for the provider-specific parameters and requirements.

