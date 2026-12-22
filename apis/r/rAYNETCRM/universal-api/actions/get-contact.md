# RAYNET CRM: Get Contact



```
POST https://connect.mindcloud.co/v2/universal/apps/rAYNETCRM/actions/get-contact/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a RAYNET CRM `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rAYNETCRM/actions/get-contact/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "personId": "12345"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rAYNETCRM/actions/get-contact/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "personId": "12345"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `personId` | number | yes | The Raynet contact identifier from the /person/{personId}/ path. Example: `12345`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "activeUserAccount": true,
      "contactInfo": {
        "email": "ava@example.com",
        "email2": "ava@example.com",
        "tel1": "string"
      },
      "firstName": "Ava",
      "id": 1,
      "keyman": true,
      "lastName": "Chen",
      "owner": {
        "fullName": "Ava Chen"
      },
      "primaryRelationship": {
        "company": {
          "id": 1,
          "name": "Ava Chen"
        },
        "type": "string"
      },
      "privateAddress": {
        "country": "string",
        "countryCode": "string"
      },
      "rowInfo": {
        "createdAt": "2026-05-07T12:00:00.000Z"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `activeUserAccount` | boolean | Whether the contact has an active user account. |
| `contactInfo.email` | string | Primary email address. |
| `contactInfo.email2` | string | Secondary email address. |
| `contactInfo.tel1` | string | Primary phone number. |
| `firstName` | string | Contact first name. |
| `id` | number | Raynet contact identifier. |
| `keyman` | boolean | Whether the contact is marked as keyman. |
| `lastName` | string | Contact last name. |
| `owner.fullName` | string | Assigned owner full name. |
| `primaryRelationship.company.id` | number | Primary company identifier. |
| `primaryRelationship.company.name` | string | Primary company name. |
| `primaryRelationship.type` | string | Primary relationship type. |
| `privateAddress.country` | string | Private address country. |
| `privateAddress.countryCode` | string | Private address country code. |
| `rowInfo.createdAt` | date | Record creation timestamp. |

## Native endpoint

Through the native RAYNET CRM API, this operation is `GET person/:personId/` (base URL `https://app.raynetcrm.com/api/v2/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-contact.md) for the provider-specific parameters and requirements.

