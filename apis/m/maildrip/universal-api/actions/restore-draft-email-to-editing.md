# Maildrip: Restore draft email to editing



```
POST https://connect.mindcloud.co/v2/universal/apps/maildrip/actions/restore-draft-email-to-editing/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Maildrip `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/maildrip/actions/restore-draft-email-to-editing/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "campaignId": "string",
    "emailId": "ava@example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/maildrip/actions/restore-draft-email-to-editing/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "campaignId": "string",
      "emailId": "ava@example.com"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `campaignId` | string | yes | ID of the campaign |
| `emailId` | string | yes | ID of the draft email |

## Response

```json
{
  "success": true,
  "data": [
    {
      "__v": 1,
      "_id": "string",
      "assets": [
        "string"
      ],
      "attachments": [
        "string"
      ],
      "body": "string",
      "campaign": "string",
      "createdAt": "2026-05-07T12:00:00.000Z",
      "defaultAssets": [
        "string"
      ],
      "groups": [
        "string"
      ],
      "groupType": [
        "string"
      ],
      "status": 1,
      "subject": "string",
      "title": "string",
      "typeOfMail": "string",
      "updatedAt": "2026-05-07T12:00:00.000Z",
      "user": "string",
      "x_processed_status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `__v` | number |  |
| `_id` | string |  |
| `assets` | array<string> |  |
| `attachments` | array<string> |  |
| `body` | string |  |
| `campaign` | string |  |
| `createdAt` | date |  |
| `defaultAssets` | array<string> |  |
| `groups` | array<string> |  |
| `groupType` | array<string> |  |
| `status` | number |  |
| `subject` | string |  |
| `title` | string |  |
| `typeOfMail` | string |  |
| `updatedAt` | date |  |
| `user` | string |  |
| `x_processed_status` | string |  |

## Native endpoint

Through the native Maildrip API, this operation is `GET /api/v1/campaigns/{campaignId}/{emailId}/restore-mail-to-editing` (base URL `https://api.maildrip.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/restore-draft-email-to-editing.md) for the provider-specific parameters and requirements.

