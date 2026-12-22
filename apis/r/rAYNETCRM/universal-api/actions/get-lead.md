# RAYNET CRM: Get Lead



```
POST https://connect.mindcloud.co/v2/universal/apps/rAYNETCRM/actions/get-lead/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a RAYNET CRM `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rAYNETCRM/actions/get-lead/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "leadId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rAYNETCRM/actions/get-lead/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "leadId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `leadId` | string | yes | Raynet lead identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "address": {
        "city": "string",
        "countryCode": "string",
        "countryName": "Ava Chen",
        "street": "string",
        "zipCode": "string"
      },
      "code": "string",
      "companyName": "Ava Chen",
      "contactInfo": {
        "email": "ava@example.com",
        "tel1": "string",
        "www": "string"
      },
      "firstName": "Ava",
      "id": 1,
      "lastName": "Chen",
      "leadDate": "2026-05-07T12:00:00.000Z",
      "leadPerson": true,
      "leadPhase": {
        "code01": "string",
        "id": 1
      },
      "owner": {
        "fullName": "Ava Chen",
        "id": 1
      },
      "priority": "string",
      "rowInfo": {
        "createdAt": "string",
        "createdBy": "string"
      },
      "securityLevel": {
        "name": "Ava Chen"
      },
      "status": "string",
      "topic": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `address.city` | string | Lead city. |
| `address.countryCode` | string | Lead country code. |
| `address.countryName` | string | Lead country name. |
| `address.street` | string | Lead street. |
| `address.zipCode` | string | Lead postal code. |
| `code` | string | Lead code. |
| `companyName` | string | Company name captured directly on the lead. |
| `contactInfo.email` | string | Lead email address. |
| `contactInfo.tel1` | string | Primary lead phone number. |
| `contactInfo.www` | string | Lead website URL. |
| `firstName` | string | Lead first name. |
| `id` | number | Raynet lead identifier. |
| `lastName` | string | Lead last name. |
| `leadDate` | date | Lead creation date. |
| `leadPerson` | boolean | Whether the lead represents a person. |
| `leadPhase.code01` | string | Lead phase label. |
| `leadPhase.id` | number | Lead phase identifier. |
| `owner.fullName` | string | Assigned owner full name. |
| `owner.id` | number | Assigned owner identifier. |
| `priority` | string | Lead priority. |
| `rowInfo.createdAt` | string | Record creation timestamp. |
| `rowInfo.createdBy` | string | Record creator label. |
| `securityLevel.name` | string | Assigned security level name. |
| `status` | string | Lead lifecycle status. |
| `topic` | string | Lead topic or summary. |

## Native endpoint

Through the native RAYNET CRM API, this operation is `GET lead/:leadId/` (base URL `https://app.raynetcrm.com/api/v2/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-lead.md) for the provider-specific parameters and requirements.

