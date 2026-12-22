# AnyDB: Get Upload URL

Retrieves a direct upload URL for AnyDB attachments.

```
POST https://connect.mindcloud.co/v2/universal/apps/anyDB/actions/get-upload-url/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a AnyDB `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/anyDB/actions/get-upload-url/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "filename": "Ava Chen",
    "teamId": "string",
    "databaseId": "string",
    "recordId": "string",
    "fileSize": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/anyDB/actions/get-upload-url/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "filename": "Ava Chen",
      "teamId": "string",
      "databaseId": "string",
      "recordId": "string",
      "fileSize": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `filename` | string | yes | The filename to upload. |
| `teamId` | string | yes | The AnyDB team ID. |
| `databaseId` | string | yes | The AnyDB database ID. |
| `recordId` | string | yes | The AnyDB record ID. |
| `fileSize` | number | yes | The file size in bytes. |
| `cellPosition` | string | no | Optional AnyDB cell position to upload into. |
| `importContent` | boolean | no | Whether the uploaded asset should be imported as content. |
| `importMedia` | boolean | no | Whether the uploaded asset should be imported as media. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native AnyDB API returns.

## Native endpoint

Through the native AnyDB API, this operation is `GET /api/integrations/ext/getuploadurl` (base URL `https://app.anydb.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-upload-url.md) for the provider-specific parameters and requirements.

