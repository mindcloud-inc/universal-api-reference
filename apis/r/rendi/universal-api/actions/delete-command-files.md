# Rendi: Delete Command Files

Deletes stored output files for a command in Rendi.

```
POST https://connect.mindcloud.co/v2/universal/apps/rendi/actions/delete-command-files/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Rendi `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rendi/actions/delete-command-files/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "commandId": "5f3f7a72-f14e-4f02-8feb-8debbf29eeac"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rendi/actions/delete-command-files/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "commandId": "5f3f7a72-f14e-4f02-8feb-8debbf29eeac"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `commandId` | string | yes | UUID of the command whose stored files should be deleted. Example: `5f3f7a72-f14e-4f02-8feb-8debbf29eeac`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Rendi API returns.

## Native endpoint

Through the native Rendi API, this operation is `DELETE /v1/commands/:command_id/files` (base URL `https://api.rendi.dev`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-command-files.md) for the provider-specific parameters and requirements.

