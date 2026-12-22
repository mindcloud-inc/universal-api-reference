# Engage: Update List

Updates an existing list in Engage.

```
POST https://connect.mindcloud.co/v2/universal/apps/engage/actions/update-list/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Engage `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/engage/actions/update-list/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/engage/actions/update-list/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | The Engage list ID. |
| `title` | string | no | List title. |
| `description` | string | no | List description. |
| `redirectUrl` | string | no | URL to redirect users to after subscription. |
| `doubleOptin` | boolean | no | Whether subscribers should confirm their subscription by email. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "broadcastCount": 1,
      "createdAt": "2026-05-07T12:00:00.000Z",
      "description": "string",
      "doubleOptin": true,
      "id": "string",
      "redirectUrl": "https://example.com",
      "subscriberCount": 1,
      "title": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `broadcastCount` | number |  |
| `createdAt` | date |  |
| `description` | string |  |
| `doubleOptin` | boolean |  |
| `id` | string |  |
| `redirectUrl` | string |  |
| `subscriberCount` | number |  |
| `title` | string |  |

## Native endpoint

Through the native Engage API, this operation is `PUT /lists/:id` (base URL `https://api.engage.so/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-list.md) for the provider-specific parameters and requirements.

