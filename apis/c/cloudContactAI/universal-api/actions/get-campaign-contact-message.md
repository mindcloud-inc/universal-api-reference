# CloudContactAI: Get Campaign Contact Message



```
POST https://connect.mindcloud.co/v2/universal/apps/cloudContactAI/actions/get-campaign-contact-message/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a CloudContactAI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cloudContactAI/actions/get-campaign-contact-message/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cloudContactAI/actions/get-campaign-contact-message/run', {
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
| `campaignId` | string | no | The campaign ID. |
| `contactId` | string | no | The contact ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "campaignId": 1,
      "contactFirstName": "Ava",
      "contactLastName": "Chen",
      "createdAt": "2026-05-07T12:00:00.000Z",
      "id": 1,
      "isArchived": true,
      "message": "string",
      "phone": "string",
      "segments": 1,
      "sentAt": "2026-05-07T12:00:00.000Z",
      "status": "string",
      "twilioErrorCode": "string",
      "twilioErrorMessage": "string",
      "updatedAt": "2026-05-07T12:00:00.000Z",
      "userClientId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `campaignId` | number |  |
| `contactFirstName` | string |  |
| `contactLastName` | string |  |
| `createdAt` | date |  |
| `id` | number |  |
| `isArchived` | boolean |  |
| `message` | string |  |
| `phone` | string |  |
| `segments` | number |  |
| `sentAt` | date |  |
| `status` | string |  |
| `twilioErrorCode` | string |  |
| `twilioErrorMessage` | string |  |
| `updatedAt` | date |  |
| `userClientId` | string |  |

## Native endpoint

Through the native CloudContactAI API, this operation is `GET api/v2/messages/campaign/:campaignId/contact/:contactId` (base URL `https://core.cloudcontactai.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-campaign-contact-message.md) for the provider-specific parameters and requirements.

