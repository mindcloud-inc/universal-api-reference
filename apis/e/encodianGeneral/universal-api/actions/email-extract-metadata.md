# Encodian - General: Email Extract Metadata

Extracts metadata from an email file in Encodian.

```
POST https://connect.mindcloud.co/v2/universal/apps/encodianGeneral/actions/email-extract-metadata/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Encodian - General `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/encodianGeneral/actions/email-extract-metadata/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "fileContent": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/encodianGeneral/actions/email-extract-metadata/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "fileContent": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `fileContent` | string | yes | Base64-encoded email file content. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "bcc": "string",
      "bccArray": [
        "string"
      ],
      "bodyHtml": "string",
      "bodyText": "string",
      "cc": "string",
      "ccArray": [
        "string"
      ],
      "Errors": [
        "string"
      ],
      "fileSize": 1,
      "from": "string",
      "hasAttachments": true,
      "headers": "string",
      "HttpStatusCode": 1,
      "HttpStatusMessage": "string",
      "messageId": "string",
      "OperationId": "string",
      "OperationStatus": "string",
      "priority": "string",
      "sensitivity": "string",
      "sent": "string",
      "subject": "string",
      "to": "string",
      "toArray": [
        "string"
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `bcc` | string |  |
| `bccArray` | array<string> |  |
| `bodyHtml` | string |  |
| `bodyText` | string |  |
| `cc` | string |  |
| `ccArray` | array<string> |  |
| `Errors` | array<string> |  |
| `fileSize` | number |  |
| `from` | string |  |
| `hasAttachments` | boolean |  |
| `headers` | string |  |
| `HttpStatusCode` | number |  |
| `HttpStatusMessage` | string |  |
| `messageId` | string |  |
| `OperationId` | string |  |
| `OperationStatus` | string |  |
| `priority` | string |  |
| `sensitivity` | string |  |
| `sent` | string |  |
| `subject` | string |  |
| `to` | string |  |
| `toArray` | array<string> |  |

## Native endpoint

Through the native Encodian - General API, this operation is `POST /api/v1/General/GetEmailInfo` (base URL `https://api.apps-encodian.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/email-extract-metadata.md) for the provider-specific parameters and requirements.

