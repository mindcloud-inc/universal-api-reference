# Sisense: Delete Table Column

Deletes a column from a Sisense table.

```
POST https://connect.mindcloud.co/v2/universal/apps/sisense/actions/delete-table-column/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Sisense `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sisense/actions/delete-table-column/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sisense/actions/delete-table-column/run', {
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
| `columns[].id` | string | no | The identifier of a column to keep after deletion. |
| `columns[].name` | string | no | The name of a column to keep after deletion. |
| `columns[].oid` | string | no | The oid of a column to keep after deletion. |
| `columns[].type` | string | no | The Sisense column type integer for a remaining column. |
| `datamodelId` | string | no | The Datamodel oid. |
| `datasetId` | string | no | The Dataset oid. |
| `tableId` | string | no | The Table oid. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Sisense API returns.

## Native endpoint

Through the native Sisense API, this operation is `PATCH /api/v2/datamodels/:datamodelId/datasets/:datasetId/tables/:tableId` (base URL `https://signup-126940n0.sisense.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-table-column.md) for the provider-specific parameters and requirements.

