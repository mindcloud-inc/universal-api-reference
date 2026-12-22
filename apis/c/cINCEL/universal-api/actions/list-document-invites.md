# CINCEL: List Document Invites



```
POST https://connect.mindcloud.co/v2/universal/apps/cINCEL/actions/list-document-invites/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a CINCEL `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cINCEL/actions/list-document-invites/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "team": "string",
    "folder": "string",
    "document": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cINCEL/actions/list-document-invites/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "team": "string",
      "folder": "string",
      "document": "string"
    },
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `team` | string | yes | Team UUID from the path. |
| `folder` | string | yes | Folder UUID from the path. |
| `document` | string | yes | Document UUID from the path. |
| `includeDeleted` | boolean | no | Include deleted invites. |
| `nameLike` | string | no | Filter invites by name substring. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createdAt": "2026-05-07T12:00:00.000Z",
      "deletedAt": "2026-05-07T12:00:00.000Z",
      "document": "string",
      "email": "ava@example.com",
      "expectedRfc": "string",
      "identityVerification": true,
      "identityVerificationAttemptsLimit": 1,
      "name": "Ava Chen",
      "reminderFrequency": 1,
      "rfcValidated": true,
      "rfcValidation": true,
      "sentAt": "2026-05-07T12:00:00.000Z",
      "signatureAllowedTypes": "string",
      "signatureCoordinates": [
        {}
      ],
      "signatureNotifyCreator": true,
      "signatureType": "string",
      "stage": 1,
      "status": "string",
      "type": "string",
      "updatedAt": "2026-05-07T12:00:00.000Z",
      "userCoordinates": true,
      "uuid": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdAt` | date | Invite creation timestamp. |
| `deletedAt` | date | Invite deletion timestamp when present. |
| `document` | string | Document UUID. |
| `email` | string | Invitee email address. |
| `expectedRfc` | string | Expected RFC when configured. |
| `identityVerification` | boolean | Whether identity verification is required. |
| `identityVerificationAttemptsLimit` | number | Maximum identity verification attempts when configured. |
| `name` | string | Invitee name. |
| `reminderFrequency` | number | Reminder frequency when configured. |
| `rfcValidated` | boolean | Whether RFC has been validated. |
| `rfcValidation` | boolean | Whether RFC validation is required. |
| `sentAt` | date | Invite sent timestamp when present. |
| `signatureAllowedTypes` | string | Allowed signature types. |
| `signatureCoordinates` | array<object> | Explicit signature coordinates when configured. |
| `signatureNotifyCreator` | boolean | Whether creator is notified on signature. |
| `signatureType` | string | Selected signature type when present. |
| `stage` | number | Invite stage. |
| `status` | string | Invite status. |
| `type` | string | Invite role. |
| `updatedAt` | date | Invite update timestamp. |
| `userCoordinates` | boolean | Whether geolocation is required. |
| `uuid` | string | Invite UUID. |

## Native endpoint

Through the native CINCEL API, this operation is `GET /teams/:team/folders/:folder/documents/:document/invites` (base URL `https://api.cincel.digital/v3`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-document-invites.md) for the provider-specific parameters and requirements.

