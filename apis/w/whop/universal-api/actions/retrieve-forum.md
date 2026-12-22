# Whop: Retrieve Forum

Retrieves forum details from the Whop platform.

```
POST https://connect.mindcloud.co/v2/universal/apps/whop/actions/retrieve-forum/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Whop `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/whop/actions/retrieve-forum/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/whop/actions/retrieve-forum/run', {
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
| `id` | string | yes | The unique identifier of the forum. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "emailNotificationPreference": "ava@example.com",
      "experience": {
        "id": "string",
        "name": "Ava Chen"
      },
      "id": "string",
      "whoCanComment": "string",
      "whoCanPost": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `emailNotificationPreference` | string |  |
| `experience` | object |  |
| `experience.id` | string |  |
| `experience.name` | string |  |
| `id` | string |  |
| `whoCanComment` | string |  |
| `whoCanPost` | string |  |

## Native endpoint

Through the native Whop API, this operation is `GET /api/v1/forums/:id` (base URL `https://api.whop.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-forum.md) for the provider-specific parameters and requirements.

