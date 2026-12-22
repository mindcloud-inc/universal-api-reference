# Twenty: Update Person



```
POST https://connect.mindcloud.co/v2/universal/apps/twenty/actions/update-person/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Twenty `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/twenty/actions/update-person/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/twenty/actions/update-person/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes |  |
| `phones.primaryPhoneNumber` | string | no |  |
| `phones.primaryPhoneCountryCode` | string | no |  |
| `phones.primaryPhoneCallingCode` | string | no |  |
| `phones.additionalPhones[]` | array<string> | no |  |
| `name.firstName` | string | no |  |
| `name.lastName` | string | no |  |
| `emails.primaryEmail` | string | no |  |
| `emails.additionalEmails[]` | array<string> | no |  |
| `city` | string | no |  |
| `xLink.primaryLinkLabel` | string | no |  |
| `xLink.primaryLinkUrl` | string | no |  |
| `xLink.secondaryLinks[]` | array<string> | no |  |
| `jobTitle` | string | no |  |
| `linkedinLink.primaryLinkLabel` | string | no |  |
| `linkedinLink.primaryLinkUrl` | string | no |  |
| `linkedinLink.secondaryLinks[]` | array<string> | no |  |
| `companyId` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "avatarFile": "string",
      "avatarUrl": "https://example.com",
      "city": "string",
      "companyId": "string",
      "createdAt": "2026-05-07T12:00:00.000Z",
      "createdBy": {
        "name": "Ava Chen",
        "source": "string"
      },
      "deletedAt": "string",
      "emails": {
        "additionalEmails": [
          "ava@example.com"
        ],
        "primaryEmail": "ava@example.com"
      },
      "id": "string",
      "jobTitle": "string",
      "linkedinLink": {
        "primaryLinkLabel": "https://example.com",
        "primaryLinkUrl": "https://example.com",
        "secondaryLinks": [
          "https://example.com"
        ]
      },
      "name": {
        "firstName": "Ava",
        "lastName": "Chen"
      },
      "phones": {
        "additionalPhones": [
          "string"
        ],
        "primaryPhoneCallingCode": "string",
        "primaryPhoneCountryCode": "string",
        "primaryPhoneNumber": "string"
      },
      "position": 1,
      "searchVector": "string",
      "updatedAt": "2026-05-07T12:00:00.000Z",
      "updatedBy": {
        "name": "Ava Chen",
        "source": "string"
      },
      "xLink": {
        "primaryLinkLabel": "https://example.com",
        "primaryLinkUrl": "https://example.com",
        "secondaryLinks": [
          "https://example.com"
        ]
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `avatarFile` | string |  |
| `avatarUrl` | string |  |
| `city` | string |  |
| `companyId` | string |  |
| `createdAt` | date |  |
| `createdBy.name` | string |  |
| `createdBy.source` | string |  |
| `deletedAt` | string |  |
| `emails.additionalEmails` | array<string> |  |
| `emails.primaryEmail` | string |  |
| `id` | string |  |
| `jobTitle` | string |  |
| `linkedinLink.primaryLinkLabel` | string |  |
| `linkedinLink.primaryLinkUrl` | string |  |
| `linkedinLink.secondaryLinks` | array<string> |  |
| `name.firstName` | string |  |
| `name.lastName` | string |  |
| `phones.additionalPhones` | array<string> |  |
| `phones.primaryPhoneCallingCode` | string |  |
| `phones.primaryPhoneCountryCode` | string |  |
| `phones.primaryPhoneNumber` | string |  |
| `position` | number |  |
| `searchVector` | string |  |
| `updatedAt` | date |  |
| `updatedBy.name` | string |  |
| `updatedBy.source` | string |  |
| `xLink.primaryLinkLabel` | string |  |
| `xLink.primaryLinkUrl` | string |  |
| `xLink.secondaryLinks` | array<string> |  |

## Native endpoint

Through the native Twenty API, this operation is `PATCH /rest/people/:id` (base URL `https://api.twenty.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-person.md) for the provider-specific parameters and requirements.

