# edatalia Sign Online: Get Envelope Details

Retrieves envelope details from edatalia Sign Online.

```
POST https://connect.mindcloud.co/v2/universal/apps/edataliaSignOnline/actions/get-envelope-details/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a edatalia Sign Online `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/edataliaSignOnline/actions/get-envelope-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "documentSetId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/edataliaSignOnline/actions/get-envelope-details/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "documentSetId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `documentSetId` | string | yes | Identifier of the envelope to retrieve. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "creationDate": "2026-05-07T12:00:00.000Z",
      "documents": [
        {}
      ],
      "documentSetId": "string",
      "documentSetName": "Ava Chen",
      "documentSetReference": "string",
      "downloaded": true,
      "estimatedPurgationDate": "2026-05-07T12:00:00.000Z",
      "expirationDate": "2026-05-07T12:00:00.000Z",
      "expireDays": 1,
      "flowName": "Ava Chen",
      "flowTokenId": "string",
      "listDatesReminderDays": [
        "2026-05-07T12:00:00.000Z"
      ],
      "ltv": true,
      "purgated": true,
      "purgationDate": "2026-05-07T12:00:00.000Z",
      "recipients": [
        {}
      ],
      "reminderDays": 1,
      "senderMail": "string",
      "senderName": "Ava Chen",
      "sendMethod": 1,
      "status": 1,
      "statusTime": "2026-05-07T12:00:00.000Z",
      "teamId": "string",
      "teamName": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `creationDate` | date | Date and time when the envelope was created. |
| `documents` | array<object> | Documents in the envelope, including document id, name, and hash when returned. |
| `documentSetId` | string | Unique identifier of the envelope. |
| `documentSetName` | string | Envelope name. |
| `documentSetReference` | string | Customer or external reference for the envelope. |
| `downloaded` | boolean | Whether the signed documents have been downloaded. |
| `estimatedPurgationDate` | date | Estimated date and time when documents may be purged. |
| `expirationDate` | date | Date and time when the envelope expires. |
| `expireDays` | number | Expiration timeout in days. |
| `flowName` | string | Flow name used to create the envelope, when present. |
| `flowTokenId` | string | Flow token identifier used to create the envelope, when present. |
| `listDatesReminderDays` | array<date> | Specific reminder dates for the envelope. |
| `ltv` | boolean | Whether long-term validation was requested. |
| `purgated` | boolean | Whether the envelope documents have been purged. |
| `purgationDate` | date | Date and time when the envelope documents were purged. |
| `recipients` | array<object> | Recipients in the envelope, including signer identity and action status details when returned. |
| `reminderDays` | number | Reminder interval in days. |
| `senderMail` | string | Email address of the envelope sender. |
| `senderName` | string | Name of the envelope sender. |
| `sendMethod` | number | Send method used for the envelope. |
| `status` | number | Envelope status code. |
| `statusTime` | date | Date and time when the envelope reached its current status. |
| `teamId` | string | Team identifier associated with the envelope. |
| `teamName` | string | Team name associated with the envelope. |

## Native endpoint

Through the native edatalia Sign Online API, this operation is `GET /PSC/v40/DocumentSet/:documentSetId` (base URL `https://restapi.firmar.online`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-envelope-details.md) for the provider-specific parameters and requirements.

