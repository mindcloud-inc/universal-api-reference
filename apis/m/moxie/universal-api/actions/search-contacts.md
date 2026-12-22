# Moxie: Search Contacts

Finds contacts in Moxie.

```
POST https://connect.mindcloud.co/v2/universal/apps/moxie/actions/search-contacts/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Moxie `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/moxie/actions/search-contacts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/moxie/actions/search-contacts/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `query` | string | no | Optional search string that can match first, last, or email. Example: `Darryl Kelly`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "accountId": 1,
      "clientId": "string",
      "clientPortalUserId": 1,
      "defaultContact": true,
      "email": "ava@example.com",
      "firstName": "Ava",
      "id": "string",
      "importRecordId": "string",
      "invoiceContact": true,
      "lastName": "Chen",
      "mobile": "string",
      "notes": "string",
      "phone": "string",
      "portalAccess": true,
      "role": "string",
      "sampleData": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `accountId` | number |  |
| `clientId` | string |  |
| `clientPortalUserId` | number |  |
| `defaultContact` | boolean |  |
| `email` | string |  |
| `firstName` | string |  |
| `id` | string |  |
| `importRecordId` | string |  |
| `invoiceContact` | boolean |  |
| `lastName` | string |  |
| `mobile` | string |  |
| `notes` | string |  |
| `phone` | string |  |
| `portalAccess` | boolean |  |
| `role` | string |  |
| `sampleData` | boolean |  |

## Native endpoint

Through the native Moxie API, this operation is `GET /action/contacts/search` (base URL `https://pod01.withmoxie.com/api/public`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-contacts.md) for the provider-specific parameters and requirements.

