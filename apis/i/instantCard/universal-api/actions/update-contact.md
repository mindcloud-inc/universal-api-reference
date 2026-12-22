# InstantCard: Update Contact

Updates an existing contact in InstantCard.

```
POST https://connect.mindcloud.co/v2/universal/apps/instantCard/actions/update-contact/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a InstantCard `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/instantCard/actions/update-contact/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": 1,
    "organizationId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/instantCard/actions/update-contact/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": 1,
      "organizationId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `altEmail` | string | no | Alternate email. |
| `altPhoneNumber` | string | no | Alternate phone number. |
| `email` | string | no | Contact email. |
| `fullName` | string | no | Contact full name. |
| `id` | number | yes | Contact ID from InstantCard. |
| `organizationId` | number | yes | Organization ID from InstantCard. |
| `phoneNumber` | string | no | Phone number. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "addresses": [
        {}
      ],
      "alt_email": "ava@example.com",
      "alt_phone_number": "string",
      "email": "ava@example.com",
      "full_name": "Ava Chen",
      "id": 1,
      "organization_id": 1,
      "phone_number": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `addresses` | array<object> | Related addresses. |
| `alt_email` | string | Alternate email address. |
| `alt_phone_number` | string | Alternate phone number. |
| `email` | string | Primary email address. |
| `full_name` | string | Contact full name. |
| `id` | number | Contact ID. |
| `organization_id` | number | Organization ID. |
| `phone_number` | string | Primary phone number. |

## Native endpoint

Through the native InstantCard API, this operation is `PATCH /api/v2/organizations/:organizationId/contacts/:id` (base URL `https://core.instantcard.net`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-contact.md) for the provider-specific parameters and requirements.

