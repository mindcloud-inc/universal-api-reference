# Click2Mail: Create Document From URL

Creates a document in Click2Mail from a URL.

```
POST https://connect.mindcloud.co/v2/universal/apps/click2Mail/actions/create-document-from-url/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Click2Mail `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/click2Mail/actions/create-document-from-url/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "documentFormat": "string",
    "documentClass": "string",
    "url": "https://example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/click2Mail/actions/create-document-from-url/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "documentFormat": "string",
      "documentClass": "string",
      "url": "https://example.com"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `documentFormat` | string | yes | document Format |
| `documentClass` | string | yes | Document Class |
| `url` | string | yes | Document url |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `documentName` | string | no | Document name as it will be stored in your account |

## Response

```json
{
  "success": true,
  "data": [
    {
      "response": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `response` | string |  |

## Native endpoint

Through the native Click2Mail API, this operation is `POST /molpro/documents/url` (base URL `https://stage-rest.click2mail.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-document-from-url.md) for the provider-specific parameters and requirements.

