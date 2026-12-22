# Amberscript: Export VTT

Retrieves VTT subtitle export for an Amberscript job.

```
POST https://connect.mindcloud.co/v2/universal/apps/amberscript/actions/export-vtt/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Amberscript `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/amberscript/actions/export-vtt/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "jobId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/amberscript/actions/export-vtt/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "jobId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `jobId` | string | yes | The finished job to export. |
| `maxCharsPerRow` | number | no | Maximum characters per subtitle row. Default: `42`. |
| `maxNumberOfRows` | number | no | Maximum number of subtitle rows per caption. Default: `2`. |
| `maxScreenTimePerRowSeconds` | number | no | Maximum number of seconds allocated to each subtitle row. Default: `2`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Amberscript API returns.

## Native endpoint

Through the native Amberscript API, this operation is `GET /jobs/export-vtt` (base URL `https://api.amberscript.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/export-vtt.md) for the provider-specific parameters and requirements.

