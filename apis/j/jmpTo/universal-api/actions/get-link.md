# JmpTo: Get Link

Retrieves a link from JmpTo.

```
POST https://connect.mindcloud.co/v2/universal/apps/jmpTo/actions/get-link/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a JmpTo `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/jmpTo/actions/get-link/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/jmpTo/actions/get-link/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | number | yes | Link ID to retrieve. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "alias": "string",
      "date": "string",
      "description": "string",
      "device": "string",
      "expiry": "string",
      "id": 1,
      "location": "string",
      "longurl": "https://example.com",
      "shorturl": "https://example.com",
      "title": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `alias` | string | Custom short-link alias. |
| `date` | string | Link creation date/time. |
| `description` | string | Resolved page description. |
| `device` | string | Link device-targeting value when set. |
| `expiry` | string | Link expiration value when set. |
| `id` | number | Link ID. |
| `location` | string | Link geo-targeting value when set. |
| `longurl` | string | Destination URL. |
| `shorturl` | string | Shortened URL. |
| `title` | string | Resolved page title. |

## Native endpoint

Through the native JmpTo API, this operation is `GET /url/:id` (base URL `https://jmpto.net/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-link.md) for the provider-specific parameters and requirements.

