# Linkbreakers: Get a Visitor

Retrieves detailed visitor information from Linkbreakers.

```
POST https://connect.mindcloud.co/v2/universal/apps/linkbreakers/actions/get-visitor/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Linkbreakers `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/linkbreakers/actions/get-visitor/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/linkbreakers/actions/get-visitor/run', {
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
| `id` | string | yes | The ID of the visitor to retrieve. |
| `include[]` | array<string> | no | Relationships to include in the visitor response. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "attributes": {},
      "createdAt": "string",
      "devices": [
        {}
      ],
      "email": "ava@example.com",
      "events": [
        {}
      ],
      "firstName": "Ava",
      "id": "string",
      "lastName": "Chen",
      "links": [
        {}
      ],
      "phone": "string",
      "updatedAt": "string",
      "workspaceId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `attributes` | object |  |
| `createdAt` | string |  |
| `devices` | array<object> |  |
| `email` | string |  |
| `events` | array<object> |  |
| `firstName` | string |  |
| `id` | string |  |
| `lastName` | string |  |
| `links` | array<object> |  |
| `phone` | string |  |
| `updatedAt` | string |  |
| `workspaceId` | string |  |

## Native endpoint

Through the native Linkbreakers API, this operation is `GET /v1/visitors/:id` (base URL `https://api.linkbreakers.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-visitor.md) for the provider-specific parameters and requirements.

