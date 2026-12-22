# Firebolt: Check Async Query Status

Retrieves asynchronous query status from Firebolt.

```
POST https://connect.mindcloud.co/v2/universal/apps/firebolt/actions/check-async-query-status/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Firebolt `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/firebolt/actions/check-async-query-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "engineUrl": "01abcde12345.api.us-east-1.app.firebolt.io",
    "asyncToken": "CiQ..."
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/firebolt/actions/check-async-query-status/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "engineUrl": "01abcde12345.api.us-east-1.app.firebolt.io",
      "asyncToken": "CiQ..."
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `engineUrl` | string | yes | Firebolt engine URL host or engine endpoint used to check async query status. Example: `01abcde12345.api.us-east-1.app.firebolt.io`. |
| `asyncToken` | string | yes | Async query token returned by Firebolt. Example: `CiQ...`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `database` | string | no | Database to target for user-engine async status checks when required. Example: `analytics`. |
| `engineName` | string | no | User engine name to target when checking async query status on a user engine. Example: `mc_fb_act_20260422_engine`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "accountName": "Ava Chen",
      "endTime": "string",
      "errorMessage": "string",
      "queryId": "string",
      "requestId": "string",
      "retries": "string",
      "scannedBytes": "string",
      "scannedRows": "string",
      "startTime": "string",
      "status": "string",
      "submittedTime": "string",
      "userName": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `accountName` | string |  |
| `endTime` | string |  |
| `errorMessage` | string |  |
| `queryId` | string |  |
| `requestId` | string |  |
| `retries` | string |  |
| `scannedBytes` | string |  |
| `scannedRows` | string |  |
| `startTime` | string |  |
| `status` | string |  |
| `submittedTime` | string |  |
| `userName` | string |  |

## Native endpoint

Through the native Firebolt API, this operation is `POST https://:engineUrl` (base URL `https://api.app.firebolt.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/check-async-query-status.md) for the provider-specific parameters and requirements.

