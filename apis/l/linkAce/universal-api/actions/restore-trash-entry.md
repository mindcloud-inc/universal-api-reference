# LinkAce: Restore Trash Entry

Restores a trashed entry in LinkAce.

```
POST https://connect.mindcloud.co/v2/universal/apps/linkAce/actions/restore-trash-entry/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a LinkAce `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/linkAce/actions/restore-trash-entry/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/linkAce/actions/restore-trash-entry/run', {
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



## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native LinkAce API returns.

## Native endpoint

Through the native LinkAce API, this operation is `PATCH /trash/restore` (base URL `https://demo.linkace.org/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/restore-trash-entry.md) for the provider-specific parameters and requirements.

