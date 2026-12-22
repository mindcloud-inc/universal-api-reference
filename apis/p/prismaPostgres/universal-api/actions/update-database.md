# Prisma Postgres: Update Database

Updates an existing database in Prisma Postgres.

```
POST https://connect.mindcloud.co/v2/universal/apps/prismaPostgres/actions/update-database/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Prisma Postgres `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/prismaPostgres/actions/update-database/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "databaseId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/prismaPostgres/actions/update-database/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "databaseId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `databaseId` | string | yes | Database identifier to update. |
| `name` | string | no | New display name for the database. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "connections": [
        {}
      ],
      "createdAt": "2026-05-07T12:00:00.000Z",
      "defaultConnectionId": "string",
      "id": "string",
      "isDefault": true,
      "name": "Ava Chen",
      "project": {},
      "region": {},
      "source": {},
      "status": "string",
      "type": "string",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `connections` | array<object> |  |
| `createdAt` | date |  |
| `defaultConnectionId` | string |  |
| `id` | string |  |
| `isDefault` | boolean |  |
| `name` | string |  |
| `project` | object |  |
| `region` | object |  |
| `source` | object |  |
| `status` | string |  |
| `type` | string |  |
| `url` | string |  |

## Native endpoint

Through the native Prisma Postgres API, this operation is `PATCH /databases/{databaseId}` (base URL `https://api.prisma.io/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-database.md) for the provider-specific parameters and requirements.

