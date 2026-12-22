# Prisma Postgres: Rotate Connection Credentials

Rotates credentials for a Prisma Postgres connection.

```
POST https://connect.mindcloud.co/v2/universal/apps/prismaPostgres/actions/rotate-connection-credentials/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Prisma Postgres `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/prismaPostgres/actions/rotate-connection-credentials/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/prismaPostgres/actions/rotate-connection-credentials/run', {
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
| `id` | string | yes | Connection identifier to rotate. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "connectionString": "string",
      "createdAt": "2026-05-07T12:00:00.000Z",
      "database": {},
      "directConnection": {},
      "endpoints": [
        {}
      ],
      "host": "string",
      "id": "string",
      "kind": "string",
      "name": "Ava Chen",
      "pass": "string",
      "type": "string",
      "url": "https://example.com",
      "user": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `connectionString` | string |  |
| `createdAt` | date |  |
| `database` | object |  |
| `directConnection` | object |  |
| `endpoints` | array<object> |  |
| `host` | string |  |
| `id` | string |  |
| `kind` | string |  |
| `name` | string |  |
| `pass` | string |  |
| `type` | string |  |
| `url` | string |  |
| `user` | string |  |

## Native endpoint

Through the native Prisma Postgres API, this operation is `POST /connections/{id}/rotate` (base URL `https://api.prisma.io/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/rotate-connection-credentials.md) for the provider-specific parameters and requirements.

