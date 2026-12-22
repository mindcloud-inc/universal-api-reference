# Contacts+: Update Contact

Updates an existing contact in Contacts+.

```
POST https://connect.mindcloud.co/v2/universal/apps/contacts/actions/update-contact/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Contacts+ `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/contacts/actions/update-contact/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "contact": {}
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/contacts/actions/update-contact/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "contact": {}
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `contact` | object | yes | The contact object to update, including contactId and etag. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `resolveConflicts` | boolean | no | Resolve server conflicts during update. |
| `teamId` | string | no | Update the contact in this team instead of personal contacts. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "contact": {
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
          }
        },
        "contactId": "string",
        "created": "2026-05-07T12:00:00.000Z",
        "etag": "string",
        "updated": "2026-05-07T12:00:00.000Z"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `contact.contactData.emails[].type` | string |  |
| `contact.contactData.emails[].value` | string |  |
| `contact.contactData.name.familyName` | string |  |
| `contact.contactData.name.givenName` | string |  |
| `contact.contactId` | string |  |
| `contact.created` | date |  |
| `contact.etag` | string |  |
| `contact.updated` | date |  |

## Native endpoint

Through the native Contacts+ API, this operation is `POST /api/v1/contacts.update` (base URL `https://api.contactsplus.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-contact.md) for the provider-specific parameters and requirements.

