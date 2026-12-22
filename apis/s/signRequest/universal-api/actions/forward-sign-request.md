# SignRequest: Forward SignRequest



```
POST https://connect.mindcloud.co/v2/universal/apps/signRequest/actions/forward-sign-request/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SignRequest `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/signRequest/actions/forward-sign-request/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "uuid": "38525278-876a-4f53-a69c-db39e82c753f",
    "signerEmailToForward": "stage3-signer@example.com",
    "signerEmailToForwardTo": "stage3-forwarded@example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/signRequest/actions/forward-sign-request/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "uuid": "38525278-876a-4f53-a69c-db39e82c753f",
      "signerEmailToForward": "stage3-signer@example.com",
      "signerEmailToForwardTo": "stage3-forwarded@example.com"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `uuid` | string | yes | UUID of the SignRequest to forward Example: `38525278-876a-4f53-a69c-db39e82c753f`. |
| `signerEmailToForward` | string | yes | Email address of the signer that forwards the SignRequest Example: `stage3-signer@example.com`. |
| `signerEmailToForwardTo` | string | yes | Email address of the new signer Example: `stage3-forwarded@example.com`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `forwardedReason` | string | no | Reason why the SignRequest is being forwarded Example: `Out of office this week`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "disableAttachments": true,
      "disableBlockchainProof": true,
      "disableDate": true,
      "disableEmails": true,
      "disableText": true,
      "disableTextSignatures": true,
      "disableUploadSignatures": true,
      "document": "string",
      "forceSignatureColor": "string",
      "fromEmail": "ava@example.com",
      "fromEmailName": "ava@example.com",
      "integration": "string",
      "integrationData": {},
      "isBeingPrepared": true,
      "message": "string",
      "prepareUrl": "https://example.com",
      "redirectUrl": "https://example.com",
      "redirectUrlDeclined": "https://example.com",
      "requiredAttachments": [
        [
          {}
        ]
      ],
      "sendReminders": true,
      "signers": [
        [
          {}
        ]
      ],
      "subject": "string",
      "textMessageVerificationLocked": true,
      "url": "https://example.com",
      "uuid": "string",
      "who": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `disableAttachments` | boolean |  |
| `disableBlockchainProof` | boolean |  |
| `disableDate` | boolean |  |
| `disableEmails` | boolean |  |
| `disableText` | boolean |  |
| `disableTextSignatures` | boolean |  |
| `disableUploadSignatures` | boolean |  |
| `document` | string |  |
| `forceSignatureColor` | string |  |
| `fromEmail` | string |  |
| `fromEmailName` | string |  |
| `integration` | string |  |
| `integrationData` | object |  |
| `isBeingPrepared` | boolean |  |
| `message` | string |  |
| `prepareUrl` | string |  |
| `redirectUrl` | string |  |
| `redirectUrlDeclined` | string |  |
| `requiredAttachments[]` | array<object> |  |
| `sendReminders` | boolean |  |
| `signers[]` | array<object> |  |
| `signers[].afterDocument` | string |  |
| `signers[].approveOnly` | boolean |  |
| `signers[].attachments[]` | array<object> |  |
| `signers[].declined` | boolean |  |
| `signers[].declinedOn` | date |  |
| `signers[].displayName` | string |  |
| `signers[].downloaded` | boolean |  |
| `signers[].email` | string |  |
| `signers[].emailed` | boolean |  |
| `signers[].emailViewed` | boolean |  |
| `signers[].embedUrl` | string |  |
| `signers[].embedUrlUserId` | string |  |
| `signers[].firstName` | string |  |
| `signers[].forceLanguage` | boolean |  |
| `signers[].forwarded` | boolean |  |
| `signers[].forwardedOn` | date |  |
| `signers[].forwardedReason` | string |  |
| `signers[].forwardedToEmail` | string |  |
| `signers[].inPerson` | boolean |  |
| `signers[].inputs[]` | array<object> |  |
| `signers[].integrations[]` | array<object> |  |
| `signers[].language` | string |  |
| `signers[].lastName` | string |  |
| `signers[].message` | string |  |
| `signers[].needsToSign` | boolean |  |
| `signers[].notifyOnly` | boolean |  |
| `signers[].order` | number |  |
| `signers[].redirectUrl` | string |  |
| `signers[].redirectUrlDeclined` | string |  |
| `signers[].signed` | boolean |  |
| `signers[].signedOn` | date |  |
| `signers[].useStampForApproveOnly` | boolean |  |
| `signers[].verifyBankAccount` | string |  |
| `signers[].verifyPhoneNumber` | string |  |
| `signers[].viewed` | boolean |  |
| `subject` | string |  |
| `textMessageVerificationLocked` | boolean |  |
| `url` | string |  |
| `uuid` | string |  |
| `who` | string |  |

## Native endpoint

Through the native SignRequest API, this operation is `POST /signrequests/:uuid/forward_signer/` (base URL `https://signrequest.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/forward-sign-request.md) for the provider-specific parameters and requirements.

