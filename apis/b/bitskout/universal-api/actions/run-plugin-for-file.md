# Bitskout: Run Plugin for File

Runs a Bitskout plugin on a file.

```
POST https://connect.mindcloud.co/v2/universal/apps/bitskout/actions/run-plugin-for-file/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Bitskout `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bitskout/actions/run-plugin-for-file/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "plugin": "string",
    "fileUrl": "https://example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/bitskout/actions/run-plugin-for-file/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "plugin": "string",
      "fileUrl": "https://example.com"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `plugin` | list<string> | yes | Unique Plugin ID returned by List Plugins. |
| `fileUrl` | string | yes | Direct download URL for the file that Bitskout should process. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Bitskout API returns.

## Native endpoint

Through the native Bitskout API, this operation is `POST /powerauto/run_file` (base URL `https://api.bitskout.com/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/run-plugin-for-file.md) for the provider-specific parameters and requirements.

