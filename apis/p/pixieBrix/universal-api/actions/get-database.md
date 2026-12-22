# PixieBrix: Get Database

Retrieves a database from PixieBrix.

```
POST https://connect.mindcloud.co/v2/universal/apps/pixieBrix/actions/get-database/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PixieBrix `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pixieBrix/actions/get-database/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string",
    "organizationPk": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pixieBrix/actions/get-database/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string",
      "organizationPk": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | PixieBrix database identifier. |
| `organizationPk` | string | yes | PixieBrix organization identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "created_at": "2026-05-07T12:00:00.000Z",
      "enforce_schema": true,
      "id": "string",
      "last_write_at": "2026-05-07T12:00:00.000Z",
      "name": "Ava Chen",
      "num_records": 1,
      "organization_id": "string",
      "owner_field": "string",
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `created_at` | date |  |
| `enforce_schema` | boolean |  |
| `id` | string |  |
| `last_write_at` | date |  |
| `name` | string |  |
| `num_records` | number |  |
| `organization_id` | string |  |
| `owner_field` | string |  |
| `type` | string |  |

## Native endpoint

Through the native PixieBrix API, this operation is `GET /api/organizations/:organization_pk/databases/:id/` (base URL `https://app.pixiebrix.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-database.md) for the provider-specific parameters and requirements.

