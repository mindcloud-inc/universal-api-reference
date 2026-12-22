# Astra: Get Database

Retrieves one Astra database by ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/astra/actions/get-database/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Astra `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/astra/actions/get-database/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/astra/actions/get-database/run', {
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
| `databaseId` | string | yes | The Astra database ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "creationTime": "2026-05-07T12:00:00.000Z",
      "id": "string",
      "info": {},
      "metrics": {},
      "observedStatus": "string",
      "orgId": "string",
      "ownerId": "string",
      "status": "string",
      "terminationTime": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `creationTime` | date | When the database was created. |
| `id` | string | The Astra database ID. |
| `info` | object | Database metadata including name, region, tier, keyspaces, and datacenters. |
| `metrics` | object | Usage and error counters for the database. |
| `observedStatus` | string | The observed database lifecycle status. |
| `orgId` | string | The owning organization ID. |
| `ownerId` | string | The owning principal ID. |
| `status` | string | The database lifecycle status. |
| `terminationTime` | date | When the database is scheduled for termination. |

## Native endpoint

Through the native Astra API, this operation is `GET /v2/databases/:databaseId` (base URL `https://api.astra.datastax.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-database.md) for the provider-specific parameters and requirements.

