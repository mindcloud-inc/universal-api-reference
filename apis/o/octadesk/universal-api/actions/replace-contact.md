# Octadesk: Replace Contact

Replaces an existing contact in Octadesk.

```
POST https://connect.mindcloud.co/v2/universal/apps/octadesk/actions/replace-contact/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Octadesk `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/octadesk/actions/replace-contact/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "email": "codex-stage3-replaced@example.com",
    "id": "0ccc5c56-5948-4182-983b-866a05e6efb3",
    "name": "Codex Stage3 Contact Replaced"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/octadesk/actions/replace-contact/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "email": "codex-stage3-replaced@example.com",
      "id": "0ccc5c56-5948-4182-983b-866a05e6efb3",
      "name": "Codex Stage3 Contact Replaced"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `email` | string | yes | Customer email. Example: `codex-stage3-replaced@example.com`. |
| `id` | string | yes | Contact ID from Octadesk. Example: `0ccc5c56-5948-4182-983b-866a05e6efb3`. |
| `name` | string | yes | Customer name. Example: `Codex Stage3 Contact Replaced`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "customFields": [
        "string"
      ],
      "email": "ava@example.com",
      "id": "string",
      "name": "Ava Chen",
      "phoneContacts": [
        "string"
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `customFields` | array |  |
| `email` | string |  |
| `id` | string |  |
| `name` | string |  |
| `phoneContacts` | array |  |

## Native endpoint

Through the native Octadesk API, this operation is `PUT /contacts/:id` (base URL `{{credentials.baseUrl}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/replace-contact.md) for the provider-specific parameters and requirements.

