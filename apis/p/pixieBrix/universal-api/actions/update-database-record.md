# PixieBrix: Update Database Record

Updates a database record in PixieBrix, creating it if needed.

```
POST https://connect.mindcloud.co/v2/universal/apps/pixieBrix/actions/update-database-record/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PixieBrix `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pixieBrix/actions/update-database-record/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "data": {},
    "databasePk": "string",
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pixieBrix/actions/update-database-record/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "data": {},
      "databasePk": "string",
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
| `data` | object | yes | Updated record data object. |
| `databasePk` | string | yes | PixieBrix database identifier. |
| `id` | string | yes | Record id/key to update. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `mergeStrategy` | string | no | How PixieBrix should merge record data. Defaults to replace. One of: `0`, `1`, `2`, `3`. Default: `replace`. |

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

Through the native PixieBrix API, this operation is `PUT /api/databases/:database_pk/records/` (base URL `https://app.pixiebrix.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-database-record.md) for the provider-specific parameters and requirements.

