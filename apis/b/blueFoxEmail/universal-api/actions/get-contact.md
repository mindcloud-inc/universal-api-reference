# BlueFox Email: Get Contact

Retrieves a contact from BlueFox Email.

```
POST https://connect.mindcloud.co/v2/universal/apps/blueFoxEmail/actions/get-contact/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a BlueFox Email `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/blueFoxEmail/actions/get-contact/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "projectId": "string",
    "contactEmailAddress": "ava@example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/blueFoxEmail/actions/get-contact/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "projectId": "string",
      "contactEmailAddress": "ava@example.com"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `projectId` | string | yes | BlueFox project ID. |
| `contactEmailAddress` | string | yes | Email address of the contact to retrieve. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "accountId": "string",
      "createdAt": "2026-05-07T12:00:00.000Z",
      "email": "ava@example.com",
      "Id": "string",
      "Lists": [
        "string"
      ],
      "projectId": "string",
      "tags": [
        "string"
      ],
      "updatedAt": "2026-05-07T12:00:00.000Z",
      "V": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `accountId` | string | BlueFox account ID. |
| `createdAt` | date | When the contact was created. |
| `email` | string | Contact email address. |
| `Id` | string | BlueFox contact ID. |
| `Lists` | array<string> | Subscriber lists the contact belongs to. |
| `projectId` | string | BlueFox project ID. |
| `tags` | array<string> | Tags assigned to the contact. |
| `updatedAt` | date | When the contact was last updated. |
| `V` | number | BlueFox internal version number. |

## Native endpoint

Through the native BlueFox Email API, this operation is `GET /v1/contacts/:projectId/:contactEmailAddress` (base URL `https://api.bluefox.email`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-contact.md) for the provider-specific parameters and requirements.

