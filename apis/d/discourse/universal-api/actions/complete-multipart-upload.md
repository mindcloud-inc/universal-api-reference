# Discourse: Complete Multipart Upload

Completes a multipart upload in Discourse.

```
POST https://connect.mindcloud.co/v2/universal/apps/discourse/actions/complete-multipart-upload/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Discourse `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/discourse/actions/complete-multipart-upload/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "parts": "string",
    "unique_identifier": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/discourse/actions/complete-multipart-upload/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "parts": "string",
      "unique_identifier": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `parts` | string | yes | JSON array of multipart part objects with part_number and etag. |
| `unique_identifier` | string | yes | The unique identifier returned by Create Multipart Upload. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "filesize": 1,
      "height": 1,
      "human_filesize": "string",
      "id": 1,
      "original_filename": "Ava Chen",
      "short_path": "string",
      "short_url": "https://example.com",
      "url": "https://example.com",
      "width": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `filesize` | number |  |
| `height` | number |  |
| `human_filesize` | string |  |
| `id` | number |  |
| `original_filename` | string |  |
| `short_path` | string |  |
| `short_url` | string |  |
| `url` | string |  |
| `width` | number |  |

## Native endpoint

Through the native Discourse API, this operation is `POST /uploads/complete-multipart.json` (base URL `https://mindcloud.discourse.group`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/complete-multipart-upload.md) for the provider-specific parameters and requirements.

