# Mime Automation: Extract Files From TNEF

Retrieves attachments from a TNEF-encoded file in Mime Automation.

```
POST https://connect.mindcloud.co/v2/universal/apps/mimeAutomation/actions/extract-files-from-tnef/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Mime Automation `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mimeAutomation/actions/extract-files-from-tnef/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "content": "Paste base64-encoded TNEF content"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mimeAutomation/actions/extract-files-from-tnef/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "content": "Paste base64-encoded TNEF content"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `content` | string | yes | Base64-encoded string of a TNEF file, such as winmail.dat. Example: `Paste base64-encoded TNEF content`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "content": "string",
      "fileName": "Ava Chen"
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

## Native endpoint

Through the native Mime Automation API, this operation is `POST /MimeAutomation/ExtractFiles` (base URL `https://accloudsolutions.p.nadles.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/extract-files-from-tnef.md) for the provider-specific parameters and requirements.

