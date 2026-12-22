# Baserow: List Fields

Retrieves fields from a Baserow table.

```
POST https://connect.mindcloud.co/v2/universal/apps/baserow/actions/list-fields/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Baserow `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/baserow/actions/list-fields/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "tableId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/baserow/actions/list-fields/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "tableId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `tableId` | number | yes | The Baserow table whose fields you want to inspect. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "databaseId": 1,
      "dbIndex": true,
      "description": {},
      "id": 1,
      "immutableProperties": true,
      "immutableType": true,
      "longTextEnableRichText": true,
      "name": "Ava Chen",
      "order": 1,
      "primary": true,
      "readOnly": true,
      "tableId": 1,
      "textDefault": "string",
      "type": "string",
      "workspaceId": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `databaseId` | number |  |
| `dbIndex` | boolean |  |
| `description` | object |  |
| `id` | number |  |
| `immutableProperties` | boolean |  |
| `immutableType` | boolean |  |
| `longTextEnableRichText` | boolean |  |
| `name` | string |  |
| `order` | number |  |
| `primary` | boolean |  |
| `readOnly` | boolean |  |
| `tableId` | number |  |
| `textDefault` | string |  |
| `type` | string |  |
| `workspaceId` | number |  |

## Native endpoint

Through the native Baserow API, this operation is `GET /api/database/fields/table/:table_id/` (base URL `https://api.baserow.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-fields.md) for the provider-specific parameters and requirements.

