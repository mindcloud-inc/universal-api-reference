# iLovePDFv2: Download Task Result

Downloads output files for an iLovePDFv2 task.

```
POST https://connect.mindcloud.co/v2/universal/apps/iLovePDFv2/actions/download-task-result/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a iLovePDFv2 `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/iLovePDFv2/actions/download-task-result/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "server": "string",
    "task": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/iLovePDFv2/actions/download-task-result/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "server": "string",
      "task": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `server` | string | yes | Processing server from Start Task. |
| `task` | string | yes | Task ID to download. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "file": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `file` | string |  |

## Native endpoint

Through the native iLovePDFv2 API, this operation is `GET https://:server/v1/download/:task` (base URL `https://api.ilovepdf.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/download-task-result.md) for the provider-specific parameters and requirements.

