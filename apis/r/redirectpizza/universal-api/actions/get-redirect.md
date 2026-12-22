# redirect.pizza: Get Redirect



```
POST https://connect.mindcloud.co/v2/universal/apps/redirectpizza/actions/get-redirect/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a redirect.pizza `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/redirectpizza/actions/get-redirect/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/redirectpizza/actions/get-redirect/run', {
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
| `id` | number | yes | ID of the redirect. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createdAt": "string",
      "destination": "string",
      "domains": [
        {}
      ],
      "id": 1,
      "keepQueryString": true,
      "notes": "string",
      "redirectType": "string",
      "sources": [
        {}
      ],
      "tags": [
        "string"
      ],
      "tracking": true,
      "updatedAt": "string",
      "uriForwarding": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdAt` | string |  |
| `destination` | string |  |
| `domains` | array<object> |  |
| `id` | number |  |
| `keepQueryString` | boolean |  |
| `notes` | string |  |
| `redirectType` | string |  |
| `sources` | array<object> |  |
| `tags` | array<string> |  |
| `tracking` | boolean |  |
| `updatedAt` | string |  |
| `uriForwarding` | boolean |  |

## Native endpoint

Through the native redirect.pizza API, this operation is `GET /api/v1/redirects/{id}` (base URL `https://redirect.pizza`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-redirect.md) for the provider-specific parameters and requirements.

