# Appwrite: Create relationship column

Creates a new relationship column in your Appwrite project.

```
POST https://connect.mindcloud.co/v2/universal/apps/appwrite/actions/tables-dbcreate-relationship-column/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Appwrite `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/appwrite/actions/tables-dbcreate-relationship-column/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "databaseId": "string",
    "tableId": "string",
    "relatedTableId": "string",
    "type": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/appwrite/actions/tables-dbcreate-relationship-column/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "databaseId": "string",
      "tableId": "string",
      "relatedTableId": "string",
      "type": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `databaseId` | string | yes | Database ID. |
| `tableId` | string | yes | Table ID. |
| `relatedTableId` | string | yes | Related Table ID. |
| `type` | string | yes | Relation type |
| `twoWay` | boolean | no | Is Two Way? |
| `key` | string | no | Column Key. |
| `twoWayKey` | string | no | Two Way Column Key. |
| `onDelete` | string | no | Constraints option |

## Response

```json
{
  "success": true,
  "data": [
    {
      "$createdAt": "string",
      "$updatedAt": "string",
      "array": true,
      "error": "string",
      "key": "string",
      "onDelete": "string",
      "relatedTable": "string",
      "relationType": "string",
      "required": true,
      "side": "string",
      "status": "string",
      "twoWay": true,
      "twoWayKey": "string",
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `$createdAt` | string | Column creation date in ISO 8601 format. |
| `$updatedAt` | string | Column update date in ISO 8601 format. |
| `array` | boolean | Is column an array? |
| `error` | string | Error message. Displays error generated on failure of creating or deleting an column. |
| `key` | string | Column Key. |
| `onDelete` | string | How deleting the parent document will propagate to child documents. |
| `relatedTable` | string | The ID of the related table. |
| `relationType` | string | The type of the relationship. |
| `required` | boolean | Is column required? |
| `side` | string | Whether this is the parent or child side of the relationship |
| `status` | string | Column status. Possible values: `available`, `processing`, `deleting`, `stuck`, or `failed` |
| `twoWay` | boolean | Is the relationship two-way? |
| `twoWayKey` | string | The key of the two-way relationship. |
| `type` | string | Column type. |

## Native endpoint

Through the native Appwrite API, this operation is `POST /tablesdb/{databaseId}/tables/{tableId}/columns/relationship` (base URL `https://cloud.appwrite.io/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/tables-dbcreate-relationship-column.md) for the provider-specific parameters and requirements.

