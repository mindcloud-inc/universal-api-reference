# AnyDB: Remove Record From Parents

Removes a record from parent records in AnyDB.

```
POST https://connect.mindcloud.co/v2/universal/apps/anyDB/actions/remove-record-from-parents/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a AnyDB `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/anyDB/actions/remove-record-from-parents/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "recordId": "string",
    "databaseId": "string",
    "teamId": "string",
    "removeFromIds": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/anyDB/actions/remove-record-from-parents/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "recordId": "string",
      "databaseId": "string",
      "teamId": "string",
      "removeFromIds": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `recordId` | string | yes | The AnyDB record ID. |
| `databaseId` | string | yes | The AnyDB database ID. |
| `teamId` | string | yes | The AnyDB team ID. |
| `removeFromIds` | string<string> | yes | Comma-separated AnyDB parent IDs to detach the record from. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native AnyDB API returns.

## Native endpoint

Through the native AnyDB API, this operation is `DELETE /api/integrations/ext/remove` (base URL `https://app.anydb.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/remove-record-from-parents.md) for the provider-specific parameters and requirements.

