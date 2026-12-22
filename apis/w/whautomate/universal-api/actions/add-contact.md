# Whautomate: Add Contact

Creates a new contact in Whautomate.

```
POST https://connect.mindcloud.co/v2/universal/apps/whautomate/actions/add-contact/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Whautomate `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/whautomate/actions/add-contact/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "location": {},
    "name": "Ava Chen",
    "phoneNumber": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/whautomate/actions/add-contact/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "location": {},
      "name": "Ava Chen",
      "phoneNumber": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `customFields` | object | no |  |
| `location` | object | yes |  |
| `name` | string | yes |  |
| `notes` | string | no |  |
| `phoneNumber` | string | yes |  |
| `tags[]` | array<string> | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "channel": "string",
      "createdAt": "2026-05-07T12:00:00.000Z",
      "customFields": {},
      "id": "string",
      "lastActivity": "2026-05-07T12:00:00.000Z",
      "location": {},
      "name": "Ava Chen",
      "notes": "string",
      "phoneNumber": "string",
      "tags": [
        "string"
      ],
      "updatedAt": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `channel` | string |  |
| `createdAt` | date |  |
| `customFields` | object |  |
| `id` | string |  |
| `lastActivity` | date |  |
| `location` | object |  |
| `name` | string |  |
| `notes` | string |  |
| `phoneNumber` | string |  |
| `tags` | array<string> |  |
| `updatedAt` | date |  |

## Native endpoint

Through the native Whautomate API, this operation is `POST /v1/contacts` (base URL `https://api.whautomate.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/add-contact.md) for the provider-specific parameters and requirements.

