# Aloware: Lookup Contact By Phone Number

Finds a contact in Aloware by phone number.

```
POST https://connect.mindcloud.co/v2/universal/apps/aloware/actions/lookup-contact-by-phone-number/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Aloware `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/aloware/actions/lookup-contact-by-phone-number/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "phoneNumber": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/aloware/actions/lookup-contact-by-phone-number/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "phoneNumber": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `phoneNumber` | string | yes | Phone number of the contact you want to look up. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "address": {},
      "campaignIds": [
        "string"
      ],
      "cnamCity": "string",
      "cnamCountry": "string",
      "cnamSource": {},
      "cnamState": "string",
      "cnamZipcode": {},
      "companyId": 1,
      "companyName": {},
      "createdAt": "2026-05-07T12:00:00.000Z",
      "customLink": {},
      "dateOfBirth": "2026-05-07T12:00:00.000Z",
      "dispositionStatusId": {},
      "email": "ava@example.com",
      "firstName": "Ava",
      "id": 1,
      "inboundCallCount": 1,
      "inboundSmsCount": 1,
      "initialCampaignId": {},
      "intakeSource": "string",
      "integrationData": {},
      "isBlocked": true,
      "isDnc": true,
      "lastEngagementAt": "2026-05-07T12:00:00.000Z",
      "lastEngagementText": "string",
      "lastName": "Chen",
      "leadSource": "string",
      "leadSourceId": {},
      "lrnType": 1,
      "name": "Ava Chen",
      "nbCommunications": 1,
      "notes": "string",
      "outboundCallCount": 1,
      "outboundSmsCount": 1,
      "phoneNumber": "string",
      "sequenceId": {},
      "tags": [
        "string"
      ],
      "textAuthorized": 1,
      "textAuthorizedAt": "2026-05-07T12:00:00.000Z",
      "timezone": "string",
      "unreadCount": 1,
      "unreadMissedCallCount": 1,
      "unreadVoicemailCount": 1,
      "userId": {},
      "uuidV4": "string",
      "website": {},
      "workflowId": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `address` | object |  |
| `campaignIds` | array |  |
| `cnamCity` | string |  |
| `cnamCountry` | string |  |
| `cnamSource` | object |  |
| `cnamState` | string |  |
| `cnamZipcode` | object |  |
| `companyId` | number |  |
| `companyName` | object |  |
| `createdAt` | date |  |
| `customLink` | object |  |
| `dateOfBirth` | date |  |
| `dispositionStatusId` | object |  |
| `email` | string |  |
| `firstName` | string |  |
| `id` | number |  |
| `inboundCallCount` | number |  |
| `inboundSmsCount` | number |  |
| `initialCampaignId` | object |  |
| `intakeSource` | string |  |
| `integrationData` | object |  |
| `isBlocked` | boolean |  |
| `isDnc` | boolean |  |
| `lastEngagementAt` | date |  |
| `lastEngagementText` | string |  |
| `lastName` | string |  |
| `leadSource` | string |  |
| `leadSourceId` | object |  |
| `lrnType` | number |  |
| `name` | string |  |
| `nbCommunications` | number |  |
| `notes` | string |  |
| `outboundCallCount` | number |  |
| `outboundSmsCount` | number |  |
| `phoneNumber` | string |  |
| `sequenceId` | object |  |
| `tags` | array |  |
| `textAuthorized` | number |  |
| `textAuthorizedAt` | date |  |
| `timezone` | string |  |
| `unreadCount` | number |  |
| `unreadMissedCallCount` | number |  |
| `unreadVoicemailCount` | number |  |
| `userId` | object |  |
| `uuidV4` | string |  |
| `website` | object |  |
| `workflowId` | object |  |

## Native endpoint

Through the native Aloware API, this operation is `GET /api/v1/webhook/contact/phone-number` (base URL `https://app.aloware.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/lookup-contact-by-phone-number.md) for the provider-specific parameters and requirements.

