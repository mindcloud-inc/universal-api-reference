# Mailcoach: List Email Lists

Retrieves all email lists from Mailcoach.

```
POST https://connect.mindcloud.co/v2/universal/apps/mailcoach/actions/list-email-lists/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Mailcoach `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mailcoach/actions/list-email-lists/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mailcoach/actions/list-email-lists/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `filterName` | string | no | Filter email lists by exact name. |
| `filterSearch` | string | no | Search email lists by name. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "allowFormSubscriptions": true,
      "campaignsFeedEnabled": true,
      "confirmationMail": "string",
      "confirmationMailContent": "string",
      "confirmationMailSubject": "string",
      "createdAt": "2026-05-07T12:00:00.000Z",
      "defaultFromEmail": "ava@example.com",
      "defaultFromName": "Ava Chen",
      "defaultReplyToEmail": "ava@example.com",
      "defaultReplyToName": "Ava Chen",
      "name": "Ava Chen",
      "redirectAfterAlreadySubscribed": "string",
      "redirectAfterSubscribed": "string",
      "redirectAfterSubscriptionPending": "string",
      "redirectAfterUnsubscribed": "string",
      "reportCampaignSent": true,
      "reportCampaignSummary": true,
      "reportEmailListSummary": true,
      "reportRecipients": "string",
      "requiresConfirmation": true,
      "segmentsCount": 1,
      "subscribersCount": 1,
      "updatedAt": "2026-05-07T12:00:00.000Z",
      "uuid": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `allowFormSubscriptions` | boolean |  |
| `campaignsFeedEnabled` | boolean |  |
| `confirmationMail` | string |  |
| `confirmationMailContent` | string |  |
| `confirmationMailSubject` | string |  |
| `createdAt` | date |  |
| `defaultFromEmail` | string |  |
| `defaultFromName` | string |  |
| `defaultReplyToEmail` | string |  |
| `defaultReplyToName` | string |  |
| `name` | string |  |
| `redirectAfterAlreadySubscribed` | string |  |
| `redirectAfterSubscribed` | string |  |
| `redirectAfterSubscriptionPending` | string |  |
| `redirectAfterUnsubscribed` | string |  |
| `reportCampaignSent` | boolean |  |
| `reportCampaignSummary` | boolean |  |
| `reportEmailListSummary` | boolean |  |
| `reportRecipients` | string |  |
| `requiresConfirmation` | boolean |  |
| `segmentsCount` | number |  |
| `subscribersCount` | number |  |
| `updatedAt` | date |  |
| `uuid` | string |  |

## Native endpoint

Through the native Mailcoach API, this operation is `GET /email-lists` (base URL `https://mindcloud.mailcoach.app/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-email-lists.md) for the provider-specific parameters and requirements.

