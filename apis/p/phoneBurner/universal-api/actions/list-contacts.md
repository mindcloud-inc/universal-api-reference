# PhoneBurner: List Contacts

Retrieves a list of contacts from PhoneBurner.

```
POST https://connect.mindcloud.co/v2/universal/apps/phoneBurner/actions/list-contacts/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PhoneBurner `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/phoneBurner/actions/list-contacts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/phoneBurner/actions/list-contacts/run', {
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
| `email_address` | string | no | Optional email address filter. |
| `page` | string | no | Page number to fetch. |
| `page_size` | string | no | Number of contacts to fetch per page. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "archived": "string",
      "category": {},
      "contactOwnerId": "string",
      "contactUserId": "string",
      "dateAdded": "string",
      "dateUpdated": "string",
      "description": "string",
      "firstName": "Ava",
      "lastName": "Chen",
      "locationName": "Ava Chen",
      "notes": {},
      "ownerId": "string",
      "primaryEmail": {},
      "primaryPhone": {},
      "rawPhone": "string",
      "region": "string",
      "removed": "string",
      "timeZone": "string",
      "totalCalls": "string",
      "trashed": "string",
      "userId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `archived` | string |  |
| `category` | object |  |
| `contactOwnerId` | string |  |
| `contactUserId` | string |  |
| `dateAdded` | string |  |
| `dateUpdated` | string |  |
| `description` | string |  |
| `firstName` | string |  |
| `lastName` | string |  |
| `locationName` | string |  |
| `notes` | object |  |
| `ownerId` | string |  |
| `primaryEmail` | object |  |
| `primaryPhone` | object |  |
| `rawPhone` | string |  |
| `region` | string |  |
| `removed` | string |  |
| `timeZone` | string |  |
| `totalCalls` | string |  |
| `trashed` | string |  |
| `userId` | string |  |

## Native endpoint

Through the native PhoneBurner API, this operation is `GET rest/1/contacts` (base URL `https://www.phoneburner.com/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-contacts.md) for the provider-specific parameters and requirements.

