# Contacts+: List Contacts by ID

Retrieves contacts from Contacts+ by ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/contacts/actions/list-contacts-by-id/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Contacts+ `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/contacts/actions/list-contacts-by-id/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "contactIds[]": [
      "string"
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/contacts/actions/list-contacts-by-id/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "contactIds[]": ["string"]
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `contactIds[]` | array<string> | yes | The contact IDs to retrieve. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `teamId` | string | no | Retrieve contacts from this team instead of personal contacts. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "contactData": {
        "emails": [
          {
            "type": "ava@example.com",
            "value": "ava@example.com"
          }
        ],
        "name": {
          "familyName": "Ava Chen",
          "givenName": "Ava Chen"
        },
        "phoneNumbers": [
          {
            "type": "string",
            "value": "string"
          }
        ],
        "photos": [
          {
            "type": "string",
            "value": "string"
          }
        ]
      },
      "contactId": "string",
      "created": "2026-05-07T12:00:00.000Z",
      "etag": "string",
      "updated": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `contactData.emails[].type` | string |  |
| `contactData.emails[].value` | string |  |
| `contactData.name.familyName` | string |  |
| `contactData.name.givenName` | string |  |
| `contactData.phoneNumbers[].type` | string |  |
| `contactData.phoneNumbers[].value` | string |  |
| `contactData.photos[].type` | string |  |
| `contactData.photos[].value` | string |  |
| `contactId` | string |  |
| `created` | date |  |
| `etag` | string |  |
| `updated` | date |  |

## Native endpoint

Through the native Contacts+ API, this operation is `POST /api/v1/contacts.get` (base URL `https://api.contactsplus.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-contacts-by-id.md) for the provider-specific parameters and requirements.

