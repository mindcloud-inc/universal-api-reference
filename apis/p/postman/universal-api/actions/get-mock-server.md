# Postman: Get Mock Server

Retrieves details for a mock server from Postman.

```
POST https://connect.mindcloud.co/v2/universal/apps/postman/actions/get-mock-server/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Postman `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/postman/actions/get-mock-server/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "mockId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/postman/actions/get-mock-server/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "mockId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `mockId` | string | yes | The mock server's ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "mock": {
        "createdAt": "2026-05-07T12:00:00.000Z",
        "id": "string",
        "isPublic": true,
        "mockUrl": "https://example.com",
        "name": "Ava Chen",
        "uid": "string",
        "updatedAt": "2026-05-07T12:00:00.000Z"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `mock.createdAt` | date |  |
| `mock.id` | string |  |
| `mock.isPublic` | boolean |  |
| `mock.mockUrl` | string |  |
| `mock.name` | string |  |
| `mock.uid` | string |  |
| `mock.updatedAt` | date |  |

## Native endpoint

Through the native Postman API, this operation is `GET /mocks/:mockId` (base URL `https://api.getpostman.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-mock-server.md) for the provider-specific parameters and requirements.

