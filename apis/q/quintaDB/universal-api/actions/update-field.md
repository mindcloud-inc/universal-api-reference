# QuintaDB: Update Field

Updates an existing field in QuintaDB.

```
POST https://connect.mindcloud.co/v2/universal/apps/quintaDB/actions/update-field/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a QuintaDB `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/quintaDB/actions/update-field/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "app_id": "string",
    "entity_id": "string",
    "name": "Ava Chen",
    "property_id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/quintaDB/actions/update-field/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "app_id": "string",
      "entity_id": "string",
      "name": "Ava Chen",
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
| `app_id` | string | yes |  |
| `entity_id` | string | yes |  |
| `name` | string | yes |  |
| `property_id` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "field": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `field` | object | Updated QuintaDB field. |

## Native endpoint

Through the native QuintaDB API, this operation is `PUT /apps/:app_id/entities/:entity_id/properties/:property_id.json` (base URL `https://quintadb.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-field.md) for the provider-specific parameters and requirements.

