# Whop: Retrieve Experience

Retrieves experience details from the Whop platform.

```
POST https://connect.mindcloud.co/v2/universal/apps/whop/actions/retrieve-experience/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Whop `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/whop/actions/retrieve-experience/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/whop/actions/retrieve-experience/run', {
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
| `id` | string | yes | The unique identifier of the experience. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "app": {
        "icon": {
          "url": "https://example.com"
        },
        "id": "string",
        "name": "Ava Chen"
      },
      "company": {
        "id": "string",
        "route": "string",
        "title": "string"
      },
      "createdAt": "2026-05-07T12:00:00.000Z",
      "id": "string",
      "isPublic": true,
      "name": "Ava Chen",
      "order": "string",
      "products": [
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
| `app` | object |  |
| `app.icon` | object |  |
| `app.icon.url` | string |  |
| `app.id` | string |  |
| `app.name` | string |  |
| `company` | object |  |
| `company.id` | string |  |
| `company.route` | string |  |
| `company.title` | string |  |
| `createdAt` | date |  |
| `id` | string |  |
| `isPublic` | boolean |  |
| `name` | string |  |
| `order` | string |  |
| `products` | array |  |

## Native endpoint

Through the native Whop API, this operation is `GET /api/v1/experiences/:id` (base URL `https://api.whop.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-experience.md) for the provider-specific parameters and requirements.

