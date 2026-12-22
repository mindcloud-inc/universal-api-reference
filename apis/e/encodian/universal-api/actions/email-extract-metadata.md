# Encodian: Email Extract Metadata

Retrieves email metadata from Encodian.

```
POST https://connect.mindcloud.co/v2/universal/apps/encodian/actions/email-extract-metadata/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Encodian `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/encodian/actions/email-extract-metadata/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "fileContent": "Base64 encoded EML or MSG content"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/encodian/actions/email-extract-metadata/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "fileContent": "Base64 encoded EML or MSG content"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `fileContent` | string | yes | A Base64 encoded representation of the email file to be processed. Example: `Base64 encoded EML or MSG content`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `cultureName` | string | no | Set the culture for the document prior to conversion. Example: `en-US`. |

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
      "errors": [
        "string"
      ],
      "fileSize": "string",
      "from": "string",
      "hasAttachments": true,
      "headers": [
        "string"
      ],
      "httpStatusCode": 1,
      "httpStatusMessage": "string",
      "messageId": "string",
      "operationId": "string",
      "operationStatus": "string",
      "priority": "string",
      "sensitivity": "string",
      "sent": "2026-05-07T12:00:00.000Z",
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
| `bccArray[]` | string |  |
| `bodyHtml` | string |  |
| `bodyText` | string |  |
| `cc` | string |  |
| `ccArray[]` | string |  |
| `errors[]` | string |  |
| `fileSize` | string |  |
| `from` | string |  |
| `hasAttachments` | boolean |  |
| `headers[]` | string |  |
| `httpStatusCode` | number |  |
| `httpStatusMessage` | string |  |
| `messageId` | string |  |
| `operationId` | string |  |
| `operationStatus` | string |  |
| `priority` | string |  |
| `sensitivity` | string |  |
| `sent` | date |  |
| `subject` | string |  |
| `to` | string |  |
| `toArray[]` | string |  |

## Native endpoint

Through the native Encodian API, this operation is `POST /api/v1/General/GetEmailInfo` (base URL `https://api.apps-encodian.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/email-extract-metadata.md) for the provider-specific parameters and requirements.

