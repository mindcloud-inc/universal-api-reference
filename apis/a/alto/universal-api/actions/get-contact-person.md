# Alto: Get Contact Person

Retrieves a contact person from Alto by contact and person ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/alto/actions/get-contact-person/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Alto `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/alto/actions/get-contact-person/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "contactId": "string",
    "personId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/alto/actions/get-contact-person/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "contactId": "string",
      "personId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `contactId` | string | yes | Unique Alto contact identifier. |
| `personId` | string | yes | Unique Alto person identifier within the contact. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "emailAddresses": [
        {}
      ],
      "forename": "Ava Chen",
      "id": "string",
      "isContactArchived": true,
      "phoneNumbers": [
        {}
      ],
      "surname": "Ava Chen",
      "title": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `emailAddresses` | array<object> |  |
| `forename` | string |  |
| `id` | string |  |
| `isContactArchived` | boolean |  |
| `phoneNumbers` | array<object> |  |
| `surname` | string |  |
| `title` | string |  |

## Native endpoint

Through the native Alto API, this operation is `GET /contacts/:contactId/persons/:personId` (base URL `https://api.alto.zoopladev.co.uk`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-contact-person.md) for the provider-specific parameters and requirements.

