# Zoho Inventory: Get Contact

Retrieves a contact from Zoho Inventory.

```
POST https://connect.mindcloud.co/v2/universal/apps/zohoInventory/actions/get-contact/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Zoho Inventory `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zohoInventory/actions/get-contact/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "contactId": "string",
    "organizationId": "{{credentials.organizationId}}"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zohoInventory/actions/get-contact/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "contactId": "string",
      "organizationId": "{{credentials.organizationId}}"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `contactId` | string | yes | The Zoho Inventory contact_id for the contact. |
| `organizationId` | string | yes | Zoho Inventory organization ID to run this request against. Default: `{{credentials.organizationId}}`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "company_name": "Ava Chen",
      "contact_id": "string",
      "contact_name": "Ava Chen",
      "contact_persons": [
        {}
      ],
      "contact_type": "string",
      "created_time": "string",
      "currency_code": "string",
      "email": "ava@example.com",
      "last_modified_time": "string",
      "notes": "string",
      "phone": "string",
      "primary_contact_id": "string",
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `company_name` | string |  |
| `contact_id` | string |  |
| `contact_name` | string |  |
| `contact_persons` | array<object> |  |
| `contact_type` | string |  |
| `created_time` | string |  |
| `currency_code` | string |  |
| `email` | string |  |
| `last_modified_time` | string |  |
| `notes` | string |  |
| `phone` | string |  |
| `primary_contact_id` | string |  |
| `status` | string |  |

## Native endpoint

Through the native Zoho Inventory API, this operation is `GET /contacts/:contact_id` (base URL `{{credentials.accessTokenRequest.api_domain}}/inventory/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-contact.md) for the provider-specific parameters and requirements.

