# Dromo: Update Import Schema

Updates an existing import schema in Dromo.

```
POST https://connect.mindcloud.co/v2/universal/apps/dromo/actions/update-import-schema/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Dromo `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dromo/actions/update-import-schema/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string",
    "name": "Ava Chen",
    "fields[]": [
      {}
    ],
    "settings": {}
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dromo/actions/update-import-schema/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string",
      "name": "Ava Chen",
      "fields[]": [{}],
      "settings": {}
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | Path parameter id. |
| `name` | string | yes | Request body field name. |
| `fields[]` | array<object> | yes | Request body field fields. |
| `settings` | object | yes | Request body field settings. |
| `hooks` | object | no | Request body field hooks. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Dromo API returns.

## Native endpoint

Through the native Dromo API, this operation is `PUT /schemas/:id/` (base URL `https://app.dromo.io/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-import-schema.md) for the provider-specific parameters and requirements.

