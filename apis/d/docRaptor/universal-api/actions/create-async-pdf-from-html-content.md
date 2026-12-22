# DocRaptor: Create Async PDF from HTML Content

Creates an async PDF in DocRaptor from HTML content.

```
POST https://connect.mindcloud.co/v2/universal/apps/docRaptor/actions/create-async-pdf-from-html-content/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a DocRaptor `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/docRaptor/actions/create-async-pdf-from-html-content/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "documentContent": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/docRaptor/actions/create-async-pdf-from-html-content/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "documentContent": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `documentContent` | string | yes | HTML content to convert into an async PDF. |
| `name` | string | no | Optional output file name. |
| `test` | boolean | no | Create a watermarked test document instead of a production document. Default: `true`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `callbackUrl` | string | no | Optional URL DocRaptor should call when the async job completes. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "status_id": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `status_id` | string | ID used to check async document status. |

## Native endpoint

Through the native DocRaptor API, this operation is `POST /docs` (base URL `https://api.docraptor.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-async-pdf-from-html-content.md) for the provider-specific parameters and requirements.

