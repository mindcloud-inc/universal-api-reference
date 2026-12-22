# Ninox: List Records

Retrieves records from a Ninox table.

```
POST https://connect.mindcloud.co/v2/universal/apps/ninox/actions/list-records/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Ninox `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ninox/actions/list-records/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "teamId": "YcHTn3ir8XNSp5EXK",
    "dbId": "database_id",
    "tableId": "table_id"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ninox/actions/list-records/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "teamId": "YcHTn3ir8XNSp5EXK",
      "dbId": "database_id",
      "tableId": "table_id"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `teamId` | string | yes | Workspace ID that owns the database. Example: `YcHTn3ir8XNSp5EXK`. |
| `dbId` | string | yes | Database ID that owns the table. Example: `database_id`. |
| `tableId` | string | yes | Table ID whose records to list. Example: `table_id`. |
| `choiceStyle` | string | no | Optional choice formatting style for returned fields. Example: `text`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createdAt": 1,
      "fields": {},
      "id": 1,
      "modifiedAt": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdAt` | number | Record creation timestamp. |
| `fields` | object | Record field values. |
| `id` | number | Record ID. |
| `modifiedAt` | number | Record last-modified timestamp. |

## Native endpoint

Through the native Ninox API, this operation is `GET teams/:teamid/databases/:dbid/tables/:tableid/records` (base URL `https://api.ninox.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-records.md) for the provider-specific parameters and requirements.

