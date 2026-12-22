# Flexmail: Replace Contact

Replaces an existing contact in Flexmail.

```
POST https://connect.mindcloud.co/v2/universal/apps/flexmail/actions/replace-contact/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Flexmail `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/flexmail/actions/replace-contact/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": 1,
    "email": "ava@example.com",
    "firstName": "Ava",
    "name": "Ava Chen",
    "language": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/flexmail/actions/replace-contact/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": 1,
      "email": "ava@example.com",
      "firstName": "Ava",
      "name": "Ava Chen",
      "language": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | number | yes |  |
| `email` | string | yes |  |
| `firstName` | string | yes |  |
| `name` | string | yes |  |
| `language` | string | yes |  |
| `customFields` | object | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "response": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `response` | string | Placeholder schema for the documented no-content success response. |

## Native endpoint

Through the native Flexmail API, this operation is `PUT /contacts/{id}` (base URL `https://api.flexmail.eu`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/replace-contact.md) for the provider-specific parameters and requirements.

