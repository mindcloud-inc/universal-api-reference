# Simplicate: Get Person



```
POST https://connect.mindcloud.co/v2/universal/apps/simplicate/actions/get-person/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Simplicate `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/simplicate/actions/get-person/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/simplicate/actions/get-person/run', {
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
| `id` | string | yes | The person's id |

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
        "type": "string"
      },
      "avatar": {
        "color": "string",
        "initials": "string"
      },
      "createdAt": "string",
      "email": "ava@example.com",
      "familyName": "Ava Chen",
      "firstName": "Ava",
      "fullName": "Ava Chen",
      "gender": "string",
      "genderId": "string",
      "id": "string",
      "isActive": true,
      "mailingListEmail": "ava@example.com",
      "note": "string",
      "relationType": {
        "color": "string",
        "id": "string",
        "label": "string"
      },
      "simplicateUrl": "https://example.com",
      "timelineEmailAddress": "ava@example.com",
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
| `address.type` | string |  |
| `avatar.color` | string |  |
| `avatar.initials` | string |  |
| `createdAt` | string |  |
| `email` | string |  |
| `familyName` | string |  |
| `firstName` | string |  |
| `fullName` | string |  |
| `gender` | string |  |
| `genderId` | string |  |
| `id` | string |  |
| `isActive` | boolean |  |
| `mailingListEmail` | string |  |
| `note` | string |  |
| `relationType.color` | string |  |
| `relationType.id` | string |  |
| `relationType.label` | string |  |
| `simplicateUrl` | string |  |
| `timelineEmailAddress` | string |  |
| `updatedAt` | string |  |
| `useCustomSalutation` | boolean |  |

## Native endpoint

Through the native Simplicate API, this operation is `GET /crm/person/:id` (base URL `https://{{credentials.subdomain}}/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-person.md) for the provider-specific parameters and requirements.

