# Grist: Replace Records

Replaces records in a Grist table.

```
POST https://connect.mindcloud.co/v2/universal/apps/grist/actions/replace-records/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Grist `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/grist/actions/replace-records/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "docId": "string",
    "tableId": "string",
    "records": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/grist/actions/replace-records/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "docId": "string",
      "tableId": "string",
      "records": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `docId` | string | yes | Document ID |
| `tableId` | list<string> | yes | Table ID (e.g. Table1) |
| `records` | string | yes | Array of {require: {col: val}, fields: {col: val}} |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `noparse` | boolean | no | Skip string parsing |
| `onmany` | string | no | When multiple match: first, none, or all |
| `noadd` | boolean | no | Do not add new records |
| `noupdate` | boolean | no | Do not update existing records |

## Response

```json
{
  "success": true,
  "data": [
    {
      "value": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `value` | string | Empty response body. Grist docs for PUT /docs/{docId}/tables/{tableId}/records document HTTP 200 with 'Nothing returned'. |

## Native endpoint

Through the native Grist API, this operation is `PUT /docs/:docId/tables/:tableId/records` (base URL `https://docs.getgrist.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/replace-records.md) for the provider-specific parameters and requirements.

