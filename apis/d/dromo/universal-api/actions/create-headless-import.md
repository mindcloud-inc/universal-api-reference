# Dromo: Create Headless Import

Creates a new headless import in Dromo.

```
POST https://connect.mindcloud.co/v2/universal/apps/dromo/actions/create-headless-import/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Dromo `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dromo/actions/create-headless-import/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dromo/actions/create-headless-import/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `schema_id` | string | no | Request body field schema_id. |
| `original_filename` | string | no | Request body field original_filename. |
| `initial_data[]` | array<string> | no | Request body field initial_data. |
| `import_metadata` | object | no | Request body field import_metadata. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Dromo API returns.

## Native endpoint

Through the native Dromo API, this operation is `POST /headless/imports/` (base URL `https://app.dromo.io/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-headless-import.md) for the provider-specific parameters and requirements.

