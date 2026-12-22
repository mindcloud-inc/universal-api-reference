# iLovePDFv2: Start Validate PDF/A Task

Starts a PDF/A validation task in iLovePDFv2.

```
POST https://connect.mindcloud.co/v2/universal/apps/iLovePDFv2/actions/start-validatepdfa-task/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a iLovePDFv2 `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/iLovePDFv2/actions/start-validatepdfa-task/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "region": "us"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/iLovePDFv2/actions/start-validatepdfa-task/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "region": "us"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `region` | list | yes | Processing region / jurisdiction. One of: `0`, `1`, `2`, `3`, `4`. Default: `us`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "remaining_credits": 1,
      "remaining_files": 1,
      "server": "string",
      "task": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `remaining_credits` | number | Remaining credit allowance. |
| `remaining_files` | number | Remaining monthly file allowance. |
| `server` | string | Assigned iLoveAPI processing server. |
| `task` | string | Task identifier for upload/process/download calls. |

## Native endpoint

Through the native iLovePDFv2 API, this operation is `GET /start/validatepdfa/:region` (base URL `https://api.ilovepdf.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/start-validatepdfa-task.md) for the provider-specific parameters and requirements.

