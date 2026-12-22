# AppWright: Create Job

Creates a new job in AppWright.

```
POST https://connect.mindcloud.co/v2/universal/apps/appWright/actions/create-job/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a AppWright `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/appWright/actions/create-job/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "cmd": "awCreateJob"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/appWright/actions/create-job/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "cmd": "awCreateJob"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `cmd` | string | yes | Default: `awCreateJob`. |
| `ProcessType` | list<string> | no |  |
| `JobMode` | list<string> | no |  |
| `JobNumber` | string | no |  |
| `Order_description` | string | no |  |
| `order_resourceid` | string | no |  |
| `Order_restypid` | string | no |  |
| `Order_ResDesc` | string | no |  |
| `Request_Date` | string | no |  |
| `udb_lotnumber` | number | no |  |
| `udb_address` | string | no |  |
| `udb_model` | string | no |  |
| `udb_community` | string | no |  |
| `udb_customer` | string | no |  |
| `udb_abbreviated` | string | no |  |
| `udb_elevation` | string | no |  |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native AppWright API returns.

## Native endpoint

Through the native AppWright API, this operation is `POST awAPI/awAPI.asp` (base URL `https://{{credentials.clientId}}.AppWright.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-job.md) for the provider-specific parameters and requirements.

