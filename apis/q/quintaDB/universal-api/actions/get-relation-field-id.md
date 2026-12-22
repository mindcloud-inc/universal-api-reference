# QuintaDB: Get Relation Field ID

Retrieves a relation field ID from QuintaDB.

```
POST https://connect.mindcloud.co/v2/universal/apps/quintaDB/actions/get-relation-field-id/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a QuintaDB `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/quintaDB/actions/get-relation-field-id/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "entity_id": "string",
    "property_id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/quintaDB/actions/get-relation-field-id/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "entity_id": "string",
      "property_id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `entity_id` | string | yes |  |
| `property_id` | string | yes |  |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native QuintaDB API returns.

## Native endpoint

Through the native QuintaDB API, this operation is `GET /entities/:entity_id/get_rel_id/:property_id.json` (base URL `https://quintadb.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-relation-field-id.md) for the provider-specific parameters and requirements.

