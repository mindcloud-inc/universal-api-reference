# Microsoft Teams: Reply To Channel Message

Creates a reply to a Microsoft Teams channel message.

```
POST https://connect.mindcloud.co/v2/universal/apps/microsoftTeams/actions/reply-to-channel-message/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Microsoft Teams `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/microsoftTeams/actions/reply-to-channel-message/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "teamId": "string",
    "channelId": "string",
    "messageId": "string",
    "body.content": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/microsoftTeams/actions/reply-to-channel-message/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "teamId": "string",
      "channelId": "string",
      "messageId": "string",
      "body.content": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `teamId` | string | yes | Microsoft Graph team ID. |
| `channelId` | string | yes | Microsoft Graph channel ID. |
| `messageId` | string | yes | Microsoft Graph channel message ID. |
| `body.content` | string | yes | Reply body content. |
| `body.contentType` | list<string> | no | Choose text or HTML. HTML must be supplied explicitly; Markdown is not converted. One of: `html`, `text`. Default: `text`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `body` | object | no | Message body. Set Content Type to HTML when referencing attachments. |
| `attachments[]` | array<object> | no | Files already stored in SharePoint/OneDrive or supported cards. This does not upload file bytes. |
| `attachments[].id` | string | no | Match this ID in body.content using <attachment id="ID"></attachment> and choose HTML. |
| `attachments[].contentType` | string | no | Use reference for an existing file link, or a documented supported card media type. |
| `attachments[].contentUrl` | string | no | Existing file URL or share link accessible to recipients. Mutually exclusive with Content. |
| `attachments[].content` | string | no | Serialized card content. Mutually exclusive with Content URL. |
| `attachments[].name` | string | no | Attachment display name. |
| `attachments[].thumbnailUrl` | string | no | Optional thumbnail image URL. |
| `attachments[].teamsAppId` | string | no | Teams app associated with the attachment. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "attachments": [
        {}
      ],
      "body": {},
      "createdDateTime": "2026-05-07T12:00:00.000Z",
      "deletedDateTime": "2026-05-07T12:00:00.000Z",
      "etag": "string",
      "from": {},
      "id": "string",
      "importance": "string",
      "lastModifiedDateTime": "2026-05-07T12:00:00.000Z",
      "locale": "string",
      "mentions": [
        {}
      ],
      "messageType": "string",
      "reactions": [
        {}
      ],
      "replyToId": "string",
      "subject": "string",
      "summary": "string",
      "webUrl": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `attachments` | array<object> | Message attachments. |
| `body` | object | Message body content. |
| `createdDateTime` | date | Timestamp at which the message was created. |
| `deletedDateTime` | date | Timestamp at which the message was deleted, when applicable. |
| `etag` | string | Version tag for the message. |
| `from` | object | Sender identity. |
| `id` | string | Unique identifier for the message. |
| `importance` | string | Importance of the message. |
| `lastModifiedDateTime` | date | Timestamp at which the message was last modified. |
| `locale` | string | Locale of the message. |
| `mentions` | array<object> | Mentions included in the message. |
| `messageType` | string | Type of chat message. |
| `reactions` | array<object> | Message reactions. |
| `replyToId` | string | ID of the parent message when this item is a reply. |
| `subject` | string | Subject of the message. |
| `summary` | string | Summary text for the message. |
| `webUrl` | string | Link to the message in Microsoft Teams. |

## Native endpoint

Through the native Microsoft Teams API, this operation is `POST /v1.0/teams/:teamId/channels/:channelId/messages/:messageId/replies` (base URL `https://graph.microsoft.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/reply-to-channel-message.md) for the provider-specific parameters and requirements.

