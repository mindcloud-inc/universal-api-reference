# Whautomate: Add Client

Creates a new client in Whautomate.

```
POST https://connect.mindcloud.co/v2/universal/apps/whautomate/actions/add-client/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Whautomate `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/whautomate/actions/add-client/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "fullName": "Ava Chen",
    "primaryLocation": {}
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/whautomate/actions/add-client/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "fullName": "Ava Chen",
      "primaryLocation": {}
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `contactType` | string | no |  |
| `countryCode` | string | no |  |
| `email` | string | no |  |
| `fullName` | string | yes |  |
| `phone` | string | no |  |
| `preferredName` | string | no |  |
| `primaryLocation` | object | yes |  |
| `tags[]` | array<string> | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "address": "string",
      "addressType": "string",
      "clientId": "string",
      "company": {},
      "contactType": "string",
      "countryCode": "string",
      "createdAt": "2026-05-07T12:00:00.000Z",
      "email": "ava@example.com",
      "emergencyName": "Ava Chen",
      "emergencyPhone": "string",
      "emergencyRelationType": "string",
      "fullName": "Ava Chen",
      "gender": "string",
      "id": "string",
      "identificationNumber": "string",
      "maritalStatus": "string",
      "notes": "string",
      "phone": "string",
      "preferredLanguage": "string",
      "preferredName": "Ava Chen",
      "primaryLocation": {},
      "referralSource": "string",
      "registrationDate": "2026-05-07T12:00:00.000Z",
      "tags": [
        "string"
      ],
      "taxIdNumber": "string",
      "taxIdType": "string",
      "updatedAt": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `address` | string |  |
| `addressType` | string |  |
| `clientId` | string |  |
| `company` | object |  |
| `contactType` | string |  |
| `countryCode` | string |  |
| `createdAt` | date |  |
| `email` | string |  |
| `emergencyName` | string |  |
| `emergencyPhone` | string |  |
| `emergencyRelationType` | string |  |
| `fullName` | string |  |
| `gender` | string |  |
| `id` | string |  |
| `identificationNumber` | string |  |
| `maritalStatus` | string |  |
| `notes` | string |  |
| `phone` | string |  |
| `preferredLanguage` | string |  |
| `preferredName` | string |  |
| `primaryLocation` | object |  |
| `referralSource` | string |  |
| `registrationDate` | date |  |
| `tags` | array<string> |  |
| `taxIdNumber` | string |  |
| `taxIdType` | string |  |
| `updatedAt` | date |  |

## Native endpoint

Through the native Whautomate API, this operation is `POST /v1/clients` (base URL `https://api.whautomate.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/add-client.md) for the provider-specific parameters and requirements.

