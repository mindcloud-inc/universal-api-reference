# Slack: Get File Upload URL



```
POST https://connect.mindcloud.co/v2/universal/apps/slack/actions/get-file-upload-url/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Slack `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/slack/actions/get-file-upload-url/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "length": 1,
    "filename": "Ava Chen"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/slack/actions/get-file-upload-url/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "length": 1,
      "filename": "Ava Chen"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `length` | number | yes | Exact file size in bytes. |
| `filename` | string | yes | File name sent to Slack. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "file_id": "string",
      "ok": true,
      "upload_url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `file_id` | string | Slack file ID to pass to Complete File Upload. |
| `ok` | boolean | Whether Slack issued an upload URL. |
| `upload_url` | string | One-time URL for uploading exact file bytes. |

## Native endpoint

Through the native Slack API, this operation is `POST files.getUploadURLExternal` (base URL `https://slack.com/api/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-file-upload-url.md) for the provider-specific parameters and requirements.

