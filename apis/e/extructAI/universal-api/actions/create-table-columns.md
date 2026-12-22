# Extruct AI: Create Table Columns

Creates table columns in Extruct AI.

```
POST https://connect.mindcloud.co/v2/universal/apps/extructAI/actions/create-table-columns/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Extruct AI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/extructAI/actions/create-table-columns/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "tableId": "string",
    "columnConfigs[]": [
      {}
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/extructAI/actions/create-table-columns/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "tableId": "string",
      "columnConfigs[]": [{}]
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `tableId` | string | yes | Target table identifier. |
| `columnConfigs[]` | array<object> | yes | List of new column config objects. |
| `insertAfter` | string | no | Defaults to true; may also be false or a column ID string. Default: `true`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "config": {
        "key": "string",
        "kind": "string",
        "name": "Ava Chen"
      },
      "created_at": "2026-05-07T12:00:00.000Z",
      "id": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `config.key` | string |  |
| `config.kind` | string |  |
| `config.name` | string |  |
| `created_at` | date |  |
| `id` | string |  |

## Native endpoint

Through the native Extruct AI API, this operation is `POST /v1/tables/:table_id/columns` (base URL `https://api.extruct.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-table-columns.md) for the provider-specific parameters and requirements.

