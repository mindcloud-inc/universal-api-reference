# Whautomate: Search Clients

Finds matching clients in Whautomate.

```
POST https://connect.mindcloud.co/v2/universal/apps/whautomate/actions/search-clients/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Whautomate `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/whautomate/actions/search-clients/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/whautomate/actions/search-clients/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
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
| `endDate` | date | no |  |
| `primaryLocationId` | string | no |  |
| `searchText` | string | no |  |
| `startDate` | date | no |  |
| `tags` | string | no |  |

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

Through the native Whautomate API, this operation is `GET /v1/clients` (base URL `https://api.whautomate.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/search-clients.md) for the provider-specific parameters and requirements.

