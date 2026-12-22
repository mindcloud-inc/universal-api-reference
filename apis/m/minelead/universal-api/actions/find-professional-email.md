# Minelead: Find Professional Email

Finds a professional email in Minelead by name and domain.

```
POST https://connect.mindcloud.co/v2/universal/apps/minelead/actions/find-professional-email/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Minelead `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/minelead/actions/find-professional-email/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "domain": "string",
    "firstname": "Ava",
    "lastname": "Chen"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/minelead/actions/find-professional-email/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "domain": "string",
      "firstname": "Ava",
      "lastname": "Chen"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `domain` | string | yes | Company domain for the person lookup. |
| `firstname` | string | yes | Person's first name. |
| `lastname` | string | yes | Person's last name. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "domain": "string",
      "email": "ava@example.com",
      "firstname": "Ava",
      "lastname": "Chen",
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `domain` | string |  |
| `email` | string |  |
| `firstname` | string |  |
| `lastname` | string |  |
| `status` | string |  |

## Native endpoint

Through the native Minelead API, this operation is `GET /find` (base URL `https://api.minelead.io/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/find-professional-email.md) for the provider-specific parameters and requirements.

