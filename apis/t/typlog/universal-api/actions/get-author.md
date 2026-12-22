# Typlog: Get Author

Retrieves a Typlog author by ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/typlog/actions/get-author/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Typlog `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/typlog/actions/get-author/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "1",
    "siteId": "4863"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/typlog/actions/get-author/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "1",
      "siteId": "4863"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | number | yes | ID of the author. Example: `1`. |
| `siteId` | number | yes | Typlog site ID used to set the X-Site-Id header. Example: `4863`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "avatar": "string",
      "bio": "string",
      "cover": {},
      "createdAt": "2026-05-07T12:00:00.000Z",
      "id": 1,
      "meta": {},
      "name": "Ava Chen",
      "username": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `avatar` | string |  |
| `bio` | string |  |
| `cover` | object |  |
| `createdAt` | date |  |
| `id` | number |  |
| `meta` | object |  |
| `name` | string |  |
| `username` | string |  |

## Native endpoint

Through the native Typlog API, this operation is `GET /authors/[:id]` (base URL `https://api.typlog.com/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-author.md) for the provider-specific parameters and requirements.

