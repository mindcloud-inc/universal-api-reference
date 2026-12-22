# Mime Automation: Extract Files From EML

Retrieves attachments from a base64-encoded EML file in Mime Automation.

```
POST https://connect.mindcloud.co/v2/universal/apps/mimeAutomation/actions/extract-files-from-eml/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Mime Automation `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mimeAutomation/actions/extract-files-from-eml/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "content": "Paste base64-encoded EML content"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mimeAutomation/actions/extract-files-from-eml/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "content": "Paste base64-encoded EML content"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `content` | string | yes | Base64-encoded string of an EML file. Example: `Paste base64-encoded EML content`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "content": "string",
      "fileName": "Ava Chen",
      "mimeType": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `content` | string | Base64-encoded attachment file content. |
| `fileName` | string | File name with extension. |
| `mimeType` | string | Content or media type, for example image/png. |

## Native endpoint

Through the native Mime Automation API, this operation is `POST /MimeAutomation/ExtractFilesFromEml` (base URL `https://accloudsolutions.p.nadles.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/extract-files-from-eml.md) for the provider-specific parameters and requirements.

