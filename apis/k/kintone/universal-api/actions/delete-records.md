# Kintone: Delete Records

Deletes existing records from Kintone.

```
POST https://connect.mindcloud.co/v2/universal/apps/kintone/actions/delete-records/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Kintone `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/kintone/actions/delete-records/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "appId": 1,
    "recordIds[]": [
      1
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/kintone/actions/delete-records/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "appId": 1,
      "recordIds[]": [1]
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `appId` | number | yes | The Kintone app ID. |
| `recordIds[]` | array<number> | yes | The record IDs to delete. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `revisions[]` | array<number> | no | Optional revision numbers that must match before deletion succeeds. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Kintone API returns.

## Native endpoint

Through the native Kintone API, this operation is `DELETE /records.json` (base URL `{{credentials.baseUrl}}/k/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-records.md) for the provider-specific parameters and requirements.

