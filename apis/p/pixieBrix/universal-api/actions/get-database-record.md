# PixieBrix: Get Database Record

Retrieves a record from a PixieBrix database.

```
POST https://connect.mindcloud.co/v2/universal/apps/pixieBrix/actions/get-database-record/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PixieBrix `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pixieBrix/actions/get-database-record/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "databasePk": "string",
    "key": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pixieBrix/actions/get-database-record/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "databasePk": "string",
      "key": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `databasePk` | string | yes | PixieBrix database identifier. |
| `key` | string | yes | PixieBrix database record key. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "created_at": "2026-05-07T12:00:00.000Z",
      "data": {},
      "id": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `created_at` | date |  |
| `data` | object |  |
| `id` | string |  |

## Native endpoint

Through the native PixieBrix API, this operation is `GET /api/databases/:database_pk/records/:key/` (base URL `https://app.pixiebrix.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-database-record.md) for the provider-specific parameters and requirements.

