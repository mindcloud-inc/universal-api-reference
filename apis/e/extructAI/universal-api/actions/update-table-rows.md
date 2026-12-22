# Extruct AI: Update Table Rows

Updates table rows in Extruct AI.

```
POST https://connect.mindcloud.co/v2/universal/apps/extructAI/actions/update-table-rows/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Extruct AI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/extructAI/actions/update-table-rows/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "tableId": "string",
    "rows[]": [
      {}
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/extructAI/actions/update-table-rows/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "tableId": "string",
      "rows[]": [{}]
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
| `rows[]` | array<object> | yes | Array of row update objects; each requires `data` and can include `id` for the target row. |
| `run` | boolean | no | Whether to run the table after updating rows. Default: `false`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "company_profile_id": "string",
      "created_at": "2026-05-07T12:00:00.000Z",
      "data": {},
      "id": "string",
      "metadata": {},
      "parent_data": {},
      "parent_row_id": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `company_profile_id` | string |  |
| `created_at` | date |  |
| `data` | object |  |
| `id` | string |  |
| `metadata` | object |  |
| `parent_data` | object |  |
| `parent_row_id` | string |  |

## Native endpoint

Through the native Extruct AI API, this operation is `PATCH /v1/tables/:table_id/rows` (base URL `https://api.extruct.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-table-rows.md) for the provider-specific parameters and requirements.

