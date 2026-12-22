# LOBSTR.IO: Check Sync Status

Retrieves sync task status from LOBSTR.IO.

```
POST https://connect.mindcloud.co/v2/universal/apps/lOBSTRIO/actions/check-sync-status/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a LOBSTR.IO `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/lOBSTRIO/actions/check-sync-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "syncTaskId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/lOBSTRIO/actions/check-sync-status/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "syncTaskId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `syncTaskId` | string | yes | The synchronization task ID returned by Sync Account or Refresh Cookies. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "accountHash": "string",
      "id": "string",
      "object": "string",
      "statusCode": 1,
      "statusText": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `accountHash` | string |  |
| `id` | string |  |
| `object` | string |  |
| `statusCode` | number |  |
| `statusText` | string |  |

## Native endpoint

Through the native LOBSTR.IO API, this operation is `GET /v1/synchronize/:sync_task_id` (base URL `https://api.lobstr.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/check-sync-status.md) for the provider-specific parameters and requirements.

