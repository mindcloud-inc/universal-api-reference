# Streamtime: List Company Contacts



```
POST https://connect.mindcloud.co/v2/universal/apps/streamtime/actions/list-company-contacts/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Streamtime `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/streamtime/actions/list-company-contacts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "companyId": "711949"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/streamtime/actions/list-company-contacts/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "companyId": "711949"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `companyId` | number | yes | Company ID Example: `711949`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "active": true,
      "companyId": 1,
      "contactStatus": {},
      "email": "ava@example.com",
      "firstName": "Ava",
      "id": 1,
      "lastName": "Chen",
      "notes": "string",
      "phoneNumber": "string",
      "position": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `active` | boolean | Is contact active |
| `companyId` | number | Company ID |
| `contactStatus` | object | Contact status |
| `email` | string | Email address |
| `firstName` | string | First name |
| `id` | number | Contact ID |
| `lastName` | string | Last name |
| `notes` | string | Notes |
| `phoneNumber` | string | Phone number |
| `position` | string | Position |

## Native endpoint

Through the native Streamtime API, this operation is `GET /companies/:company_id/contacts` (base URL `https://api.streamtime.net/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-company-contacts.md) for the provider-specific parameters and requirements.

