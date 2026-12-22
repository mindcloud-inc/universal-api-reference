# Appwrite: Create datetime column

Creates a new datetime column in your Appwrite project.

```
POST https://connect.mindcloud.co/v2/universal/apps/appwrite/actions/tables-dbcreate-datetime-column/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Appwrite `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/appwrite/actions/tables-dbcreate-datetime-column/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "databaseId": "string",
    "tableId": "string",
    "key": "string",
    "required": true
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/appwrite/actions/tables-dbcreate-datetime-column/run', {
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
      "required": true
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
| `key` | string | yes | Column Key. |
| `required` | boolean | yes | Is column required? |
| `default` | string | no | Default value for the column in [ISO 8601](https://www.iso.org/iso-8601-date-and-time-format.html) format. Cannot be set when column is required. |
| `array` | boolean | no | Is column an array? |

## Response

```json
{
  "success": true,
  "data": [
    {
      "$createdAt": "string",
      "$updatedAt": "string",
      "array": true,
      "default": "string",
      "error": "string",
      "format": "string",
      "key": "string",
      "required": true,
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
| `$createdAt` | string | Column creation date in ISO 8601 format. |
| `$updatedAt` | string | Column update date in ISO 8601 format. |
| `array` | boolean | Is column an array? |
| `default` | string | Default value for column when not provided. Only null is optional |
| `error` | string | Error message. Displays error generated on failure of creating or deleting an column. |
| `format` | string | ISO 8601 format. |
| `key` | string | Column Key. |
| `required` | boolean | Is column required? |
| `status` | string | Column status. Possible values: `available`, `processing`, `deleting`, `stuck`, or `failed` |
| `type` | string | Column type. |

## Native endpoint

Through the native Appwrite API, this operation is `POST /tablesdb/{databaseId}/tables/{tableId}/columns/datetime` (base URL `https://cloud.appwrite.io/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/tables-dbcreate-datetime-column.md) for the provider-specific parameters and requirements.

