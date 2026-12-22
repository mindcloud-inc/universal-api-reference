# Contacts+: Upload Contact Photo

Uploads a photo for an existing Contacts+ contact.

```
POST https://connect.mindcloud.co/v2/universal/apps/contacts/actions/upload-contact-photo/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Contacts+ `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/contacts/actions/upload-contact-photo/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "contact": {},
    "photoFile": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/contacts/actions/upload-contact-photo/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "contact": {},
      "photoFile": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `contact` | object | yes | The contact object identifying which contact photo to upload. |
| `photoFile` | file | yes | The image file to upload as the contact photo. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `teamId` | string | no | Upload the photo to a team contact instead of personal contacts. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "contact": {
        "contactData": {
          "name": {
            "familyName": "Ava Chen",
            "givenName": "Ava Chen"
          },
          "photos": [
            {
              "type": "string",
              "value": "https://example.com"
            }
          ]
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
| `contact.contactData.name.familyName` | string |  |
| `contact.contactData.name.givenName` | string |  |
| `contact.contactData.photos[].type` | string |  |
| `contact.contactData.photos[].value` | string |  |
| `contact.contactId` | string |  |
| `contact.created` | date |  |
| `contact.etag` | string |  |
| `contact.updated` | date |  |

## Native endpoint

Through the native Contacts+ API, this operation is `POST /api/v1/contacts.uploadPhoto` (base URL `https://api.contactsplus.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/upload-contact-photo.md) for the provider-specific parameters and requirements.

