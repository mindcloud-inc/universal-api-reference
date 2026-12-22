# QuintaDB: Update All Records

Updates all records in a QuintaDB form.

```
POST https://connect.mindcloud.co/v2/universal/apps/quintaDB/actions/update-all-records/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a QuintaDB `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/quintaDB/actions/update-all-records/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "app_id": "string",
    "confirm_action": "string",
    "entity_id": "string",
    "update_id": "string",
    "update_term": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/quintaDB/actions/update-all-records/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "app_id": "string",
      "confirm_action": "string",
      "entity_id": "string",
      "update_id": "string",
      "update_term": "string"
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
| `confirm_action` | string | yes |  |
| `entity_id` | string | yes |  |
| `update_id` | string | yes |  |
| `update_term` | string | yes |  |
| `view` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "success": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `success` | string | Bulk update-all confirmation returned by QuintaDB. |

## Native endpoint

Through the native QuintaDB API, this operation is `POST /dtypes/confirm_action/:app_id/:entity_id.json` (base URL `https://quintadb.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-all-records.md) for the provider-specific parameters and requirements.

