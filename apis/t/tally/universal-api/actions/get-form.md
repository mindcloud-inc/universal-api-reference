# Tally: Get Form



```
POST https://connect.mindcloud.co/v2/universal/apps/tally/actions/get-form/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Tally `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tally/actions/get-form/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "formId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/tally/actions/get-form/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "formId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `formId` | list<string> | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "blocks": [
        {
          "groupType": "string",
          "groupUuid": "string",
          "type": "string",
          "uuid": "string"
        }
      ],
      "createdAt": "string",
      "hasDraftBlocks": true,
      "id": "string",
      "index": 1,
      "isClosed": true,
      "isNameModifiedByUser": true,
      "name": "Ava Chen",
      "numberOfSubmissions": 1,
      "organizationId": "string",
      "settings": {
        "closeDate": {},
        "closeMessageDescription": {},
        "closeMessageTitle": {},
        "closeTime": {},
        "closeTimezone": {},
        "hasPartialSubmissions": true,
        "hasProgressBar": true,
        "hasRespondentEmailNotifications": true,
        "hasSelfEmailNotifications": true,
        "hasVerifyEmailNotifications": true,
        "isClosed": true,
        "language": "string",
        "metaDescription": {},
        "metaImageUrl": {},
        "metaSiteFaviconUrl": {},
        "metaSiteName": {},
        "metaTitle": {},
        "pageAutoJump": true,
        "password": {},
        "redirectOnCompletion": {},
        "respondentEmailBody": {},
        "respondentEmailFromName": {},
        "respondentEmailReplyTo": {},
        "respondentEmailSendingDomainId": {},
        "respondentEmailSubject": {},
        "respondentEmailTo": {},
        "saveForLater": true,
        "selfEmailBody": {},
        "selfEmailFromName": {},
        "selfEmailReplyTo": {},
        "selfEmailSendingDomainId": {},
        "selfEmailSubject": {},
        "selfEmailTo": {},
        "styles": {},
        "submissionsDataRetentionDuration": {},
        "submissionsDataRetentionUnit": {},
        "submissionsLimit": {},
        "uniqueSubmissionKey": {},
        "verifyEmailFromName": {},
        "verifyEmailSendingDomainId": {}
      },
      "status": "string",
      "updatedAt": "string",
      "workspaceId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `blocks[].groupType` | string |  |
| `blocks[].groupUuid` | string |  |
| `blocks[].type` | string |  |
| `blocks[].uuid` | string |  |
| `createdAt` | string |  |
| `hasDraftBlocks` | boolean |  |
| `id` | string |  |
| `index` | number |  |
| `isClosed` | boolean |  |
| `isNameModifiedByUser` | boolean |  |
| `name` | string |  |
| `numberOfSubmissions` | number |  |
| `organizationId` | string |  |
| `settings.closeDate` | object |  |
| `settings.closeMessageDescription` | object |  |
| `settings.closeMessageTitle` | object |  |
| `settings.closeTime` | object |  |
| `settings.closeTimezone` | object |  |
| `settings.hasPartialSubmissions` | boolean |  |
| `settings.hasProgressBar` | boolean |  |
| `settings.hasRespondentEmailNotifications` | boolean |  |
| `settings.hasSelfEmailNotifications` | boolean |  |
| `settings.hasVerifyEmailNotifications` | boolean |  |
| `settings.isClosed` | boolean |  |
| `settings.language` | string |  |
| `settings.metaDescription` | object |  |
| `settings.metaImageUrl` | object |  |
| `settings.metaSiteFaviconUrl` | object |  |
| `settings.metaSiteName` | object |  |
| `settings.metaTitle` | object |  |
| `settings.pageAutoJump` | boolean |  |
| `settings.password` | object |  |
| `settings.redirectOnCompletion` | object |  |
| `settings.respondentEmailBody` | object |  |
| `settings.respondentEmailFromName` | object |  |
| `settings.respondentEmailReplyTo` | object |  |
| `settings.respondentEmailSendingDomainId` | object |  |
| `settings.respondentEmailSubject` | object |  |
| `settings.respondentEmailTo` | object |  |
| `settings.saveForLater` | boolean |  |
| `settings.selfEmailBody` | object |  |
| `settings.selfEmailFromName` | object |  |
| `settings.selfEmailReplyTo` | object |  |
| `settings.selfEmailSendingDomainId` | object |  |
| `settings.selfEmailSubject` | object |  |
| `settings.selfEmailTo` | object |  |
| `settings.styles` | object |  |
| `settings.submissionsDataRetentionDuration` | object |  |
| `settings.submissionsDataRetentionUnit` | object |  |
| `settings.submissionsLimit` | object |  |
| `settings.uniqueSubmissionKey` | object |  |
| `settings.verifyEmailFromName` | object |  |
| `settings.verifyEmailSendingDomainId` | object |  |
| `status` | string |  |
| `updatedAt` | string |  |
| `workspaceId` | string |  |

## Native endpoint

Through the native Tally API, this operation is `GET forms/:formId` (base URL `https://api.tally.so`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-form.md) for the provider-specific parameters and requirements.

