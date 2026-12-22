# Appwrite: Create index

Creates a new index in your Appwrite project.

```
POST https://connect.mindcloud.co/v2/universal/apps/appwrite/actions/tables-dbcreate-index/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Appwrite `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/appwrite/actions/tables-dbcreate-index/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "databaseId": "string",
    "tableId": "string",
    "key": "string",
    "type": "string",
    "columns[]": [
      "string"
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/appwrite/actions/tables-dbcreate-index/run', {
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
      "key": "string",
      "type": "string",
      "columns[]": ["string"]
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `columns` | string | no | Array of columns to index. Maximum of 100 columns are allowed, each 32 characters long. |
| `databaseId` | string | yes | Database ID. |
| `lengths` | string | no | Length of index. Maximum of 100 |
| `orders` | string | no | Array of index orders. Maximum of 100 orders are allowed. |
| `tableId` | string | yes | Table ID. You can create a new table using the Database service [server integration](https://appwrite.io/docs/references/cloud/server-dart/tablesDB#createTable). |
| `key` | string | yes | Index Key. |
| `type` | string | yes | Index type. |
| `columns[]` | array<string> | yes | Array of columns to index. Maximum of 100 columns are allowed, each 32 characters long. |
| `orders[]` | array<string> | no | Array of index orders. Maximum of 100 orders are allowed. |
| `lengths[]` | array<number> | no | Length of index. Maximum of 100 |

## Response

```json
{
  "success": true,
  "data": [
    {
      "$createdAt": "string",
      "$id": "string",
      "$updatedAt": "string",
      "columns": [
        "string"
      ],
      "error": "string",
      "key": "string",
      "lengths": [
        1
      ],
      "orders": [
        "string"
      ],
      "status": "string",
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `$createdAt` | string | Index creation date in ISO 8601 format. |
| `$id` | string | Index ID. |
| `$updatedAt` | string | Index update date in ISO 8601 format. |
| `columns` | array<string> | Index columns. |
| `error` | string | Error message. Displays error generated on failure of creating or deleting an index. |
| `key` | string | Index Key. |
| `lengths` | array<number> | Index columns length. |
| `orders` | array<string> | Index orders. |
| `status` | string | Index status. Possible values: `available`, `processing`, `deleting`, `stuck`, or `failed` |
| `type` | string | Index type. |

## Native endpoint

Through the native Appwrite API, this operation is `POST /tablesdb/{databaseId}/tables/{tableId}/indexes` (base URL `https://cloud.appwrite.io/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/tables-dbcreate-index.md) for the provider-specific parameters and requirements.

