# Simplicate: List Persons



```
POST https://connect.mindcloud.co/v2/universal/apps/simplicate/actions/list-persons/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Simplicate `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/simplicate/actions/list-persons/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/simplicate/actions/list-persons/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "address": {
        "country": "string",
        "countryCode": "string",
        "countryId": "string",
        "id": "string",
        "line1": "string",
        "locality": "string",
        "postalCode": "string",
        "type": "string"
      },
      "avatar": {
        "color": "string",
        "initials": "string"
      },
      "createdAt": "string",
      "dateOfBirth": "string",
      "email": "ava@example.com",
      "facebookUrl": "https://example.com",
      "familyName": "Ava Chen",
      "familyNamePrefix": "Ava Chen",
      "firstName": "Ava",
      "fullName": "Ava Chen",
      "gender": "string",
      "genderId": "string",
      "id": "string",
      "initials": "string",
      "isActive": true,
      "linkedinUrl": "https://example.com",
      "mailingListEmail": "ava@example.com",
      "phone": "string",
      "relationType": {
        "color": "string",
        "id": "string",
        "label": "string"
      },
      "simplicateUrl": "https://example.com",
      "timelineEmailAddress": "ava@example.com",
      "twitterUrl": "https://example.com",
      "updatedAt": "string",
      "useCustomSalutation": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `address.country` | string |  |
| `address.countryCode` | string |  |
| `address.countryId` | string |  |
| `address.id` | string |  |
| `address.line1` | string |  |
| `address.locality` | string |  |
| `address.postalCode` | string |  |
| `address.type` | string |  |
| `avatar.color` | string |  |
| `avatar.initials` | string |  |
| `createdAt` | string |  |
| `dateOfBirth` | string |  |
| `email` | string |  |
| `facebookUrl` | string |  |
| `familyName` | string |  |
| `familyNamePrefix` | string |  |
| `firstName` | string |  |
| `fullName` | string |  |
| `gender` | string |  |
| `genderId` | string |  |
| `id` | string |  |
| `initials` | string |  |
| `isActive` | boolean |  |
| `linkedinUrl` | string |  |
| `mailingListEmail` | string |  |
| `phone` | string |  |
| `relationType.color` | string |  |
| `relationType.id` | string |  |
| `relationType.label` | string |  |
| `simplicateUrl` | string |  |
| `timelineEmailAddress` | string |  |
| `twitterUrl` | string |  |
| `updatedAt` | string |  |
| `useCustomSalutation` | boolean |  |

## Native endpoint

Through the native Simplicate API, this operation is `GET /crm/person` (base URL `https://{{credentials.subdomain}}/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-persons.md) for the provider-specific parameters and requirements.

