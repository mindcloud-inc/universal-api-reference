# Google Mail: Get Thread

Retrieves a Gmail thread.

```
POST https://connect.mindcloud.co/v2/universal/apps/gmail/actions/get-thread/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Google Mail `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/gmail/actions/get-thread/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/gmail/actions/get-thread/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | list<string> | yes | (Required) The ID of the thread to retrieve. |
| `fields` | string | no | e.g. historyId,messages(id,labelIds,internalDate,snippet,payload/headers) |
| `format` | list<string> | no | One of: `full`, `metadata`, `minimal`. |
| `metadataHeaders` | string | no | Accepts multiple values as an array. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "attachments": [
        {
          "attachmentId": "string",
          "contentId": "string",
          "filename": "Ava Chen",
          "inline": true,
          "mimeType": "string",
          "partId": "string",
          "size": 1
        }
      ],
      "date": "string",
      "emailId": "ava@example.com",
      "historyId": "string",
      "htmlContent": "string",
      "labelIds": [
        "string"
      ],
      "messageLink": "https://example.com",
      "originalHeaders": [
        {
          "name": "Ava Chen",
          "value": "string"
        }
      ],
      "simpleHeaders": {
        "recipients": [
          {
            "email": "ava@example.com",
            "name": "Ava Chen"
          }
        ],
        "sender": {
          "email": "ava@example.com",
          "name": "Ava Chen"
        },
        "subject": "string",
        "threadTopic": "string"
      },
      "snippet": "string",
      "subject": "string",
      "textContent": "string",
      "threadId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `attachments[].attachmentId` | string |  |
| `attachments[].contentId` | string |  |
| `attachments[].filename` | string |  |
| `attachments[].inline` | boolean |  |
| `attachments[].mimeType` | string |  |
| `attachments[].partId` | string |  |
| `attachments[].size` | number |  |
| `date` | string |  |
| `emailId` | string |  |
| `historyId` | string |  |
| `htmlContent` | string |  |
| `labelIds[]` | string |  |
| `messageLink` | string |  |
| `originalHeaders[].name` | string |  |
| `originalHeaders[].value` | string |  |
| `simpleHeaders.recipients[].email` | string |  |
| `simpleHeaders.recipients[].name` | string |  |
| `simpleHeaders.sender.email` | string |  |
| `simpleHeaders.sender.name` | string |  |
| `simpleHeaders.subject` | string |  |
| `simpleHeaders.threadTopic` | undefined |  |
| `snippet` | string |  |
| `subject` | string |  |
| `textContent` | string |  |
| `threadId` | string |  |

## Native endpoint

Through the native Google Mail API, this operation is `GET /threads/:id` (base URL `https://gmail.googleapis.com/gmail/v1/users/:userId`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-thread.md) for the provider-specific parameters and requirements.

