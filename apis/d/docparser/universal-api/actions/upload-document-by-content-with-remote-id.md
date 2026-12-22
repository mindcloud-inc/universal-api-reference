# Docparser: Upload Document By Content With Remote ID

Uploads document content to a Docparser parser and assigns a remote ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/docparser/actions/upload-document-by-content-with-remote-id/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Docparser `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/docparser/actions/upload-document-by-content-with-remote-id/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "parserId": "string",
    "fileContent": "string",
    "fileName": "Ava Chen",
    "remoteId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/docparser/actions/upload-document-by-content-with-remote-id/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "parserId": "string",
      "fileContent": "string",
      "fileName": "Ava Chen",
      "remoteId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `parserId` | string | yes |  |
| `fileContent` | string | yes |  |
| `fileName` | string | yes |  |
| `remoteId` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "filename": "Ava Chen",
      "fileSize": 1,
      "id": "string",
      "pages": 1,
      "quotaGranted": "string",
      "quotaLeft": 1,
      "quotaRefill": "string",
      "quotaUsed": 1,
      "success": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `filename` | string |  |
| `fileSize` | number |  |
| `id` | string |  |
| `pages` | number |  |
| `quotaGranted` | string |  |
| `quotaLeft` | number |  |
| `quotaRefill` | string |  |
| `quotaUsed` | number |  |
| `success` | boolean |  |

## Native endpoint

Through the native Docparser API, this operation is `POST /v1/document/upload/:PARSER_ID` (base URL `https://api.docparser.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/upload-document-by-content-with-remote-id.md) for the provider-specific parameters and requirements.

