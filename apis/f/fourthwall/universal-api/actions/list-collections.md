# Fourthwall: List Collections

Retrieves a paginated list of collections from Fourthwall.

```
POST https://connect.mindcloud.co/v2/universal/apps/fourthwall/actions/list-collections/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Fourthwall `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fourthwall/actions/list-collections/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/fourthwall/actions/list-collections/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `search` | string | no | Search collections by keyword. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "available": true,
      "description": "string",
      "id": "string",
      "name": "Ava Chen",
      "shopId": "string",
      "slug": "string",
      "state": {
        "available": true,
        "type": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `available` | boolean |  |
| `description` | string |  |
| `id` | string |  |
| `name` | string |  |
| `shopId` | string |  |
| `slug` | string |  |
| `state.available` | boolean |  |
| `state.type` | string |  |

## Native endpoint

Through the native Fourthwall API, this operation is `GET /open-api/v1.0/collections` (base URL `https://api.fourthwall.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-collections.md) for the provider-specific parameters and requirements.

